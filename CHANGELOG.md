# Changelog

Notable changes to `orbit-sql-mysql` are recorded here.

## Unreleased

- Remove workspace-specific install commands and internal implementation inventories from public guides.
- Initial release notes for the async MySQL adapter, including bounded pooled connections,
  parameterized SQL translation, explicit transaction scopes, and typed provider error mapping.
- Documented read-replica selection and read-only transaction behavior, plus the optional Core
  lifecycle and CLI integration. Provider-specific implicit DDL commits and replica lag remain
  relevant operational constraints.
