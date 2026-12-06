# Pomodoro Desk

A calm, browser-only focus timer PWA built with Next.js 15, React 19, and TypeScript — zero third-party UI or state dependencies.

![Pomodoro Desk Screenshot](docs/screenshot-placeholder.png)
<!-- Replace with a screenshot or GIF of the timer ring and stats view -->

## Features
- Customizable focus / short break / long break intervals (25 / 5 / 15 defaults)
- Keyboard-first controls (`Space` to start/pause, `Skip` to advance)
- Optional completion chime and desktop notifications
- Local session history, daily focus-block goal tracking (default 8), and JSON export
- Installable web app via PWA manifest (`app/manifest.ts`)

## Tech Stack
- **Framework:** Next.js 15 (App Router), React 19, TypeScript
- **Styling & Storage:** Custom CSS, browser Web Audio / Notifications / LocalStorage APIs

## Run Locally
```bash
npm install
npm run dev
```
Open `http://localhost:3000`.

## What I Built & Learned
- Built accurate drift-resistant timer ticking (`lib/ticker.ts`), state transitions (`lib/flow.ts`), and unit-tested time formatting (`lib/time.test.ts`) without external UI/state libraries.
- Designed a client-only architecture that persists user settings and session stats locally with clean export support.
