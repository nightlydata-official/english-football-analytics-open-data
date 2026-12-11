
# English Football Analytics Open Data (Matchday Nightly)

Weekly Premier League and EFL Championship analytics: club ratings (Elo, attack, defence), match predictions with their track record, season simulations (title, top four, promotion, relegation), power rankings, fixture difficulty, Fantasy expected points, milestones, form, tables, results and fixtures. Updated every week from the live data on [matchdaynightly.com](https://matchdaynightly.com/data-license?utm_source=github).

Last update: **2026-12-11** · season 2026/27 · 17 tables · License: **CC BY 4.0**

It is football: the Premier League (20 clubs, 38 matchweeks) and the EFL Championship (24 clubs, 46 matchweeks).

## Quick start

Python with pandas, reading straight from GitHub:

```python
import pandas as pd
base = "https://raw.githubusercontent.com/nightlydata-official/english-football-analytics-open-data/main/data/"
df = pd.read_csv(base + "season-simulation.csv")
df.sort_values("p_title", ascending=False).head()
```

Hugging Face `datasets` (each table is a config):

```python
from datasets import load_dataset
ds = load_dataset("nightlydata/english-football-analytics-open-data", "predictions")
```

## Where to get it

- GitHub: https://github.com/nightlydata-official/english-football-analytics-open-data
- Hugging Face: https://huggingface.co/datasets/nightlydata/english-football-analytics-open-data
- Kaggle: https://www.kaggle.com/datasets/nightlydata/english-football-analytics-open-data
- Zenodo (monthly versions with a DOI): https://doi.org/10.5281/zenodo.25090613
- Live JSON API (hourly): https://matchdaynightly.com/api/open
- For AI assistants (MCP server): https://matchdaynightly.com/mcp-docs
- Column types and descriptions: `datapackage.json` and `DATA_DICTIONARY.md`

## Tables

### clubs
The 44 clubs of the season (Premier League and Championship): competition, ground, city, capacity, league position and record, our Elo, attack, defence and power ratings, last five results.

- `data/clubs.csv` (44 rows, 24 columns)

Live JSON: https://matchdaynightly.com/api/open?part=clubs

### table
The league table of both competitions with home and away records, points per match, form over the last five and ten, clean sheets and matches without scoring.

- `data/table.csv` (44 rows, 33 columns)

Live JSON: https://matchdaynightly.com/api/open?part=table

### matches
Every match of the season in both competitions, played and to play: matchweek, kick-off (UTC and UK date), clubs, status, full-time and half-time score, ground and attendance.

- `data/matches.csv` (932 rows, 17 columns)

Live JSON: https://matchdaynightly.com/api/open?part=matches

### ratings
Our club ratings day by day through the season: Elo, attack and defence (goals scored and conceded against an average Premier League side on neutral ground) and power.

- `data/ratings.csv` (804 rows, 8 columns)

Live JSON: https://matchdaynightly.com/api/open?part=ratings

### power-rankings
Our weekly power rankings, every Monday of the season: rank, movement, Elo and its weekly change, attack, defence, league position, form, luck, strength of schedule played and to come, and the main reason for the move.

- `data/power-rankings.csv` (792 rows, 22 columns)

Live JSON: https://matchdaynightly.com/api/open?part=power-rankings

### predictions
Our pre-match probabilities for every match of the season (home, draw, away), expected goals of the model, most likely score, clean-sheet probabilities, with the result once played. kind says whether the call was made before kick-off or reconstructed afterwards.

- `data/predictions.csv` (932 rows, 26 columns)

Live JSON: https://matchdaynightly.com/api/open?part=predictions

### prediction-record
The track record of the match model: walk-forward backtest since 2021/22 (log loss, Brier score, ranked probability score, accuracy against naive baselines) by competition and season, and the calibration table.

- `data/prediction-record-record.csv` (16 rows, 11 columns)
- `data/prediction-record-calibration.csv` (9 rows, 5 columns)

Live JSON: https://matchdaynightly.com/api/open?part=prediction-record

### season-simulation
The season played 10,000 times, as of today: expected points and position, the full finishing-position distribution and the probability of the title, top four, relegation, automatic promotion and the play-offs for every club.

- `data/season-simulation.csv` (44 rows, 26 columns)

Live JSON: https://matchdaynightly.com/api/open?part=season-simulation

### season-simulation-history
The same season simulation for every match day of the season: how each club's title, top-four, promotion and relegation probabilities moved.

- `data/season-simulation-history.csv` (2188 rows, 24 columns)

Live JSON: https://matchdaynightly.com/api/open?part=season-simulation-history

### fixture-difficulty
Every remaining match of every club as our model sees it: win, draw and loss probability, expected goals for and against, clean-sheet probability and a 1 to 5 difficulty rating (overall, for attackers, for defenders).

- `data/fixture-difficulty.csv` (1104 rows, 17 columns)

Live JSON: https://matchdaynightly.com/api/open?part=fixture-difficulty

### form
Form and open streaks for every club: last five and ten, points and goals in them, and the current runs (unbeaten, wins, winless, losses, scoring, clean sheets, not scoring, conceding).

- `data/form.csv` (44 rows, 18 columns)

Live JSON: https://matchdaynightly.com/api/open?part=form

### table-history
The table after every match of every club: position, points, goals for and against, and cumulative expected points where we can compute them.

- `data/table-history.csv` (760 rows, 8 columns)

Live JSON: https://matchdaynightly.com/api/open?part=table-history

### head-to-head
The league head-to-head record of every pair of this season's clubs, since 1993/94: matches, wins, draws, goals, first and last meeting.

- `data/head-to-head.csv` (883 rows, 11 columns)

Live JSON: https://matchdaynightly.com/api/open?part=head-to-head

### milestones
Milestones reached in the last fortnight and coming up: career and club totals of players, clubs and managers, open streaks and age records, each with the season our count starts from and a 1 to 100 significance score.

- `data/milestones.csv` (102 rows, 16 columns)

Live JSON: https://matchdaynightly.com/api/open?part=milestones

### referees
Referee records computed from the match records: matches, yellow and red cards, penalties awarded, per-match rates and home/draw/away results, by competition and season (season 0 = every season we hold).

- `data/referees.csv` (759 rows, 20 columns)

Live JSON: https://matchdaynightly.com/api/open?part=referees

### fantasy-expected-points
Our Fantasy Premier League projections for the coming gameweeks: expected points and ceiling, expected minutes, chance of playing, model expected goals and assists, clean-sheet probability.

- `data/fantasy-expected-points.csv` (3395 rows, 15 columns)

Live JSON: https://matchdaynightly.com/api/open?part=fantasy-expected-points

## What is in this dataset, what is not, and why

The rule: we publish what is ours to give, and facts nobody owns. Nothing else.

**In**

- **Our own models**: club ratings (Elo, attack, defence), match predictions and their track record, season simulations, weekly power rankings, fixture difficulty, Fantasy expected points. We built them; they are ours to license.
- **What we add up ourselves** from match records: form, open streaks, home and away splits, the table after every match, expected points, head-to-head records, referee card rates, milestones.
- **Plain facts**: the fixture list, results, the league table, club names and grounds. A score or a date is a fact, not anyone's property; they are here so the model tables can be joined and checked.

**Left out, on purpose**

- **The Premier League's official data feed (Opta)** as such: expected goals per shot, match or player, shots, passes, touches, line-ups, events, and the season statistics of players and clubs. Matchday Nightly shows them on its pages with credit, but a statistics feed is its provider's database: republishing it in bulk is not ours to do. The only numbers here that lean on it are our own derived metrics (expected points, luck), never the inputs.
- **The Fantasy Premier League game's own data**: prices, ownership, points, form. Our projections are here; the game's numbers are not.
- **ESPN match detail** for the Championship and the **football-data.co.uk** result files, including any bookmaker prices. There are no bookmaker prices anywhere in this dataset: every probability is our model's estimate.
- **Photos, club crests, video and articles.**

The same line is drawn by the other Nightly datasets (for example, the MLB one publishes metrics computed by Dugout Nightly and game facts, not the league's feeds or anyone's text and images).

## Reading the numbers honestly

- **Predictions** use club ratings and home advantage only: no team news, injuries, rest or line-ups. `kind = "before kick-off"` is a real pre-match call, frozen at kick-off; `"reconstructed"` rows were rebuilt afterwards from that morning's ratings, for the matches played before the model existed (9 December 2026). Keep the two apart when you score the model.
- **Season simulations** assume ratings do not move inside a simulated season, plus random noise for what cannot be known. Places five to seven are finishing positions, not European qualification (which also depends on the cups).
- **Championship** tables have no expected-goals inputs: ratings there come from results only.
- **Milestones** say from which season the count starts (`counted_from_season`); `whole_career` is true only when the total certainly covers the whole career.
- Seasons are named by their start year: 2026 = 2026/27.

## How to cite
DOI: [10.5281/zenodo.25090613](https://doi.org/10.5281/zenodo.25090613) (Zenodo, always resolves to the latest version)

> Source: Matchday Nightly, matchdaynightly.com (CC BY 4.0)

You are free to use, share and adapt the data, including commercially, as long as you credit Matchday Nightly with a link to https://matchdaynightly.com.
Full terms: https://matchdaynightly.com/data-license

```bibtex
@dataset{english_football_analytics_open_data,
  title     = {English Football Analytics Open Data (Matchday Nightly)},
  author    = {Matchday Nightly},
  year      = {2026},
  publisher = {Zenodo},
  url       = {https://matchdaynightly.com/data-license},
  doi       = {10.5281/zenodo.25090613}
}
```

## Notes

- Models and methods are described on https://matchdaynightly.com/methodology.
- Nested values are flattened to `parent.child` columns; lists are stored as JSON strings.
- Club and competition names are used only to identify them; this dataset is independent and not affiliated with the Premier League, the EFL or any club.
