# Sparkle Swap

A short match-3 playable ad in a single HTML file (canvas + plain JavaScript, no libraries or images). Play it here: https://ifnotzaid.github.io/sparkle-swap-playable/ (or open `index.html` in a browser).

Size: about 19 KB (6.5 KB gzipped).

## Features

- Goal: collect 15 red gems in 12 moves (or 35 seconds)
- A hint shows a valid move at the start and again if the player is idle for 3.5 seconds
- Swipe or tap two neighbouring gems
- Matches, falling gems, cascades and combo text ("GREAT!", "AMAZING!")
- The board never starts with a match, always has a possible move, and reshuffles if it gets stuck
- End screen with a "Play now" button and replay
- The store button uses `mraid.open()` when running inside an ad network, otherwise `window.open()`
- Works in portrait and landscape and on high-DPI screens

## Testing

- `?seed=7` in the URL gives the same board every time.
- `window.__game` exposes the board logic for testing in the browser console.

Settings like the goal, number of moves, time limit and hint delay are constants at the top of the script, so they are easy to change for A/B tests.
