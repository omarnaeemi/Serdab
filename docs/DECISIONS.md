# Decisions

Append-only. Newest at the bottom.

| # | Date | Decision | Why | Alternatives considered |
|---|------|----------|-----|-------------------------|
| 1 | 2026-12-02 | Repo layout: core / scenes / autoloads / design / data / art / audio / tests / tools / docs | Keep simulation separate from rendering so rules are testable headless | n/a |
| 2 | 2026-12-02 | /server and /backend are not created yet | /server only if multiplayer; /backend only after the stack is a logged decision here | Create empty placeholders now |
| 3 | 2026-12-02 | Stack: Godot 4.7.x, statically typed GDScript, Compatibility (OpenGL ES 3) renderer. Targets PC (Windows, macOS, Linux) and mobile (Android, iOS). Local saves to user:// only; no backend. | Strong native 2D, one project exports to all targets, small builds, free with no revenue share. Compatibility renderer reaches low-end Android that Vulkan excludes, and 2D needs nothing Vulkan adds. | Unity (heavier, licensing risk), Defold (thinner ecosystem), Bevy or raw frameworks (engine work instead of game work), C# in Godot (mobile export friction). GDExtension (C++/Rust) reserved for profiled hot spots only. |
