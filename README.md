<p align="center"><a href="https://leiaperch.github.io/neve-arete/"><img src="docs/images/hero.jpg" alt="Launch page of the Arête watch, in the light theme" width="100%"></a></p>

<h1 align="center">Névé Arête</h1>

<p align="center">A launch page for a mountaineering watch, where the product moves as you read.<br>
<a href="https://leiaperch.github.io/neve-arete/">Live demo</a> · <a href="https://www.altaxia.fr/projets/neve/">Project page</a> · <a href="README.fr.md">Lire en français</a></p>

NÉVÉ is a fictional watchmaker about to open pre-orders for the Arête, a watch that only exists as a 3D file. The page presents it without a photo shoot: each paragraph has its own camera shot, and the camera follows your reading.

This is a case study. The brand, the price and the specifications are invented, and the order form sends nothing. The interface is in French.

| | |
|---|---|
| ![Close-up of the dial](docs/images/dial.jpg) | ![The engraved bezel](docs/images/bezel.jpg) |
| ![A name being engraved on the case back](docs/images/engraving.jpg) | ![The red colourway](docs/images/colours.jpg) |
| ![The strap seen from inside](docs/images/strap.jpg) | ![The dark theme](docs/images/dark.jpg) |

## What you can try

- Scroll to move from one shot to the next, in both directions
- Read your own time on the watch: the hands follow your device's clock
- Type up to 18 characters and see them engraved on the case back
- Switch between four colourways, and between the light and dark themes

## How it works

- **Native scrolling.** The page never takes over the scroll. The reading position picks a camera shot, and the camera joins it with a light easing. See [`story.ts`](src/story.ts).
- **Rendering on demand.** The scene is only redrawn when something changes. A visitor who reads without moving costs one image per second, for the second hand. See [`stage.ts`](src/stage.ts).
- **A lighter model.** A script repaints the textures that carried logos, compresses the geometry and converts the textures to WebP. The file goes from 7.4 to 2.2 MB. See [`build-model.mjs`](tools/build-model.mjs).
- **Colourways without a freeze.** They are material variants inside the glTF file, compiled while the page loads.
- **Live measurements.** The end of the page shows how many images your browser has drawn, and how long it has been idle.

## Run it

```bash
npm install
npm run dev
```

The page opens on http://localhost:5192.

Built with three.js, TypeScript, GSAP and Vite.

## Credits and rights

- Art direction, writing and code: Altaxia
- 3D model: "Chronograph Watch" by Eric Chadwick, Darmstadt Graphics Group, from the [Khronos glTF Sample Assets](https://github.com/KhronosGroup/glTF-Sample-Assets), [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The original logos were removed, and the dial, clasp and case back repainted.

Apart from the model, this repository has no open source licence. You are welcome to read the code and run the demo; please ask before reusing it.
