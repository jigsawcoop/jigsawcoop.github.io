# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project overview

A single-file, zero-dependency web app (`index.html`) implementing the **Jigsaw cooperative learning technique** for teachers. It runs entirely in the browser — no build step, no server, no npm.

To use: open `index.html` directly in a browser (or serve it with any static server, e.g. `python3 -m http.server`).

## Architecture

Everything lives in one `index.html` file with three sections:

1. **CSS** (`<style>`) — scoped with CSS custom properties (`--bg`, `--surface`, etc.), two screens (`#screen-setup`, `#screen-main`), and a print stylesheet.

2. **HTML** — two screens toggled via `.screen.active`. Setup screen collects students and subtopics; main screen shows phase navigation, timer, legend, and group cards.

3. **JavaScript** (`<script>`) — vanilla JS, no frameworks:
   - `LANGS` object — all UI strings for ES/CA/GA/EU/EN; `t(key, vars)` does template substitution (`{n}`, `{s}` placeholders).
   - `applyLang(code)` — switches language, persists to `localStorage`, re-renders all `data-i18n` elements and dynamic content.
   - `S` — central state object: `students`, `subtopics`, `topic`, `baseGroups`, `expertGroups`, `phase`, `timer`.
   - `formGroups()` — Fisher-Yates shuffle → distributes students into base groups; remainder students become co-experts (★).
   - `renderPhase()` — updates phase stepper, content title/subtitle/banner, next-button label, then calls `renderLegend()` + `renderGroups()`.
   - `renderGroups()` — phases 0 and 2 render base groups; phase 1 renders expert groups. Generates card HTML via template strings.
   - Timer functions (`startTimer`, `tickTimer`, `stopTimer`, `resetTimerDisplay`) — `setInterval`-based countdown with CSS class transitions for warn/danger/done states.

## Key conventions

- **i18n**: All user-visible strings go in `LANGS[langCode]`. Elements use `data-i18n="key"`, `data-i18n-ph="key"` (placeholder), or `data-i18n-title="key"` (title attribute). `applyLang()` resolves them all.
- **Color palette**: `COLORS` array (6 entries max) maps subtopic index → `{ bg, light, text }`. Subtopic count is capped at 6.
- **State resets**: `backToSetup()` fully resets `S` and all form fields; always call `stopTimer()` before phase transitions.
- **Rendering**: Group cards are built with inline styles from `COLORS` — no CSS classes per subtopic. `void grid.offsetWidth` is used to force a CSS animation restart on re-render.
- **No persistence**: Session state is not saved between page loads; `localStorage` is used only for language preference.
