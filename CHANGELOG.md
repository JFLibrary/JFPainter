# Changelog

All notable changes to JFPainter are recorded here. The format follows
[Keep a Changelog 1.1.0](https://keepachangelog.com/en/1.1.0/), and versions follow
[Semantic Versioning 2.0.0](https://semver.org/spec/v2.0.0.html). `python tools/release/release.py
prepare X.Y.Z` turns `[Unreleased]` into a release and raises the version in `PACKAGE`,
`Cargo.toml` and `Cargo.lock`; [docs/RELEASE.md](docs/RELEASE.md) describes the whole release.

## [Unreleased]

## [0.1.0] - 2026-12-05

The first release of JFPainter, a raster image editor written in Rust with
[JFLib](https://jflib.org) 0.2.3. Until November 2026 it was called PaintCraft and lived in the
JFLib repository, where it had no releases; its settings do not carry over.

Not in this release: the host for original paint.net plugins (it can be built with
`python tools/pdn_host.py` and placed next to the program, see `pdn-host/README.md`), the
browser and Android versions (`cargo jflib web`, `cargo jflib android`), and a signed Windows
setup.

### Added

- Several images in tabs, each with layers: opacity, blend modes, order, merging, hiding; undo
  and redo with a History panel.
- Painting: brush, pencil, eraser, fill, gradients, colour picker, clone stamp and recolouring;
  bitmap brush tips with angle, scatter, size and angle variation, flow, direction tracking and
  pen pressure; Brush Factory and Dynamic Draw presets in part.
- Selections: rectangle, ellipse, lasso and magic wand, combined, moved and transformed.
- Text with OpenType shaping, bidirectional text and font fallback; lines, curves, built-in
  shapes and shapes from XAML path geometry.
- Crop, resize the image or the canvas, rotate and flip; adjustments and effects (blur, noise,
  distortion, artistic and more).
- Files: PNG, JPEG, BMP, GIF, TIFF, TGA, DDS, WebP, AVIF, HEIC/HEIF, JPEG XL, JPEG XR,
  paint.net documents (`.pdn`) and Photoshop documents (`.psd`) with their raster layers;
  Photoshop's `.psb` is opened.
- Native plugins (PNAPI) for effects, adjustments, file types and shapes on Windows and Linux
  (x86-64); G'MIC-Qt as a separate program.
- Every package carries the licence texts of its fonts and Rust crates: `licenses/` beside the
  program on Windows, `share/doc/jfpainter/licenses/` on Linux, `Contents/Resources/licenses/` in
  the macOS app.
- Four looks, JFLib's WinUI, Classic, macOS and KDE styles, each light or dark; the interface is
  German, English and French in large part.
- Packages: a setup for Windows, a `.deb`, an RPM, an AppImage and a Flatpak bundle for Linux and
  a `.dmg` for macOS (Apple silicon and Intel). Hilfe › Info shows the package's version, and
  Einstellungen › Aktualisierung › Jetzt prüfen compares it with the releases on GitHub (it
  needs Python 3).
