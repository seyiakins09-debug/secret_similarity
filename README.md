# SECRET SIMILARITY — SEY GAMERZ

## Deploy on Render
- Create a new **Web Service** from this repository.
- Runtime: Node.
- Build command: `npm install`
- Start command: `npm start`
- Do not deploy as a Static Site; this game uses a WebSocket server.

## Included gameplay
- 20 game-night sets, 10 rounds per set, and 20 preloaded words per round.
- Enter the player roster once; each round assigns a different private word to each player.
- Maximum 20 players.
- Two-minute countdown begins automatically at the start of each player's turn. The host dashboard and all player dashboards display the same host-controlled countdown.
- When time expires, the turn ends, the clue giver loses 1 point, and the host chooses **NEXT PLAYER**.
- A clue score of **90% or higher** opens the private guessing area for the other players.
- Up to 10 clue attempts; failure to reach 90% within 10 attempts costs the clue giver 1 point.
- The host reveals private guesses; the game waits for the host to advance to the next player.
- After a player's turn ends, their private word is cleared from their player screen.
- All players see the complete clue history for the active turn.
- After all players finish a round, the host gets a dedicated **NEXT ROUND** button.
- Temporary in-memory game data; no permanent player accounts or database.

## Notes
The similarity model runs in the browser and requires internet access to load the model from jsDelivr on first use. Render Web Service is required for WebSocket multiplayer.
