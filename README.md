# 1DevTool 2.0 (native) — releases

This repository holds the downloads and update feeds for **1DevTool 2.0**, the native macOS, Windows and Linux app. The source
code is private; nothing here builds the app.

Each release carries:

| File | What it is |
| --- | --- |
| `1DevTool-Native-<version>.dmg` | First install on a Mac |
| `1DevTool-Native-<version>.zip` | The update the app downloads (signed for Sparkle) |
| `1DevTool-Native-<version>-win-x64.zip` | Self-contained Windows x64 build |
| `1DevTool-<version>-linux-amd64.deb` | Install on Ubuntu 24.04 or newer, x64 (the version is written with dashes: `2-0-0-alpha-10`) |
| `1DevTool-<version>-linux.AppImage` | The same Linux app, runs without installing |
| `*.sha256` | SHA-256 checksum for a Windows download |
| `appcast.xml` | Sparkle's feed: every release so far |
| `stoic-feed.json`, `stoic-feed.json.sig` | StoicSoft's signed feed, which the engine reads to decide which version each install may take |

Pro needs a 1DevTool licence key; the same key works in 1DevTool 1.x and 2.0. Keys: https://store.stoicsoft.com
