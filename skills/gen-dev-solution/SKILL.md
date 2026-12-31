---
name: gen-dev-solution
description: 根据代码改动（commit/diff）重新生成 Jira Issue 的「开发方案」章节。严格遵循 Jira wiki markup 格式，通过 REST API 读取原始描述、定位锚点替换、PUT 写回并回读校验。适用于用户提供 commit/issue 并要求「生成/重新生成/更新开发方案」的场景。
---

# 根据开发结果重新生成开发方案

本文档沉淀自实际踩坑经验。凡是生成/更新 Jira Issue 的「开发方案」章节，必须遵循下面的流程与 wiki markup 语法，否则会出现列表编号全是 1、花括号内容被当宏解析、段落换行错乱等显示问题。

## 触发条件

当用户说以下内容时触发：
- "生成开发方案" / "重新生成开发方案" / "更新开发方案"
- 提供 commit hash 或 Jira issue 号，要求"按之前的方式生成/更新开发方案"
- 代码改动已完成，需要把开发结果回写到 Jira

## 一、前置：获取 Jira 凭证（PAT）

Jira REST API 操作所需的 PAT 从**已加载的 JiraConflunce MCP 配置**中读取（认证信息在 `mcpServers.JiraConflunce.env` 下）。配置文件位置随开发者/IDE 不同而不同，按下面顺序找，命中哪个用哪个：

| IDE / 工具 | 常见配置路径 |
|------------|--------------|
| Trae | `~/.trae-cn-server/data/Machine/mcp.json` |
| Cursor | `~/.cursor/mcp.json` |
| Claude Code | `~/.claude.json`（顶层 `mcpServers` 字段） |
| Claude Desktop | `~/.config/Claude/claude_desktop_config.json`（Linux）/ `~/Library/Application Support/Claude/claude_desktop_config.json`（macOS） |
| Windsurf | `~/.codeium/windsurf/mcp_config.json` |
| VS Code | `~/.vscode/mcp.json`（用户级）/ `.vscode/mcp.json`（项目级） |
| opencode | `~/.config/opencode/opencode.json`（全局）/ `opencode.json`（项目级） |
| 项目级 | `<项目根>/.mcp.json` |

一个都找不到时，用 `JIRA_PERSONAL_TOKEN` 全局搜索定位（该 key 唯一）：

```bash
grep -rl "JIRA_PERSONAL_TOKEN" ~/.trae-cn-server ~/.cursor ~/.claude.json ~/.config/Claude ~/.codeium ~/.vscode ~/.config/opencode . 2>/dev/null | head -5
```

找到后抽取 PAT（把 `<配置文件>` 换成实际路径）：

```bash
cat <配置文件> | python3 -c "import json,sys; d=json.load(sys.stdin); e=d['mcpServers']['JiraConflunce']['env']; print('JIRA_URL=' + e['JIRA_URL']); print('JIRA_TOKEN=' + e['JIRA_PERSONAL_TOKEN'])"
```

> 注意：`mcpServers.JiraConflunce.env` 的抽取结构适用于 Trae / Cursor / Claude 这类 MCP 标准 schema；VS Code 用顶层 `servers`、opencode 用顶层 `mcp`（env 写作 `environment`）。若上面命令报 KeyError，直接打开命中的文件，取 `JIRA_URL` 与 `JIRA_PERSONAL_TOKEN` 两行即可。

- 认证方式：Header 用 `Authorization: Bearer <PAT>`，**不能用 Basic**（Basic 会 401）。
- 后续命令中引用的环境变量：
  - `JIRA_BASE_URL` = JIRA_URL（如 `https://jira.i.uco.com/`）
  - `JIRA_API_TOKEN` = JIRA_PERSONAL_TOKEN

## 二、获取代码改动并理解逻辑

- `git show <commit>` 或 `git diff` 查看改动；`git log --oneline -8` 定位最近提交。
- 读相关源码上下文，理解改动的调用链、触发分支（如提前 return、拦截条件、兜底分支）。
- **重点**：改动若是「抽取方法/重构」类，必须理解新方法在调用链中的位置，以及它相对原逻辑是否改变了执行时机（如从「方法内联、提前 return 后走不到」变为「独立调用、无条件执行」，从而覆盖新场景）。

## 三、读取 Issue 原始描述（关键前提）

- Jira Description 实际存储的是 **wiki markup**（如 `h2. *背景*`、`# 条目`、`* 条目`、`{code:sql}...{code}`），**不是** Markdown。
- 用 `jira_get_issue`（MCP）读取到的是服务端转好的类 Markdown 文本，**不要拿它当原文去拼接写回**。
- **必须用 Jira REST API 读取原始字段**再拼接：

