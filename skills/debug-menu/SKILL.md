---
name: debug-menu
description: Adds an in-app debug panel (toggled with F5) that exposes the project's tuning values as live sliders and toggles, so the user can tune feel by hand instead of re-prompting. Use when the user keeps asking to make something faster, slower, bigger, heavier or "a bit more" of anything.
---

# debug-menu

Source of the idea: Lauren Tan on xQc's stream, 13 Dec 2026 (VOD 5:32:39): a debug menu so you can "tweak constants in the game while you're playing it", opened with F5.

## Steps

1. Start with the values behind what the user keeps asking to change, then other feel values in the same area (max 25): speeds, gravity, jump height, timers, damage, spawn rates, camera distance, volumes, colors, durations, easing. List them with file and line.
2. Move them into one config object or file (`tuning.json`, `Tuning.ts`, a data asset in Unreal, a ModuleScript in Roblox), with the current values as defaults.
3. Build a panel that opens with F5 (in a browser, stop F5 from reloading the page while the panel is on; if F5 is taken, use the closest free key) and shows each value as a slider or toggle with a sensible min and max, grouped by area. Changes apply live, without a restart.
4. Add "copy values" (writes the current values as JSON to the clipboard or a file) and "reset" buttons.
5. Make sure the panel cannot ship to players: guard it with a dev flag or build config.
6. Tell the user: open with F5, tune until it feels right, press "copy values", paste them back to you, and you will save them as the new defaults.

## Rules

- Do not change the current values while building this. The game should feel exactly the same with the panel closed.
- If there are more than 10 values, show the 10 that matter most first and fold the rest.
