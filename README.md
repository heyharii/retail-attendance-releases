# RetailOS Attendance — Releases

Public distribution point for **RetailOS Attendance — Releases** desktop installers and the
electron-updater auto-update feed.

This repository contains **binaries only** — no source code. Source lives in a
private repository. Releases are published automatically by CI.

Each release contains:
- the Windows installer (`.exe`)
- `latest.yml` — the electron-updater version manifest
- `*.exe.blockmap` — enables differential (delta) downloads

Installed apps poll this repo and self-update in the background.