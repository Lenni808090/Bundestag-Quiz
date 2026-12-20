# Bundestag Parties Quiz

React-based game: match politicians to their parties. Game logic chooses entries and candidate parties, checks the answer, tracks scores and supports a knockout leaderboard.

## Start and play

```sh
npm ci
npm run dev
```

Open the URL Vite prints. Identify the displayed politician and drag/select the corresponding party according to the UI. Correct answers increase score and streak; an incorrect answer resets the streak. Try the knockout mode and submit a test name to the leaderboard. Never submit personally identifying information as a test.

## How a round works

[src/lib/gameLogic.js](src/lib/gameLogic.js) implements independent game functions. For example:
```js
import { updateScore, getAccuracy, isCorrectDrop } from './src/lib/gameLogic.js'
const entry = { partyId: 'demo' }
const correct = isCorrectDrop(entry, 'demo')
const score = updateScore({ correct: 0, total: 0, streak: 0 }, correct)
console.log(score, getAccuracy(score))
```
Expected: {correct: 1, total: 1, streak: 1}, 100.

The picker avoids previously used IDs until the pool runs out, favors historical entries via an adjustable probability and caps per-party sampling weights. Six party targets are requested by default, using nearby parliamentary eras when enough candidates exist.

The leaderboard ranks up to 20 entries and normalizes player names to a maximum of 14 characters. Local storage utilities live in src/lib/leaderboard.js; the shared leaderboard handler is netlify/functions/leaderboard.js and uses Netlify Blobs. A plain Vite server does not host Netlify functions.

## Development

```sh
npm test
npm run lint
npm run build
```

Tests cover game logic and leaderboard helpers. The npm run data:build script rebuilds politician data from its configured inputs; inspect scripts/build-politician-data.mjs before running it. The deployment build includes scripts/prepare-sites-build.mjs. Do not trigger deployment simply to test game logic. This guide describes the checked-out source and does not verify production leaderboard availability.
