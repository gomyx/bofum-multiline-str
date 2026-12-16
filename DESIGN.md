# bofum-multiline-str design notes

These design notes explain why bofum-multiline-str keeps its multiline str report sorted, small and free of runtime dependencies.

Covers multiline str for TOML files. Out of scope: everything else.

- Reproducible output, ordered findings.
- Offline, no packages beyond the standard library.
- Dotted keys and table headers can define the same table in conflicting ways, so this case is handled explicitly.
