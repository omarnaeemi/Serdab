# Architecture

Serdab is a 2D game focused on digging underground.

## Layers
- core: rules and simulation, no drawing.
- scenes: screens and renderers that present core state.
- autoloads: a small set (3 to 4) of global singletons.
- design: tokens, theme, components.
- data: translations and JSON content.

## Dependency rule
scenes -> core is allowed. core -> scenes is not.
