# Releasing JFPainter

As of 2026-12-30: the pipeline is in place (`.github/workflows/release.yml`, `tools/release/`),
its dry runs on GitHub were green (section "Trial runs"), 0.1.0 is prepared and not tagged yet. It
follows JFNetworker's pipeline, which has made its releases since 0.1.0 (19 November 2026).

## Goal

A tag `vX.Y.Z` on `main` is all it takes: GitHub Actions builds every package from exactly that
commit, signs it where there are keys, smoke-tests it and creates a **draft** release on GitHub.
The draft is reviewed and published by hand. Then painter.jfreund.org links the downloads.

Principles:

- **Build and sign in CI**, not locally: every release comes from a clean runner with
  `Cargo.lock` and belongs to one commit and one log.
- **Nothing leaves on its own**: the keys are secrets of the GitHub environment `release`, which
  waits for an approval; the release stays a draft until it is published.
- **Every file can be checked**: `SHA256SUMS` (GPG-signed once there is a key) and a provenance
  attestation by GitHub (`gh attestation verify FILE --repo JFLibrary/JFPainter`), also for the
  unsigned setup.

## What a release contains

| File | System | Style | Signature |
|---|---|---|---|
| `JFPainter_Setup.exe` | Windows 10/11 x64 | all four, picked in the setup | none yet (no certificate) |
| `JFPainter-X.Y.Z-universal.dmg` | macOS 13+, Apple silicon and Intel | macOS | Developer ID, notarized, ticket stapled (with the secrets) |
| `jfpainter_X.Y.Z_amd64.deb` | Debian, Ubuntu | all four, debconf asks (default KDE) | through `SHA256SUMS` |
| `jfpainter-X.Y.Z-1.x86_64.rpm` | Fedora, openSUSE | all four as alternatives (default KDE) | through `SHA256SUMS` (cargo-jflib does not sign RPMs) |
| `JFPainter-X.Y.Z-kde-x86_64.AppImage` | Linux x64 | KDE | GPG (`appimagetool --sign` format) once there is a key |
| `JFPainter-X.Y.Z-x86_64.flatpak` | Linux x64 with Flatpak (runtime `org.freedesktop.Platform//26.08`) | KDE (`default_linux`) | GPG in the bundle once there is a key; no updates |
| `SHA256SUMS` (`SHA256SUMS.asc`) | | | GPG once there is a key |

The styles per format were decided on 2026-12-05: the setup, the `.deb` and the RPM carry all four
styles of `PACKAGE`; of the formats that make one file per style, the AppImage and the Flatpak
take KDE and the dmg takes the macOS style.

Not in a release (yet): the host for original paint.net plugins (gap 1), the browser and Android
versions, MSIX, the plugins in `plugins/`.

## The procedure

1. **Prepare** (on `main`): write `CHANGELOG.md` under `[Unreleased]`, then
   `python tools/release/release.py prepare X.Y.Z` (it turns that into `## [X.Y.Z] - DATE` and raises
   the version in `PACKAGE`, `Cargo.toml` and `Cargo.lock`); the full tests on Windows and Linux as
   for every push (`cargo jflib test`, `python tools/linux_test.py`).
2. **Tag** `vX.Y.Z` and push it (`update_check.py` reads tags `vX.Y.Z`).
3. **`.github/workflows/release.yml`** (on tags `v*`; "Run workflow" is a dry run without a
   release):
   - `check`: `release.py check vX.Y.Z`: the tag, `PACKAGE`, `Cargo.toml`, `Cargo.lock` and a
     section in `CHANGELOG.md` agree.
   - `windows` (windows-latest): `cargo jflib package --formats setup`.
   - `linux` (ubuntu-latest): `rpm`, `flatpak-builder` and the runtime of `PACKAGE`
     `flatpak_runtime=`, then `cargo jflib package --formats deb,appimage,rpm,flatpak`.
   - `macos` (macos-latest, Apple silicon): `cargo jflib package --formats dmg --styles macos` with
     `jfgui_MAC_IDENTITY` and `jfgui_MAC_NOTARY` when the secrets are there.
   - **Smoke test of every package** (`tools/release/smoke.uis`, headless: the installed program
     opens `tests/fixtures/a6_photo.png`, checks its layer hash, inverts the colours, undoes,
     opens Hilfe › Info): the setup in the installer's test mode (`ASMINST_SHELL_DIR`,
     `tools/release/inst.uis`, `--dir`: no registry, no Start menu), then uninstalled, the folder
     must be empty (Windows); the `.deb` installed with apt and every style's program run, the
     AppImage with `--appimage-extract-and-run`, the RPM in containers with Fedora 44 (every
     style) and openSUSE Tumbleweed, the Flatpak bundle in its sandbox (Linux); the `.dmg`
     mounted, `spctl -a` must say "source=Notarized Developer ID" when it is notarized, the
     program native and under Rosetta (macOS).
   - **The licence texts** of the fonts and the Rust crates must be in every package.
   - `publish`: `SHA256SUMS` (+ GPG signature), `actions/attest-build-provenance` for every file,
     a draft on GitHub with the CHANGELOG section (`release.py notes`: download table, the note
     about the unsigned setup and SmartScreen, checksum and attestation).
4. **Review and publish** the draft on GitHub.
5. **Website** (jfreundWebsite, content first): a download section for painter.jfreund.org like
   networker's (`web/content/releases/networker.ts`), a news entry, then `deploy/deploy.py`.

