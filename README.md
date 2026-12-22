# Clearmark

A calm, fast Markdown reader and editor for the desktop.

**[⬇ Download the latest release](https://github.com/daudakhtarnaveed98/clearmark-releases/releases/latest)**

- Read Markdown with clean typography, syntax-highlighted code, LaTeX math and Mermaid diagrams
- Edit in Live, Reader, Split or Source view; save straight back to the file on disk
- Works with Obsidian vaults: `[[links]]`, embedded notes, images and PDFs, callouts, properties, linked mentions, and canvas boards (view only)
- Light, Sepia, Dark, Graphite and Black themes; Sans or Serif text; adjustable size and width
- Export to PDF, HTML or Markdown, or print
- Private by default: images from other servers can be blocked, and documents never leave your computer

This repository holds only the installers. Clearmark updates itself from here.

---

## Downloads

Clearmark is currently available for **64-bit Linux (x86_64)**. Windows and macOS builds will be added here when they're ready.

| File | For | Updates itself |
| --- | --- | --- |
| `Clearmark_<version>_amd64.AppImage` | Any distribution; runs without installing | Yes |
| `Clearmark_<version>_amd64.deb` | Ubuntu, Debian, Linux Mint, Pop!_OS | Yes (asks for your password) |
| `Clearmark-<version>-1.x86_64.rpm` | Fedora, RHEL, openSUSE | Yes (asks for your password) |

**Requirements:** glibc 2.34 or newer and WebKitGTK 4.1. That covers Ubuntu 22.04 or newer (and Linux Mint 21, Pop!_OS 22.04), Debian 12 or newer, Fedora 37 or newer (the first with WebKitGTK 4.1), and most other distributions from 2022 on. The `.deb` and `.rpm` packages install WebKitGTK for you. To see your glibc version, run `ldd --version`.

## Install

### AppImage

```bash
chmod +x Clearmark_*_amd64.AppImage
./Clearmark_*_amd64.AppImage
```

AppImages need FUSE 2. If it doesn't start, install it: `sudo apt install libfuse2t64` on Ubuntu and Debian, or `sudo dnf install fuse-libs` on Fedora. You can also run it without FUSE: `./Clearmark_*_amd64.AppImage --appimage-extract-and-run`.

Keep the AppImage in a folder you own, such as `~/Applications`, so Clearmark can replace it when it updates. After the first launch, Clearmark appears in your system's **Open With** menu for Markdown and text files.

### Debian / Ubuntu (.deb)

```bash
sudo apt install ./Clearmark_*_amd64.deb
```

### Fedora / RHEL / openSUSE (.rpm)

```bash
sudo dnf install ./Clearmark-*-1.x86_64.rpm      # Fedora / RHEL
sudo zypper install ./Clearmark-*-1.x86_64.rpm   # openSUSE
```

Clearmark then appears in your applications menu and in the **Open With** menu for `.md`, `.markdown`, `.mdx` and `.txt` files. To make it the default app for these files, open **Settings (gear) → Default App**.

## Updates

Clearmark checks this repository for a new version a few seconds after it starts. When one is available, a bar appears at the top of the window. Choose **Update & restart** to download and install it. If you have unsaved changes, Clearmark asks you to save them first.

- **Turn off automatic checks:** **Settings → Privacy → Check for updates automatically**.
- **Check now:** **Settings → Privacy → Check for updates**. Your installed version is shown there too.
- **Privacy:** the check downloads [`latest.json`](https://github.com/daudakhtarnaveed98/clearmark-releases/releases/latest/download/latest.json) from GitHub. Nothing about you or your documents is sent, beyond what any download request includes, such as your IP address.
- **Security:** every update is checked against a signing key built into Clearmark before it's installed. A file that has been tampered with, or that wasn't signed with that key, is refused.

Clearmark 1.0.0 is the first version that updates itself. If you have an earlier build, install the latest release by hand once.

## Verify a download (optional)

Each installer has a matching `.sig` file: a [minisign](https://jedisct1.github.io/minisign/) signature, base64-encoded. To check a file yourself, install `minisign` and run:

```bash
FILE=Clearmark_1.0.3_amd64.deb   # the file you downloaded
base64 -d "$FILE.sig" > "$FILE.minisig"
minisign -Vm "$FILE" -x "$FILE.minisig" \
  -P RWQL2Ji3auyWe68IHN03tvDljgb29FoRlTF4lvG29rWRPGwEwfu9ZmXR
```

`Signature and comment signature verified` means the file is exactly what was published. The public key's ID is `7B96EC6AB798D80B`.

## Uninstall

```bash
sudo apt remove clearmark    # .deb
sudo dnf remove clearmark    # .rpm (Fedora / RHEL)
sudo zypper remove clearmark # .rpm (openSUSE)
```

For the AppImage, delete the file.

Your settings and any documents kept only inside Clearmark (not saved as files) stay in `~/.local/share/app.clearmark.reader`. Delete that folder to remove them too. **This can't be undone.**

## What's in each release

| File | Purpose |
| --- | --- |
| `.AppImage`, `.deb`, `.rpm` | Installers |
| `.sig` | Signature for the installer of the same name |
| `latest.json` | Tells the app which version is newest and where to download it |

## Problems or ideas?

Open an issue in the [Issues](https://github.com/daudakhtarnaveed98/clearmark-releases/issues) tab. Include your Clearmark version (**Settings → Privacy**), your Linux distribution, and which file you installed.

## License

Clearmark is proprietary software: free to download and use, but not open source. Copyright (c) 2026 the Clearmark authors. All rights reserved. Copying, modifying, redistributing and reverse engineering are not permitted.

Clearmark is an independent app. It is not affiliated with, endorsed by, or sponsored by Obsidian. "Obsidian" is a trademark of its owner and is used here only to describe file compatibility.

Clearmark includes open-source components under their own licenses. Their notices are installed with the app, in `THIRD_PARTY_NOTICES.md`.
