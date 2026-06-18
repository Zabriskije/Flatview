![Flatview](banner.jpg)

A lightweight browser player that lets you watch 180°, 360° and stereoscopic VR videos flat on your screen, without needing a headset. No install, no ads, fully local.

It's all bundled into `index.html`, so if you prefer to run it offline, grab it and you're good to go. You don't even need a web server to run it, just open it in your browser of choice.

> [!NOTE]
> On Safari, and on any browser running on iPhone or iPad, playback can stutter, but this comes down to the video file rather than the player. WebKit can only decode H.264 in hardware up to 4096 pixels wide. Above that, it falls back to software decoding, which can't keep up with high-resolution video and drops playback to a few frames per second. HEVC (H.265) is hardware-decoded all the way up to 8K, so for smooth playback on Safari and iOS, prefer HEVC, or keep H.264 files at 4096 pixels wide or less. On Chromium-based browsers this limit doesn't apply.

## What it does

It turns immersive videos into a flat projection, so you can watch them without a headset.\
Under the hood, it uses WebGL2 and maps each view ray onto the video frame in a fragment shader, so the projection, the stereo layout, and the look direction are all handled on the GPU.

## Features

For viewing, you can choose between:

- **Projections**: fisheye 180°, equirectangular 180°, and equirectangular 360°.
- **Stereoscopic 3D**: mono, side-by-side, and over-under layouts, with left or right eye selection.

There are also toggles to mirror the image, recenter the view, enable autoplay, and turn the timeline preview thumbnails on or off while scrubbing. That last one is GPU-intensive, so if you notice any lag during playback, switch it off (it's off by default).

There's also a neat cheatsheet shown before you load a video, so if you forget something, the main controls are written right there.

### Keyboard shortcuts

| Key     | Action          |
| ------- | --------------- |
| `Space` | Play or pause   |
| `M`     | Mute or unmute  |
| `O`     | Open a video    |
| `R`     | Recenter view   |
| `F`     | Fullscreen      |
| `S`     | Settings        |
