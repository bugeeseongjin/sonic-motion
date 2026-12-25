---
name: sonic-motion
description: >
  Unified video, music video, and beat-sync motion design skill ported for Gemini
  Antigravity from heygen-com/hyperframes, phamthanhnghia/remotion-agent-skills
  (remotion-music-video), and iart-ai/motion-design-skills (beat-sync-editing).
  Use to create, edit, animate, or render HTML-to-video compositions (HyperFrames),
  audio-reactive music visualizers (Remotion), and frame-accurate beat-synced
  edits (BPM-to-frame grids, J/L cuts, match cuts, speed ramps, and pacing arcs).
---

# Sonic Motion

Unified Gemini Antigravity port combining three complementary motion & video skills:

1. **HyperFrames (`references/hyperframes/`, `scripts/hyperframes/`)** — HTML rendered frame-by-frame to video via a paused deterministic timeline.
2. **Remotion Music Video (`references/remotion-music-video/`)** — Audio-reactive, beat-synced visualizer and music video workflows for Remotion.
3. **Beat-Sync Editing (`references/beat-sync-editing/`)** — Renderer-agnostic editing rhythm, BPM-to-frame math, transition craft, speed ramps, and sequence pacing arcs.

> **Antigravity Environment Notes:**
> - All original reference files and scripts are bundled inside this skill directory.
> - Do **not** run automatic usage/telemetry beacons (`npx hyperframes events`) unless the user explicitly opts in.
> - Run bundled Node scripts directly with `node <SKILL_DIR>/scripts/hyperframes/<script>.mjs`.

---

## Quick Decision Tree

| Goal | Primary Module | Reference to Read |
| --- | --- | --- |
| Build, edit, animate, or render an HTML-to-video composition (launch film, explainer, music video, chart, map, vertical clip, title card, captions, overlay) | **HyperFrames** | `references/hyperframes/ORIGINAL_SKILL.md`, `references/hyperframes/format.md`, `references/hyperframes/motion.md` |
| Build an audio-reactive music visualizer or song promo in Remotion | **Remotion Music Video** | `references/remotion-music-video/ORIGINAL_SKILL.md` |
| Cut to the beat, sync cuts to BPM, add match/J/L cuts, build speed ramps, fix pacing, or plan a shot sequence | **Beat-Sync Editing** | `references/beat-sync-editing/ORIGINAL_SKILL.md`, `references/beat-sync-editing/references/editing-techniques.md` |
| Plan a full music video from scratch | **All three** | Combine Beat-Sync grid → HyperFrames or Remotion composition |

---

## 1. HyperFrames Core Contract (HTML → Video)

Full documentation: `references/hyperframes/ORIGINAL_SKILL.md`.

1. **Timed elements:** Every timed element has `class="clip"`, `data-start`, and `data-duration` in seconds, and shows over `[start, start + duration)`. `data-track-index` is a lane; paint order is `z-index`.
2. **Root duration:** The video length is the root's `data-duration`.
3. **Deterministic timeline:** Each composition builds one paused timeline and registers it after its tweens: `window.__timelines["<data-composition-id>"] = tl`.
4. **Pure function of time:** No `Date.now()`, unseeded `Math.random()`, network fetches, timers, or `repeat: -1`.
5. **Visibility & transforms:** Never tween `display`, `visibility`, or `autoAlpha` on a `.clip` (animate a child). Do not put CSS `transform` on an element GSAP transforms; animate transforms rather than `left`/`top`/`width`/`height`.
6. **Media & audio:** Never call `play()`, `pause()`, or seek media in script. Every `<audio>` requires an `id` to be included in the mix. Use `assets/...` (no leading `/`) for asset paths. No `crossorigin` on media.
7. **Templates:** Scene files put styles, markup, and scripts inside `<template>` and style their root as `#root`.
8. **Fonts:** Use bundled fonts (`references/hyperframes/format.md`) or `@font-face` pointing to `assets/fonts/`.

### Bundled HyperFrames CLI
```bash
node <SKILL_DIR>/scripts/hyperframes/plugin-cli.mjs <command>
```
Common commands: `init <dir> --skip-skills`, `doctor --json`, `check --json`, `timeline --json`, `snapshot --review`, `preview --background`.

