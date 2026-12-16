# guhoq design notes

These design notes explain why guhoq keeps its row sample report sorted, small and free of runtime dependencies.

Goals: row sample for CSV files, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Empty trailing columns change the field count per row, so the parser treats that case explicitly.
