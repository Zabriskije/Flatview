<h1 align="center">
  <img src="logo.svg" alt="Flatview" width="128">
  <br />
  Flatview
</h1>
<p align="center">
  A lightweight browser player that lets you watch 180°, 360° and stereoscopic VR videos flat on your screen, without needing a headset. No install, no ads, fully local.
</p>
<br />

## What it does

It turns VR videos into a flat projection, so you can watch them without a headset.\
Under the hood, it uses WebGL2 and maps each view ray onto the video frame in a fragment shader, so the projection, the stereo layout, and the look direction are all handled on the GPU.

It's all bundled into `index.html`, so if you prefer to run it offline, grab it and you're good to go. You don't even need a web server to run it, just open it in your browser of choice.

> [!NOTE]
> If you're using Safari: please don't.\
> Joking aside, WebKit leans heavily on your hardware to decode video, so what plays smoothly comes down to the device you're on.\
> Some formats (AV1, for instance) may not be supported at all, and high-resolution H.264 above 4096 pixels wide can drop to software decoding and stutter down to a few frames per second.\
> If a file won't play or plays poorly, your safest bets are H.264 ≤ 4096 pixels, or HEVC, which is hardware-decoded up to 8K on supported devices.\
> On Chromium-based browsers and Firefox you're far less likely to run into any of this.

## Features

For viewing, you can choose between:

- **Projections**: fisheye 180°, equirectangular 180°, and equirectangular 360°.
- **Stereoscopic 3D**: mono, side-by-side, and over-under layouts, with left or right eye selection.

There are also toggles to mirror the image, recenter the view, enable autoplay, and turn the timeline preview thumbnails on or off while scrubbing. That last one is GPU-intensive, so if you notice any lag during playback, switch it off (it's off by default).

There's also a neat cheatsheet shown before you load a video, so if you forget something, the main controls are written right there.

### Keyboard shortcuts

| Key                       | Action                  |
| ------------------------- | ----------------------- |
| <kbd>Space</kbd>          | Play or pause           |
| <kbd>←</kbd> <kbd>→</kbd> | Skip 10s back / forward |
| <kbd>M</kbd>              | Mute or unmute          |
| <kbd>O</kbd>              | Open a video            |
| <kbd>R</kbd>              | Recenter view           |
| <kbd>F</kbd>              | Fullscreen              |
| <kbd>S</kbd>              | Settings                |
