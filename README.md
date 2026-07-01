# Card Counting Trainer

A single-file, self-contained web app for learning blackjack card counting — the Hi-Lo system, deviations, and the math behind the edge. No dependencies, no build step: just open `index.html`.

**Live:** https://jackgriffin83.github.io/blackjack-counter-trainer/

## What's inside

- **Learn** — why counting works, Hi-Lo tags, running vs. true count.
- **Basic Strategy** — full color charts (hard/soft/pairs, 6-deck S17 DAS) plus a trainer, both driven by one strategy engine so they never disagree.
- **Count Drill** — flashcards; keep the running count at adjustable speed.
- **Live Shoe** — deal a real shuffled shoe and get quizzed on running & true count.
- **True Count** — the divide-under-pressure drill.
- **Deviations** — the Illustrious 18 + Fab 4, a 🚦 traffic-light Deviation Radar, and a quiz.
- **The Odds** — house-edge-by-rules, edge vs. true count, bankroll/variance/risk-of-ruin, EV calculator.
- **Play + EV** — a playable table that scores every decision against the mathematically best play for the exact remaining cards, then splits your session into *EV lost to misplays* (your fault) vs. *luck* (variance).
- **Simulation** — Monte Carlo equity curves and a 1,000-session risk-of-ruin distribution.
- **Systems** — Hi-Lo vs. KO, Red 7, Hi-Opt I/II, Omega II, Zen, with betting/playing/insurance correlations.

## Notes

Educational tool. Index numbers are standard published Hi-Lo values for 6-deck S17 and vary slightly by ruleset/source. The EV engine uses an infinite-deck-with-current-density approximation; the edge from counting is real but small, and the variance is large.
