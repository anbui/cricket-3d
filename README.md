# Esha Cup 3D

A 3D cricket batting game that runs in the browser. You chase a target in a night match under floodlights: **3 overs, 3 wickets, one target**. The bowler mixes swing, yorkers, short balls and bouncers. Read the length, pick the right shot, and time the swing.

Built with [three.js](https://threejs.org/) (r128) in a single `index.html`. There is no build step, framework or server.

## Play

**Locally:** clone the repo and open `index.html` in a modern browser (Chrome, Edge, Firefox or Safari). It works straight from disk (`file://`).

```bash
git clone https://github.com/anbui/cricket-3d.git
cd cricket-3d
start index.html        # Windows  (macOS: open index.html, Linux: xdg-open index.html)
```

An internet connection is needed the first time, because three.js and the fonts load from a CDN.

**Online:** enable GitHub Pages (*Settings → Pages → Deploy from branch → `main` / root*). The game is then live at `https://anbui.github.io/cricket-3d/`.

## How to play

Watch the delivery, read its length and line, then play the matching shot as the ball reaches the bat.

| Delivery | Shot | Keyboard |
|---|---|---|
| Full and straight (yorkers, half-volleys, inswingers) | Straight drive | `↑` / `W` / `Space` / `1` |
| Full, outside off (outswingers) | Cover drive | `→` / `D` / `2` |
| Short, waist high | Pull | `←` / `A` / `3` |
| Bouncer, head high | Hook | `↓` / `S` / `4` |
| Any of the above, hit in the air | Loft | hold `Shift`, or toggle with `L` |

- The wrong shot misses or gets an edge. Not swinging leaves the ball.
- The timing bar shows how you did: early swings go to the leg side, late ones to the off side.
- Lofted shots can clear the rope for six, but they can also be caught.
- On touch screens, tap the on-screen shot buttons.

### Difficulty

| Level | Target | Bowling speed |
|---|---|---|
| Club | 30 off 18 balls | 115–130 km/h |
| Pro | 42 off 18 balls | 120–140 km/h |
| Legend | 54 off 18 balls | 128–150 km/h |

### Features

- Floodlit 3D stadium with crowd, ad boards, trophy banners and a turf texture
- Speed gun, live scorebug, over tracker and required-rate display
- Spoken two-voice commentary (excited caller and calmer expert), pre-rendered with neural voices
- Fireworks, crowd roar, camera shake and slow motion on big hits
- **HD** toggle (bloom, colour grading, 4× MSAA) that adjusts automatically on slower devices
- **Voice** and **Sound** toggles; respects `prefers-reduced-motion`

## Project structure

```
index.html            The whole game: markup, styles, three.js scene, physics, UI, commentary logic
assets.js             Generated: images from images/ packed as data URIs (window.ASSETS)
commentary.js         Generated: commentary voice clips as base64 MP3 (window.COMM_CLIPS, ~7 MB)
images/               Source artwork: turf texture, crest, ad boards, trophy banner (see CREDITS.txt)
tools/
  build_assets.py     Rebuilds assets.js from images/
  make_commentary.py  Rebuilds commentary.js from the commentary lines in index.html
```

The images and audio are embedded in JavaScript files rather than loaded as separate files. This lets the game run from `file://`, where browsers block `fetch` of local files.

## Customising

Run both tools from the repo root. They need Python 3.8+.

**Change the artwork:** edit or replace files in `images/`, then rebuild `assets.js`. Ad boards are `board-*.svg` (640×128) and are used in file-name order.

```bash
pip install pillow
python tools/build_assets.py
```

**Change the commentary:** edit the `LINES`, `XLINES` or `ENERGY` blocks in `index.html`, then regenerate the voice clips. This uses Microsoft Edge's online neural TTS, so it needs internet access. To change the voices, edit `VOICES` in the script; `edge-tts --list-voices` lists the options.

```bash
pip install edge-tts
python tools/make_commentary.py
```

If a phrase has no pre-rendered clip, the game falls back to the browser's built-in speech synthesis.

## Credits

- Turf texture: "Grass004" from [ambientCG](https://ambientcg.com/view?id=Grass004), CC0 1.0.
- All SVG artwork (Esha Cup crest, ad boards, banners) is original and made for this game. The teams and sponsors are fictional.
- 3D rendering: [three.js](https://github.com/mrdoob/three.js) (MIT).
