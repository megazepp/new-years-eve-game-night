# New Year's Eve — Family Game Night

Mobile-first interactive demo for the family New Year's Eve game night.

## Preview

The app entry point is [index.html](./index.html).

After enabling GitHub Pages with **Deploy from a branch → main → /(root)**, it will be available at:

https://megazepp.github.io/new-years-eve-game-night/

## What's in this first demo

- Party-style landing page and live leaderboard
- Five individual game detail views with rules and scoring explanations
- Placement entry for the Quiz and Party Game (4 / 3 / 2 / 1 once after the complete game)
- Round winners for Hitster Bingo (3 rounds) and Stadt, Land, Fluss (5 rounds)
- Per-correct-term scoring for Montagsmaler
- Editable team names and a local demo reset
- Responsive mobile navigation
- Six custom SVG illustrations in `assets/` (fireworks hero plus five game visuals)

## Important: prototype status

This is a front-end dummy version. Scores and team names are stored in the current browser's local storage only. It does **not** yet sync between phones, authenticate a host, or write to Firebase. Do not treat demo data as the official event score.

## Next implementation steps

1. Review the visual direction and game details on a phone.
2. Replace the CSS-drawn hero treatment with the final custom image assets.
3. Connect the separate event data branch in the existing Firebase project.
4. Add host permissions, shared live updates, score history and safe correction/undo.
