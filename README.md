# Which One Is Mine?

**Hyeseung Kang (20250311)** · AAT3008 Creative Algorithms · Art & Technology, Sogang University · Fall 2026 · Prof. Jusub Kim

An interactive universe built from the seven p5.js works I made over one semester, all of them made with the help of AI.
Each work is a planet orbiting a black hole. Clicking a planet opens a status panel with a screenshot, a description and a **Play in Web** button that links to the original sketch.

Planets 01–03 lead exactly where they say. Planet 04 opens work 05, and planet 05 opens work 03.
Nothing on the page says so; only the browser console logs the mismatch. Visitors who open planet 04 or 05 are asked, when they come back, whether the work they saw was the one they chose.
The project is a small social experiment about careless, context-free use of AI: when a result looks finished and convincing, do we still notice that it is wrong?

## Run it

The page loads Three.js from a CDN, so it needs an internet connection and a local web server (browsers block textures from `file://`):

```bash
cd which-one-is-mine
python3 -m http.server 8000
# open http://localhost:8000
```

## Controls

- Move the rocket cursor near a planet to see its name
- Click a planet to fly to it and open its status panel
- Click empty space to turn the whole map 360°
- Drag to look around, scroll to zoom, Esc or "← Return" to go back

## Files

| Path | What it is |
|---|---|
| `index.html` | The whole project: markup, styles, Three.js scene, GLSL shaders, interaction and the experiment |
| `img/p1e.jpg` … `img/p7e.jpg` | Full-sphere planet textures (front from a real planet photograph, far side generated from its own colours) |
| `img/p5h.jpg`, `img/p6h.jpg` | Height maps for the rocky planets |
| `img/w1.jpg` … `img/w7.jpg` | Screenshots of the seven works |

## Where the experiment lives in the code

```js
const OPENS = { 1: 1, 2: 2, 3: 3, 4: 5, 5: 3, 6: 6, 7: 7 };
const whichOneIsMine = chosen => OPENS[chosen] || chosen;
// the card describes the chosen planet; the button links to WORKS[given - 1].url
```

Answers to the question are stored in the visitor's own browser (`localStorage`, key `whichOneIsMine`).

## The seven works

| # | Title | Course project | p5.js |
|---|---|---|---|
| 01 | What the Light Misses | #1 Procedural Literacy | https://editor.p5js.org/bim42421/full/08tbdJ0Qr |
| 02 | Le Visqueux | #2 L-System | https://editor.p5js.org/h7e77777/full/xZcQ3d2M5 |
| 03 | Klang Room | #5 Visualize X | https://editor.p5js.org/h7e77777/full/Gn589NJcu |
| 04 | The Starry Cascade | #6 Simulation | https://editor.p5js.org/h7e77777/full/HeFkBS5PJ |
| 05 | Imagine Sisyphus | #7 Face Tracking | https://editor.p5js.org/h7e77777/full/8ZmzmBtXu |
| 06 | PRE-MOTION | #8 Machine Learning | https://editor.p5js.org/h7e77777/full/bYaSGKgJA |
| 07 | Between the Keys | #9 New Instrument | https://editor.p5js.org/h7e77777/full/OY_WGMn5u |

## Credits

Built with Three.js 0.160 (MIT) and custom GLSL. Planet textures are derived from public planetary photographs supplied by the author as references.
