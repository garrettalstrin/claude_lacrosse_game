# Lacrosse duel

A fast lacrosse game for iPad, phone or computer.

**Play:** https://garrettalstrin.github.io/claude_lacrosse_game/

- **1 player** against an Easy, Medium or Hard bot
- **2 players** on one iPad, sitting at opposite ends
- **Online** against someone on another device: create a game, then send the link or the 5-character code

## How to play

Drag your stick onto the ball to scoop it up, then flick at the far net to shoot. The ball goes where you flick.
Pull back as a hard shot arrives to catch it. You have 7 seconds to shoot, and you must win by 2.

## How online play works

The two browsers connect to each other with WebRTC. The free [PeerJS](https://peerjs.com) service introduces them,
and may relay the game when a network blocks direct connections. Each device runs its own half of the field, so your
own catches and saves don't wait for the network.

There is no build step: `index.html` is the whole game, and `peerjs.min.js` is PeerJS 1.5.4 (MIT, see `peerjs.LICENSE.txt`).
