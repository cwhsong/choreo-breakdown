# Choreo Looper

A practice tool for learning dance choreography from video, 8-count by 8-count.

Paste a YouTube link or load a choreo video from your device, set the tempo and where count 1 lands, then loop each 8-count at slow speed in a mirrored view before running the whole routine at full speed.

https://cwhsong.github.io/choreo-breakdown/

## Features

- Paste a YouTube link (or use "Paste link & load") to practice straight from YouTube, no download needed. You can also open `?v=<link or video ID>` directly.
- Or use any video file on your device (MP4, MOV, WebM). Files never leave your device. Handy when a YouTube video can't be embedded.
- Tempo detection from the song's audio (files only), plus manual BPM, ½ time / ×2 and tap tempo.
- Set count 1 anywhere, then nudge it by a beat or by 0.02s.
- Loop a single 8-count, or chain 8-counts together.
- A–B loops for drilling any stretch: tap A and B (or type times like `0:05` and `0:13`), optionally snapped to the nearest count. Save loops with names; each remembers its speed.
- Library of your YouTube pieces, each with its tempo, count 1, notes, saved loops and where you left off.
- Speed from 25% to 150% in 5% steps (YouTube videos use the speeds YouTube offers, usually 25% steps).
- Mirror view, count clicks, and a big on-screen count.
- Per-count notes for each 8-count, saved in your browser per video. The last video (YouTube or file) reopens automatically.

## Keyboard shortcuts

| Key | Action |
| --- | --- |
| Space | Play / pause |
| ← → | Back / forward one count (Shift for the &) |
| ↑ ↓ | Previous / next 8-count |
| , . | Back / forward one frame (pauses) |
| [ ] | Speed −5% / +5% (next YouTube speed on YouTube) |
| L | Loop on/off |
| A / B | Set loop start / end at the current moment |
| M | Mirror on/off |
| C | Count clicks on/off |
| T | Tap tempo |
| 1 | Set count 1 at the current moment |
| < > | Nudge count 1 earlier / later |

## Run it locally

Serve the folder (YouTube embeds need an http:// page, so opening the file directly only works for local videos):

```
python3 -m http.server
```

then go to http://localhost:8000.

## Deploy

The site is a single static page published with GitHub Pages from the `main` branch. Push to `main` and the live site updates in about a minute.
