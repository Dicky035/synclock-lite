# SyncLock Lite — Narration, Image & Subtitle Sync Checklist

Free checklist and beat-sheet template for AI explainer videos, motion comics,
and faceless Shorts whose picture, voice, and subtitles must stay locked in
sync, line by line.

## The problem

Your AI explainer video is probably not failing because of the topic. It is
failing quietly:

- The narration describes one thing while the screen shows another.
- A whole sentence is silent, and the overall volume average hides it.
- The subtitles do not match what the voice actually says.
- Images are spread evenly across a scene instead of changing when the
  speaker or action changes.

Viewers leave in the first seconds, and you re-render blind.

## The fix: beat sheet first, then audit

1. **Beat sheet first.** Number every spoken line with its speaker, the exact
   image that must be on screen while it is heard, and the subtitle text.
   No media generation before the beat sheet exists.
2. **One line, one picture.** The image changes when the speaker or narrated
   action changes — never spread evenly to fill time. Whoever speaks is
   shown for their line.
3. **Assemble to the audio.** Time each image to its beat, burn subtitles
   from the beat sheet, and render a lightweight preview before the master.
4. **Audit the rendered file.** Extract a frame at the midpoint of every
   line and compare it with that line. Measure loudness and silence per
   segment, not just the overall average. Proof subtitle spelling against
   the beat sheet.
5. **Deliver with evidence.** A short QC report: beats checked, frames
   compared, segments measured, issues fixed — and any check you could not
   run, stated plainly instead of claimed as verified.

## What's in this repo (free)

- [`SKILL.md`](SKILL.md) — the SyncLock Lite agent skill: the same
  checklist as a procedure an AI agent (Claude Code, Codex, Cursor, or
  similar) can follow step by step.
- [`CHECKLIST.md`](CHECKLIST.md) — the full sync checklist to run before
  every delivery.
- [`templates/beat-sheet.csv`](templates/beat-sheet.csv) — beat-sheet
  template you can copy for each video.

## Example beat sheet

| beat | speaker  | line                              | image on screen        | subtitle                       |
|------|----------|-----------------------------------|------------------------|--------------------------------|
| 1    | Narrator | "The sky is not blue because it reflects the ocean." | Blue sky, big hook text | The sky is not blue because it reflects the ocean |
| 2    | Narrator | "Sunlight scatters off tiny air molecules." | Sun rays hitting air molecules | Sunlight scatters off tiny air molecules |
| 3    | Narrator | "Blue light scatters the most, so blue reaches your eyes." | Blue light reaching an eye | Blue light scatters the most |

Every line has exactly one picture that matches it. That is the whole idea.

## Full version: SyncLock Explainer Video

SyncLock Lite is the checklist. The full **SyncLock Explainer Video** agent
skill adds the complete workflow for AI agents (Claude Code, Codex, Cursor,
or similar) plus Python QC scripts that extract a frame at every subtitle
midpoint, measure loudness/silence per segment, and diff subtitle text
against your beat sheet — so the audit produces a report instead of a guess.

- Agensi ($12, live): https://www.agensi.io/skills/synclock-explainer-video-sync-qc-for-ai-agents
- PromptBase: https://promptbase.com/profile/dickylesmaniac

You need Python 3.10+ and ffmpeg for the QC scripts, and your own licensed
images, voice, and music.

## Honest limits

This is a production QC workflow, not a viral button. It does not guarantee
views or monetization, clone real voices, copy other creators, or bypass
platform policies. Follow your platform's AI-disclosure rules and only use
assets you own or have licensed.

## License

The Lite materials in this repo are MIT licensed — see
[`LICENSE.txt`](LICENSE.txt). The full SyncLock skill is sold separately
under its own license.
