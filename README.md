# 3D GLB Viewer

An in-browser 3D model viewer built with [Three.js](https://threejs.org/).  
Open any `.glb` or `.gltf` file and interact with it right in your browser — **no install needed**.

## Features

- 🖱 **Rotate** — left-click drag
- 🔎 **Zoom** — scroll wheel
- ✋ **Pan** — right-click drag (or two-finger drag on touch)
- 📂 **Load any `.glb` file** — file-picker button or drag-and-drop onto the canvas
- 🧊 Animated placeholder cube shown when no file is loaded
- Runs entirely offline after the Three.js CDN scripts are cached

## Usage

Simply open `src/index.html` in any modern browser:

```bash
# e.g. with Python's built-in server
cd src
python3 -m http.server 8080
# then open http://localhost:8080
```

Or just double-click `src/index.html` — most browsers support loading it directly from disk.

## Structure

- `src/index.html` — self-contained viewer application
- `tests/` — automated tests (add as the project grows)