```bash
curl -s -H "Authorization: Bearer $JIRA_API_TOKEN" \
  "${JIRA_BASE_URL}rest/api/2/issue/INT-XXXXX?fields=description" \
  -o /tmp/issue.json
```

- 提取原始字段：
  `python3 -c "import json; print(json.load(open('/tmp/issue.json'))['fields']['description'])"`
- 用原始 `h2. *xxx*` 锚点切分。INT issue 常见章节标题（顺序）：背景 / 业务期望 / 产品方案 / 开发方案 / 注意事项 / 自测场景 / 上线操作。

## 四、定位「开发方案」章节并替换

```python
import re

start = desc.find('h2. *开发方案*')
if start == -1:
    raise RuntimeError('未找到「开发方案」锚点，停止写入，禁止在无锚点情况下追加/覆盖描述')

# 默认结束位置：下一个 h2（注意事项/自测场景/测试环境配置等因单而异，动态定位，不写死）
m = re.search(r'^h2\.', desc[start + 1:], flags=re.M)
next_h2 = start + 1 + m.start() if m else len(desc)

# 若「开发方案」章节内存在用户手动添加的内容（图片 !image-...png! / 测试订单备注），
# 替换到该内容之前为止，保留用户手动内容
img_pos = desc.find('!image-', start, next_h2)
end = img_pos if img_pos != -1 else next_h2

prefix, suffix = desc[:start], desc[end:]
new_desc = prefix + NEW_CONTENT.rstrip('\n') + ('\n\n' + suffix if suffix else '\n')
```

- 只替换「开发方案」锚点与「用户手动内容 / 下一个 h2」之间的内容，**绝不改动 prefix/suffix 里其它章节**。
- **找不到起始锚点必须中止并报错**，禁止把新内容直接拼接到描述末尾。
- 下一章标题必须动态定位；若开发方案已是最后章节，suffix 为空，保留一个结尾换行。
- **章节内若已有用户手动添加的截图/测试备注（`!image-` 开头），必须保留**，替换边界设为 `!image-` 之前，不要覆盖。

## 五、wiki markup 语法要点（不遵守会显示错乱）

### 1. 列表/编号：条目必须连续、条目之间不能有空行 ⭐核心坑

- **同一条目之间插空行 → Jira 会把每条拆成独立的 `<ol>`，每条都从 1 开始（看起来全是 1）。**
- 正确写法：一个列表块内，条目之间用**单个换行**连接，条目行首的标记（`#` 或 `*`）连续出现。用空行分隔的是「不同的列表块」，不是「列表里的条目」。
  ```
  # 拆分侧：Constant/Split/Dimension 新增 PRODUCT_TAG=3。
  # MergeRuleType 新增 DESIGNATED_TAG=3。
  # MergeService 改 canMergeJudgeByProduct。
  ```
  会渲染成一条连续编号的 `<ol>`（1、2、3）。
- `#`（有序/数字）与 `*`（无序/圆点）**不要混在同一块**；需要次级/分组信息时另起一个列表块并加说明句。

### 2. 花括号内容会被当成 Jira 宏 ⭐核心坑

- 写 `{1:产品编码,2:品牌}` 会被解析成宏，渲染错乱。
- 改写为纯文本，例如 `产品编码(1)、品牌(2)`、`CONTAIN_NOT_MERGE=0 限制不合并`、`PRODUCT=1`。
- 实在要字面量花括号，用 `{noformat}` 或代码块包裹。

### 3. 换行符：单一 `\n` 即可，不要双重 CRLF ⭐核心坑

- 用代码拼接时若先 `content.replace('\n','\r\n')` 又用 `'\r\n'.join(lines)`，会产生 `\r\r\n`，把段落/列表解析打断。
- 统一用单 `\n` 分隔行，交给 Jira 渲染。最终 PUT 的 body 是 JSON 字符串，`\n` 会被正确存储。

### 4. 标题层级

- `h2. *一级*`（= 每个大章节，已有模板勿改），方案内小节用 `h4. 小节`。
- 标题文本可用 `*加粗*`，如 `h4. *核心逻辑*`。
- `自测场景` 是「开发方案」下的模板自带小节，保持 `h3. *自测场景*` 不变。

### 5. 代码块

```
{code:sql}
ALTER TABLE `SalesOrderSplitRule` ADD COLUMN `tagSplitType` smallint ...;
{code}
```

- 语言类型：sql / php / bash 等。代码块首尾 `{code:语言}` 与 `{code}` 各占一行。

### 6. 其它

- 英文半角符号保持原样即可；避免在正文里用会被转义的裸 `{`、`}`。
- 内联强调可用 `*文本*`。代码标识符（方法名/变量名/字段名）用纯文本写，不要用 `{{}}` 或 `{}` 包裹（易踩宏坑）。

