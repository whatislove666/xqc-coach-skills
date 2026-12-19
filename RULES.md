# rules block

Paste this into CLAUDE.md (claude code) or AGENTS.md (codex), then start a new session: both files are read only when a session starts. Project-level file, or the global one:
claude code: ~/.claude/CLAUDE.md · codex: ~/.codex/AGENTS.md
Using both tools? Put it in AGENTS.md only and add the line `@AGENTS.md` to your CLAUDE.md.

```
## how we work
- read BIBLE.md before starting any task. if it's missing or still the blank template, offer to fill it in with me, one section at a time (template: https://github.com/whatislove666/xqc-coach-skills/blob/main/BIBLE.md).
- build the fun part / core moment first. graphics and polish last.
- when I rant or describe something by feel, run rage-translator before touching code.
- when I correct you, run save-correction before you continue (if it comes as a rant, run rage-translator first and save once I say yes).
- when I keep asking for "a bit more / less" of something, offer debug-menu.
- when I'm unsure what I want, offer five-prototypes instead of guessing.
- when I start a new project or a big feature, offer spec-interview (five-prototypes first if it's judged by feel).
- when I share a screen recording or say "watch this", run video-feedback.
- verify your work by running it. never say "it works" without having run it.

## parallel agents
- use subagents only for work that is truly independent: separate prototypes, separate characters or screens, separate files.
- never split one feature or one bug across several agents. one main thread owns it.
- max 4 subagents at once unless I say otherwise.
```

Why the cap: Tibo Sottiaux (Codex, OpenAI) gave xQc a 128-subagent setup on 14 Dec 2026 and replied a minute later: "This will destroy your usage." (https://x.com/thsottiaux/status/2132328102026199477). Lauren Tan on xQc's 13 Dec stream: "if you swarm everything that can actually slow you down" (VOD 5:38:55). Thariq, replying on X the same day: breaking down one task is "not super useful, a main thread can do it"; splitting off separate work is what helps (https://x.com/trq212/status/2132210603976782300). The number 4 is our default, not theirs: raise it when the work really splits.

Tibo's original setup (a settings change plus an AGENTS.md line telling codex to proactively spawn up to 128 subagents) is in his post: https://x.com/thsottiaux/status/2132327938427425201
