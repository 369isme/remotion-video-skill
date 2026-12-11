---
name: 'remotion-video-skill'
description: 'Programmatic video with Remotion: compositions, scene timing, word-synced captions, and proof that the rendered file is right'
---

# Remotion Video Skill — Templates That Render the Same Way Twice

Remotion turns a video into a React program: props in, frames out. That
pays off when the same shape of video must be produced again and again
with different words, prices, names, or scenes — and when "it looked
fine in the editor" is not proof enough.

This text is an original rewrite prepared for Muse work. The source it
learned from is credited in `CREDITS.md`; nothing here is copied from it.

## Reach for Remotion when the video is a template

- The layout repeats and only the content changes: explainers, quote
  cards, product spots, episode intros, captioned shorts.
- Captions, charts, or kinetic type must land on exact frames.
- One script needs several aspect ratios or language variants.
- An app menu (for example a Render Video screen) should let the user
  queue renders without opening a video editor.
- Skip it for one-off edits where dragging clips in an editor is
  honestly faster, and say so instead of forcing code onto the job.

Before writing components, pin down in one pass: destination platform,
aspect ratio, target duration, narration source, caption language, and
who approves the final file before it is posted anywhere.

## Lock the canvas before touching animation

Declare width, height, frames per second, and total duration in one
place, and derive everything else from those four numbers. A vertical
short might be 1080x1920 at 30 fps; a three-minute piece at that rate
is 5,400 frames, and knowing that figure up front shapes how scenes
are budgeted. Changing fps later silently retimes every animation, so
treat it as a contract, not a preference.

Reserve safe margins early: platform buttons, titles, and progress
bars cover the edges of vertical video. Keep faces, captions, and any
text that must be read inside the safe area from the first draft.

## Scene table first, components second

Write the scene list as data before building visuals: each scene gets
an id, a start frame, a duration, its on-screen text, and its audio
cue. Components then read the table instead of hiding magic numbers in
JSX. When a scene runs long, the table shows exactly which later
scenes shift, and the total duration updates in one edit.

A scene that cannot be described in one line of the table is usually
two scenes. Split it; short scenes are easier to retime, re-caption,
and re-render than one long tangled sequence.

## Motion that reads at phone size

Drive animation from the current frame with interpolation and easing,
never from wall-clock timers, so preview and render agree frame for
frame. Then judge readability at real phone size, not on a desktop
monitor: a headline that flashes past in twelve frames is decoration,
not communication. Give each line of text a minimum hold time, let
elements settle before the next one enters, and prefer one clear
movement per beat over five simultaneous ones.

Fonts are part of timing. Load the exact font files the render will
use and wait for them; a fallback font swapping in mid-render changes
line breaks and can push captions out of the safe area.

## Captions, narration, and the silent-phone test

Where word-level timestamps exist, highlight the spoken word and keep
two lines maximum on screen. Where they do not, time captions by
phrase against the narration track and check the joins by ear. Captions
are not a transcript dump: break lines where a reader breathes.

Run the silent test before rendering: watch the preview muted. If the
story still reads through captions and visuals alone, it will survive
the feed. If it only makes sense with sound, the captions are behind.

## Preview cheap, render once

Scrub the composition at every scene boundary, check overflow, missing
images, and silent gaps, and render a low-resolution draft for timing
approval. Full-quality rendering is the last step, after the user has
approved the draft's story and pacing — not the tool for discovering
that scene three is dull. Keep renders resumable and named by version
so a failed render never overwrites the last good file.

## Traps that waste a render

- Timing constants scattered across components, so one edit desyncs
  captions from narration three scenes later.
- Animating text faster than it can be read, then blaming the viewer.
- Rendering at full quality to check a draft, burning time and disk.
- Trusting a zero exit code: the command can succeed while the video
  is black, silent, or three seconds short.
- Looping a short scene to fill a long slot. If the brief is three
  minutes, the story must advance for three minutes; a repeated loop
  is a different, lesser deliverable and must be labelled as such.
- Watermarks or stock overlays sneaking in from a template the user
  never approved.

## Render gate: prove the file, not the command

- [ ] Canvas, fps, and total frames match the brief exactly
- [ ] Every scene boundary was scrubbed in preview
- [ ] Captions sit inside safe margins and track the narration
- [ ] The muted preview still tells the story
- [ ] The rendered file was probed for duration, resolution, and audio
- [ ] The file was played end to end, not just sampled at the start
- [ ] Anything unproven (a platform upload, a phone check) is named

## Worked example: Pasar Pagi as a three-minute Remotion piece

Brief: a vertical morning-market story that must run a full three
minutes with an advancing plot, not a five-second loop. The scene
table budgets 5,400 frames at 30 fps across, say, nine scenes: dawn
arrival, first stall, a missing ingredient, a detour, a negotiation,
a neighbour's help, the return, cooking, and the closing shot. Each
row carries its narration line and caption phrases, so re-recording
one line only retimes its own scene.

Leo, the recurring character, is a component driven by props — pose,
expression, position — so he stays identical across scenes while the
market around him changes. Headlines hold long enough to read, stall
signs stay inside the safe area, and the muted preview is checked
scene by scene. A low-resolution draft goes to the user for pacing
approval; only then does the full render run, followed by probing the
MP4 and playing it through before anyone calls it finished. The same
template can later serve an AkunHub Render Video menu, where queued
jobs reuse the scene table instead of a hand-edited timeline.

## Handing the render back

Deliver the actual file plus a short note: dimensions, duration,
version, what was verified, and what still needs the user's eyes or a
device check. Posting, scheduling, or uploading happens only after
explicit approval, and a render that is merely queued is reported as
queued — never as done.
