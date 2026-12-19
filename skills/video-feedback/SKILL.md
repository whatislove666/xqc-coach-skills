---
name: video-feedback
description: Turns a screen recording of the user using the app or playing the game, with them pointing at things and talking, into a list of concrete fixes. Use when the user shares a video, says "watch this", or finds it easier to show a problem than describe it.
---

# video-feedback

Source of the idea: Thariq on xQc's stream, 13 Dec 2026 (VOD 5:34:02): "record yourself playing the game and point at things", saying what you like and what you don't, instead of only dictating.

## Steps

1. If the clip is over 3 minutes, ask which part matters first. If you can watch video directly, watch it. If you can only read images, extract frames first:
   `mkdir -p /tmp/frames && ffmpeg -i <clip> -vf "fps=1,scale=1280:-1" /tmp/frames/%04d.jpg`
   and, if the clip has speech, transcribe it with a local tool that's already installed (for example whisper) so you have the user's words with timestamps. If none is installed, ask the user what they said instead of installing one.
2. Build a timeline: timestamp, what's on screen, what the user said or pointed at.
3. Sort every moment into "keep" (they liked it) and "fix" (they didn't). Keep the user's own words next to each item.
4. For each "fix", write the concrete change and the file or system it touches.
5. Show both lists and ask which fixes to do first. Save every "keep" item to BIBLE.md under "what's fun", so later changes don't break it.

## Rules

- Never assume what they meant from one frame. If a moment is unclear, put it under "questions" with the timestamp.
- Delete extracted frames when done.
