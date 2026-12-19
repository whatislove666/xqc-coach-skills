# xqc coach skills

6 skills for claude code and codex, built from what openai and grok engineers told xQc live on stream while he vibe-coded a game.
for anyone building with an AI agent who keeps rage-prompting it, repeating the same fix, or swarming agents on one bug.

rant → precise brief · corrections → permanent rules · 5 throwaway prototypes · live tuning panel · spec interview · screen recording → fix list

unofficial fan kit. not affiliated with or endorsed by xQc, the engineers quoted, or their employers. the skills are my reading of their tips, and every skill file names the quote it came from. by [@whatislovv_](https://x.com/whatislovv_)

## install

**easiest (any OS):** open claude code or codex in your project and paste:

> install the skills from https://github.com/whatislove666/xqc-coach-skills into this project: copy every folder in skills/ into .claude/skills/ (claude code) or .agents/skills/ (codex), copy BIBLE.md to the project root unless one already exists, and add the block from RULES.md to CLAUDE.md (claude code) or AGENTS.md (codex).

**terminal (mac, linux, git bash):** from your project root

```
git clone --depth 1 https://github.com/whatislove666/xqc-coach-skills
```

claude code:
```
mkdir -p .claude/skills && cp -r xqc-coach-skills/skills/* .claude/skills/ && { [ -e BIBLE.md ] || cp xqc-coach-skills/BIBLE.md .; }
```

codex:
```
mkdir -p .agents/skills && cp -r xqc-coach-skills/skills/* .agents/skills/ && { [ -e BIBLE.md ] || cp xqc-coach-skills/BIBLE.md .; }
```

then paste the block from [RULES.md](RULES.md) into CLAUDE.md / AGENTS.md, start a new session, and delete the `xqc-coach-skills/` folder (don't commit it). an existing BIBLE.md is never overwritten.

try it: type `/rage-translator` (claude code) or `$rage-translator` (codex) and rant.
for all projects: copy the skills to `~/.claude/skills/` or `~/.agents/skills/` instead, and put the rules block in `~/.claude/CLAUDE.md` or `~/.codex/AGENTS.md`.

## what's inside

| file | from | what it does |
|---|---|---|
| [BIBLE.md](BIBLE.md) | Thariq | one file every session reads: references, the fun part, words, rules |
| [RULES.md](RULES.md) | all three | paste into CLAUDE.md / AGENTS.md: when to use each skill, swarm cap |
| [rage-translator](skills/rage-translator/SKILL.md) | xQc's idea, Lauren's prompt | turns your rant into a precise brief in pro vocabulary, idea intact |
| [save-correction](skills/save-correction/SKILL.md) | Lauren | every correction becomes a permanent rule |
| [five-prototypes](skills/five-prototypes/SKILL.md) | Lauren | 5 deliberately different throwaway prototypes behind one switcher |
| [debug-menu](skills/debug-menu/SKILL.md) | Lauren | F5 panel to tune values live instead of re-prompting |
| [spec-interview](skills/spec-interview/SKILL.md) | Thariq | agent interviews you, writes SPEC.md + clickable html mockups |
| [video-feedback](skills/video-feedback/SKILL.md) | Thariq | turns a recording of you pointing at things into a fix list |

## where it comes from

[Thariq](https://x.com/trq212) (openai, ex claude code) and [Lauren Tan](https://x.com/poteto) (works on grok) coached xQc on his 13 dec 2026 stream. [Tibo Sottiaux](https://x.com/thsottiaux) (codex and chatgpt at openai) posted a 128-subagent setup for him the same night.

- the call: [Twitch VOD](https://www.twitch.tv/videos/2957890644?t=4h21m39s), 13 dec, from 4:21:39 to about 5:55
- 10-minute cut of the call with chapters, by [@alexmichael](https://x.com/alexmichael): https://x.com/alexmichael/status/2132289701050532012
- Thariq's workflow post: https://x.com/trq212/status/2132202069406994826
- Thariq on subagents: https://x.com/trq212/status/2132210603976782300
- Thariq on when to write more (reply to Primeagen): https://x.com/trq212/status/2132229260370989078
- Lauren's "no spec" reply: https://x.com/poteto/status/2132243920314872156
- Lauren's prototypes prompt: https://x.com/poteto/status/2132991639727849748
- Tibo's 128-subagent setup: https://x.com/thsottiaux/status/2132327938427425201
- Tibo's warning a minute later: https://x.com/thsottiaux/status/2132328102026199477

license: MIT for the text in this repo. quotes belong to the people who said them.
