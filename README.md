# show-up

Two standalone apps. Each is a single HTML file with no build step, no
dependencies and no network calls — open it, then use **Share → Add to Home
Screen** in Safari to run it full screen like a native app. They share nothing
but this repo and its GitHub Pages hosting.

- **Show Up** — [`index.html`](index.html) — training tracker.
- **Bench Coach** — [`bench-coach.html`](bench-coach.html) — courtside foul and
  timeout tracker for NFHS basketball.

## Bench Coach

One tap per foul, one tap per timeout, for both benches.

- **Foul alerts** — a full-screen warning at 3 fouls (amber), 4 fouls (red,
  "one away"), and again when a player fouls out at 5.
- **Timeouts** — NFHS defaults: 3 full (60-second) + 2 thirty-second per game,
  unused ones carry over, plus 1 full timeout each overtime. Full-screen
  warning when a team is down to its last timeout and when it has none left.
- **Team fouls** — counted automatically from player fouls, reset each quarter,
  with a bonus alert on the 5th team foul of the quarter.
- **Undo** on every action, and the game is saved on the device, so a locked
  screen or an accidental refresh never loses it.
- Every rule number (timeout counts, foul-out, bonus, warning threshold) is
  editable in Settings for state associations that differ from NFHS.
