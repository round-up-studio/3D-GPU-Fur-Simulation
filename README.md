<a href="https://fluff-avatar.pages.dev/"><img src="docs/banner.jpg" width="100%" alt="Try Mochi-Puff, a furry avatar that follows your movements"></a>

<h1 align="center">Fluff Avatar + 3D GPU Fur Simulation</h1>

<p align="center"><strong>A fluffy streaming avatar that copies your face, and real-time fur for the browser and for Godot.</strong></p>

<p align="center">
  <strong><a href="https://fluff-avatar.pages.dev/">Try Fluff Avatar in your browser →</a></strong> &nbsp; · &nbsp;
  <a href="#stream-it-in-obs">Add it to OBS</a> &nbsp; · &nbsp;
  <a href="#fur-for-your-godot-game">Fur for your Godot game</a>
</p>

## Want to stream without showing your face?

Turn your head, blink or talk and Mochi-Puff does the same. Pick a character, style its coat in your browser and put it on your stream with a transparent background. Your camera and microphone never leave your device.

<table>
  <tr>
    <td width="45%" align="center">
      <a href="https://fluff-avatar.pages.dev/"><img src="docs/ui.png" width="100%" alt="Mochi-Puff in the fur demo with its settings panel"></a>
    </td>
    <td>
      <strong>Style the coat</strong>
      <p>Choose Mochi-Puff, Kitty, Cub or Bun. Change the colours, the lighting and the wind, and watch 60,000 strands react.</p>
      <strong><a href="https://fluff-avatar.pages.dev/">Open the fur demo →</a></strong>
    </td>
  </tr>
  <tr>
    <td width="45%" align="center">
      <img src="docs/output.png" width="100%" alt="Mochi-Puff alone on a green key background">
    </td>
    <td>
      <strong>Put it on stream</strong>
      <p>Detach the preview and you get a window with only the creature. Use a transparent background in OBS, or green, blue or magenta for a chroma key.</p>
      <strong><a href="#stream-it-in-obs">Set it up in OBS →</a></strong>
    </td>
  </tr>
</table>

**Making a game?** The same fur runs in Godot 4 on any rigged or static mesh. It moves with the skeleton and works on WebGL and mobile. [Get the Godot fur →](#fur-for-your-godot-game)

## Stream it in OBS

Everything is in the **Streaming** section of the settings panel.

- **Detach preview** opens a window with only the creature. Click it to cycle the background: green, blue, magenta, **transparent** and **blurred camera** (your own camera, blurred, behind it; it stays on your device). It mirrors the panel live: coat, colours, lighting and wind.
- **Transparent, no chroma key:** add an OBS **Browser Source** with `https://fluff-avatar.pages.dev/output?bg=transparent`.
- **Window capture:** add a **Window Capture** of the preview window plus a **Chroma Key** filter. Your stream gets the creature without the settings UI.
- **Head tracking:** the creature follows your head and blinks when you do (camera).
- **Mouth follows:** **My jaw** (camera, the default), **My mic** (how loud your microphone is) or **Other people** (how loud a shared tab or screen is, for example a call, so the creature speaks when they do). Each option explains itself before the browser asks for permission.

## Privacy

- The camera, microphone and shared audio are processed only on your device, in the browser tab. Head tracking uses [MediaPipe Face Landmarker](https://ai.google.dev/edge/mediapipe/solutions/vision/face_landmarker); audio is only measured for loudness.
- Nothing is recorded, stored or uploaded.
- Head angles, mouth openness and settings pass to the preview window through `BroadcastChannel`, inside the same browser.
- No server.

## Characters

The four quick presets in the panel are also the four characters: Sakura Mochi (Mochi-Puff), Golden Fluff (Kitty), Midnight Velvet (Cub) and Matcha Puff (Bun). They are sculpted in code in this repo (`src/characters.js`, `src/blobCreature.js`), so they are MIT with no third-party model licence. Each has a real mouth that opens through the fur, driven by your jaw and voice.

## The fur demo

`index.html` is the interactive demo: 64 volumetric shells and 60,000 instanced strands, GPGPU spring physics, and Marschner / Kajiya-Kay hair shading, across studio, nature and AR scenes.

`grass.html` is a 100k-blade grass painter built on the same techniques. [Paint grass in your browser](https://fluff-avatar.pages.dev/grass). Its Godot 4 port, grass for a whole world that follows the camera, is **[Godot Grass Blades](https://github.com/round-up-studio/Godot-Grass-Blades)**.

## Fur for your Godot game

[`godot/`](godot/) holds `FurCoat.gd` and `fur_shell.gdshader`. They put this shell fur on **any rigged or static mesh** in Godot 4 (Compatibility renderer, so it works on WebGL and mobile). Fur direction follows the skeleton, fur is shorter on thin parts, eyes and noses stay bald, and it fades at a distance. They are used for the animals in [SECTOR](https://thesector.games/). See [`godot/README.md`](godot/README.md).

The grass painter has its own Godot port, in a separate MIT repo: [Godot Grass Blades](https://github.com/round-up-studio/Godot-Grass-Blades). It is the grass in SECTOR.

## Run locally

```bash
npm install
npm run dev        # http://localhost:3000
npm run build      # static site in dist/
```

The camera needs `localhost` or HTTPS.

## More from Round Up Studio

[Play SECTOR](https://thesector.games/) · [Godot Grass Blades](https://github.com/round-up-studio/Godot-Grass-Blades) · [ScrapVR](https://github.com/round-up-studio/ScrapVR) · [Discord Lobbies SDK](https://github.com/round-up-studio/Discord_Lobbies_SDK) · [All projects](https://github.com/round-up-studio)

<sub>By <a href="https://roundup.studio/">Round Up Studio</a>. MIT licence, see <a href="LICENSE">LICENSE</a>. Third-party notices (Three.js, React, Vite, MediaPipe, and the research the shading is based on) are in <a href="LICENSES.md">LICENSES.md</a>.</sub>
