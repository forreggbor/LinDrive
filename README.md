# LinDrive

A free, open-source, GUI Google Drive client for Linux — desktop-environment
agnostic, with real-time local sync and a system tray icon.

## Why

Linux has no first-party Google Drive desktop client. Existing options are
either CLI-only and cumbersome, or paid and expensive. LinDrive aims to be
functionally comparable to Google's own Windows/Mac "Drive for desktop" app,
while being:

- **Easy to use** — GUI-first, not CLI-first
- **Efficient** — low resource footprint, real local file-change reactivity
- **Desktop-environment agnostic** — not tied to GNOME, KDE, XFCE, or any
  specific window manager

## Planned features

- Unlimited Google account management, authenticated via the browser (OAuth
  2.0 + PKCE) — no embedded webview
- Per-folder sync direction: upload-only, download-only, or two-way
- Real-time local change detection, with automatic conflict handling for
  two-way synced folders
- System tray icon for status and quick actions
- Native `.deb` and Flatpak packages

## Status

Early development. Not yet usable — no releases exist yet.

## License

[GPLv3](LICENSE) — LinDrive is not a commercial product, and no
monetization is planned.
