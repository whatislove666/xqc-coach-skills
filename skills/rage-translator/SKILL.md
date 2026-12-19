---
name: rage-translator
description: Turns a messy, angry or vague request ("this menu is trash, fix it") into a precise brief in the words a senior developer or game designer would use, keeping the user's idea intact. Use when the user rants, dictates a stream of thoughts, or describes a problem by feel instead of by name.
---

# rage-translator

Source of the idea: on his 13 Dec 2026 stream xQc wanted to build himself "a translator" (VOD 4:58:20). Lauren Tan sent him a prompt for it: you just talk, it finds the words you don't know and rephrases you the way a real game developer would, and it "keeps... your idea intact. So that's the translator you want." (VOD 5:01:44)

The rant is good input. It carries a lot of information about what the user feels. Your job is to keep all of it and make it executable.

## Steps

1. Read the whole rant. Do not start working on the code yet.
2. List every distinct complaint or wish in it, one per line, in plain words. Keep all of them, including the small ones said in passing.
3. For each one, name it the way a professional in this field would. Use the real term and a one-line definition in brackets the first time, for example "diegetic UI (information shown inside the game world, not on a HUD)". If you are not sure which term fits, give the two most likely and say which you picked.
4. Turn each item into a concrete change with a check the user can see: what changes, where, and how we will know it worked ("HUD shows 4 elements or fewer during combat").
5. List what is ambiguous as at most 3 short questions. If a sensible default exists, state the default instead of asking.
6. Show the result in this shape and stop:

```
what you said      → what it's called → the change → how we check it
...
open questions (max 3):
...
new words for you: [term]: [one line] (3 to 5 terms max)
you might also want (max 2): ...
```

7. Ask "run it?" and wait. Only start changing files after the user says yes, or says "just do it" in the original rant.

## Rules

- Never drop an item because it was rude, vague or said as a joke.
- Never add features the user did not ask for. Suggestions go in a separate "you might also want" line, max 2.
- Keep the user's taste words ("cozy", "crunchy", "less noisy") next to the technical term, so their intent stays visible.
