# RepLog

A lightweight, offline-first workout tracker for recording exercise results and following your progress over time.

## Features

- **Multiple exercises** — create exercises, rename them, switch between them, and delete them independently.
- **Workout logging** — record the date and number of repetitions for each workout.
- **Edit and delete entries** — keep your workout history accurate.
- **Progress overview** — see your personal best, average repetitions per workout, total repetitions, and number of workouts.
- **Interactive progress chart** — view your progress over time and tap a data point to see its exact date and result.
- **Date-range filters** — view the last 7 days, 30 days, 3 months, year, or all-time history.
- **Period statistics** — see the best result, average, total repetitions, workout count, average workouts per week, and the percentage of days on which you trained.
- **Dark mode** — switch between light and dark themes; your choice is saved on your device.
- **Local data storage** — workout data and preferences are stored locally in your browser.
- **Backup and restore** — export your data to a JSON file and import it later.
- **Future dates blocked** — workout entries can be recorded for today or a past date, but not a future date.
- **Installable PWA** — can be installed on supported devices from the GitHub Pages website.

## Privacy

RepLog does not require an account. Your workout records are stored locally on your device using browser storage. The app does not provide cloud synchronization between devices.

Use **Export backup** regularly if you want to keep a separate copy of your data or move it to another device. Importing a backup can replace the data currently stored in the app, so export a backup before restoring if you want to preserve your current records.

Clearing the browser's site data may erase locally stored workouts and preferences.

## Getting started

1. Open the app using the GitHub Pages link below.
2. Add your first exercise.
3. Record workouts by entering a date and the number of repetitions.
4. Use the chart filters and period summary to review your progress.
5. Export a backup periodically.

## Installation

On a supported mobile browser, open the hosted app and use the browser's **Add to Home Screen** or **Install app** option, if available.

The app must be served over HTTPS (such as GitHub Pages) for service-worker and PWA installation features to work correctly.

## GitHub Pages

**Live app:** `https://YOUR-USERNAME.github.io/YOUR-REPOSITORY/`

Replace the URL above with your GitHub Pages address.

## Updating the app

To publish an update, commit and push the updated app files to the branch and folder configured for GitHub Pages.

Updating the website files normally does not erase users' locally stored workout data. However, avoid changing the app's storage format without a migration, and do not clear site data when troubleshooting. Keep the backup/export feature available.

## Built with

- HTML
- CSS
- JavaScript
- Browser Local Storage
- Chart.js
- Progressive Web App (PWA)
