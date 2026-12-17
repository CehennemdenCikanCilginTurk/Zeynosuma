# Five Flowers — WebGL

This is a standalone interactive flower scene inspired by the point-cloud and fine-line approach in the referenced Lily project. It is an original implementation; the flowers are generated as 3D surfaces and stems in WebGL.

## Open

Open `five_flowers_webgl.html` in Chrome or Edge. Keep the `assets` folder beside it so the background music can load.

## Controls

- Drag the scene to turn it; use the mouse wheel to rotate horizontally.
- The camera moves through the flowers automatically. Each flower fades fully out before the next appears, so two flower designs are never on screen together.
- The MP3 has no visible player. Click or touch the scene to start it; press Space to pause or resume.
- The scene uses the original MP3 file and plays it once.

The page has a black background and cycles through 3D point-cloud models of a rose bouquet, lily, chrysanthemum bouquet, hydrangea, and tulip bouquet. Petals and leaves have front and back surfaces, thickness, and varied depth curvature so they retain volume when turned. It does not need Blender or a render step.

The WebGL drawing buffer is fixed at 3840×2160 (4K UHD). To reduce frame drops, only the currently visible flower and the small background layer are submitted for drawing. The visible 16:9 canvas is centered in the browser window.