## Keys (secrets of the environment `release`)

| Secret | For | From |
|---|---|---|
| `MAC_CERT_P12`, `MAC_CERT_PASSWORD` | Developer ID Application, base64 | the same as JFNetworker's (Team 6RBCBNA6DJ) |
| `NOTARY_KEY_P8`, `NOTARY_KEY_ID`, `NOTARY_ISSUER` | `notarytool` with an API key | the same as JFNetworker's |
| `GPG_SIGNING_KEY`, `GPG_PASSPHRASE` | AppImage, Flatpak, `SHA256SUMS` | optional; a release subkey (main key offline) |

Without them the workflow builds everything unsigned (the dmg ad hoc) and says so in the logs and
in the release notes.

## What you set up once

1. **Environment** `release` (GitHub › JFPainter › Settings › Environments): yourself as *required
   reviewer*, deployment branches and tags limited to `main` and `v*`. The first dry run created it
   without protection (2026-12-05), so these two settings are still to be made.
2. **Secrets** in it: the five Apple secrets of JFNetworker's environment (GitHub does not show
   secrets again, so they are entered once more, from the Mac mini's keychain export and the
   App Store Connect key). Optional: the GPG subkey.

Claude does not handle passwords or keys; entering the secrets is yours.

## Gaps

| | Gap | State |
|---|---|---|
| 1 | The paint.net host (`pdn-host/`) is not in the setup: `PACKAGE` `win_files` needs a cargo-jflib that knows it, 0.2.3 does not (JFLib's branch `cargo-jflib-files`), and building the host needs an installed paint.net | 0.1.0 goes without it (decided 2026-12-05); the CHANGELOG says how to add it by hand. Later: cargo-jflib with `win_files`, paint.net in the Windows job |
| 2 | The Windows setup is not signed | as JFNetworker: a cloud signing service later (SignPath Foundation or Azure Trusted Signing) |
| 3 | No RPM signature, no apt/dnf/Flatpak repository: no updates through the package manager | as JFNetworker (its gaps 12 and 13) |
| 4 | The program's version was a constant "0.7", and Hilfe › Info said "Linux, x86-64" on every system but Windows and the browser | done: `PN_VERSION` is `CARGO_PKG_VERSION` (Hilfe › Info, crash reports, update check); Info names macOS, iOS, Android and ARM64, and its sentence about the systems includes macOS, the browser and Android |
| 5 | The `.deb` names `nobody@localhost` as maintainer | as JFNetworker: `maintainer=` in `PACKAGE` when there is an address for it |
| 6 | cargo-jflib 0.2.2 left the licence texts out of the macOS `.app` (the OFL of the fonts and the MIT licences of the crates ask for them in every copy) | done: cargo-jflib 0.2.3 puts them in, and the smoke test of every package looks for them |

## Trial runs

### Local (2026-12-05)

`cargo jflib package --formats setup,appimage --styles winui,kde` on Windows: 24 minutes (four
release builds of 5 to 8 minutes each), the setup 15.6 MB with two styles, the AppImages 7.8 MB
each; nothing signed, as expected. The setup in the installer's test mode with `inst.uis`:
`JFPainter.exe`, `licenses/`, `uninstall.exe`; `smoke.uis` passed; uninstalled without a rest.
The KDE AppImage in WSL (Ubuntu 24.04) without `DISPLAY` and `WAYLAND_DISPLAY`: `smoke.uis`
passed headless, and the same script with a wrong hash ended with exit code 1.

### On GitHub (2026-12-05, run 47520649090, "Run workflow" on 61b31fb, without secrets)

All five jobs green in 18 minutes: `check` 5 s, Linux 11 min, macOS 11 min, Windows 17 min (four
style builds of under 3 minutes after the first), `publish` 23 s. The files: `JFPainter_Setup.exe`
25.8 MB (four styles), `jfpainter_0.1.0_amd64.deb` 21.7 MB, `jfpainter-0.1.0-1.x86_64.rpm`
18.0 MB, `JFPainter-0.1.0-universal.dmg` 11.5 MB (x86_64 + arm64, ad hoc), the KDE AppImage
7.7 MB, `JFPainter-0.1.0-x86_64.flatpak` 4.3 MB. `smoke.uis` passed on the setup (test mode,
uninstalled without a rest), the `.deb` and the RPM in Fedora 44 with each of the four styles'
programs, the RPM in openSUSE Tumbleweed, the AppImage, the Flatpak in its sandbox and the dmg
natively and under Rosetta. The downloaded files match `SHA256SUMS`, `gh attestation verify`
accepts the setup, and the setup installed here in test mode registers "JFPainter", 0.1.0,
"Jakob Freund" and shows "Version 0.1.0 (Windows, x64)" in Hilfe › Info. The notes have the
CHANGELOG section with the download table.

### On GitHub (2026-12-30, run 52823838242, "Run workflow" on aa386cf, JFLib 0.2.3, without secrets)

All five jobs green in 19 minutes: Linux 12 min, macOS 15 min, Windows 18 min. The files:
`JFPainter_Setup.exe` 26.0 MB, the `.deb` 21.9 MB, the RPM 18.1 MB, the dmg 12.0 MB, the KDE AppImage
7.8 MB, the Flatpak 4.3 MB. The same smoke tests as on 2026-12-05 passed, and GitHub has an
attestation of aa386cf for each of the six files. This run did not look for the licence texts yet.
