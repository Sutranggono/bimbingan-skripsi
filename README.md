# Dasbor Bimbingan Skripsi

A single-page dashboard for thesis supervision. It shows each student's progress, this week's deadline, and every supervision resource in one place.

**Live:** https://sutranggono.github.io/bimbingan-skripsi/

## Features

- **Overview:** status notices, a countdown to the current stage's deadline, a progress table with progress rings, and a roadmap to the thesis defense.
- **Student pages:** a personal progress ring, notices, the roadmap, and links to the student's folder.
- **Live data:** refreshed every three minutes without a full reload when nothing has changed.
- **Weekly progress chart:** each student page shows the average completion of every week so far.
- **Calendar links:** add this week's deadline or the weekly supervision meeting to Google Calendar in one tap.
- **Sort by attention:** the progress table can list students from the furthest behind.
- **Swipe and shortcuts:** swipe between student pages on phones; on a keyboard, press 1 to 9 for a student, 0 for the overview, and the arrow keys to move between students.
- **Offline:** without a connection the page shows the last data it received, labelled with its time.
- **Installable:** works as a PWA and opens quickly from the home screen.
- **Accessible motion:** animations respect the system's reduced-motion setting.

## How it works

The page is static and hosted on GitHub Pages. Data comes from a Google Apps Script web app that reads a Google Sheet and returns JSON (`?format=json`). If the data cannot be fetched, the page falls back to the Apps Script web app itself.

When opened outside both environments, the dashboard renders built-in sample data with fictional students.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | The whole dashboard: markup, styles and scripts |
| `sw.js` | Service worker: network first, cached copy when offline |
| `manifest.webmanifest` | PWA manifest |
| `icon-192.png`, `icon-512.png`, `apple-touch-icon.png` | App icons |
| `og.png` | Link preview image |

## Deployment

Push to `main`. GitHub Pages serves the repository root.
