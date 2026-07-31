# Work Schedule Tool — AGENTS.md

## Project

Single-page Hebrew shift management app (`index.html`). Vanilla HTML/CSS/JS, no build step — open in a browser directly.

## Key facts

- **Storage**: All data in `localStorage` under key `workSchedule_v1`. No backend, no API except hebcal for Shabbat times.
- **No tooling**: no package.json, no tests, no linter, no formatter, no CI. Nothing to install.
- **External deps**: `html2canvas` (CDN, image export); `hebcal.com` (Shabbat times, fetched live).
- **Language**: UI is Hebrew, RTL (`dir="rtl"`). All labels, comments, and internal strings are in Hebrew.
- **Persistence key**: `workSchedule_v1` (theme stored separately as `workSchedule_theme`).
- **State versioning**: `state.version` (currently `DATA_VERSION = 2`). Adding fields requires bumping `DATA_VERSION` and a migration step in `migrateState()` — never mutate storage shape without migrating.
- **Validation**: employee names require 2–30 chars, must be unique (case-insensitive). Shabbat fetch retries up to `SHABBAT_MAX_RETRIES` (2) with exponential backoff.

## Code structure (single file, ~1092 lines)

| Function | Line | Purpose |
|---|---|---|
| `renderGrid()` | ~549 | Assignment grid — editing view |
| `renderSchedule()` | ~628 | Weekly schedule view — final display |
| `exportImage()` | ~1005 | PNG export via html2canvas |
| `fetchShabbatTimes()` | ~746 | Hebcal API for candle/havdalah times (retries with backoff) |
| `migrateState()` | ~342 | Data migration on load; bump `DATA_VERSION` when shape changes |

## Manager badge

The manager badge is a crown emoji (`👑`). It appears:
- In `renderGrid()` (assignment grid, for reference during editing)
- Was removed from `renderSchedule()` (final shift layout)

If re-adding a badge in the schedule view, render it inside a `<span class="manager-badge">`.

## Common edits

- To change the schedule display (rows, labels, layout): edit `renderSchedule()`.
- To change the assignment grid: edit `renderGrid()`.
- To add/remove shift types: edit `DAY_SHIFTS` object (line 332) and the `<option>` values in `renderGrid()`.


## Tool Restrictions

# Agent Instructions

You have access ONLY to these tools: bash, edit, glob, grep, question, read, skill, task, todowrite, webfetch, write.

Never call a tool named "explore", "general", or "search" - they do not exist.
For code exploration, use `glob` (find files by pattern) and `grep` (search contents) instead of inventing tools.

## Tool Call Format
Always use the platform's native function-calling mechanism to invoke tools. Never write tool calls as visible text using tags like <function=...> or XML - the system will not execute those. If you are unsure how to call a tool, ask instead of guessing a format.