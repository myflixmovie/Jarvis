# NEON RUNNER 3D — Source Code

A mobile-friendly 3D endless running game built with Three.js.

## Run it
1. Extract the ZIP.
2. Open `index.html` in a modern browser with internet access (Three.js and fonts load from CDNs).
3. If your browser blocks ES modules from `file://`, run a local server from this folder:
   - Python: `python -m http.server 8000`
   - Then open `http://localhost:8000`

## Controls
- Keyboard: Left/Right arrows or A/D to change lanes, Up/Space to jump, Down to slide.
- Touchscreen: swipe left/right/up/down. Tap to jump.
- Avoid obstacles and collect glowing energy rings.

## Character model file
`assets/Survival_Character.blend` is the Blender file supplied with the request. This browser demo currently uses a procedural Three.js runner so it works immediately without needing a Blender conversion step. To use the supplied character in-game, open it in Blender and export it as a `.glb`, then load that GLB with Three.js `GLTFLoader` and replace the procedural character setup in `game.js`.

## Notes
- This is source code, not a compiled Android APK.
- Best score is stored locally in the browser.
- Performance varies by device. On phones, close other tabs/apps for smoother gameplay.
