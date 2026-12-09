# Contributing

Thanks for helping improve Engineering Skills.

## Before contributing
- Search for an existing skill or shared reference before creating a duplicate.
- Keep the portable skill core independent of a specific AI agent.
- Confirm that examples and workflows do not expose internal credentials, customer data, or proprietary source code.

## Adding a skill
Create a directory under the appropriate category in `skills/`. Each skill must include a `SKILL.md` with YAML frontmatter containing at least:

```yaml
---
name: skill-name
description: A concise description of what the skill does and when to use it.
---
```

The body should describe the skill's purpose, triggers, inputs, workflow, outputs, and safety constraints. Add supporting reference files only when they materially improve maintainability.

## Pull requests
A pull request should explain the problem and intended behavior, identify affected skills/adapters/integrations, include validation performed and limitations, and add or update evaluation cases for meaningful behavior changes.

## Safety review
Do not include secrets, production endpoints that are not intended for publication, customer records, internal business payloads, or proprietary code. Production-impacting operations must have clear human approval gates.
