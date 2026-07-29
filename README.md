# 積み重ね (Tsumikasane) — Deployment Guide

This folder is a complete, standalone Progressive Web App. No build step, no dependencies — just static files.

## Files in this folder
- `index.html` — the whole app
- `manifest.json` — makes it installable ("Add to Home Screen")
- `sw.js` — service worker, caches the app shell for offline loading
- `icon-192.png`, `icon-512.png` — app icons

## Before you deploy: get an API key (and keep it free)
The app calls the Anthropic API directly from your browser using your own key.
1. Go to https://console.anthropic.com
2. Sign up / log in → complete SMS phone verification → Anthropic drops **$5 in free API credits** into your account automatically (one-time, no card required — but it expires 14 days after you claim it, so don't claim early)
3. Create an API Key → paste it into the app's settings (⚙ icon) after it's live — it's saved only in your browser's local storage, never sent anywhere else
4. The app is set to use **Claude Haiku 4.5**, the cheapest current model ($1 / $5 per million input/output tokens) — plenty for flashcard generation, journal feedback, and lookups. $5 in credit goes a long way at this rate for personal, occasional use.
5. Once the $5 runs out, you'd need to add real payment to keep using the API — there's no permanent free tier. Hosting itself, though, stays free forever regardless.

---

## Easiest option: Netlify Drop (no account needed to start, ~2 minutes)
1. Go to https://app.netlify.com/drop
2. Drag this entire folder onto the page
3. It gives you a live URL immediately (e.g. `random-name-123.netlify.app`)
4. Open that URL on your phone, tap the browser's "Share" → "Add to Home Screen"
5. (Optional) Create a free Netlify account afterward to keep the site permanently and set a custom subdomain name

## Recommended for a portfolio: GitHub Pages (free, and doubles as your project's code repo)
1. Create a new GitHub repository, e.g. `tsumikasane`
2. Upload all files in this folder to the repo root (or `git push` if using the command line)
3. In the repo: Settings → Pages → Source → select `main` branch, `/ (root)` folder → Save
4. GitHub gives you a URL like `https://yourusername.github.io/tsumikasane/`
5. This also means recruiters can see both the live app AND your source code from the same link — good for a first portfolio project

## Also good: Vercel
1. Go to https://vercel.com, sign up with GitHub
2. "Add New Project" → import the same GitHub repo above → Deploy
3. No configuration needed since it's static files

---

## After deploying
1. Open the live URL
2. Tap the ⚙ settings icon, paste your Anthropic API key, save
3. On mobile: use "Add to Home Screen" (Safari: Share button → Add to Home Screen. Chrome/Android: menu → Install app) — it'll open full-screen like a native app
4. Try the offline behavior: turn off wifi/data, reopen — the app shell should still load (though AI features need a connection)

## Note on the API key
Since this is a pure static site with no backend, your API key lives in the browser and calls the API directly. That's fine for **personal use on your own devices**, but:
- Don't share the deployed URL publicly with your key already saved on someone else's device
- If you ever want other people to use it without their own key, you'd need to add a small backend (e.g. a Vercel serverless function) to hold the key server-side — worth mentioning as a "next step" in your portfolio writeup, even if you don't build it yet

## For the mobile-app-store route (later)
Once this is live as a website, wrap it with [Capacitor](https://capacitorjs.com/) to produce an installable iOS/Android app from the same code — no rewrite needed. Only worth doing if you want it in the App Store / Play Store specifically.
