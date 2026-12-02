# SPEC: Camera and depth visibility

Status: agreed, not built. See DECISIONS #8.

## Problem
Landscape (#7) shows about 17 rows of tiles. In a digging game the interesting part is below the player, so the camera and tools must help the player see deeper.

## 1. Downward camera bias (default)
- While the player is underground, the camera keeps the miner in the upper third of the screen, so about two thirds of the view is below them.
- On the surface, the camera centers normally.
- Smooth transition between the two, no snapping.

## 2. Depth scanner (gameplay tool)
- An upgradeable tool that reveals what lies beyond the visible area, mainly below.
- Use: player taps the scanner button. A pulse expands from the miner.
- Result: ores and hazards inside the scan radius show as icons. Ones off screen show as edge markers pointing toward them, with rough distance.
- Markers fade after a few seconds.
- Limited by a cooldown or an energy cost, so it is a choice, not a constant overlay.
- Upgrade tiers increase radius and add detail, for example:
  - Tier 1: shows that "something valuable" is there.
  - Tier 2: shows the ore type.
  - Tier 3: shows hazards (gas, water, unstable rock) too.
- Scan results are computed in /core (pure query over the world grid). /scenes only draws the pulse and markers.

## 3. Zoom-out
- A button (and pinch on touch) toggles between normal view and a zoomed-out view.
- Pixel art must stay crisp, so zoom uses whole-number steps only: normal (1.0) and zoomed out (0.5). No in-between values, which make pixels shimmer.
- Open technical question, decide when building: with the current stretch mode ("viewport", #6), zooming out to 0.5 drops every other art pixel and loses detail. Options:
  - A. Switch stretch mode to "canvas_items" with integer scale and pixel snapping, so 0.5 zoom maps one art pixel to one screen pixel on 2x and higher devices.
  - B. Make the zoomed-out view a simplified "survey map" that draws each tile as a small flat color block instead of its full sprite.
  - B is safer on low-resolution phones and reads more clearly at a glance. A looks nicer on high-resolution phones.
- Gameplay while zoomed out: movement allowed, digging disabled, so it is a planning view, not a way to play at a smaller scale.

## Out of scope
- Free camera panning.
- Persistent minimap overlay (could come later as an upgrade).
