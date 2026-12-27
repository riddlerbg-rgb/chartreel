# ChartReel v1.0

A lightweight, single-file web tool for turning CSV, TSV, and spreadsheet tables into clean animated charts (**Bar Chart Race**, **Line Chart Race**, and **Donut / Ring**) directly in your browser.

**Live app:** https://riddlerbg-rgb.github.io/chartreel/

## Privacy & Local Processing

ChartReel runs **100% locally** inside your browser. There is no backend server, no database, no login, no cookies, and no external CDN scripts or tracking. When you paste data or load a file, nothing leaves your computer.

You can also download `index.html` and run it completely offline.

## Features

- **Three chart modes:** Bar Chart Race (adjustable bar thickness), Line Chart Race (collision-free labels on wide layouts), and Donut / Ring chart (automatic "Other" grouping and total readout).
- **Spreadsheet-friendly input:** Supports long format (`period, name, value`) and wide format (`name, 2019, 2020, ...`), with automatic comma (`,`), semicolon (`;`), and `TAB` separator detection.
- **Export options:** Local `.mp4` / `.webm` video export via the browser's `MediaRecorder` API, full-resolution `.png` snapshots, and versioned `.json` project files (`schemaVersion: 1`).
- **Format presets:** `16:9` (landscape), `1:1` (square), and `9:16` (vertical with an optional on-screen safe-zone overlay excluded from exports).
- **Styling & pacing:** Dark/light themes, custom background colors and subtle gradients, automatic text contrast, Sans/Mono/Serif system fonts, speed/duration controls, fixed decimal formatting, and custom value prefixes/suffixes.
- **Bilingual UI:** Switch instantly between English (`EN`) and Serbian (`SR`).

## Supported Formats

- **Input:** `.csv`, `.tsv`, `.txt`, direct copy-paste from Excel / Google Sheets, and `.json` project files (`schemaVersion: 1`).
- **Output:** `.mp4` or `.webm` video (browser-dependent), `.png` image, and `.json` project save file.

## Note on Video Export

Video recording uses the browser's built-in `MediaRecorder` and `canvas.captureStream` APIs rather than a bundled encoder. Available formats (`.mp4` vs `.webm`) depend on your browser; modern Chromium-based browsers (Chrome, Edge) are recommended. Keep the tab open and visible during export.

## Background

Built as a first coding project to solve a simple practical need: creating clean animated charts for reports, slides, and short clips without heavy editing software or uploading raw tables to third-party services.

## Status & Independence
This is an independent, free prototype (v1.0) running locally in the browser. It is not affiliated with `chartreel.com` or other projects using a similar name.

## Usage & Rights
© 2026 Milan Vujaklija. Free to use locally as-is. Copying, redistribution, or commercial resale of this source code is not permitted without permission.
