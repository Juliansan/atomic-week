sl# ⚛ Atomic Week — Julian's Weekly System

A PWA (Progressive Web App) based on **Atomic Habits** principles. Install it on your phone's home screen or use it on desktop — no app store needed.

## Features

- **📅 Daily Schedule** — tap any block to add notes and set alerts
- **✅ Habit Tracker** — daily check-offs with streak tracking
- **⚛ Habits Tab** — Atomic Habits playbook (stacking, 2-min rule, environment, identity)
- **🥗 Meal Planner** — add/edit meals per day with recipes and notes
- **🔔 Alerts** — browser notifications 5 min before each block
- **📱 Installable** — works offline, installs to home screen
- **💾 Persistent** — all data saved in localStorage

## Deploy to GitHub Pages (5 min)

```bash
# 1. Create repo
gh repo create atomic-week --public --clone
cd atomic-week

# 2. Copy files
cp /path/to/atomic-week/* .

# 3. Push
git add .
git commit -m "Initial deploy"
git push

# 4. Enable GitHub Pages
# Go to repo → Settings → Pages → Source: main branch → Save
# Your app will be at: https://YOUR_USERNAME.github.io/atomic-week/
```

## Install on Phone

1. Open the GitHub Pages URL in your phone's browser
2. **iOS**: Tap Share → "Add to Home Screen"
3. **Android**: Tap the install banner or Menu → "Install app"

## Local Development

```bash
# Any local server works
python3 -m http.server 8080
# Open http://localhost:8080
```

## Future Enhancements

- [ ] Weekly review summary with charts
- [ ] Recipe database with nutritional info
- [ ] Exercise progression tracking
- [ ] Export/import data
- [ ] Dark/light theme toggle
- [ ] Calendar sync

## Stack

Pure HTML/CSS/JS — zero dependencies, zero build step. Migrate to Vue 3 when ready.

---

*"You do not rise to the level of your goals. You fall to the level of your systems." — James Clear*
