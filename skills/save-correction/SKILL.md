---
name: save-correction
description: Saves a correction the user just gave as a permanent project rule, so it never has to be repeated. Use right after the user corrects your output, says "no, not like that", "I told you before", or fixes the same thing twice.
---

# save-correction

Source of the idea: Lauren Tan on xQc's stream, 13 Dec 2026 (VOD 5:41:22): "every time I correct you... save it as a skill", so you stop repeating the same correction.

## Steps

1. If it's a one-off fix (a typo, this one value), just fix it and don't save it. Otherwise, restate the correction as one rule in one sentence, written as an instruction to a future agent: "Do X" or "Never do Y", plus "because Z" if the user gave a reason.
2. Make it specific enough to check. Bad: "make it look better". Good: "Buttons in menus are 48px tall minimum, because the user plays on a TV."
3. Find the right home:
   - If the rule is about one area (UI, audio, physics, tests, copy), append it to that area's skill in the project skills folder, creating `house-rules-<area>/SKILL.md` if it does not exist.
   - If it applies everywhere, append it to the "rules (from corrections)" section of `BIBLE.md` (create the section if needed).
   - Claude Code project skills live in `.claude/skills/`. Codex project skills live in `.agents/skills/`. Use whichever this project already has; if both exist, write to both. If neither exists, create the one for the tool you're running in.
4. Do not duplicate: if a rule on the same topic exists, update it instead of adding a second one. If the new correction contradicts an old rule, replace the old rule and mention it.
5. Reply with one line: "saved: [rule] → [file]". Then continue the task with the correction applied.

## Template for a new house-rules skill

```
---
name: house-rules-<area>
description: Project rules for <area> collected from the user's corrections. Read before changing anything related to <area>.
---
# house rules: <area>
- [rule] (added YYYY-MM-DD)
```
