# duvit design notes

These design notes explain why duvit keeps its trigger lint report sorted, small and free of runtime dependencies.

Goals: trigger lint for SQL statements, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Keywords are case-insensitive but identifiers may not be, so the parser treats that case explicitly.
