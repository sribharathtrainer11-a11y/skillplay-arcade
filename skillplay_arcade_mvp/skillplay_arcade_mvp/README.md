# SkillPlay Arcade — MVP

A zero-dependency static HTML/CSS/JavaScript arcade starter.

## Included
- Responsive arcade homepage
- Lightning Tap reflex game
- Memory Match game
- Math Sprint game
- Local best-score storage via `localStorage`
- No backend, paid API, login, analytics or advertising code

## Run locally
1. Extract the ZIP.
2. Open `index.html` in a modern browser.
3. For a local web server, run `python -m http.server 8000` in this folder and open `http://localhost:8000`.

## Deploy to Cloudflare Pages
1. Create a GitHub repository and upload the contents of this folder.
2. In Cloudflare Dashboard, create a Pages project and connect the repository.
3. For this plain static site, use no framework preset and no build command.
4. Set the output directory to `/` (or the repository root, as the dashboard expects).
5. Deploy and test the generated `pages.dev` URL on mobile and desktop.

## Before public monetization
- Replace the proposed brand after checking trademarks and domain availability.
- Add real contact, privacy, terms and cookie disclosures appropriate to the markets served.
- Test accessibility, performance, mobile controls and browser compatibility.
- Add analytics only with appropriate privacy notices/consent.
- Apply for advertising only after publishing substantial original content and reviewing current program policies.
- Never click your own ads, buy fake traffic or encourage ad clicks.

## Project structure
```
index.html
styles.css
games/
  reflex.html
  memory.html
  math.html
```

This is a prototype, not a production-ready commercial platform. It has no accounts, leaderboards, multiplayer, server-side score validation or payment system.
