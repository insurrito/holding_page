# Insurrito sign-up prototype

A static site, so it needs no build step and no settings.

## Deploy to Vercel
1. Go to vercel.com/new and choose to deploy without Git (drag and drop), or run `npx vercel` in this folder.
2. Upload the whole `insurrito-signup` folder.
3. Leave Framework Preset set to "Other" and leave the build and output settings blank.

## Files
- `index.html`: the page and all its styles.
- `app.js`: the journey logic, with React bundled in.
- `burrito.svg`: the mascot.

## Handy links
- `/signup/?demo`: fills in sample answers.
- `/signup/?step=5`: jumps straight to a screen. Use 0 for the welcome screen, 1 to 8 for the bites and 9 for the finish screen. You can combine it with demo: `/signup/?step=9&demo`.

## Notes
- This is a prototype. Answers stay in the browser and aren't saved or sent anywhere.
- The addresses, rewards and celebrity birthday list are placeholders.
- `robots: noindex` keeps it out of search results. Remove that line from `index.html` when you want it found.
