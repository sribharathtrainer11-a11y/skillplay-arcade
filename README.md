# SkillPlay Arcade 2.0

A free, static browser arcade with ten original mini-game experiences. Built with HTML, CSS and vanilla JavaScript; no framework, build step, API key or paid service is required.

## Included games
1. Lightning Tap — reaction-time challenge
2. Memory Match — six-pair memory game
3. Math Sprint — timed arithmetic quiz
4. Word Scramble — timed word puzzle
5. Pattern Master — sequence recognition
6. Color Rush — color/word interference challenge
7. Number Quest — number-sequence puzzle
8. Focus Finder — odd-symbol observation game
9. Logic Challenge — short logic questions
10. Quick Quiz — general knowledge trivia

## Included platform features
- Responsive homepage and searchable/filterable game library
- Daily rotating featured challenge
- Local personal-best records, recent activity and achievements
- Progress counters and day streak
- Local browser storage only; no sign-up or external tracking

## Run locally
Extract the ZIP and open `index.html`, or run a local server from this folder:

```bash
python -m http.server 8000
```

Then visit `http://localhost:8000`.

## Deploy as static assets
Upload the **contents** of this folder to a static hosting provider. The entry file `index.html`, `styles.css` and `app.js` must remain together at the site root. No build command is needed. If using Cloudflare's direct static upload, choose the static assets upload workflow and upload the complete project folder (or a ZIP if the upload UI supports ZIP extraction).

## Important limitations
- Scores, bests, achievements and activity are stored in the player's browser using `localStorage`.
- There is no global leaderboard, cloud account, cross-device sync, multiplayer, or server-verified score system in this free static MVP. A real global leaderboard requires a backend/database and abuse prevention.
- Daily challenge rotates based on the device date; it is not a server-enforced competition.
- The Google Fonts import is optional; system fonts are used as fallback. For fully offline use, remove the `@import` line in `styles.css`.

## Suggested next phase
Add a privacy-reviewed analytics solution, optional accounts and a database-backed global leaderboard only after validating player retention and choosing a backend. Keep secrets and admin credentials out of frontend JavaScript.
