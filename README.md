# Cobentt Harness downloads

This repository publishes Cobentt Harness installers. It does not contain the application source.

Download the latest version: [GitHub releases](https://github.com/COGERPHEREAILABS/Cobentt_download_Public/releases/latest)

| Computer | Installer |
| --- | --- |
| Linux | `Cobentt-Harness-*-x86_64.AppImage` |
| Debian or Ubuntu | `Cobentt-Harness-*-amd64.deb` |
| Windows | `Cobentt-Harness-*-x64.exe` |
| Mac (Apple Silicon) | `Cobentt-Harness-*-arm64.dmg` |

On Linux, after downloading the AppImage:

```bash
chmod +x Cobentt-Harness-*-x86_64.AppImage
./Cobentt-Harness-*-x86_64.AppImage
```

On Debian or Ubuntu:

```bash
sudo apt install ./Cobentt-Harness-*-amd64.deb
```

The Windows and Mac files install in the usual way. Release notes for each version are in [RELEASE_NOTES.md](RELEASE_NOTES.md). Use of the installers is covered by the [license](LICENSE).

Installers are attached to [GitHub releases](https://github.com/COGERPHEREAILABS/Cobentt_download_Public/releases). They are not stored in the git history. The only files allowed in this repository are this page, the license, the release notes, `.gitignore`, and the checks under `.github/workflows/`.
