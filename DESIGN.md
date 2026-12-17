# patak-c14n-watch design notes

These design notes explain why patak-c14n-watch keeps its c14n watch report sorted, small and free of runtime dependencies.

Goal: c14n watch for XML documents. Non-goals: anything beyond that.

- Results sorted before printing.
- Works offline; nothing to install.
- Namespace prefixes are arbitrary; only the URI identifies the namespace, so this case is handled explicitly.
