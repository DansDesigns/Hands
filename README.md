# Freehand — Spatial Computing
![Freehand](https://github.com/DansDesigns/OSM-Phone/blob/main/OS%20Concepts/Alternix_Preview.png)


Freehand is an open-source, camera-based **hand interaction** application for Windows and Linux.

It uses MediaPipe hand tracking to control native desktop input and render virtual hands, a Glass Menu, the Garden/Space virtual desktop and a drawing whiteboard/blackboard.


## Install from source

1. Download and extract the repository.
2. On Windows, run `install_windows.bat`, then `run_windows.bat`, or launch from the installed Start Menu shortcut.
3. On Linux, run `sh install_linux.sh` and then `bash run_linux.sh`, or use the application menu.
4. Allow camera access. On first launch, Freehand downloads Google's MediaPipe hand-landmarker `.task` file if it isn't already cached in `models/`.


## Core features

- Two-hand gesture tracking; independent pinch, drag, scrolling, calibration, TPI indicators and native desktop control.
- Gesture-controlled Glass Menu, gesture map, per-hand settings and clipboard.
- Full-screen whiteboard/blackboard with palette, eraser and PNG export.
- Garden and Space virtual desktop and interactive onboarding imagery.
- Windows/Linux camera handling, automatic startup overlays, sounds and updater.

The settings and calibration are stored locally. The updater reads `version.txt` for the installed application version.

## Custom 3D hands

Create hand models in glTF Binary (`.glb`) format. Put custom models in a local `models/hands/` folder, with `custom-left.glb` or `custom-right.glb` (one side can be mirrored).
Bones can use common WebXR, Rigify or Mixamo names, or user-provided `.joints.json` mappings. The optional renderer needs ModernGL.

## Licences and attributions

- Freehand source: GPL-3.0-or-later — [`LICENSE`](LICENSE).
- Generic 3D hands: Amazon/WebXR Input Profiles, MIT — [`assets/hands/LICENSE-webxr-input-profiles.md`](assets/hands/LICENSE-webxr-input-profiles.md).
- Interface sound assets: sourced from Pixabay under their applicable Content License — [`assets/sounds/LICENSE-PIXABAY.md`](assets/sounds/LICENSE-PIXABAY.md).
- Python packages/native libraries/models: see [`THIRD_PARTY_LICENSES.md`](THIRD_PARTY_LICENSES.md).

See [`changelog.txt`](changelog.txt) for release history.
