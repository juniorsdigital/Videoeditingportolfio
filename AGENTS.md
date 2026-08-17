# Video Editing Portfolio

Personal video-editing portfolio ("Junior Edits"). See `README.md` for the product overview.

## Cursor Cloud specific instructions

- This is a single-file static website. All markup, CSS, and JS live inline in `index.html`. There is no package manager, build step, lint config, or automated tests — do not look for `package.json`, lockfiles, or a `scripts/` directory.
- Run it locally by serving the repo root over HTTP and opening the page: `python3 -m http.server 8080`, then visit `http://localhost:8080/`. `python3` is available on the base image. Serving over HTTP (rather than `file://`) is preferred so relative asset paths behave normally.
- Editing is instant: refresh the browser after changing `index.html`. There is no hot reload, watcher, or compilation.
- Runtime relies on external network resources: YouTube `iframe` embeds and Fontshare web fonts. If these are blocked by egress policy, videos and custom fonts will not load, but the page layout still renders.
- `index.html` references `./assets/hero-bg.png` for the hero background, which is not committed to the repo. The hero background image will be absent until that asset is added — this is expected, not an environment problem.
