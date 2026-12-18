# Mistral_Power

A dependency-free, single-page supernova simulation built with WebGL2 and the Web Audio API.

## Run

Open `index.html` in a current browser with WebGL2 and hardware acceleration enabled, or serve the folder locally:

```bash
python3 -m http.server 8000
```

Then visit `http://localhost:8000`.

## Experience

- A 3D progenitor star collapses into a turbulent, filamentary explosion
- HDR scene rendering with bright-pass bloom, ACES tone mapping, chromatic aberration, and film grain
- Layered procedural audio with a collapse riser, stereo explosion, debris crackles, and convolution reverb
- Live telemetry, playback controls, camera orbit/zoom, and fullscreen mode

## Controls

- **Initiate simulation** starts the 16-second core-collapse sequence with sound
- **Drag** to orbit the camera
- **Scroll** to zoom
- **Space** pauses or resumes
- **R** replays the simulation
- **M** toggles sound
- **F** toggles fullscreen

No media files or third-party libraries are required; the visuals and audio are generated at runtime.
