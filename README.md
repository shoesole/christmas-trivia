# Christmas Trivia

A Christmas trivia party game for a TV or laptop, with phones as answer pads. No accounts, no install.

## Playing

1. Open the site on the laptop that's hooked to the TV. It opens to the join lobby.
2. Players scan the QR code, or go to the same address and type the 4-letter join code, then type their name.
3. Choose a 30-second timer or "Until everyone answers", then tap **Make teams** (3 or 4 per team) or **Play as individuals**, then **Start the game**.
4. Questions run in order: all six 100-point questions, then the 200s, up to the 500s. Players tap A, B, C or D on their phones. The answer is revealed when time runs out or everyone has answered, and the answer screen moves on by itself after 20 seconds (tap **Pause** to hold it, or **Next question** to go now). Points are added when it moves on.
   Speed bonus: the fastest right answers get 20%, 15%, 10% and 5% extra. The number of bonus places is one less than the number of teams or players, up to four. On a team, the first teammate to lock in the team's answer sets its time. You can turn it off in Settings.
5. A leaderboard shows after each round. Then comes a final question worth 1,000 points, and a tiebreaker if the top is tied.

## Question pool

Every spot on the board has five questions, so there are 150 in all, plus five final questions and five tiebreakers. Each new game draws questions this browser hasn't shown yet and shuffles the answer order, so the same group can play five games without a repeat. Run every game from the same browser on the same laptop, because that's where the record of shown questions is kept.

## How the phones connect

The board and the phones talk directly over WebRTC using [PeerJS](https://peerjs.com). PeerJS's free public server only introduces them; game data goes browser to browser. Phones need internet access (Wi-Fi or cellular). Some strict networks (certain guest Wi-Fi or corporate firewalls) block WebRTC; if phones can't join, try cellular.

## Hosting on GitHub Pages

Settings > Pages > Build and deployment > Source: **Deploy from a branch**, branch `main`, folder `/ (root)`. GitHub Pages on a private repo needs a paid GitHub plan; on a free plan, make the repo public first.

## Files

- `index.html`: the whole game
- `vendor/peerjs.min.js`: PeerJS 1.5.5 (MIT)
- `vendor/qrcode.js`: qrcode-generator 1.4.4 (MIT)
