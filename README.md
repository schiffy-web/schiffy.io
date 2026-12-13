# schiffy.io

A static photography portfolio for [schiffy.io](https://schiffy.io), at [github.com/schiffy-web/schiffy.io](https://github.com/schiffy-web/schiffy.io), whose HTML and JPEG preview generators are written in BTRC and built with Nix.

GitHub Pages serves the checked-in site directly from `docs/`, and `docs/index.html` opens directly in a browser for offline viewing. The BTRC site generator reads JPEG dimensions, EXIF orientation, and camera/exposure metadata (camera, lens, focal length, aperture, shutter speed, ISO, and capture date, stripping GPS tags) into the gallery markup without modifying original files. An incremental preview tool decodes each changed JPEG once, applies EXIF orientation, preserves embedded RGB color profiles, and writes 240x240 thumbnails and 1280x960 previews.

## Build and workflow

```sh
nix run             # regenerate docs/index.html from gallery.html and docs/img/photography/medium-res/
nix run .#previews  # generate missing or stale thumbnails (240x240) and previews (1280x960)
nix build           # write a deployable copy of docs/ to result/
nix flake check     # verify checked-in docs/index.html matches the generated build
nix develop         # enter a shell with gallery and btrcpy on PATH
```

## Adding photos

1. Place JPEGs in `docs/img/photography/medium-res/` (filenames become photo URLs).
2. Run `nix run .#previews` to generate thumbnails and previews (optional; photos without previews fall back to their original).
3. Run `nix run` to regenerate `docs/index.html`, then commit the photos and updated page.

## Gallery and lightbox

`docs/js/grid.js` shuffles photos once per visit into justified rows with progressive thumbnail-to-preview loading. `docs/js/lightbox.js` handles viewing and gestures with zero runtime dependencies:

- Touch and trackpad: drag left/right or swipe with two fingers to browse (panning first when zoomed), pinch or hold Ctrl/Command while scrolling to zoom, double-tap or double-click to toggle zoom, pull down past the top edge or pinch smaller than fit to close, and drag the minimap to pan.
- Keyboard: `ArrowLeft` and `ArrowRight` browse at fit (all four arrow keys pan when zoomed), `+`/`=` and `-` zoom, `0` fits, `i` toggles EXIF photo details, and `Escape` closes.

## Layout

```text
generator/    BTRC sources (Gallery.btrc, Photographs.btrc, Previews.btrc)
gallery.html  HTML page template with the <!-- photos --> insertion marker
docs/         Published static site (index.html, css/, js/, fonts/, img/)
tests/        Node.js lightbox unit, fuzz, permutation, and browser checks
```

## Platforms and tests

The Nix flake builds on `aarch64-darwin`, `x86_64-darwin`, `aarch64-linux`, and `x86_64-linux`. The static site runs in modern browsers, and lightbox tests require Node.js:

```sh
node --test tests/lightbox.test.mjs   # lightbox state-machine and gesture unit tests
node tests/lightbox.test.mjs --bench  # hot-path benchmarks
```
