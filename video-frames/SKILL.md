---
name: video-frames
description: Extract frames from a video file with ffmpeg and analyze the motion frame by frame. Use when the user provides a video file (mp4/mov/webm/gif/mkv/avi) and wants to understand its content, UI animations, motion effects, transitions or interaction flows, e.g. "analyze this video", "how does this animation move", "look at this transition", 「分析這個影片」「這個動畫怎麼動」「看一下這個轉場」.
---

# video-frames — frame-by-frame video analysis

Turn a video into a bounded set of frame images, read them in order, and report a timeline from a motion-design point of view. The goal is to understand how the motion works: direction, timing, easing, stagger.

## Step 0 — Preflight

1. Run `which ffmpeg ffprobe`. If either is missing, stop and tell the user to install it: `brew install ffmpeg` (macOS) or `sudo apt install ffmpeg` (Ubuntu/Debian, includes ffprobe). Run the install yourself only after the user agrees.
2. Confirm the video file exists. If ffprobe fails, the file is not a valid video: report the error message and stop.

## Step 1 — Probe metadata

```bash
ffprobe -v error -select_streams v:0 \
  -show_entries stream=width,height,r_frame_rate,nb_frames \
  -show_entries format=duration -of json <video>
```

Get the duration, source fps and resolution. GIF/webm/mov/mkv/avi follow the same flow as mp4.

## Step 2 — Adaptive sampling

Pick the extraction fps from the duration. Short UI animations need a high fps to capture easing; long videos need a cap on the total frame count.

| Duration | Strategy |
|---|---|
| ≤ 2s | fps=12 |
| 2–5s | fps=8 |
| 5–15s | Cap at ~40 frames total: fps = 40 / duration |
| > 15s | Two passes: pass 1 samples ~24 frames evenly (fps = 24 / duration) for an overview → identify the key segment → pass 2 re-extracts that segment at a high fps (see Step 3) |

Hard limit: read at most 48 frames in a single pass. If a pass would exceed that, split it or lower the fps, and state the sampling density in the reply.

## Step 3 — Extract frames

Write to a temporary directory (`<workdir>` below), never into the user's project. In Claude Code, use the scratchpad path listed in the system prompt; agents without a scratchpad (Codex, etc.) use `mktemp -d` and report the actual path in the reply.

```bash
mkdir -p <workdir>/frames
ffmpeg -i <video> -vf "fps=<N>,scale=768:768:force_original_aspect_ratio=decrease" \
  <workdir>/frames/frame_%04d.png
```

- `scale=768:768:force_original_aspect_ratio=decrease` caps the long edge at 768 for both portrait and landscape videos, keeping image-token cost under control.
- Timestamps come from the file name: the nth `frame_%04d.png` corresponds to `t = (n-1)/N` seconds. Always convert and cite seconds in the analysis.
- Targeted re-extraction (pass 2 of the two-pass strategy, or when a key change falls between two adjacent frames):

```bash
ffmpeg -ss <T0> -t <DT> -i <video> \
  -vf "fps=20,scale=768:768:force_original_aspect_ratio=decrease" \
  <workdir>/frames/zoom_%04d.png
```

Here the nth frame corresponds to `t = T0 + (n-1)/20` seconds.

## Step 4 — Read the frames

Load the frames with the agent's image-reading tool (Claude Code: `Read`; Codex: `view_image`), batching as many as possible per call. Compare adjacent frames in time order: which elements appear or disappear, how far they move, and how opacity and size change.

## Step 5 — Report

Present a timeline segmented by timestamp, for example:

```
0.00s–0.30s  Card slides in from the bottom, displacement shrinking → ease-out
0.30s–0.45s  Title and icon fade in one after another, ~0.05s apart (stagger)
0.45s–0.60s  Button overshoots slightly and settles back → spring
```

For each segment, record:

- Which elements move, appear or disappear, with direction and approximate distance
- Perceived easing: displacement growing between frames = ease-in; shrinking = ease-out; growing then shrinking = ease-in-out; overshoot then settle = spring/overshoot; constant = linear
- Each segment's duration and the stagger between elements
- Finish with an overall motion summary: rhythm, layering, and suggested implementation parameters such as duration and easing curve

## Edge cases

- Adjacent frames nearly identical: say "no motion detected in this interval"; do not invent content.
- No change across the whole video: report that the video is static and describe what is on screen.
- A key change falls between two frames (large difference between neighbors): zoom into that interval with the targeted re-extraction in Step 3; do not guess.
- Very long videos (> 60s): first ask the user which part to focus on, or run pass 1 for an overview, report the segments for the user to choose from, then analyze in depth.
