# Code w/ Claude — Interactive Learning Hub

A self-contained, developer-focused learning hub distilling all 20 talks from
Anthropic's first developer conference, **Code w/ Claude** (May 22, 2025), into
10 topic modules — each with a summary, hands-on tutorial, links to the source
videos, and a scored quiz (46 questions total).

## Contents
- `index.html` — the entire app (HTML + CSS + JS in one file, no build step, no external runtime deps)

## Run locally
Just open `index.html` in a browser, or serve it:

```bash
npx serve -s .
```

## Deploy on Railway
This repo is Railway-ready:
- `package.json` runs [`serve`](https://www.npmjs.com/package/serve) bound to `$PORT`
- `railway.json` pins the Nixpacks builder and start command

In Railway: **New Project → Deploy from GitHub repo → select this repo**. It builds and serves automatically.

## Modules
1. The Developer Platform · 2. Claude 4 Models · 3. Claude Code · 4. SDK & Headless ·
5. Prompting · 6. MCP Deep Dive · 7. Tool Use in Practice · 8. Claude in the Cloud ·
9. Vibe Coding in Prod · 10. Customer Spotlights

---
🤖 Generated with [Claude Code](https://claude.com/claude-code)
