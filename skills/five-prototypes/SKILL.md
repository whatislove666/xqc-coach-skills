---
name: five-prototypes
description: Builds 5 rough, deliberately different throwaway prototypes of one idea behind a single switcher, so the user can pick what feels right before anything gets polished. Use when the user is unsure what they want, asks for options or variations, or is designing a mechanic, layout, character or UI for the first time.
---

# five-prototypes

Source of the idea: Lauren Tan (@poteto), on stream ("build me five different prototypes") and in her "embrace the slop" post of 16 Dec 2026 (https://x.com/poteto/status/2132991639727849748), where she shares a prompt along these lines: name the usual designs, avoid them, and build rough prototypes far from them behind one switcher.

## Steps

1. Write down in one line what the thing is and the one feeling it must create ("a jump that feels floaty but precise").
2. List the 10 most common ways people build this. Show the list briefly.
3. Design 5 prototypes that avoid those defaults and differ from each other as much as possible. Give each a 3-word name.
4. Build all 5 behind ONE switcher (keys 1 to 5, a dropdown, or a URL param). Placeholder art only: boxes, flat colors, no polish.
5. These are independent, so they can be built in parallel. If you can run subagents, give each prototype its own subagent. Otherwise build them one after another. Do not split a single prototype across agents.
6. Put all prototype code in one folder (`prototypes/<feature>/`) so it is easy to delete.
7. Finish with a 5-line table: name, what's different, what to try, what to feel for. Then ask which ones to keep.

## Rules

- Rough beats pretty. Spend time on the feel, not the graphics.
- After the user picks, delete the losers unless told otherwise, and save the winning direction in BIBLE.md.
