# Christmas Trivia

A Christmas trivia party game for a TV or laptop, with phones as answer pads. No accounts, no install.

## Playing

1. Open the site on the laptop that's hooked to the TV. That screen is the game board.
2. Tap **Join on phones**. Players scan the QR code, or go to the same address and type the 4-letter join code.
3. Each player types their name. On the board, choose a timer or "Until everyone answers", then tap **Make teams** (3 or 4 per team) or **Play as individuals**. Players wait at the door until you do.
4. Teams take turns picking a category and point value. Phones show A to D; the board counts answers and marks scores when you reveal.

The board can also be played without phones: tap the teams that got it right.

## How the phones connect

The board and the phones talk directly over WebRTC using [PeerJS](https://peerjs.com). PeerJS's free public server only introduces them; game data goes browser to browser. Phones need internet access (Wi-Fi or cellular). Some strict networks (certain guest Wi-Fi or corporate firewalls) block WebRTC; if phones can't join, try cellular.

## Hosting on GitHub Pages

Settings > Pages > Build and deployment > Source: **Deploy from a branch**, branch `main`, folder `/ (root)`. GitHub Pages on a private repo needs a paid GitHub plan; on a free plan, make the repo public first.

## Files

- `index.html`: the whole game
- `vendor/peerjs.min.js`: PeerJS 1.5.5 (MIT)
- `vendor/qrcode.js`: qrcode-generator 1.4.4 (MIT)
