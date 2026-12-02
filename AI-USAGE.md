# AI-USAGE.md

## Lab 6
- Generated: an AI assistant (Claude) typed in the lab's code for `demo/` and the
  React components in `app/src/` from the lab statement, scaffolded the Vite app,
  and drafted `RENDERING-NOTES.md`.
- Added by the AI: the "Additions for Labs 6–7" block at the end of `styles.css`
  (`.selected`, `.span-all`, `.text-muted`, table button styles), because my repo
  had `public/style.css` from Lab 3 rather than a Lab 5 `styles.css`.
- Reviewed: ran every demo route, checked the time in the source and on refresh,
  timed `/stream` (TTFB ≈ 1 ms, total ≈ 1.5 s), ran `npm run build` (no TypeScript
  errors), tested Select/Cancel with mouse and with Enter/Space, checked View Source
  shows only `<div id="root"></div>`, and ran Lighthouse Accessibility (100).
- Rejected: storing the booked count in state; it is derived from `booked.length`.
