# LUMS Pack — Student Planner and Life Tracker

A desktop-first planner designed for university students to track academic progress, daily reflections, photos, life goals, and wellbeing insights. Built with React, TypeScript, Vite, and Tauri, the app runs locally and stores all user data on the device.

## Overview

LUMS Pack combines campus-specific academic tracking with personal planning and reflection tools. It is designed to support students across a multi-year program by visualizing progress, preserving journal entries, and encouraging mindful planning.

## Key features

- **Academic Journey Dashboard**: Visualizes all 208 weeks of a typical 4-year degree program, tracks current progress automatically based on student batch year, and supports notes/photos per week.
- **Journal**: Create, search, and export daily journal entries in PDF, Word (.docx), TXT, or PNG formats.
- **Photo Diary**: Save one photo per day, annotate images with captions, and browse recent entries.
- **Life Grid**: Visualize life as a calendar of weeks, compare completed weeks to expected remaining years, and view university progress metrics.
- **Wheel of Life**: Rate eight dimensions of wellbeing on an interactive radar chart and save reflective notes.
- **Fear Setting**: Apply a structured Tim Ferriss-style framework for naming fears, defining worst-case scenarios, and planning prevention or repair strategies.
- **Memento Mori**: Answer Stoic-style reflection prompts to clarify priorities and long-term goals.
- **Life Expectancy Estimator**: Estimate remaining years using lifestyle factors, including diet, sleep, exercise, and stress.

## Installation

```bash
npm install
npm run dev
```

To run the desktop app through Tauri:

```bash
npm run tauri dev
```

To build for production:

```bash
npm run build
```

## Tech stack

- React 19
- TypeScript
- Vite
- Tauri v2
- jsPDF, html2canvas, docx

## Data privacy

- All data is stored locally in the browser/Tauri WebView storage.
- The app does not require user accounts or external servers.
- Backup and restore functionality is provided via JSON export/import.

## Project structure

- `src/` — React components and app logic
- `src-tauri/` — Tauri configuration and Rust runtime support
- `package.json` — frontend dependencies and scripts
- `README.md` — project documentation
