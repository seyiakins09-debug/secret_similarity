# SECRET SIMILARITY — SEY GAMERZ

## Included
- `index.html` — game interface and browser-based semantic similarity engine
- `server.js` — WebSocket room server; room/player state exists in memory only
- `package.json` — Node dependencies and start command
- `render.yaml` — Render Web Service blueprint

## Deploy
1. Extract this ZIP. Upload the **contents** of this folder to the root of a new GitHub repository. `index.html`, `server.js`, `package.json`, and `render.yaml` must be at repository root.
2. In Render, choose **New + → Blueprint** and connect that GitHub repository. Alternatively choose **New + → Web Service**, select the repo, set Build Command to `npm install`, Start Command to `npm start`, and Health Check Path to `/health`.
3. Deploy. Open the HTTPS URL Render provides.
4. Host opens the URL, enters roster and first-round words, creates a room, then shares the URL and room code with players. Players choose Join as player and enter their exact registered names.

## Game rules implemented
- 20 selectable game-night sets; 10 rounds per set
- Host enters one private word per player for each round
- Clues are evaluated with a browser-loaded MiniLM semantic embedding model; threshold is 95% displayed score
- Below 95%: clue giver tries again; at/above 95%: eligible players can submit one private guess each
- Guesses are hidden from other players until host reveal
- Correct guessers each earn +1; if nobody is correct, clue giver earns +1 and continues the turn
- Scores carry across the 10 rounds of the current game night
- No player accounts or database; room state is held in server memory and cleared when host ends the room, server restarts, or the four-hour room expiry is reached

## Important operating notes
- Use a Render **Web Service**, not Static Site: this app needs its WebSocket room server.
- The semantic model is downloaded from a CDN on the host device the first time a clue is checked. Host needs a stable internet connection; allow the model to finish loading before play. Players do not download the AI model.
- The displayed percentage is a normalized semantic-similarity score, **not** a probability or universal measure of correctness. The 95% game threshold should be play-tested with your word sets and may need calibration.
- Keep the host browser open throughout the game. If the host disconnects or the Render service restarts, the temporary room ends; no recovery or permanent save is provided by design.
- Test first with 3–4 phones and a practice round before a tournament. Do not use a high-stakes live event until that test succeeds.

## Local test
Requires Node.js 18+. Run `npm install`, then `npm start`, then open `http://localhost:10000`. For phones on the same Wi-Fi, use the computer's LAN IP and ensure its firewall allows port 10000. WebSocket access over a deployed HTTPS site is automatic (`wss`).
