# Habits

A minimal habit tracker I built for my iPhone, so I wouldn't need a paid app. It runs as a home screen web app: no App Store, no account and no server.

**Live:** https://asteriskdotexe.github.io/habits/ (open it in Safari on an iPhone, then Share → Add to Home Screen)

## Features

- **Build:** habits to do every day, like reading. One tap marks today as done, and each habit shows its streak and progress for the month.
- **Improve:** habits to do better, like less screen time. Every tap adds one for the day, and the minus button takes one away.
- **Habit details:** current and best streak, completion rate, totals, and a calendar to change past days.
- **Stats:** an 18-week activity grid for each habit type, one column per week.
- **Works offline:** a service worker keeps a copy of the app on the phone.
- **Private:** all data stays in the phone's local storage. Export and Import save and restore a JSON backup.

## Tech

A single `index.html` with plain HTML, CSS and JavaScript (no framework and no build step), a web app manifest for the home screen icon, and a service worker (`sw.js`) for offline use. Hosted for free on GitHub Pages.

## Updating

Change the files, bump `CACHE` in `sw.js` (for example `habits-v5`), and push. The service worker checks the network first, so the new version shows up the next time the app opens.
