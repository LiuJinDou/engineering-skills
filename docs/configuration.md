# Configuration

Skills should not contain environment-specific secrets or hardcoded production settings.

Use the target project's approved configuration, environment variables, or local secret manager for:
- Environment and endpoint selection
- Database and service connections
- Repository and workspace paths
- Time zones and business calendars
- Data redaction rules and access scopes

Document required configuration keys, accepted values, safe defaults, and validation behavior. Never publish secret values.
