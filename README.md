# SECRET SIMILARITY — SEY GAMERZ

## Game package

- `index.html` — host/player interfaces, semantic similarity checker, preloaded word banks, public reveal, leaderboard.
- `server.js` — temporary WebSocket room server.
- `package.json` — Node.js dependencies.
- `render.yaml` — Render Web Service configuration.
- `.gitignore` — common local files to exclude.

## Official game structure

- 20 selectable sets (each set is a separate game night).
- 10 rounds in every set.
- Each set contains a separate preloaded word bank for each round.
- Each round's bank contains 20 different secret words (4,000 preloaded words across all 20 sets).
- Host enters player names once when creating the room; maximum 20 players.
- The same registered players continue through all 10 rounds.
- When the host starts a round, the system randomly assigns one unique word from that round's bank to each registered player. No manual word entry or re-entry is needed.
- All registered players must be connected before the host can start a round.
- Players keep their assigned words private.

## Turn and scoring rules

1. Each player turn has an automatic 2-minute timer. The active clue giver has a maximum of 10 clues to reach the 90% semantic similarity threshold.
2. If the 2-minute timer expires, the turn ends and the player loses 1 point. The host manually clicks **Next player**. If the clue giver does not reach 90% within 10 clues, they also lose 1 point.
3. Once a clue reaches 90%, every eligible player may submit one private guess. The 2-minute timer continues running during the guessing phase.
4. The host clicks **Reveal guessed words**. All connected players see the secret word, all submitted guesses, correct/incorrect status, winner(s) or **NO WINNER**, and the updated leaderboard.
5. Every correct guesser earns +1 point. If nobody guesses correctly, the clue giver earns +1 point and may continue their turn if they have clues remaining.
6. After the reveal, the game waits for the host to click **Next player**. It does not move automatically.
7. Scores carry across all 10 rounds of the selected set.
8. Ending the session clears temporary game data.

## Deploy with GitHub and Render

1. Extract this ZIP.
2. Replace the files in the GitHub repository connected to your existing Render Web Service. Keep the files at the repository root.
3. Commit and push the changes.
4. Render should redeploy automatically. If not, use **Manual Deploy → Deploy latest commit**.
5. Reload the website and create a fresh room.

Use a Render **Web Service**, not Static Site:
- Build command: `npm install`
- Start command: `npm start`
- Health check path: `/health`
- Node.js 18 or later

## Important notes

- This package does not deploy to your Render account automatically.
- The AI model loads in the host's browser from a CDN; the host needs internet access.
- The displayed similarity score is a normalized model score, not a probability.
- Room and player data are held in temporary server memory. A server restart or host disconnect ends the active room.
- Test with several phones after redeployment before a live event.


Similarity scoring update: clue scores use a recalibrated semantic-relatedness scale. Exact matches score 100; related clues are evaluated by the embedding model on a more practical scale so the 90% acceptance threshold is attainable for strongly related clues. Scores are game ratings, not probabilities. The browser embedding model is not a full human knowledge graph, so obscure or highly context-dependent relationships may still need host judgment.
