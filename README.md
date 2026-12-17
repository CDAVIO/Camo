<p align="center">
  <img src="logo.svg" width="120" alt="Camo logo, a multicolor chameleon">
</p>

<h1 align="center">Camo</h1>

<p align="center">
  <strong>Who needs a color scanner when you have a MacBook?</strong><br>
  Camo turns real-world colors into HEX codes and color names with your camera.
</p>

<p align="center">
  <a href="https://cdavio.github.io/Camo/"><strong>Open Camo</strong></a> ·
  <a href="https://cdavio.github.io/Camo/?demo">Try the demo</a>
</p>

<p align="center">
  <img src="images/home.png" alt="Camo home page" width="860">
</p>

## What it does

Hold any object up to your camera: a pen, a piece of fabric, a paint chip, a leaf. Camo reads the color inside the circle and tells you:

- its **HEX code**, for example `#C42036`
- its **color name** in English, for example *Crimson Red*
- its **RGB**, **HSL** and **OKLCH** values

Like a chameleon, the whole screen turns into the color you scan, so you can see it at full size next to the real object.

## Every color has a secret code

A HEX code is a color's recipe. Every screen mixes three lights, red, green and blue, and the code says how much of each to use. The code has three pairs of characters, one pair for each light:

| Code `#C42036` | Pair | Value | Amount of light |
| --- | --- | --- | --- |
| Red | `C4` | 196 of 255 | a lot |
| Green | `20` | 32 of 255 | a little |
| Blue | `36` | 54 of 255 | a little |

Each pair runs from `00`, light off, to `FF`, full light. The pairs are written in hexadecimal, a way of counting that uses 0–9 and then A–F, which is where the name HEX comes from. Mixing the three lights gives 256 × 256 × 256 = **16,777,216** colors, and Camo finds the one in front of your camera.

The Camo page shows this recipe for the last color you scanned, with a bar for each light.

## Made for curious minds

- **Curious kids.** Point the camera at a toy, a banana or a sock and find out its real name. Who can find Turquoise first?
- **Designers.** Pick a brand color from a printed card, a package or a wall, and copy the exact code in one click.
- **Artists and makers.** Match paint, yarn, fabric or nail polish before you buy, and keep every shade in a palette.
- **Teachers.** Show a class how a screen mixes red, green and blue light to make every color they can see.

Nothing to sign up for. Nothing uploaded. No ads. Just colors.

## Features

- **Movable scan circle.** Drag the circle onto any part of the webcam image.
- **Zoom.** Make the circle smaller to read a tiny detail, or bigger to average a large area. Use the slider, the − and + buttons, the scroll wheel or a pinch.
- **Big preview circle.** Shows exactly what Camo is reading, magnified.
- **Auto capture.** Hold still for about a second and the color is saved by itself.
- **Screen light.** Your display becomes a white light around the edges, so the object is lit evenly.
- **Color evolution.** A ribbon of the colors seen in the last 15 seconds.
- **Saved palette.** Click any saved color to copy its code. Copy all codes at once, or export them as a CSS file.
- **Demo mode.** No camera? The demo shows marker caps sliding past the lens.

## How to use

1. Open [cdavio.github.io/Camo](https://cdavio.github.io/Camo/) in Safari or Chrome.
2. Press **Webcam SCAN Color** and allow camera access.
3. Drag the circle onto your object, then zoom until the circle holds only the color you want.
4. Read the code and the name, or click the code to copy it.

| Key | Action |
| --- | --- |
| `Space` | Save the current color |
| `C` | Copy the HEX code |
| `F` | Freeze or resume the image (or double-click the webcam) |
| `Esc` | Leave the scanner |

## How it works

Camo draws the area under the circle onto a small canvas on every screen frame. It keeps only the pixels inside the circle, drops the brightest and darkest 12% (glare and shadow), and averages the rest. The result is smoothed over time so the reading stays calm while your hand moves. The color name is the closest match in a list of about 100 named colors, measured in the OKLab color space, which follows how people see color differences.

Accuracy depends on your light and on the camera's white balance. Daylight or the Screen light option gives the best results.

## Privacy

Everything runs in your browser. The video is never recorded, uploaded or stored. Only your saved colors are kept, in your browser's local storage.

## Devices

Works on Mac, iPhone and iPad in Safari and Chrome, and in any modern browser with camera access. The camera needs a secure connection, which GitHub Pages provides.

## Run it on your own computer

Camo is a single HTML file with no build step.

```bash
git clone https://github.com/CDAVIO/Camo.git
cd Camo
python3 -m http.server 4220
```

Then open http://localhost:4220. Browsers allow the camera on `localhost` without HTTPS.

## License

Free and open source under the [MIT License](LICENSE).

Copyright © 2026 CDAV.IO
