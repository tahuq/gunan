# gunan design notes

These design notes explain why gunan keeps its base fix report sorted, small and free of runtime dependencies.

Goal: base fix for HTML pages. Non-goals: anything beyond that.

- Results sorted before printing.
- Works offline; nothing to install.
- Browsers repair broken markup differently than strict parsers, so this case is handled explicitly.
