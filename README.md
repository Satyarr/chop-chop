# Chop Chop

Work a night market stall with two flying knives. Your hands are the blades: slice what the order ticket asks for before the clock runs out.

**[Play Chop Chop](https://satyarr.github.io/chop-chop/)**

![Chop Chop](static/cover.jpg)

## How to play

- **Swing** either hand through the food to slice it.
- **Fill the ticket** in the corner to cook a dish and win back time.
- **Leave the tin cans alone.** Each one costs you 5 seconds.
- **Slice several at once** for combos, and earn coins for new knives.

No camera? Sweep the mouse through the food, or use the arrow keys. On a phone, swipe.

## Three ways to use a camera

1. **Laptop, or a TV with a webcam:** choose *Use this screen’s camera*.
2. **Any TV with a web browser:** choose *Use a phone as the camera*, scan the code with your phone and prop the phone up by the TV.
3. **On a phone:** prop it up, step back and play on its own screen.

Menus work by hand too. Point at a button and hold, or raise both hands to start.

## Privacy

The camera picture is processed on the device that films it and is never sent or saved. When a phone is the camera, only the positions of your joints go to the big screen, directly between the two devices. PeerJS’s public server introduces them to each other.

## Run it yourself

```
npm install
npm start
```

Then open http://localhost:5173. The site is built into `docs/`, which GitHub Pages serves. Cameras only work on `localhost` or over HTTPS.

Built with three.js, MediaPipe Pose Landmarker and PeerJS. All scenery, characters, sounds and music are generated in code. Third-party licences are in [docs/licenses.txt](docs/licenses.txt).
