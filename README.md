# ✏️ Scribble

A bare-bones multiplayer draw-and-guess game (like skribbl.io) that runs entirely on **GitHub Pages**. There's no server to set up.

## How it works

GitHub Pages can only serve static files, so players connect **directly to each other** using WebRTC through [PeerJS](https://peerjs.com/). The free PeerJS cloud server is only used to introduce players to each other.

- The person who clicks **Create room** is the **host**. Their browser runs the game (turns, timer, scoring).
- Everyone else joins with the 5-letter room code or the invite link.
- **If the host closes their tab, the game ends for everyone.** The host should keep the tab open. It's fine if the tab is in the background.

## Put it on GitHub Pages

1. Create a new **public** repository on GitHub, for example `scribble`.
2. Upload `index.html`. You can drag it into the repo page and use **Add file → Upload files**.
3. Go to **Settings → Pages**. Under *Build and deployment*, choose **Deploy from a branch**, select `main` and `/ (root)`, then click **Save**.
4. After about a minute, the game will be live at `https://<your-username>.github.io/scribble/`.

## Playing

1. Open the site, enter a name, and click **Create room**.
2. Click **Copy invite link** and send it to your friends. They can also type the room code.
3. Pick the number of rounds and the draw time (you can also add custom words), then click **Start game**. You need at least 2 players.
4. Each turn, the drawer picks one of 3 words and draws it. Everyone else types guesses in the chat.

### Scoring
- Guessers earn up to 500 points, and faster guesses earn more (minimum 50).
- The drawer earns 50 points for each player who guesses correctly.
- Up to 2 letters are revealed as hints, at 50% and 25% of the time remaining.
- If a guess is one letter off, the guesser gets a private "close!" message.
- Once you've guessed the word, your chat messages are only shown to the drawer and other players who have guessed it.

## Customizing

Everything is in `index.html`:
- **Words:** edit the `WORDS` list near the top of the `<script>`.
- **Colors and brush sizes:** `COLORS` and `SIZES`.
- **Scoring:** search for `500 * G.timeLeft`.

## Known limits

- A few strict networks (some school or corporate Wi-Fi) block direct peer-to-peer connections. If one player can't connect, they can try a phone hotspot. Fixing this for good would require adding a TURN server to `PEER_OPTS`.
- The free PeerJS cloud server occasionally has downtime. If you can't create a room, wait a bit and try again.
- There's no anti-cheat. The host's browser knows the word. It's meant for playing with friends.
