# Flight to Fuel - how to publish (for IT)

A single static page. No build step, no server code. Total size about 9 MB.

## Steps (GitHub Pages)
0. Note: the folder now contains `intro.mp4` (about 1.5 MB) as well as index.html. Upload every file.
1. Create a new repository, e.g. `flight-to-fuel` (see "Public or private" below).
2. Upload everything in this folder to the repo root (index.html, intro.mp4, manifest.webmanifest, icon-*.png, robots.txt, .nojekyll).
3. Repo > Settings > Pages > Source: "Deploy from a branch", branch `main`, folder `/ (root)`. Save.
4. After a minute the game is at `https://<org-or-user>.github.io/flight-to-fuel/`.
5. Open that link on an iPhone in Safari. Tap the game's "CONTROL: TOUCH" button to switch to TILT and allow motion access.

## Must be its own page
Tilt only works when the game is opened directly by its own https link. It does NOT work if the page is embedded (iframe) inside the intranet or Wix. Link to it, do not embed it.

## Public or private
- Free GitHub plan: Pages needs a public repo. Anyone with the link can open it and see the files (team portraits included). It is unlisted (noindex, robots.txt), but not secret.
- Private access (only people signed in to GitHub with repo access) needs GitHub Enterprise Cloud. Finn would need a GitHub login on his phone.
- Optional alternative: a subdomain such as game.hamrenergy.com pointed at the Pages site (DNS CNAME) for a cleaner link.

## Notes
- High scores are saved on each device only.
- Add to Home Screen in Safari gives a full-screen icon.
- Contains a lizard boss that resembles a famous movie monster; keep the link inside the team.

- The Christmas intro plays once per phone. Add `?intro` to the link to force it, or use the REPLAY INTRO button on the home screen. In index.html, `INTRO.on = false` turns it off for the website version.
