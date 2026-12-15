
# English Football Analytics Open Data (Matchday Nightly)

Weekly Premier League and EFL Championship analytics: club ratings (Elo, attack, defence) and their history since 1993/94, match predictions with their track record, season simulations (title, top four, promotion, relegation), power rankings, fixture difficulty, Fantasy expected points and their record, our shot-model expected goals, player percentiles and similarity, milestones, form, tables, final tables since 1993/94, results, goals and cards, squads, managers, grounds, attendances and match weather. Updated every week from the live data on [matchdaynightly.com](https://matchdaynightly.com/data-license?utm_source=github).

Last update: **2026-12-15** · season 2026/27 · 43 tables · License: **CC BY 4.0**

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

- `data/ratings.csv` (848 rows, 8 columns)

Live JSON: https://matchdaynightly.com/api/open?part=ratings

### power-rankings
Our weekly power rankings, every Monday of the season: rank, movement, Elo and its weekly change, attack, defence, league position, form, luck, strength of schedule played and to come, and the main reason for the move.

- `data/power-rankings.csv` (836 rows, 22 columns)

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

- `data/season-simulation-history.csv` (2364 rows, 24 columns)

Live JSON: https://matchdaynightly.com/api/open?part=season-simulation-history

### fixture-difficulty
Every remaining match of every club as our model sees it: win, draw and loss probability, expected goals for and against, clean-sheet probability and a 1 to 5 difficulty rating (overall, for attackers, for defenders).

- `data/fixture-difficulty.csv` (1060 rows, 17 columns)

Live JSON: https://matchdaynightly.com/api/open?part=fixture-difficulty

### form
Form and open streaks for every club: last five and ten, points and goals in them, and the current runs (unbeaten, wins, winless, losses, scoring, clean sheets, not scoring, conceding).

- `data/form.csv` (44 rows, 18 columns)

Live JSON: https://matchdaynightly.com/api/open?part=form

### table-history
The table after every match of every club: position, points, goals for and against, and cumulative expected points where we can compute them.

- `data/table-history.csv` (804 rows, 8 columns)

Live JSON: https://matchdaynightly.com/api/open?part=table-history

### head-to-head
The league head-to-head record of every pair of this season's clubs, since 1993/94: matches, wins, draws, goals, first and last meeting.

- `data/head-to-head.csv` (885 rows, 11 columns)

Live JSON: https://matchdaynightly.com/api/open?part=head-to-head

### milestones
Milestones reached in the last fortnight and coming up: career and club totals of players, clubs and managers, open streaks and age records, each with the season our count starts from and a 1 to 100 significance score.

- `data/milestones.csv` (104 rows, 16 columns)

Live JSON: https://matchdaynightly.com/api/open?part=milestones

### referees
Referee records computed from the match records: matches, yellow and red cards, penalties awarded, per-match rates and home/draw/away results, by competition and season (season 0 = every season we hold).

- `data/referees.csv` (760 rows, 20 columns)

Live JSON: https://matchdaynightly.com/api/open?part=referees

### fantasy-expected-points
Our Fantasy Premier League projections for the coming gameweeks: expected points and ceiling, expected minutes, chance of playing, model expected goals and assists, clean-sheet probability.

- `data/fantasy-expected-points.csv` (3415 rows, 15 columns)

Live JSON: https://matchdaynightly.com/api/open?part=fantasy-expected-points

### match-xg
Our shot-quality model summed per match, current season, both divisions: one row per played match with model expected goals for each side, with and without penalties (no shot coordinates or shot counts).

- `data/match-xg.csv` (402 rows, 15 columns)

Live JSON: https://matchdaynightly.com/api/open?part=match-xg

### player-xg
Our shot-quality model summed per player and club, current season, both divisions: model expected goals with and without penalties, goals and penalty goals from the same matches, goals minus model expected goals.

- `data/player-xg.csv` (920 rows, 11 columns)

Live JSON: https://matchdaynightly.com/api/open?part=player-xg

### shot-model
Our shot-quality model as a table: for each situation, body part and distance band, the mean model probability that a shot becomes a goal, with the number of shots and goals in our current-season archive it is checked against.

- `data/shot-model.csv` (39 rows, 10 columns)

Live JSON: https://matchdaynightly.com/api/open?part=shot-model

### ratings-by-season
Our club ratings summed up by season since 1993/94: one row per club and season with Elo at the start, at the end, peak and low, end-of-season attack, defence and power, and league matches played (every club starts 1993/94 at 1500, a seed rather than a measurement).

- `data/ratings-by-season.csv` (1402 rows, 13 columns)

Live JSON: https://matchdaynightly.com/api/open?part=ratings-by-season

### match-elo
Every league match with a full-time score since 2010/11 (Premier League; Championship from 2018/19 where held) with both clubs' Elo before kick-off and after the final whistle and the change the result caused.

- `data/match-elo.csv` (9824 rows, 15 columns)

Live JSON: https://matchdaynightly.com/api/open?part=match-elo

### final-tables
The final league table of every completed season since 1993/94, both divisions, rebuilt by us from the results: one row per club and season with position, record, goals and points (official points deductions applied where we hold them).

- `data/final-tables.csv` (1456 rows, 13 columns)

Live JSON: https://matchdaynightly.com/api/open?part=final-tables

### all-time-table
The all-time league table since 1993/94, one per division: one row per club with seasons, record, goals, points, titles and best finish (the season in progress included).

- `data/all-time-table.csv` (122 rows, 17 columns)

Live JSON: https://matchdaynightly.com/api/open?part=all-time-table

### season-outcomes
Who won, who went up and who went down, every season since 1993/94: one row per season with the Premier League champion and runner-up, the clubs relegated from it, the winner of the second tier (the Championship since 2004/05) and the clubs promoted to and relegated from it, as names.

- `data/season-outcomes.csv` (33 rows, 9 columns)

Live JSON: https://matchdaynightly.com/api/open?part=season-outcomes

### results-archive
Every league match of the past seasons we hold from the official match feed (Premier League since 2010/11, Championship 2018/19 to 2025/26 with gaps): date, clubs, full-time and half-time score, ground, attendance, referee, red cards and, in the Premier League, both managers.

- `data/results-archive.csv` (9422 rows, 20 columns)

Live JSON: https://matchdaynightly.com/api/open?part=results-archive

### goals
Every league goal with its minute in the matches whose events add up to the final score (Premier League since 2010/11, Championship this season): club credited, opponent, minute, half, scorer and kind (goal, penalty, own goal).

- `data/goals.csv` (18145 rows, 12 columns)

Live JSON: https://matchdaynightly.com/api/open?part=goals

### cards
Every yellow and red card in the league matches with event detail (Premier League since 2010/11, Championship this season): club, opponent, minute, half, player and card (yellow, second yellow, red).

- `data/cards.csv` (23754 rows, 12 columns)

Live JSON: https://matchdaynightly.com/api/open?part=cards

### goal-times
When clubs score and concede, by season since 2010/11 (Premier League; Championship this season): one row per club and season with goals for and against in each 15-minute band, stoppage time counted apart.

- `data/goal-times.csv` (364 rows, 20 columns)

Live JSON: https://matchdaynightly.com/api/open?part=goal-times

### game-state
How clubs handle the score, by season since 2010/11 (Premier League; Championship this season), from the order of the goals: record after scoring first and after conceding first, points won from losing positions and dropped from winning positions, matches led and trailed.

- `data/game-state.csv` (364 rows, 21 columns)

Live JSON: https://matchdaynightly.com/api/open?part=game-state

### half-time-full-time
Half-time against full-time, by club and season for every season we hold: record when leading, level and trailing at half-time (wins, draws, defeats), from the official half-time and full-time scores.

- `data/half-time-full-time.csv` (508 rows, 13 columns)

Live JSON: https://matchdaynightly.com/api/open?part=half-time-full-time

### club-season-splits
Home, away and overall records of every club in every season we hold (Premier League since 2010/11, Championship seasons since 2018/19): one row per club, season and venue with record, goals, points per match, clean sheets, matches both sides scored, three-goal matches and half-time record.

- `data/club-season-splits.csv` (1524 rows, 20 columns)

Live JSON: https://matchdaynightly.com/api/open?part=club-season-splits

### referee-clubs
Every referee with every club since 2010/11 (Premier League; Championship seasons we hold): matches, the club's wins, draws and defeats, and the yellow and red cards the club received where the events are held.

- `data/referee-clubs.csv` (2749 rows, 13 columns)

Live JSON: https://matchdaynightly.com/api/open?part=referee-clubs

### grounds
Every ground that hosted a Premier League or Championship home league match since 2010/11: name, city, coordinates (Wikidata, CC0), home clubs, first and last league match, home record and average and record league attendance.

- `data/grounds.csv` (61 rows, 24 columns)

Live JSON: https://matchdaynightly.com/api/open?part=grounds

### attendances
League attendance by ground, home club and season since 2010/11: matches, matches with a reported crowd, average crowd and home record (attendance is thin for the Championship before 2025/26).

- `data/attendances.csv` (740 rows, 11 columns)

Live JSON: https://matchdaynightly.com/api/open?part=attendances

### squads
Every Premier League squad since 2010/11, from the team sheets and match events: one row per player, club and season with times named, appearances, starts, minutes, goals, yellow and red cards, starts as captain, first and last appearance, age on 1 September.

- `data/squads.csv` (11110 rows, 19 columns)

Live JSON: https://matchdaynightly.com/api/open?part=squads

### squad-profiles
The make-up of every Premier League squad since 2010/11: players used, minutes-weighted age, share of minutes by age band, nationalities, and the share of minutes from players kept from the previous season.

- `data/squad-profiles.csv` (340 rows, 20 columns)

Live JSON: https://matchdaynightly.com/api/open?part=squad-profiles

### player-percentiles
Our player percentiles for the current season (players with at least 30% of the available minutes): one row per player and statistic with the percentile against the same position and against every outfield player; 100 is always best. Underlying values are not included.

- `data/player-percentiles.csv` (75780 rows, 12 columns)

Live JSON: https://matchdaynightly.com/api/open?part=player-percentiles

### player-similarity
Our player similarity for the current season: for every player with enough minutes, the ten most similar players in the same division by statistical profile, with a 0 to 100 similarity score and the statistics they share most.

- `data/player-similarity.csv` (6590 rows, 12 columns)

Live JSON: https://matchdaynightly.com/api/open?part=player-similarity

### manager-spells
Every manager spell we can date since 2010/11 (official match sheets in the Premier League, Wikidata in the Championship): manager, club, first and last league match, record, points per match, and our model's expected points per match from the Elo of both clubs.

- `data/manager-spells.csv` (436 rows, 18 columns)

Live JSON: https://matchdaynightly.com/api/open?part=manager-spells

### fantasy-model-record
The track record of our Fantasy Premier League projections: one row per scope (all, made before the deadline, reconstructed, each position, each gameweek) with error, bias and rank correlation of the projected points against two naive baselines.

- `data/fantasy-model-record.csv` (19 rows, 16 columns)

Live JSON: https://matchdaynightly.com/api/open?part=fantasy-model-record

### desk-index
The index of the Matchday Nightly Desk: one row per published piece with date, club, kind (report, preview ...), title and link. The articles themselves are not part of the open data.

- `data/desk-index.csv` (102 rows, 8 columns)

Live JSON: https://matchdaynightly.com/api/open?part=desk-index

### match-weather
Weather at kick-off for every Premier League and Championship league match since 2010/11, from Open-Meteo (ERA5 reanalysis, CC BY 4.0, credit: Weather data by Open-Meteo.com): temperature, rain during the match, wind and gusts, WMO weather code, with the score.

- `data/match-weather.csv` (14882 rows, 16 columns)

Live JSON: https://matchdaynightly.com/api/open?part=match-weather

## What is in this dataset, what is not, and why

The rule: we publish what is ours to give, and facts nobody owns. Nothing else.

**In**

- **Our own models**: club ratings (Elo, attack, defence), match predictions and their track record, season simulations, weekly power rankings, fixture difficulty, Fantasy expected points. We built them; they are ours to license.
- **Our shot-quality model**: its expected goals summed per match and per player, and the model itself as a table (mean probability by situation, body part and distance). Not the shots it is applied to (see below).
- **What we add up ourselves** from match records: form, open streaks, home and away splits, the table after every match, expected points, head-to-head records, referee card rates, milestones, final tables and the all-time table since 1993/94, the Elo of every match, when goals come, how clubs handle the score, half-time against full-time, squads (appearances, starts, minutes, goals and cards counted from team sheets and match events), squad profiles, manager spells with their record, referees with every club, grounds and attendances, player percentiles and player similarity.
- **Plain facts**: the fixture list, results, half-time scores, scorers, cards, referees, managers, attendances, the league table, club names and grounds. A score or a date is a fact, not anyone's property; they are here so the model tables can be joined and checked.
- **The Desk index**: title, date, club and link of each published piece (not the text).
- **Match weather** from [Open-Meteo](https://open-meteo.com/) (ERA5 reanalysis), published by Open-Meteo under CC BY 4.0 and passed on under the same licence: *Weather data by Open-Meteo.com*.

**Left out, on purpose**

- **The Premier League's official data feed (Opta)** as such: its expected goals, shots, passes, touches, assists, line-ups as published, set-piece counts, and the season and match statistics of players and clubs. Matchday Nightly shows them on its pages with credit, but a statistics feed is its provider's database: republishing it in bulk is not ours to do. The numbers here that lean on it are our own derived metrics (expected points, luck, percentiles without the values behind them, similarity scores) and counts of plain facts (appearances, goals, cards), never the statistics themselves.
- **The shots behind our shot model**: their pitch coordinates, zones and situations come from ESPN's match commentary. Only our model's outputs are here, summed per match and per player, and the model table; no shot coordinates and no shot counts per match or player.
- **TV channels per match**, which come from the Premier League's broadcasting service.
- **The Fantasy Premier League game's own data**: prices, ownership, points, form. Our projections are here; the game's numbers are not.
- **ESPN match detail** for the Championship and the **football-data.co.uk** result files, including any bookmaker prices. There are no bookmaker prices anywhere in this dataset: every probability is our model's estimate.
- **Photos, club crests, video and articles.**

The same line is drawn by the other Nightly datasets (for example, the MLB one publishes metrics computed by Dugout Nightly and game facts, not the league's feeds or anyone's text and images).

## Reading the numbers honestly

- **Predictions** use club ratings and home advantage only: no team news, injuries, rest or line-ups. `kind = "before kick-off"` is a real pre-match call, frozen at kick-off; `"reconstructed"` rows were rebuilt afterwards from that morning's ratings, for the matches played before the model existed (9 December 2026). Keep the two apart when you score the model.
- **Season simulations** assume ratings do not move inside a simulated season, plus random noise for what cannot be known. Places five to seven are finishing positions, not European qualification (which also depends on the cups).
- **Championship** tables have no expected-goals inputs: ratings there come from results only.
- **Coverage differs by table**: event-based tables (goals, cards, goal times, game state, referees with clubs) cover the Premier League since 2010/11 and the Championship only from this season; squads and squad profiles cover the Premier League since 2010/11; the shot model covers this season, both divisions. Final tables and the all-time table go back to 1993/94 (1992/93 is missing). Each table's description says its coverage.
- **Shot-model expected goals** are ours (a logistic model on distance, angle, header and situation, penalties at 0.83), not the official Opta figures shown on the site; they will differ from them.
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
