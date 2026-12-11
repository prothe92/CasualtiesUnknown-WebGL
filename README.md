# Casualties Unknown Mobile — WebGL

Browser build version `7.0.1-mobile-v12.4.2`.

**Play:** https://prothe92.github.io/CasualtiesUnknown-WebGL/ (available after the first Pages deployment completes).

The first load downloads about 394 MiB. A desktop browser with WebGL and a stable connection is recommended. Device compatibility and memory limits vary. Native UDP/LAN multiplayer is disabled in the WebGL build.

## Build and deployment

The verified Unity HTML5 build is distributed as `CasualtiesUnknown-WebGL-release.zip` in release [`v12.4.2-webgl`](https://github.com/doubleduoyt/CasualtiesUnknown-WebGL/releases/tag/v12.4.2-webgl) of the original project. It contains the launch page, Unity loader, data, WebAssembly, symbols, template resources, and StreamingAssets. The Unity editor project is not included.

GitHub Actions downloads the archive from that release, verifies its SHA-256, and deploys its contents to GitHub Pages, serving all runtime resources from one origin. Deployment runs when the workflow is updated on `main` or when **Deploy WebGL** is started manually from Actions.

SHA-256: `1ef0271e7f6aba39c7d72536f47de8b7e1d97c34e8b16315b4732d520fd6abbb`

For local execution, extract the archive and serve it over HTTP, for example `python -m http.server 8000 --bind 127.0.0.1`, then visit http://127.0.0.1:8000/.

## iOS support

The launch page (`index.html`) is copied over the archive's stock page during deployment and adds iOS Safari handling for the features that work on Android:

- Detects iPhone, iPad and iPadOS (which reports as a Mac) and uses the full-screen mobile layout with safe-area (`viewport-fit=cover`) support.
- Touch input: disables pinch/double-tap zoom, page scroll and rubber-banding, and the long-press menu, and sets `touch-action: none` on the canvas.
- Audio: resumes the WebAudio context on the first touch, as iOS requires.
- Saves: persists data to IndexedDB (`autoSyncPersistentDataPath`).
- Memory: caps the device pixel ratio at 2 to stay within Safari's WebGL limits.
- Fullscreen: the button is hidden where the Fullscreen API is unavailable (iPhone). Use Share > Add to Home Screen to play fullscreen.

These changes are untested on physical iOS hardware. The roughly 394 MiB download may exceed memory on older iPhones.
