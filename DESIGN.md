# rebeg design notes

These design notes explain why rebeg keeps its ext map scan report sorted, small and free of runtime dependencies.

Goal: ext map scan for media types. Non-goals: anything beyond that.

- Results sorted before printing.
- Works offline; nothing to install.
- Parameters like charset are part of the media type and change its meaning, so this case is handled explicitly.
