# SASCAN desktop downloads

This repository holds public SASCAN desktop packages only. It does not contain SASCAN source code.

Latest release: https://github.com/JakeScervino/SASCAN-releases/releases/latest

## Stable download links

These filenames stay the same on every release, so a website can link to them permanently:

- macOS Apple Silicon: https://github.com/JakeScervino/SASCAN-releases/releases/latest/download/SASCAN-macos-arm64.zip
- macOS Intel: https://github.com/JakeScervino/SASCAN-releases/releases/latest/download/SASCAN-macos-x86_64.zip
- Windows 64-bit: https://github.com/JakeScervino/SASCAN-releases/releases/latest/download/SASCAN-windows-amd64.zip
- SHA-256 checksums: https://github.com/JakeScervino/SASCAN-releases/releases/latest/download/SHA256SUMS.txt

Each zip includes the desktop app and the command-line scanner. Python is not required.

## macOS

The macOS app is unsigned and not notarized. After unzipping:

1. Right-click `SASCAN.app`.
2. Choose **Open**.
3. Confirm **Open**.

A normal double-click may be blocked by Gatekeeper the first time.

## Windows

The Windows build is unsigned. SmartScreen may show "Windows protected your PC." If you downloaded the zip from this release page, choose **More info**, then **Run anyway**.

## Optional local AI model

The AI model file is optional and user-supplied. These downloads do not include model weights. SASCAN still runs a rules and offline knowledge-base diagnosis when no GGUF model is installed. If you want the optional local model, add a GGUF yourself after installing the app.
