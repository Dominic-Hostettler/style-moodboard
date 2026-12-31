# Style Moodboard

One HTML file, 52 UI styles, identical demo content — flip through them with a sticky bottom menu and copy a ready-to-use style prompt for AI coding sessions.

**Live: https://dominic-hostettler.github.io/style-moodboard/**

## What it is

A single-file style explorer built from the style database of the [ui-ux-pro-max](https://github.com/Dominic-Hostettler/ui-ux-pro-max-skill) skill (51 active styles) plus one extra variant (`dark-neutral`). Every style reskins the same demo page: nav, hero, stats, feature cards, pricing, buttons, chips, alerts, a full form, typography and a data table — so styles are directly comparable.

Deep-linkable per style, e.g. `/#neubrutalism`, `/#glassmorphism`, `/#dark-neutral`.

## Usage

- Open the live URL or just double-click `index.html` locally — no build, no server, no dependencies (only Google Fonts via CDN).
- Navigate: click chips in the bottom dock, use the arrows, or the ← → keyboard keys.
- Scroll sideways over the chip row with the mouse wheel.
- **Copy style prompt** copies a complete style specification for the selected style: design tokens as CSS variables, usage rules, and the style-specific CSS effects. Paste it into any AI session (or hand it to a developer) as the visual spec for a web app.
- **View prompt** toggles a preview of the prompt inside the dock; it updates live when you switch styles.

## Files

| File | Purpose |
|---|---|
| `index.html` | Everything: markup, base CSS, all 52 theme definitions, engine |
| `dark-neutral.css` | Standalone token file for the Dark Neutral style (handoff example) |

## Adding or tweaking a style

Each style is one `T({...})` entry in the `THEMES` array in `index.html` — colors, radii, shadows, fonts, transition speed, plus an optional `css` string for signature effects (scanlines, grain, glow, hard shadows…). `T()` merges over light-theme defaults, so you only specify what differs. The copyable prompt is generated automatically from the same data.
