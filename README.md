# Bitcoin Pulse Board 2

The board now lives behind a request-and-approve access gate (Cloudflare Worker `pulse-gate`):
https://pulse-gate.rydawg2026.workers.dev/board-2/

This GitHub Pages URL only forwards visitors there. Visitors must be approved by the owner, per device and per board.

The last directly-served version of the board is tagged `pre-access-gate` (revert with `git revert` of the gate commit).
`indicators.js`, `news.js`, `badges.js` and `callers.js` stay here because `engine/build.py` bundles them into the pulse2-engine Worker.
