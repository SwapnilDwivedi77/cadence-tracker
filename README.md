# Cadence — daily task tracker

A single-file, zero-dependency task tracker. Tasks with independent subtasks,
optional start/end dates, live task **age**, monthly grouping with end-of-month
**rollover**, and per-task notes — all in one viewport, no page scroll. Data is
saved locally in your browser (`localStorage`); Export/Import gives you a JSON backup.

**Tech:** plain HTML + CSS + vanilla JS. No build step, no framework.

## Run locally

Just open the file — double-click `index.html`, or:

```bash
open index.html            # macOS
```

(Or serve it: `python3 -m http.server` then visit `http://localhost:8000`.)

## Deploy to GitHub Pages

1. Create a repo and push this folder's contents so `index.html` is at the repo root:
   ```bash
   cd day-tracker
   git init
   git add .
   git commit -m "Cadence task tracker"
   git branch -M main
   git remote add origin git@github.com:<you>/<repo>.git
   git push -u origin main
   ```
2. On GitHub: **Settings → Pages → Build and deployment → Source: Deploy from a branch**,
   pick **`main`** / **`/ (root)`**, Save.
3. Your app goes live at `https://<you>.github.io/<repo>/` within a minute or two.

> Data lives in the browser it's opened in — it does not sync across devices/browsers.
> Use **⋯ → Export backup** to move it, **Import** to restore.

## Keyboard

- **Enter** in the add box → new task; in the subtask box → new subtask.
- Click the status dot to cycle **To-do → Doing → Done**.
- **Esc** deselects the open task.
