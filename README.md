# Logbook

Luke's training, swim and food tracker, with AI food logging (photo + "3 eggs and a dash of egg whites").
It's a plain web app with no build step and no server, so it keeps working without any AI subscription.

## Where things live

| What | Where |
|---|---|
| Your logs (workouts, swims, food, ticks) | On your phone only (browser storage). Back up from Settings. |
| Gemini API key | On your phone only. Never in this repo. |
| The app itself | `index.html` (everything: layout, styles and code) |
| Offline support | `sw.js` |
| Home-screen name and icon | `manifest.webmanifest`, `icon-*.png`, `apple-touch-icon.png` |
| Hosting settings (Vercel) | `vercel.json` |

## Finding things in index.html

Search for these names:

- `const W=`: the 5 workouts (exercises, sets, rep ranges, rest)
- `const HOW=`: the "How to" steps for each exercise
- `const DAYPLAN=`: which workout falls on which weekday
- `const W1=`: the date week 1 started
- `function phase(`: the 12-week phases
- `const SWK=`: which cardio falls on which weekday (3 swims + 2 walks)
- `function swimPlan(`: swim and walk sessions
- `function todayCard(`: the "What's on today" section
- `function bodyStats(`: weigh-in trend and the eat-more/eat-less rules
- `const TGT=`: daily calorie target (2,300)
- `const PLAN=`: the 2-week meal plan
- `const TRIPS=`: the shopping lists
- `function foodSys(`: everything the AI is told about you (profile, pantry, meal plan, your past corrections)
- `function pickModels(`: picks the newest Gemini Flash model automatically

## Updating the app

1. Edit `index.html` (yourself, or paste it into any AI and ask for the change).
2. Upload the new file to this GitHub repo (Add file → Upload files), replacing the old one.
3. Vercel redeploys automatically in about 30 seconds. Close and reopen the app to get the new version.

If you change `sw.js`, bump the `CACHE = 'logbook-v3'` number.

## AI costs

Google's free Gemini tier covers personal food logging. If Google changes that, create a paid key in AI Studio and paste it into Settings.
Nothing else needs to change.
