# SyncLock Sync Checklist

Run this before delivering any narrated explainer, motion-comic, or faceless
Short. A render that "succeeded" is not finished until you can prove, line by
line, that what viewers see matches what they hear.

## Before generating anything

- [ ] Beat sheet exists: every spoken line numbered, with speaker, exact
      line, the image that must be on screen, and subtitle text.
- [ ] Hook lands in the first 2 seconds (surprising fact or conflict, large
      on-screen text).
- [ ] Every image, clip, font, music track, and voice is owned or licensed
      for the intended use. Crowd/location ambience is a real recording
      with a verified license.
- [ ] Character/logo/mascot references are locked; every generated image
      will be checked against them.

## While assembling

- [ ] One line, one picture: the image changes when the speaker or narrated
      action changes — never spread evenly across a scene.
- [ ] Whoever speaks is shown for their line.
- [ ] Subtitles use correct viewer spelling. Phonetic spelling for
      text-to-speech pronunciation stays in the TTS input only, never on
      screen.
- [ ] Voice takes are decoded to one common format (e.g. 44.1 kHz WAV)
      before joining; music stays under narration.
- [ ] A lightweight preview is rendered first; preview and master files are
      named so they cannot be confused.

## Audit on the rendered file (required)

- [ ] Frame check: extract a frame at the midpoint of every line/subtitle
      and compare it with that line. Fix any speaker/action mismatch.
- [ ] Loudness check: measure loudness and silence per segment. An overall
      average hides silent stretches — flag silent or far-off segments.
- [ ] Tempo check: listen to a narration sample at final speed; reject
      slowed or rushed takes.
- [ ] Subtitle proof: compare subtitle text against the beat sheet
      (spelling, names, numbers).
- [ ] File probe: duration, audio stream present, dimensions/fps,
      subtitles present.

## Delivery

- [ ] QC report included: beats checked, frames compared, segments
      measured, issues fixed.
- [ ] Any check that could not run is stated plainly — never claimed as
      verified.
- [ ] Revisions are new versioned files; each says which version it
      replaces. Silent/corrupted beats are re-recorded, not stretched.
- [ ] Platform AI-disclosure rules followed. No promises of virality or
      monetization.

---

Want the audit automated? The full SyncLock Explainer Video skill ships
Python QC scripts for the frame, loudness, and subtitle checks:
https://www.agensi.io/creator/dikilesmana ·
https://promptbase.com/profile/dickylesmaniac
