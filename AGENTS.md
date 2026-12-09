# Repository Instructions

## Mission
Maintain a portable, reliable collection of AI Agent skills for software engineering and data engineering workflows.

## General rules
- Read relevant skill and repository documentation before changing behavior.
- Prefer small, focused changes with clear validation.
- Do not invent files, commands, schemas, APIs, table names, or runtime behavior. Inspect the source or clearly label assumptions.
- Keep reusable skill logic tool-agnostic. Put agent-specific behavior in `adapters/`.
- Reuse existing project documentation, scripts, and specialized skills where available.

## Safety
- Treat production systems as read-only by default.
- Require explicit human approval before production writes, data mutations, resend/replay operations, destructive file operations, releases, or externally visible business actions.
- Never expose or commit credentials, tokens, private keys, customer data, or sensitive production payloads.
- For database changes, prepare reviewable SQL and explain impact; do not execute without approval.
- Use least-privilege access and redact sensitive values in generated reports.

## Skill authoring
Every skill should define:
1. Name and concise description in YAML frontmatter.
2. Scope and explicit non-goals.
3. Trigger conditions and required inputs.
4. A deterministic workflow with evidence collection.
5. Output format and completion criteria.
6. Failure handling and uncertainty reporting.
7. Safety boundaries and approval gates.
8. Examples or evaluation cases where useful.

Keep `SKILL.md` focused. Move long references, examples, and templates into nearby files and link to them.

## Validation
- Check YAML frontmatter and required skill metadata.
- Check relative links and referenced files.
- Ensure examples contain no real secrets or personal/customer data.
- Ensure destructive or production-impacting steps have explicit approval gates.
- Run repository validation scripts when present and report what was or was not run.
