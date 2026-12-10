# RYXO release assets

This repository holds published RYXO packages. The application itself is not developed here.

## Stable downloads

The stable packages are published on the download page, not here.

## Experimental

The Windows full package in this repository's releases is **experimental**:

- It was built on Linux from the Windows runtime image and the Windows JavaFX modules.
- It has **not** been executed or tested on a real Windows machine.
- The setup executable is **unsigned**, so Windows will warn on first run.
- It is not production ready. Do not treat it as a stable download.

Verify any file you download against the SHA-256 published in the release notes.

## Website hosting

The RYXO website is published in two places. **The current, primary website is https://ryxo.surge.sh** (a Surge deployment). Link to that address and share it; it is where website changes and new releases go.

- **Primary: https://ryxo.surge.sh** - the current website. Its pages carry `rel="canonical"` and social-preview URLs pointing at `ryxo.surge.sh`.
- **Secondary: https://sunjinoo.github.io/ryxo/** - a GitHub Pages copy of the same site, served from the `site` branch of this repository (legacy Pages build, branch `site`, path `/`). It is kept exactly as it is for reference and as a fallback; it is not the current website.
- **https://sunjinoo.github.io/** - the GitHub Pages user-site root, served from the `main` branch of the separate `sunjinoo/sunjinoo.github.io` repository: a small redirect page to `/ryxo/` plus a Google site-verification file.

Stable download packages are published on the download page of the primary website. The experimental package described below is published as a release of this repository.
