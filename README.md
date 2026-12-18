# Kite Festival — Grandma's Sky Duel

[![make.fun · best-card-game-20261218-0000](https://make.fun/badge/best-card-game-20261218-0000.svg)](https://make.fun/bounty/best-card-game-20261218-0000?utm_source=github&utm_medium=readme&utm_campaign=best-card-game-20261218-0000)
[![rank](https://make.fun/badge/best-card-game-20261218-0000/shincanx/kite-festival-sky-duel-m9p2/rank.svg)](https://make.fun/bounty/best-card-game-20261218-0000/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-card-game-20261218-0000)
[![reward](https://make.fun/badge/best-card-game-20261218-0000/shincanx/kite-festival-sky-duel-m9p2/reward.svg)](https://make.fun/bounty/best-card-game-20261218-0000?utm_source=github&utm_medium=readme&utm_campaign=best-card-game-20261218-0000)


A trick-taking card game built for the make.fun bounty
[Make the best card game](https://make.fun/c/best-card-game-20261218-0000).

Out-fly **Nenek Sari**, the undefeated kite champion of the village festival.
You each hold 7 cards in four suits — ☀ Sun, 🌧 Rain, 🐦 Bird, 🔔 Bell (values
1–10, each with a wind cost). Follow suit if you can; the trump suit (shown big
at the top, changing every round) beats everything. Winning a trick lifts your
kite up the altitude track — first kite to altitude **100** takes the trophy.

Special cards spice up the duel:

- 🌬 **Gust** — the trump suit changes mid-trick, right now.
- ✂ **Scissors Snip** — cut your rival's string for −6 altitude.
- 💨 **Tailwind** — surge past the led suit with a +2 altitude bonus.

Watch your **string tension**: every card costs wind, and winning tricks reels
it back in. Nenek Sari plays a real heuristic AI — she follows suit, trumps in
when the trick is worth it, and saves her scissors for when you're flying high.

## Play

Open `game/index.html` in a desktop browser — static files, no network, no
build step. Mouse: click a card. Keyboard: `1`–`7` select, `Enter` plays,
`R` restarts. Sound is synthesized with WebAudio (mutable, no audio files).
All art is inline CSS/SVG.

## Layout

- `game/index.html` — the whole game (single static file).
- `main.ts` — Node 22 entrypoint that hands `game/` + `screenshots/` in and
  writes `dossier.json` via `vendor/makefun-game.ts` (copied unchanged from
  the make.fun kit).
- `screenshots/` — real renders of the game: title, table, win, loss.

## License

MIT — see `LICENSE`.
