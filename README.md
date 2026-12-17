# ZenFit

ZenFit is a fitness app with workout plans, a diet tracker and day-by-day programs. It is one installable web app (PWA). It works offline, supports English and Hindi, and keeps all data on the device in localStorage.

## Features
- **Onboarding**: name, goal, body stats and activity level set a personal calorie target (Mifflin-St Jeor).
- **Daily tracking**: steps (with quick-add buttons), water, sleep, weight and calories. Counters **reset automatically each day** and the previous day goes into history.
- **Diet**: Indian food database plus your own custom foods, macro rings, and tap × to remove an item.
- **Workouts**: exercises by muscle group with a rep counter and timer, plus a **HIIT timer** with work/rest/rounds and beeps.
- **Programs**: built-in transformation plans, custom plans, and a day-by-day checklist.
- **Progress**: weight trend, **last 7 days chart** (steps, water, calories, sleep), body measurements, and permanent achievements.
- **Reminders**: water, workout and sleep-log notifications.
- **Profile**: edit profile, daily goals, export and import a JSON backup, reset.
- **PWA**: install to the home screen, offline service worker, app shortcuts (Water, Food, Workout).
- Dark and light theme, English and Hindi.

## Run locally
A service worker needs http(s), so serve the folder instead of opening the file directly:

```bash
python3 -m http.server 8080
# open http://localhost:8080
```

## Deploy
The app is fully static. Upload the folder to any static host: GitHub Pages, Vercel, Netlify or Cloudflare Pages.
GitHub Pages: Settings → Pages → Deploy from branch → `main` / root.

## Files
- `index.html`: the whole app (HTML, CSS and JS)
- `manifest.json`: PWA manifest
- `sw.js`: service worker (offline cache and notification clicks)
- `icons/`: app icons
