# Rightmove — Homepage Redesign (static site)

A single-file static build of the redesigned Rightmove homepage. All images
are inlined in `index.html`, so the whole site is one file.

## Deploy on Vercel (no code changes needed)

### Option A — drag and drop (fastest)
1. Go to https://vercel.com/new
2. Drag this whole folder (`rightmove-vercel`) onto the page, or use
   "Add New… > Project > Deploy" and upload it.
3. Vercel detects a static site automatically. Click Deploy.

### Option B — Vercel CLI
```bash
npm i -g vercel
cd rightmove-vercel
vercel
```
Answer the prompts (defaults are fine). Run `vercel --prod` for the
production URL.

### Option C — from Git
Push this folder to a GitHub/GitLab/Bitbucket repo, then in Vercel:
Import Project > pick the repo. Framework preset: "Other".
Build command: (leave empty). Output directory: `.` (the folder itself).

## Edit in VS Code
Open this folder in VS Code. `index.html` is the whole site (HTML + CSS +
JS in one file). Edit it, save, and re-deploy the folder.

## Notes
- Concept redesign prototype. Property details are clearly labelled
  illustrative examples; the page is not connected to Rightmove's live
  listings or services.
- Light mode only. Responsive: 1440 / 1280 / 768 / 390.
