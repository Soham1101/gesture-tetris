# Gesture Tetris

A falling-block puzzle game you play with your hand. Your webcam watches one hand: make a fist to grab the falling piece, then move your fist to slide, rotate and drop it. Everything runs in the browser in a single HTML file, with no install or build step.

Hand tracking uses Google's [MediaPipe Hand Landmarker](https://developers.google.com/mediapipe/solutions/vision/hand_landmarker), loaded from a CDN. Video stays on your computer and is not uploaded anywhere.

## Getting started

You need a webcam, an internet connection (to load MediaPipe the first time) and a recent desktop browser such as Chrome or Edge.

1. Download `index.html`, or clone this repo.
2. Open `index.html` in your browser.
3. Allow camera access when the browser asks.

If the camera doesn't start when you open the file directly, serve the folder locally and open it from there:

```bash
python -m http.server 8000
# then visit http://localhost:8000
```

The keyboard controls work even without a camera.

## How to play

Pieces fall into a 10-wide board. Fill a complete horizontal row to clear it. The game ends when the stack reaches the top.

### Hand controls

Keep **one hand** in view of the camera. If more than one hand is visible, the game ignores them (they show in red) until only one remains.

| Gesture | Action |
| --- | --- |
| Open hand | Nothing happens. The hand shows green in the camera window. |
| Make a fist | Grabs the current piece. The hand turns yellow and shows **GRAB**. |
| Move fist left or right | Slides the piece. Its column follows your fist, so you can sweep it across the board in one motion. |
| Move fist up | Rotates the piece. |
| Move fist down | Hard-drops the piece. |
| Open your hand | Releases the piece. |

You get one drop per grab: open your hand and make a fist again before dropping the next piece. A short label (LEFT, RIGHT, ROTATE, DROP) flashes on screen each time a gesture is recognized.

Movement is measured relative to the size of your hand, so it works whether you sit close to the camera or further back.

### Keyboard controls

| Key | Action |
| --- | --- |
| ← / → | Move left / right |
| ↑ | Rotate |
| ↓ or Space | Hard drop |
| P | Pause / resume |
| R | Restart after game over |
| H | Hide / show the info overlay |
| [ / ] | Lower / raise gesture sensitivity |

### Sensitivity

The slider at the top of the screen (default 65%) sets how responsive the hand controls are. Higher values need a shorter movement to rotate or drop, allow quicker repeated moves, and need less sideways travel to cross the board. Turn it down if pieces rotate or drop when you didn't mean them to.

## Scoring

| Lines cleared at once | Points |
| --- | --- |
| 1 | 100 × level |
| 2 | 300 × level |
| 3 | 500 × level |
| 4 | 800 × level |

A hard drop also adds 2 points for every row the piece falls. You go up a level every 10 lines, and pieces fall faster with each level.

## Tips

- Use even, bright lighting and a plain background so your hand is tracked reliably.
- Keep your whole hand inside the camera frame while you play.
- The ghost outline on the board shows where the piece will land if you drop it.
