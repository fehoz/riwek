# riwek design notes

These design notes explain why riwek keeps its key fix report sorted, small and free of runtime dependencies.

Goals: key fix for JSON documents, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Duplicate object keys are legal per RFC 8259 but most parsers keep only the last one, so the parser treats that case explicitly.
