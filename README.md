# Mistral_Power

A dependency-free, single-page supernova simulation built with WebGL2 and the Web Audio API.

## Run

Open `index.html` in a current browser with WebGL2 and hardware acceleration enabled, or serve the folder locally:

```bash
python3 -m http.server 8000
```

Then visit `http://localhost:8000`.

## Controls

- **Initiate simulation** starts the 14-second core-collapse sequence with sound.
- **Drag** to orbit the camera.
- **Scroll** to zoom.
- **R** replays the simulation.
- **M** toggles sound.

The visuals are generated entirely with GLSL shaders. The low rumble, shockwave blast, and crackle are synthesized at runtime with the Web Audio API; no media files or third-party libraries are required.
