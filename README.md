# ✅ Vault Tasks v1.1.9

[![Licence](https://img.shields.io/badge/licence-AGPL--3.0-blue.svg)](LICENSE)

**Private Task Management. Zero-Knowledge Security.**

Vault Tasks is a high-performance task management application designed for the privacy-conscious. It features task lists, deadlines, and smart analytics, with item payloads secured with AES-256-GCM encryption entirely within your browser.

### 🌐 Live Demo
Visit: **[nrupala.github.io/vault-tasks](https://nrupala.github.io/vault-tasks/)**

## ✨ Key Features
- **Actionable Tasks**: Tasks with priority levels and flexible deadlines.
- **Unified Calendar**: A birds-eye view of your encrypted schedule.
- **Privacy Analytics**: Heatmaps and productivity trends processed locally.
- **Multi-Format Import**: Import tasks from **JSON**, **Text**, or **iCalendar (.ics)** files.

## 🛡️ The Trust Manifest: Why Vault Tasks?

In an era of "Privacy Theater," Vault Tasks is built on **Absolute Privacy by Architecture**. We don't ask for your trust; we make it mathematically irrelevant.

### 💎 Our USP: Unbreakable Sovereignty
1. **Zero-Knowledge by Default**: We never see your password, your keys, or your data. Encryption happens on *your* CPU, before storage.
2. **The Encrypted Blob**: Item payloads are stored as **AES-256-GCM encrypted blobs**. There is no cloud sync: your data leaves the device only when you export, share or copy it.
3. **No Account, No Tracking**: No sign-ups, no cookies, no analytics. Your identity is your Master Password.
4. **Local Mastery**: Your database is on your device. You own the hardware, the database, and the keys.

---

## 🛠️ Tech Stack
- **Core**: React 19, TypeScript, Vite
- **Storage**: SQLite + SQLCipher (family standard, migration in progress)
- **Encryption**: Web Crypto API (AES-GCM)
- **Mobile**: Capacitor (iOS/Android READY)

**Storage standard (decided 2026-10-18):** This app is migrating from IndexedDB (Dexie.js) to SQLite with SQLCipher — the whole database file encrypted with AES-256, keys derived from your master password and never leaving your device. Until the migration lands, the app runs on Dexie/IndexedDB with item payloads AES-256-GCM encrypted before they reach the storage layer. Vault name, item type, timestamps, priority, flag, colour and tags, and the settings row, are stored in plaintext (see the correspondence section below). Zero-knowledge throughout: we never hold your keys or your data.

---
Part of the [Vault Tracker Ecosystem](https://github.com/nrupala/vault-tracker).
Copyright © 2026 Nrupal Akolkar.

## Correspondence notes (Gate 49)

- **Plaintext metadata at rest**: vault name, item type, timestamps, priority, flag, colour and tags, plus the whole settings row, are stored unencrypted in IndexedDB; only item payloads (and their history payloads) are encrypted.
- **Exports are plaintext**: export, clipboard copy and Web Share hand out decrypted plaintext by design; keep exported files somewhere you control.
- **Android INTERNET permission**: declared for the WebView / Capacitor shell and the Google Fonts load in `index.html`; the app makes no data-bearing network calls.
- **Service-worker `/api/` rule**: `vite.config.ts` configures NetworkFirst caching for `/api/` URLs the app never calls; it is vestigial surface, flagged for removal in a build pass.
- **Electron preload bridge**: `electron/preload.cjs` exposes only `vaultDesktop` = { platform, version }; there are no IPC channels.
- **Settings dead surface**: the retention purge (`runRetentionPurge`) is never called from any component, its auto-archive branch is a console.log placeholder, and item history is capped at 5 versions in code regardless of the history-limit setting. These are known build-lane items, named here so the docs do not present them as live behaviour.

## 🛠️ Development

```bash
npm install      # install dependencies
npm run dev      # start the dev server
npm run build    # typecheck + production build (tsc -b && vite build)
npm test         # run tests (vitest run)
npm run lint     # lint the codebase (eslint .)
```

Build, test, and lint commands are verified against `package.json` scripts.
See [CONTRIBUTING.md](CONTRIBUTING.md) for the PR-flow discipline.