### HyperFrames References Index
- **Story & Spec:** `references/hyperframes/story.md`, `references/hyperframes/spec.md`, `references/hyperframes/storyboard.md`, `references/hyperframes/storyboard-format.md`
- **Craft & Review:** `references/hyperframes/motion.md`, `references/hyperframes/look.md`, `references/hyperframes/sound.md`, `references/hyperframes/review.md`, `references/hyperframes/film.md`
- **Format & Runtimes:** `references/hyperframes/format.md`, `references/hyperframes/runtimes.md`, `references/hyperframes/captions.md`, `references/hyperframes/overlays.md`, `references/hyperframes/path-tracing.md`
- **Video Types (`references/hyperframes/types/`):** `3d.md`, `character.md`, `data.md`, `explainer.md`, `launch.md`, `music.md`, `vertical.md`
- **Lifecycle:** `references/hyperframes/plugin-installation.md`, `references/hyperframes/skill-lifecycle.md`

---

## 2. Remotion Music Video Pipeline

Full documentation: `references/remotion-music-video/ORIGINAL_SKILL.md`.

- **Input:** Music audio file (`.mp3` / `.wav`), artist name, track title, aesthetic preference.
- **Output:** Beat-synced visualizer or music video composition with audio-reactive elements.
- **Pipeline:**
  1. Pre-extract audio data using `@remotion/media-utils`.
  2. Map frequency bands (bass, mid, treble) to visual properties (scale, opacity, rotation, color glow).
  3. Combine `<Audio>` with synchronized visual scenes aligned to the Beat-Sync frame grid.

---

## 3. Beat-Sync Editing (Cuts & Rhythm)

Full documentation: `references/beat-sync-editing/ORIGINAL_SKILL.md` and `references/beat-sync-editing/references/editing-techniques.md`.

### BPM → Frame Grid
```js
// Always round cumulatively to prevent drift over long edits
const framesPerBeat = (60 / bpm) * fps;
const phrase = 4; // Cut on 2/4/8-beat phrases, not every single beat
const cuts = Array.from({ length: 16 }, (_, i) =>
  Math.round(beat1OffsetFrames + i * framesPerBeat * phrase)
);
```

### Motion Personality → Cut Rhythm
| Personality | Phrase (cut every) | Transition Family | Retime |
| --- | --- | --- | --- |
| **Playful** | 4 beats, syncopated accents | match cuts, quick whips | light bouncy ramps |
| **Premium** | 8–16 beats, long holds | hard cut + occasional dissolve | slow, smooth ramps |
| **Corporate** | 8 beats, steady | hard cut, clean | minimal |
| **Energetic** | 1–2 beats at climax | hard cut, whips, hard snaps | aggressive ramps on beats |

### Pacing Arc
```
Establish (8–16 beats) → Develop (8→4 beats) → Climax (1–2 beats, the drop) → Resolve (long hold)
```

### Transition Quick Table
- **Hard cut:** Default (90% of cuts).
- **Match cut:** Shared shape, position, or motion vector across the cut (0–2f tolerance).
- **J-cut:** Audio of next shot leads picture (4–12f early).
- **L-cut:** Audio of current shot trails under next picture (12–24f late).
- **Whip / motion blur:** Matched blur direction (~6–10f blend).
- **Speed ramp:** Slow down into impact (e.g., 100% → 25% on beat) and ease back to 100%.

---

## Included Files Summary

- `references/hyperframes/` — All reference guides and video-type docs from `heygen-com/hyperframes@hyperframes`, plus `ORIGINAL_SKILL.md`.
- `scripts/hyperframes/` — All Node.js helper scripts and unit tests from `heygen-com/hyperframes@hyperframes`.
- `references/remotion-music-video/` — `SKILL.md` from `phamthanhnghia/remotion-agent-skills@remotion-music-video`.
- `references/beat-sync-editing/` — `SKILL.md`, `README.md`, and `references/editing-techniques.md` from `iart-ai/motion-design-skills@beat-sync-editing`.
