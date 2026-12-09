# Engineering Skills

Reusable, cross-platform AI Agent skills for software and data engineering.

This repository provides practical, composable skills for engineering workflows, with a focus on repeatable execution, evidence-based diagnosis, safe automation, and portability across AI coding agents.

## Goals

- **Tool-agnostic core**: keep skill instructions independent of any single agent or vendor.
- **Portable distribution**: support Pi, Claude Code, Codex, Cursor, OpenCode, and other Agent Skills-compatible tools through thin adapters where needed.
- **Evidence-first engineering**: verify repository state, runtime behavior, schemas, logs, and data before making claims.
- **Safe automation**: make read-only work easy to automate while requiring explicit approval for production-impacting actions.
- **Composable workflows**: reuse existing project knowledge, scripts, and specialized skills instead of duplicating them.

## Initial skill roadmap

| Area | Skill | Purpose | Status |
|---|---|---|---|
| Brand integration | `brand-sync-lookup` | Read-only lookup of sync status, failures, and document history | Planned |
| Brand integration | `brand-sync-investigation` | Trace a document through the callback pipeline and identify evidence-backed failure causes | Planned |
| Brand integration | `brand-regression` | Analyze code changes and determine affected brands and regression scenarios | Planned |
| Engineering | `diagnose-bug` | Evidence-led debugging and root-cause analysis | Planned |
| Engineering | `code-review` | Structured, risk-focused code review | Planned |
| Data engineering | `data-investigation` | SQL and data-pipeline investigation | Planned |

## Repository structure

```text
.
├── skills/                 # Portable Agent Skills
│   ├── brand/
│   ├── engineering/
│   └── data/
├── adapters/               # Agent-specific installation and runtime guidance
├── integrations/           # Optional tool and service integration guidance
├── templates/              # Reusable reports and artifacts
├── evals/                  # Skill routing and behavior evaluations
├── docs/                   # Architecture, setup, security, and development docs
├── AGENTS.md               # Repository-wide agent instructions
├── CONTRIBUTING.md
├── SECURITY.md
└── CHANGELOG.md
```

## Design principles

1. A skill should have a clear trigger, scope, inputs, workflow, outputs, and safety boundaries.
2. Skills must distinguish verified facts from assumptions and unknowns.
3. Environment-specific values and credentials must come from the target project or approved local configuration, never from hardcoded examples.
4. Production writes, releases, destructive actions, and business decisions require explicit human approval.
5. Skills should reference external knowledge sources rather than copying large or fast-changing project-specific documentation.
6. Keep agent-specific metadata and installation differences in `adapters/`, not in the portable skill core.

## Safety baseline

- Never commit passwords, tokens, private keys, customer data, or production connection secrets.
- Treat production access as read-only by default.
- Do not execute production data mutations, resend/replay operations, destructive file operations, or releases without explicit approval.
- Generate reviewable SQL or change plans before any database mutation.
- Redact sensitive identifiers and payloads in reports and examples.

## Getting started

Browse `skills/` for available skills. Each skill is documented in its own `SKILL.md`.

Installation instructions for supported agents will be maintained in [docs/installation.md](docs/installation.md).

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for authoring, validation, and pull request guidelines.

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE).
