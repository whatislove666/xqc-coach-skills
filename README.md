# xqc coach skills (unofficial)

6 skills for claude code and codex, built from what thariq (@trq212, openai, ex claude code) and lauren tan (@poteto, grok) told xqc on his 13 dec 2026 stream, plus the 128-subagent setup tibo sottiaux (@thsottiaux, codex and chatgpt at openai) posted for him on 14 dec.
every skill file starts with the quote it came from. not affiliated with xqc or any of the engineers.

## what's inside

| file | from | what it does |
|---|---|---|
| BIBLE.md | Thariq | one file every session reads: references, the fun part, words, rules |
| RULES.md | all three | paste into CLAUDE.md / AGENTS.md: when to use each skill, swarm cap |
| skills/rage-translator | Lauren | turns your rant into a precise brief in pro vocabulary, idea intact |
| skills/save-correction | Lauren | every correction becomes a permanent rule |
| skills/five-prototypes | Lauren | 5 deliberately different throwaway prototypes behind one switcher |
| skills/debug-menu | Lauren | F5 panel to tune values live instead of re-prompting |
| skills/spec-interview | Thariq | agent interviews you, writes SPEC.md + clickable html mockups |
| skills/video-feedback | Thariq | turns a recording of you pointing at things into a fix list |

## install

put this folder in your project root as xqc-coach-skills/, then run from the root.

claude code (this project):
```
mkdir -p .claude/skills && cp -r xqc-coach-skills/skills/* .claude/skills/ && cp xqc-coach-skills/BIBLE.md .
```
then paste the block from RULES.md into CLAUDE.md. Use with /rage-translator, /five-prototypes, etc.
(for all projects: copy skills to ~/.claude/skills/ instead)

codex (this project):
```
mkdir -p .agents/skills && cp -r xqc-coach-skills/skills/* .agents/skills/ && cp xqc-coach-skills/BIBLE.md .
```
then paste the block from RULES.md into AGENTS.md. Use with $rage-translator or /skills.
(for all projects: copy skills to ~/.agents/skills/ instead)

## sources
- Thariq's workflow post: https://x.com/trq212/status/2132202069406994826
- Thariq on when to write more (reply to Primeagen): https://x.com/trq212/status/2132229260370989078
- Lauren's "no spec" reply: https://x.com/poteto/status/2132243920314872156
- Tibo's 128-subagent setup: https://x.com/thsottiaux/status/2132327938427425201
- Lauren's prototypes prompt: https://x.com/poteto/status/2132991639727849748
- Full coaching call, cut with chapters by @alexmichael: https://x.com/alexmichael/status/2132289701050532012
- Stream VOD (13 Dec, call at ~4:25-5:50): https://www.twitch.tv/videos/2957890644
