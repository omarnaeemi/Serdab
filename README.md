# Serdab

A 2D game focused on digging underground.

## Layout
| Folder | Purpose |
|---|---|
| core | Game rules and simulation, no nodes that draw |
| scenes | Screens and renderers |
| autoloads | Global singletons (keep to 3 or 4) |
| design | tokens.json, generated tokens, theme, components |
| data | translations.csv, JSON data |
| art, audio | Assets |
| tests | Headless checks |
| tools | Generators, benchmark, screenshot |
| docs | DECISIONS, ARCHITECTURE, SPEC files |

Added later, only when needed:
- server: only if multiplayer (Dockerfile, run scripts)
- backend: only after the stack is a logged decision in docs/DECISIONS.md
