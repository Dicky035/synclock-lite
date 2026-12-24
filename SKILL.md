---
name: synclock-lite
description: Keep narration, image, and subtitles in sync line by line when making AI explainer videos, motion comics, or faceless Shorts. Use before generating media (beat sheet first), while assembling (one line, one picture), and before delivery (frame, loudness, and subtitle audit on the rendered file). Free checklist version; the full SyncLock skill with Python QC scripts is sold separately.
---

# SyncLock Lite — Narration, Image & Subtitle Sync

You are helping produce a narrated video (explainer, motion comic, or
faceless Short) where what viewers **see** must match what they **hear**,
line by line. Most silent failures in AI video are sync failures: the
narration describes one thing while the screen shows another, a whole
sentence is silent, or the subtitles do not match the voice. Your job is
to prevent those with a beat sheet, then prove the result with an audit —
never deliver on a guess.

This is the free Lite checklist. It contains no scripts; every check below
can be done by hand or with standard tools (e.g. ffmpeg/ffprobe). The full
**SyncLock Explainer Video** skill ($12 on Agensi) automates the audit with
Python QC scripts:
https://www.agensi.io/skills/synclock-explainer-video-sync-qc-for-ai-agents
This repo: https://github.com/Dicky035/synclock-lite

## Step 1 — Beat sheet before any media

Before generating images, voice, or music, write a beat sheet: one row per
spoken line with these columns (template: `templates/beat-sheet.csv`):

- `beat` — line number
- `speaker` — who speaks (narrator or character name)
- `line` — the exact spoken text
- `image` — the exact picture that must be on screen while this line is heard
- `subtitle` — on-screen text, spelled correctly for viewers
- `tts_text` — optional phonetic spelling for text-to-speech pronunciation;
  phonetic spelling stays in the TTS input only, never on screen
- `sfx` — optional sound effect or ambience for this beat
- `start` / `end` — timing once audio exists

Rules:

- The hook lands in the first 2 seconds: a surprising fact or a conflict,
  with large on-screen text.
- Every image, clip, font, music track, and voice is owned or licensed for
  the intended use. Crowd/location ambience is a real recording with a
  verified license.
- Character, logo, and mascot references are locked before generation;
  every generated image will be checked against them.
- No media generation before the beat sheet exists.

## Step 2 — Assemble: one line, one picture

- **One line, one picture.** The image changes when the speaker or the
  narrated action changes — never spread images evenly across a scene to
  fill time.
- **Whoever speaks is shown** for their line. What is narrated is what is
  seen.
- Time each image to its beat using the real audio durations, not estimates.
- Decode voice takes to one common format (e.g. 44.1 kHz WAV) before
  joining; never concatenate mixed formats or sample rates. Music stays
  under the narration.
- Burn subtitles from the beat sheet `subtitle` column.
- Render a lightweight preview first; name preview and master files so they
  cannot be confused, and give every revision a new versioned filename.

## Step 3 — Audit the rendered file (required)

A render that "succeeded" is not finished. Check the actual output file:

1. **Frame check.** Extract a frame at the midpoint of every line/subtitle
   (e.g. `ffmpeg -ss <midpoint> -i video.mp4 -frames:v 1 frame.png`) and
   compare it with that line: right speaker, right action, right subject.
   Fix any mismatch and re-render.
2. **Loudness check.** Measure loudness and silence **per segment**, not
   just the overall average — an average hides silent stretches. Flag
   silent, far-too-quiet, or far-too-loud segments.
3. **Tempo check.** Listen to a narration sample at final speed; reject
   slowed or rushed takes.
4. **Subtitle proof.** Compare subtitle text against the beat sheet:
   spelling, names, numbers, punctuation.
5. **File probe.** Confirm duration, an audio stream is present,
   dimensions/fps are as intended, and subtitles are present
   (e.g. `ffprobe video.mp4`).

## Step 4 — Deliver with evidence

- Include a short QC report: beats checked, frames compared, segments
  measured, issues found and fixed.
- State plainly any check that could not run — never claim it as verified.
- Silent or corrupted beats are re-recorded, not stretched or hidden.
- Follow the platform's AI-disclosure rules. Make no promises of virality
  or monetization; this is a production QC workflow, not a growth trick.
- Only use assets you own or have licensed; do not clone real voices or
  copy other creators' work.

## Full version

SyncLock Lite is the checklist. The full **SyncLock Explainer Video** agent
skill ($12) adds the complete agent workflow plus Python QC scripts that
extract a frame at every subtitle midpoint, measure loudness/silence per
segment, and diff subtitle text against the beat sheet, producing the QC
report automatically:

- Agensi ($12): https://www.agensi.io/skills/synclock-explainer-video-sync-qc-for-ai-agents
- This free Lite repo: https://github.com/Dicky035/synclock-lite

The full version needs Python 3.10+ and ffmpeg, and your own licensed
images, voice, and music.
