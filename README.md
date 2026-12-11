# JIE Education & Partnerships Dashboard

Single-page dashboard for the Jamaica Institution of Engineers Education & Partnerships portfolio (Foundation to Frontiers · 50th anniversary programme · 2026–2027).

No build step: `index.html` is the whole app (vanilla HTML, CSS and JS).

## Features
- Overview with status donut, workstream progress bars, "needs attention" list, latest wins and the 2027 roadmap
- Action plan as a sortable table, cards, or a drag-and-drop status board; change status from any milestone in one tap (with undo)
- Timeline view: roadmap, dated milestones, and quick date-picking for milestones that need a date
- Partners view grouped by partner, Accomplishments and KPI tracker (table or cards, quick +1 on KPI actuals)
- Search, workstream / status / due filters, CSV export (current view or everything), JSON backup export / import
- Light and dark mode, keyboard shortcuts (`/` search, `1`–`6` views, `N` new, `T` theme, `E` CSV, `?` help)
- Responsive layout with a bottom tab bar on phones; animations respect `prefers-reduced-motion`

## Data
Records are kept in the browser's localStorage under `jie-education-partnerships-2026-27-v1`, the same key and backup JSON format as the original dashboard, so existing edits and backups carry over. UI preferences (theme, layouts, sorting) live under a separate `…:ui` key.

## Deploy
Static site: deploy the folder as-is on Vercel (no framework, no build command).