### 7. 表格（回传字段描述专用，四要素之一）

Jira wiki markup 表格语法（**不是** Markdown 表格）：表头行每格用双竖线 `||列名||`，数据行每格用单竖线 `|值|`，**每行首尾都要有竖线**；表格块前后各留一个空行与正文分隔，表格行之间不要插空行。表名/库名按规范写全 `库名.表名`（OPS / INT / OMS，Trino 写 `catalog.schema.table`）。

模板一：文件/字段回传品牌系统（描述中间表字段如何回传给品牌方，取值来源落到 OMS 具体表字段）

```
h4. *文件/字段回传品牌系统*
||中间表字段||类型/长度||是否必填||取值来源OMS||字段说明||
|platform_order_id|varchar(64)|是|OMS.SalesOrder.platformOrderId|平台订单号|
|grand_total|decimal(12,2)|是|OMS.SalesOrder.grandTotal|订单总额|
```

模板二：数据回传中间表（描述目标中间表自身的字段构成与上游取值）

```
h4. *数据回传中间表*
||字段名||是否必填||取值中间表字段||字段说明||
|platform_order_id|是|platform_order_id|平台订单号，唯一键组成部分|
|payload|否|（空值兜底 '{}'）|扩展属性 JSON|
```

- 小节标题用 `h4. *标题*`，**不要**写成带方括号的 `[文件/字段回传品牌系统]`——裸方括号在 Jira 中可能被当作页面链接解析。
- 单元格内不要再放裸花括号；需要枚举/映射时写纯文本（如 `状态：0待处理、1成功、2失败`）。
- 仅在需求确实涉及品牌回传/中间表字段映射时输出这两张表；无字段映射的需求不强制。

## 六、开发方案内容结构模板

`NEW_CONTENT` 建议按下述结构组织（小节用 `h4`，自测场景用 `h3`）：

```
h2. *开发方案*
h4. *现状逻辑*
[改动前逻辑、拦截条件、触发分支；点名被新改动覆盖的异常场景]

h4. *本次改动*
[改动内容与步骤，用 # 列表编号]
[补充说明/放行原理]

h4. *影响范围*
# 仅影响 XXX 链路；不改动既有 XXX 逻辑
# 行为不变的场景：……
# 无数据库变更、无 parameter 配置变更（无需 need-config-update 标签）

h3. *自测场景*
# 用例1
# 用例2
# 回归：……
```

## 七、写回与校验

- **更新必须走 Jira REST API（PUT），不要用 jira MCP 工具**：

```bash
curl -s -o /dev/null -w "%{http_code}\n" -X PUT \
  -H "Authorization: Bearer $JIRA_API_TOKEN" -H "Content-Type: application/json" \
  --data '{"fields":{"description":"<new_desc>"}}' \
  "${JIRA_BASE_URL}rest/api/2/issue/INT-XXXXX"
```

成功返回 204。

- PUT 后**必须回读校验渲染结果**（列表编号是否连续、宏是否被吞、用户手动内容是否保留）：

```bash
curl -s -H "Authorization: Bearer $JIRA_API_TOKEN" \
  "${JIRA_BASE_URL}rest/api/2/issue/INT-XXXXX?expand=renderedFields&fields=description"
```

- 校验要点：
  - `renderedFields.description` 中，同级条目应同处一个 `<ol>`（编号连续），`{code:sql}` 正常。
  - 标题层级：`h2`（大章节）/ `h4`（技术小节）/ `h3`（自测场景）。
  - prefix（开发方案之前）与用户手动内容及后缀（图片/测试环境配置之后）应**逐字节一致**。

## 八、踩坑症状速查（看到即排查）

| 症状 | 根因 | 处理 |
|------|------|------|
| 列表编号全是 1 | 同一条目间插了空行 → 每条独立 `<ol>` | 条目间去空行、单 `\n` 连续 |
| `{1:...}` 之类内容渲染异常/消失 | 被 Jira 当宏 | 改纯文本或 `{noformat}`/代码块 |
| 段落/列表粘连或解析断 | 拼接产生 `\r\r\n` | 全程单 `\n` |
| 写入后章节错位/被破坏 | 拿 MCP 的 Markdown 渲染文当原文写回 | 用 REST 读原始 wiki markup 再切分 |
| 401 鉴权失败 | 用 Basic 而非 Bearer | 用 `Authorization: Bearer $JIRA_API_TOKEN` |
| 覆盖了用户手动添加的截图/备注 | 替换边界取到下一个 h2 | 边界改为章节内首个 `!image-` 之前 |
| 找不到 PAT | 配置文件路径随 IDE 不同、写死了单一路径 | 按第一节的路径表/grep 定位当前环境的 JiraConflunce 配置 |
