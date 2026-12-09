# Architecture

## Layers

- **Skills**: portable workflows and decision logic, each rooted in a `SKILL.md`.
- **Adapters**: thin instructions for agent-specific discovery, invocation, and capability differences.
- **Integrations**: optional contracts and guidance for databases, issue trackers, Git, logs, and file transfer.
- **Templates**: stable output formats for reports and engineering artifacts.
- **Evaluations**: test cases for routing, correctness, safety, and compatibility.

## Portability rule

Keep core skill instructions independent of a particular agent runtime. Use adapters only when a platform requires different metadata, paths, or invocation behavior.

## Knowledge separation

General reusable methods belong here. Project-specific schemas, business rules, endpoints, credentials, and internal operational procedures belong in the relevant private project or knowledge repository and should be referenced through configured paths.
