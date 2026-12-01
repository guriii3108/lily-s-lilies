# Lily’s Lilies

A single-page WebGL sketch of lilies drawn as points and lines. No build step, no dependencies.

## Run locally

Open `lily.html` in a browser.

- Move the mouse to tilt the view
- Press space to pause / unpause

Needs a browser with WebGL.

## Deploy

The page is `lily.html`. `vercel.json` rewrites `/` to that file so the site root works on Vercel.

1. Push to GitHub
2. Framework preset: **Other** (no build command, output directory `.`)
3. Redeploy

Then `https://your-project.vercel.app/` and `/lily.html` both load the sketch.
