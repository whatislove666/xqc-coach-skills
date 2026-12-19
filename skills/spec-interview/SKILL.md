---
name: spec-interview
description: Interviews the user one question at a time to turn a rough idea into a written spec plus clickable HTML mockups of the core flows, before any real code is written. Use when starting a new project or a big feature that cannot be described in one sentence.
---

# spec-interview

Source of the idea: Thariq (@trq212), 13 Dec 2026 (https://x.com/trq212/status/2132202069406994826): a detailed spec, "ask the model to interview you", interactive html mockups of the core flows, then build piece by piece. On when it matters (reply to Primeagen, https://x.com/trq212/status/2132229260370989078): for original work that can't be described succinctly, "expect to write a lot more about what you think you want."

## When NOT to use it

If the user can't yet say what "good" looks like, or the thing is judged by feel (game feel, animation, a visual style), use five-prototypes first and run this interview afterwards on the winning prototype. A spec written before you've seen anything tends to be wrong.

## Steps

1. Ask one question at a time, never a list. Wait for each answer. Start with: who is this for, what's the one thing they must be able to do, and what does "done" look like.
2. Keep asking until you can describe the core flows, the main screens or scenes, the rules, the data, and what's out of scope. Usually 8 to 15 questions. Offer a default with each question so the user can just say "yes".
3. Write `SPEC.md`: goal, users, core flows (numbered steps), rules, out of scope, open questions. Max 2 pages.
4. Build one self-contained `mockups/index.html` with clickable versions of the core flows. Fake data, no backend. Iterate on it with the user until they say it feels right.
5. Break the work into pieces that can each be built and checked on their own. Write them as a numbered list at the end of SPEC.md.
6. Add the key decisions to BIBLE.md, one line each under "decisions log", and fill "what this is" if it's empty.

## Rules

- Never one-shot the whole project from the spec. Build piece by piece and show each piece.
- If the build drifts far from the spec, say so. Thariq's advice: throw it out and start again with what you've learned.
