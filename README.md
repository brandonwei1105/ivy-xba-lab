# Ivy xBA Lab

Expected batting average (xBA) model and interactive pages built on TrackMan batted-ball data for the eight Ivy League baseball teams, 2023–2026.

**Read on GitHub:** [xBA leaderboard](docs/leaderboard.md) · [Columbia hitter report cards](docs/columbia_report_cards.md)

**Interactive versions:** download the repo and open `index.html` in a browser. Each page is one self-contained HTML file with its data embedded and works offline.

| Page | What it shows | Markdown version |
|---|---|---|
| [`ivy_spray_lab.html`](ivy_spray_lab.html) | Spray charts of every tracked ball in play, the model's hit-probability landscape (EV × LA), a BA vs. xBA luck chart and team totals | Screenshot below |
| [`ivy_xba_leaderboard.html`](ivy_xba_leaderboard.html) | Sortable xBA leaderboard by season or 2023–26 combined, with BA − xBA, K%, exit velocity, hard-hit rate and tracking coverage | [docs/leaderboard.md](docs/leaderboard.md) |
| [`columbia_report_cards.html`](columbia_report_cards.html) | One-page report card per Columbia hitter: Ivy percentile ranks, spray chart, strike-zone swing/whiff maps, pitch-type and platoon splits, season trend | [docs/columbia_report_cards.md](docs/columbia_report_cards.md) |

### Ivy Spray Lab
![Ivy Spray Lab](docs/img/spray_lab.png)

### Ivy xBA Leaderboard
![Ivy xBA Leaderboard](docs/img/leaderboard.png)

### Columbia Hitter Report Cards
![Columbia Hitter Report Cards](docs/img/report_card.png)

## Model

- **Target:** hit (1B/2B/3B/HR) vs. out on balls in play; sacrifices excluded from at-bats.
- **Features:** exit velocity, launch angle, pull angle (direction flipped by batter side), batter side.
- **Model:** scikit-learn `HistGradientBoostingClassifier`, 5-fold cross-validation grouped by game, plus a 2026 out-of-time test.
- **Player xBA:** out-of-fold predictions summed over at-bats (strikeouts = 0). Untracked balls use historical hit rates by batted-ball type.

| Model | Log loss | AUC |
|---|---|---|
| GBM: EV + LA + spray | 0.411 | 0.879 |
| Vendor xAVG (in export) | 0.444 | 0.856 |
| GBM: EV + LA | 0.470 | 0.837 |

At the player level, xBA is much more stable than batting average (split-half r ≈ 0.25 vs. 0.15) and slightly better at predicting future batting average.

## Data

Raw TrackMan exports are not included in this repository. Player names and IDs are anonymized: each hitter appears as a team code and number (for example, `CLMB Hitter 07`), consistent across all pages. Teams and all statistics are real.
