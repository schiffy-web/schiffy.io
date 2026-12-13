# schiffy.io

Photography portfolio. `docs/` is the published GitHub Pages site (keep it, including `docs/CNAME`);
`generator/` is the BTRC page and preview generator; `gallery.html` is the page template.
Regenerate with `nix run` and `nix run .#previews`; `nix flake check` verifies `docs/index.html`; lightbox tests run with `node --test tests/`.
