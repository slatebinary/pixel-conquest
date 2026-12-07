# Pixel Conquest PWA

Release Version: v1.0.0

## Run locally

Serve this directory over HTTP (service workers do not work from `file://`). For example:

```bash
python -m http.server 8080
```

Then open `http://localhost:8080`.

## Install

- iPhone/iPad: open the hosted URL in Safari, tap Share, then Add to Home Screen.
- Desktop Chromium: use the install icon in the address bar or browser menu.

## Included in v1.0.0

- Responsive, original dark strategy-game interface.
- Series and Infinite modes; local two-player and player-vs-AI.
- 5, 6, 7, 9, 11 and 16-cell board sizes.
- SQ/TRI and SQ/X piece sets; Chroma and Gray modes.
- Turn/game timers, last-move highlight, undo window and local preference persistence.
- Basic strategic AI with six difficulty levels and progressive Infinite difficulty (one difficulty tier per level, capped at Extreme).
- Capture, suicide scoring, repetition warning/termination and draw replay foundations.
- PWA manifest, SVG icon and offline service-worker cache.

## Known limitations in this first playable build

- The AI is a heuristic opponent, not a deep-search engine; difficulty tiers vary move selection and risk tolerance.
- The sound-effects/music toggles are stored; short result/move tones are synthesized, while background music is not yet implemented.
- The original Aippy undo sound URL is referenced as supplied, but may be unavailable outside Aippy's hosting environment.
- This is a first implementation and requires gameplay regression testing before treating all edge cases as production-ready.
