# CodeQor Air Control

Full-screen live camera hand tracking in the browser — control apps, draw, write, type and cast magic with **both hands**. No touch needed.

**Live link:** https://sreejithsureshkumar7-sketch.github.io/codeqor-air-control/

## Features

- **Full-screen stage** — the camera and hand tracking fill the whole screen, with controls overlaid on top
- **Two-hand tracking** — both hands tracked at the same time, each with its own skeleton, cursor, gesture and pinch meter (right hand = orange, left hand = cyan)
- **Magic** — open your palm to create rotating Doctor Strange-style rings around your hand; bring both hands together to form a fire ball between them, with spark trails as you move
- **Track** — live hand skeletons, finger points, gesture names and FPS from your camera
- **Air Drawing** — draw in the air with either index finger; colours, brush size, eraser, undo, clear and Save PNG
- **Write** — lined notebook page for smooth air writing with your finger; pen colours, eraser, undo, clear page and Save PNG
- **Apps** — move the hand cursor over app tiles and pinch to open them
- **Air Keyboard** — hover a letter with your hand and pinch to type, with copy and Google search

Mouse and touch also work as a fallback in every mode.

## How to use

1. Open the live link above in Chrome (phone or Chromebook).
2. Press **Camera Start**.
3. When the browser asks, tap **Allow** for camera permission.
4. Keep both hands inside the frame in good light — right hand shows orange, left hand shows cyan.
5. Gestures: index finger = cursor / draw, **pinch = click / open app / type**, two fingers = scroll / pause draw, fist = pause, open palm = stop / menu.

## Privacy

Camera video is processed **on your device only** and is never uploaded anywhere.

## Tech

- MediaPipe Hands (hand landmark tracking, loaded from CDN)
- Plain HTML / CSS / JavaScript, single `index.html`
- Hosted on GitHub Pages

## Author

**Sreejith S** — founder of **CodeQor**, web & app developer.
