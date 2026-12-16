# poqeb design notes

These design notes explain why poqeb keeps its altitude ref report sorted, small and free of runtime dependencies.

Goal: altitude ref for image metadata. Non-goals: anything beyond that.

- Results sorted before printing.
- Works offline; nothing to install.
- XMP and IPTC can hold conflicting values for the same field, so this case is handled explicitly.
