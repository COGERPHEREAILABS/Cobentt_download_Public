# Release notes

## 0.1.20

Desktop installers for Cobentt Harness 0.1.20 (Linux and Windows).

- Linux: AppImage (`Cobentt-Harness-0.1.20-x86_64.AppImage`), Debian package (`Cobentt-Harness-0.1.20-amd64.deb`), and `latest-linux.yml`
- Windows: 64-bit installer (`Cobentt-Harness-0.1.20-x64.exe`), `Cobentt-Harness-0.1.20-x64.exe.blockmap`, and `latest.yml`
- Checksums: `SHA256SUMS.txt`

Updates in this release:
- Version bump from `0.1.19` so the in-app updater offers this build cleanly
- Fixed Google Workspace connector sign-in by baking in the default Desktop OAuth client (with a hidden custom OAuth client fallback)
- Added `latest-linux.yml`, `latest.yml`, and `.blockmap` support to the release asset guard so the in-app Update button works
- Windows installer built unsigned (Windows SmartScreen will warn on first launch)

Source code is not part of this release.

## 0.1.19

Linux desktop installers for Cobentt Harness 0.1.19.

- Linux: AppImage (`Cobentt-Harness-0.1.19-x86_64.AppImage`) and Debian package (`Cobentt-Harness-0.1.19-amd64.deb`)
- Checksums: `SHA256SUMS.txt`

Updates in this release:
- Updated Cobentt Connect relay endpoint to `relay.cogerphere.com`
- Removed remaining upstream `pingdotgg`/T3 references across runtime config, server model manifest URL, workflows, and docs
- Sidebar thread ordering updates and brand cleanup

Windows and macOS installers for 0.1.19 are pending code-signing credentials.

Source code is not part of this release.

## 0.1.18

Desktop installers for Cobentt Harness 0.1.18.

- Linux: AppImage and Debian package
- Windows: 64-bit installer
- macOS: Apple Silicon disk image

This build restores sign-in. The Mac, Windows, and Linux installers include the Clerk publishable key.

Source code is not part of this release.

## 0.1.17

Desktop installers for Cobentt Harness 0.1.17.

- Linux: AppImage and Debian package
- Windows: 64-bit installer
- macOS: Apple Silicon disk image

This build adds connectors, local models, Clerk first-run, and a refreshed Cobentt UI.

Source code is not part of this release.

## 0.1.16

- UI improvements.
- Performance improvements.

## 0.1.15

Desktop installers for the current Cobentt Harness build.

- Linux: AppImage and Debian package
- Windows: 64-bit installer
- macOS: Apple Silicon disk image

Source code is not part of this release.
