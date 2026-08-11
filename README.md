[README.md](https://github.com/user-attachments/files/30950836/README.md)

# Harsh Builds — Magic Wand

A browser-based hand-tracking spellcasting demo, built with [MediaPipe Hands](https://developers.google.com/mediapipe) and Canvas 2D particle effects. No install, no backend — just open it in a browser.

## Gestures

| Key | Mode | Gesture |
|-----|------|---------|
| `1` | 🌸 Flower Bloom | Point your index finger (other fingers curled) to plant a small bouquet of flowers |
| `2` | ✦ Star Magic | Pinch your thumb and index finger together to spawn a star constellation |
| `3` | 🎨 Air Doodle | Extend index + middle finger and move to paint a smooth, glowing light ribbon |
| `4` | 🌙 Aura | Open your whole palm and hold it to release rippling aura pulses |
| — | ✊ Clear | Make a fist and hold for ~half a second, anywhere, anytime, to clear the canvas with a flash |

Works with both hands at once.

If no webcam is available (or permission is denied), it automatically falls back to **mouse mode**:
- Click & hold to cast flowers/stars/aura
- Drag to doodle
- Right-click to clear

## What's new in this version

**Camera**
- The camera feed is drawn at its true colors — no dark tint or overlay on top of the video anymore.
- Requests a 1080p feed from your webcam (falls back gracefully if your camera can't do that) so the picture is sharp instead of soft/upscaled.
- Uses a "cover fit" draw so the frame fills the screen without warping or stretching your image.

**Flowers**
- Five distinct flower species that spawn at random: classic, daisy, rose (spiral layered petals), star-bloom, and lotus.
- Pointing now plants a small **bouquet** (1–3 flowers per gesture) instead of a single bloom, and the cooldown between casts is much shorter — so flowers appear a lot faster and denser.
- Each flower has a two-tone gradient (a base hue + a highlight hue) so petals catch the light instead of looking flat.
- Fully-bloomed flowers get a few slow-orbiting sparkles for extra shimmer.
- Elastic "pop" growth animation, gentle swaying, and a soft halo glow behind every bloom.

## How to run

Browsers block camera access on files opened directly as `file://`, so serve the folder locally:

```bash
cd harsh-builds
python3 -m http.server 8000
```

Then open **http://localhost:8000** in your browser and allow camera access when prompted.

(Any static file server works — `npx serve`, VS Code's Live Server extension, etc.)

## Notes

- All hand tracking runs locally in your browser via MediaPipe (loaded from CDN) — no video is uploaded anywhere.
- Tested for modern Chrome/Edge/Firefox. Camera access requires HTTPS or `localhost`.
- Works best with good, even lighting and your hand clearly in frame.
