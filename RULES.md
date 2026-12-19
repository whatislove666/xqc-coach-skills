# rules block

Paste this into CLAUDE.md (claude code) or AGENTS.md (codex). Project-level file, or the global one:
claude code: ~/.claude/CLAUDE.md · codex: ~/.codex/AGENTS.md

```
## how we work
- read BIBLE.md before starting any task. if it doesn't exist, offer to create it from the template.
- build the fun part / core moment first. graphics and polish last.
- when I rant or describe something by feel, run rage-translator before touching code.
- when I correct you, run save-correction before you continue.
- when I keep asking for "a bit more / less" of something, offer debug-menu.
- when I'm unsure what I want, run five-prototypes instead of guessing.
- verify your work by running it. never say "it works" without having run it.

## parallel agents
- use subagents only for work that is truly independent: separate prototypes, separate characters or screens, separate files.
- never split one feature or one bug across several agents. one main thread owns it.
- max 4 subagents at once unless I say otherwise.
```

Why the cap: Tibo Sottiaux (Codex, OpenAI) gave xQc a 128-subagent setup on 14 Dec 2026 and replied a minute later: "This will destroy your usage." Lauren Tan on xQc's 13 Dec stream: "if you swarm everything, that can actually slow you down." Thariq: subagents for breaking down one task are "not super useful", splitting off separate threads of work is. The number 4 is our default, not theirs: raise it when the work really splits.

Tibo's original setup (a settings change plus an AGENTS.md line telling codex to proactively spawn up to 128 subagents) is in his post: https://x.com/thsottiaux/status/2132327938427425201
