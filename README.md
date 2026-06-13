# CareOps Command Centre — Demo

A static, data-driven demo of the CareOps Command Centre dashboard for UK homecare,
supported living and care agencies. Built for in-person provider demos.

- One screen: provider risk, six status tiles (red / amber / green), weekly action plan.
- Tap any tile to drill into that module's detail.
- All data lives in `data/mock.json` — no backend, no login.
- Responsive: laptop, tablet, mobile.

## Files

```
index.html        the dashboard (renders everything from the data file)
data/mock.json    Brightway Homecare demo data — swap this for a real provider later
README.md
```

## Run locally

Browsers block `fetch()` of a local file opened with `file://`, so serve it over HTTP:

```bash
cd careops-command-centre-demo
python3 -m http.server 8000
# then open http://localhost:8000
```

(Any static server works — `npx serve`, VS Code Live Server, etc.)

## Swap in a real provider's data

During the £750 Readiness Check, edit `data/mock.json` only — no code changes needed.

- `provider` — name, week label, overall risk (`red` / `amber` / `green`), trend.
- `modules.<key>` — each tile: `status`, `headline`, `summary`, `counts`, `rows[]`, `footnote`.
  - each row has `status` (`red` / `amber` / `green` / `lost`), `initials`, `name`, `role`, `detail`, `tag`.
  - rows auto-sort red → amber → lost → green in the detail view.
- `actionPlan[]` — the weekly list: `priority`, `status`, `text`, `due`.

Tile counts and the reds/ambers header total are derived from the data automatically.

## Deploy to GitHub Pages (free)

```bash
cd careops-command-centre-demo
git init
git add .
git commit -m "CareOps Command Centre demo"
git branch -M main
git remote add origin https://github.com/liontech-innovations/careops-command-centre-demo.git
git push -u origin main
```

Then on GitHub: **Settings → Pages → Build and deployment → Source: Deploy from a branch → Branch: `main` / `(root)` → Save.**
Your demo will be live at `https://liontech-innovations.github.io/careops-command-centre-demo/` within a minute or two.

## Deploy to Vercel (custom domain)

```bash
npm i -g vercel
cd careops-command-centre-demo
vercel
```

No build step — Vercel serves the static files as-is. Add a custom domain in the Vercel project settings if wanted.

## Notes

- Demo data only. All names are fictional.
- Compliance tile shows whether evidence is present and recent — not a quality judgement and not a CQC outcome.
