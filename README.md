# RECOMP◈TRAINER

Body recomposition tracker with AI coaching, macro tracking, training plans, and smart meal suggestions.

## Quick Deploy to GitHub Pages

```bash
# 1. Create a new repo on GitHub called "rbh_health_app"

# 2. Clone and push this project
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/rbh_health_app.git
git push -u origin main

# 3. Enable GitHub Pages
# Go to repo Settings → Pages → Source: "GitHub Actions"
# The workflow will auto-deploy on every push to main
```

Your app will be live at: `https://YOUR_USERNAME.github.io/rbh_health_app/`

## Add to iPhone Home Screen

1. Open the URL in Safari on your iPhone
2. Tap the Share button (square with arrow)
3. Scroll down and tap "Add to Home Screen"
4. The app will work like a native app with its own icon

## Local Development

```bash
npm install
npm run dev
```

## Features

- **AI Coach** — Chat with Claude about training and nutrition. Logs food and workouts automatically via tool use.
- **Macro Tracker** — Smart suggestions learned from your habits (frequency + recency + time-of-day scoring)
- **Training Plan** — Full 8-week periodized program with exercise illustrations and form cues
- **Editable Logs** — Edit any food or workout entry after logging
- **Multi-user** — Separate profiles for you and your partner
- **PWA** — Works offline for tracking, installable on mobile

## Configuration

Paste your Anthropic API key in the Profile tab. The key is stored locally in your browser only — never sent anywhere except the Anthropic API.

Estimated API cost: ~10-30 DKK/month for personal use with Claude Sonnet.
