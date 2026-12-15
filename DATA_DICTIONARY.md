# Data dictionary: English Football Analytics Open Data (Matchday Nightly)

Version 2026.12.15. Machine-readable copy: `datapackage.json`. Probabilities are between 0 and 1. Empty cell = not available or not applicable.

## clubs

The 44 clubs of the season (Premier League and Championship): competition, ground, city, capacity, league position and record, our Elo, attack, defence and power ratings, last five results.

| column | type | description |
|---|---|---|
| `club_id` | integer | Club id (the official Premier League / Opta id, shared by both divisions) |
| `club` | string | Club name |
| `short_name` | string | Short club name |
| `abbr` | string | Three-letter abbreviation |
| `competition` | string | Premier League or Championship |
| `ground` | string | Stadium |
| `city` | string | City |
| `capacity` | integer | Stadium capacity |
| `position` | integer | League position |
| `played` | integer | Matches played |
| `won` | integer | Wins |
| `drawn` | integer | Draws |
| `lost` | integer | Defeats |
| `goals_for` | integer | Goals scored |
| `goals_against` | integer | Goals conceded |
| `points` | integer | League points |
| `elo` | number | Elo rating (1500 = an average Premier League club at the start of the data) |
| `attack` | number | Attack rating: goals the club would score on neutral ground against an average Premier League side |
| `defence` | number | Defence rating: goals the club would concede on neutral ground against an average Premier League side (lower is better) |
| `power` | number | Attack rating minus defence rating |
| `rank_all` | integer | Rank by Elo among all 44 clubs of both divisions |
| `rank_competition` | integer | Rank by Elo within the club's division |
| `form5` | string | Last five league results, oldest to newest (W win, D draw, L defeat) |
| `url` | string | The page on matchdaynightly.com that shows this row |

## table

The league table of both competitions with home and away records, points per match, form over the last five and ten, clean sheets and matches without scoring.

| column | type | description |
|---|---|---|
| `competition` | string | Premier League or Championship |
| `position` | integer | League position |
| `club` | string | Club name |
| `played` | integer | Matches played |
| `won` | integer | Wins |
| `drawn` | integer | Draws |
| `lost` | integer | Defeats |
| `goals_for` | integer | Goals scored |
| `goals_against` | integer | Goals conceded |
| `goal_difference` | integer | Goals scored minus goals conceded |
| `points` | integer | League points |
| `points_deducted` | integer | Points deducted by the league |
| `note` | string | The league's own note on the club's points, when there is one |
| `points_per_match` | number | Points per match |
| `home_played` | integer | Home matches played |
| `home_won` | integer | Home wins |
| `home_drawn` | integer | Home draws |
| `home_lost` | integer | Home defeats |
| `home_goals_for` | integer | Goals scored at home |
| `home_goals_against` | integer | Goals conceded at home |
| `home_points` | integer | Points won at home |
| `away_played` | integer | Away matches played |
| `away_won` | integer | Away wins |
| `away_drawn` | integer | Away draws |
| `away_lost` | integer | Away defeats |
| `away_goals_for` | integer | Goals scored away |
| `away_goals_against` | integer | Goals conceded away |
| `away_points` | integer | Points won away |
| `form5` | string | Last five league results, oldest to newest (W win, D draw, L defeat) |
| `form10` | string | Last ten league results, oldest to newest |
| `clean_sheets` | integer | Matches without conceding |
| `failed_to_score` | integer | Matches without scoring |
| `url` | string | The page on matchdaynightly.com that shows this row |

## matches

Every match of the season in both competitions, played and to play: matchweek, kick-off (UTC and UK date), clubs, status, full-time and half-time score, ground and attendance.

| column | type | description |
|---|---|---|
| `match_id` | integer | Match id (official Premier League / Opta id) |
| `competition` | string | Premier League or Championship |
| `season` | integer | Season by its start year (2026 = 2026/27); 0 = every season held (referees) |
| `matchweek` | integer | Matchweek (round of league fixtures) |
| `kickoff_utc` | string | Kick-off, UTC, ISO 8601 |
| `date_uk` | string | Match date in the United Kingdom |
| `time_to_be_confirmed` | boolean | True when the kick-off time is not confirmed yet |
| `home` | string | Home club |
| `away` | string | Away club |
| `status` | string | played, live, scheduled or postponed (matches); upcoming, reached or active (milestones) |
| `home_score` | integer | Home goals at full time |
| `away_score` | integer | Away goals at full time |
| `half_time_home` | integer | Home goals at half-time |
| `half_time_away` | integer | Away goals at half-time |
| `ground` | string | Stadium |
| `attendance` | integer | Attendance |
| `url` | string | The page on matchdaynightly.com that shows this row |

## ratings

Our club ratings day by day through the season: Elo, attack and defence (goals scored and conceded against an average Premier League side on neutral ground) and power.

| column | type | description |
|---|---|---|
| `date` | string | Date of the snapshot (UK) |
| `club` | string | Club name |
| `competition` | string | Premier League or Championship |
| `elo` | number | Elo rating (1500 = an average Premier League club at the start of the data) |
| `attack` | number | Attack rating: goals the club would score on neutral ground against an average Premier League side |
| `defence` | number | Defence rating: goals the club would concede on neutral ground against an average Premier League side (lower is better) |
| `power` | number | Attack rating minus defence rating |
| `matches_played` | integer | League matches played that season at that date |

## power-rankings

Our weekly power rankings, every Monday of the season: rank, movement, Elo and its weekly change, attack, defence, league position, form, luck, strength of schedule played and to come, and the main reason for the move.

| column | type | description |
|---|---|---|
| `week` | string | Monday of the ranking week; the snapshot uses matches up to the Sunday before |
| `competition` | string | Premier League or Championship |
| `rank` | integer | Rank within the division, by Elo |
| `club` | string | Club name |
| `previous_rank` | integer | Rank the week before |
| `move` | integer | Places gained (+) or lost (-) on the previous week |
| `rank_all` | integer | Rank by Elo among all 44 clubs of both divisions |
| `elo` | number | Elo rating (1500 = an average Premier League club at the start of the data) |
| `elo_change` | number | Elo change over the week |
| `attack` | number | Attack rating: goals the club would score on neutral ground against an average Premier League side |
| `defence` | number | Defence rating: goals the club would concede on neutral ground against an average Premier League side (lower is better) |
| `power` | number | Attack rating minus defence rating |
| `matches_played` | integer | League matches played that season at that date |
| `points` | integer | League points |
| `league_position` | integer | League position at the time |
| `form5` | string | Last five league results, oldest to newest (W win, D draw, L defeat) |
| `points_last5` | integer | Points from the last five matches |
| `luck` | number | Real points minus the points expected from chance quality, season to date (Premier League only) |
| `schedule_strength_played` | number | Mean Elo of the opponents met |
| `schedule_strength_next5` | number | Mean Elo of the next five opponents |
| `reason` | string | Main driver of the week's move (beat_stronger, big_win, win, draw_vs_stronger, draw_vs_weaker, lost_to_weaker, heavy_defeat, defeat, idle, preseason) |
| `url` | string | The page on matchdaynightly.com that shows this row |

## predictions

Our pre-match probabilities for every match of the season (home, draw, away), expected goals of the model, most likely score, clean-sheet probabilities, with the result once played. kind says whether the call was made before kick-off or reconstructed afterwards.

| column | type | description |
|---|---|---|
| `match_id` | integer | Match id (official Premier League / Opta id) |
| `competition` | string | Premier League or Championship |
| `matchweek` | integer | Matchweek (round of league fixtures) |
| `kickoff_utc` | string | Kick-off, UTC, ISO 8601 |
| `home` | string | Home club |
| `away` | string | Away club |
| `p_home` | number | Model probability of a home win |
| `p_draw` | number | Model probability of a draw |
| `p_away` | number | Model probability of an away win |
| `model_goals_home` | number | Goals the model expects from the home side |
| `model_goals_away` | number | Goals the model expects from the away side |
| `most_likely_score` | string | Most likely scoreline (home-away) |
| `most_likely_score_p` | number | Probability of that scoreline |
| `p_clean_sheet_home` | number | Probability that the home side keeps a clean sheet |
| `p_clean_sheet_away` | number | Probability that the away side keeps a clean sheet |
| `elo_home` | number | Home club's Elo when the prediction was made |
| `elo_away` | number | Away club's Elo when the prediction was made |
| `kind` | string | predictions: 'before kick-off' = a real pre-match call, 'reconstructed' = rebuilt afterwards from that morning's ratings; simulations: 'made that day' or 'reconstructed'; milestones: career, club, streak or record |
| `model` | string | Model version |
| `made_at_utc` | string | When the prediction was last written, UTC |
| `home_score` | integer | Home goals at full time |
| `away_score` | integer | Away goals at full time |
| `result` | string | home, draw or away once played |
| `most_likely_outcome` | string | The outcome the model made most likely |
| `most_likely_outcome_hit` | boolean | True when that outcome came in |
| `url` | string | The page on matchdaynightly.com that shows this row |

## prediction-record-record

The track record of the match model: walk-forward backtest since 2021/22 (log loss, Brier score, ranked probability score, accuracy against naive baselines) by competition and season, and the calibration table.

| column | type | description |
|---|---|---|
| `scope` | string | What the row covers. Prediction record: all matches, clubs with history, a competition or a season. Fantasy model record: all, made before the deadline, reconstructed, a position or a gameweek |
| `competition` | string | Premier League or Championship |
| `season` | integer | Season by its start year (2026 = 2026/27); 0 = every season held (referees) |
| `matches` | integer | Number of matches |
| `log_loss` | number | Mean log loss of the three-way forecast (lower is better) |
| `brier` | number | Three-way Brier score, 0 to 2 (lower is better) |
| `rps` | number | Ranked probability score (lower is better) |
| `accuracy` | number | Share of matches in which the most likely outcome came in |
| `baseline_frequencies_log_loss` | number | Log loss of always guessing the historical home/draw/away frequencies |
| `baseline_frequencies_accuracy` | number | Accuracy of always picking the home side |
| `baseline_uniform_log_loss` | number | Log loss of one third each |

## prediction-record-calibration

The track record of the match model: walk-forward backtest since 2021/22 (log loss, Brier score, ranked probability score, accuracy against naive baselines) by competition and season, and the calibration table.

| column | type | description |
|---|---|---|
| `from` | number | Lower edge of the probability bin |
| `to` | number | Upper edge of the probability bin |
| `calls` | integer | Forecasts in the bin (three per match) |
| `mean_predicted` | number | Mean probability forecast in the bin |
| `observed` | number | Share of those forecasts that came in |

## season-simulation

The season played 10,000 times, as of today: expected points and position, the full finishing-position distribution and the probability of the title, top four, relegation, automatic promotion and the play-offs for every club.

| column | type | description |
|---|---|---|
| `date` | string | Date of the snapshot (UK) |
| `competition` | string | Premier League or Championship |
| `club` | string | Club name |
| `points` | integer | League points |
| `played` | integer | Matches played |
| `goal_difference` | integer | Goals scored minus goals conceded |
| `matches_left` | integer | League matches still to play |
| `expected_points` | number | Simulations: mean final points. Table history: cumulative points expected from chance quality. Fantasy: expected Fantasy points |
| `points_p10` | integer | 10th percentile of final points |
| `points_p90` | integer | 90th percentile of final points |
| `expected_position` | number | Mean final position |
| `p_title` | number | Probability of finishing first |
| `p_top4` | number | Probability of a top-four finish (Premier League) |
| `p_top5` | number | Probability of a top-five finish (Premier League) |
| `p_top6` | number | Probability of a top-six finish (Premier League) |
| `p_top7` | number | Probability of a top-seven finish (Premier League) |
| `p_relegation` | number | Probability of relegation |
| `p_automatic_promotion` | number | Probability of a top-two finish (Championship) |
| `p_playoffs` | number | Probability of finishing in a play-off place (Championship: 3rd to 8th from 2026/27) |
| `p_playoff_winner` | number | Probability of winning the play-offs (Championship) |
| `p_promotion` | number | Probability of promotion, automatic or through the play-offs (Championship) |
| `remaining_opponents_elo` | number | Mean Elo of the opponents still to play |
| `simulations` | integer | Number of simulated seasons |
| `kind` | string | predictions: 'before kick-off' = a real pre-match call, 'reconstructed' = rebuilt afterwards from that morning's ratings; simulations: 'made that day' or 'reconstructed'; milestones: career, club, streak or record |
| `position_distribution` | string | JSON list: probability of finishing 1st, 2nd, 3rd ... |
| `url` | string | The page on matchdaynightly.com that shows this row |

## season-simulation-history

The same season simulation for every match day of the season: how each club's title, top-four, promotion and relegation probabilities moved.

| column | type | description |
|---|---|---|
| `date` | string | Date of the snapshot (UK) |
| `competition` | string | Premier League or Championship |
| `club` | string | Club name |
| `points` | integer | League points |
| `played` | integer | Matches played |
| `goal_difference` | integer | Goals scored minus goals conceded |
| `matches_left` | integer | League matches still to play |
| `expected_points` | number | Simulations: mean final points. Table history: cumulative points expected from chance quality. Fantasy: expected Fantasy points |
| `points_p10` | integer | 10th percentile of final points |
| `points_p90` | integer | 90th percentile of final points |
| `expected_position` | number | Mean final position |
| `p_title` | number | Probability of finishing first |
| `p_top4` | number | Probability of a top-four finish (Premier League) |
| `p_top5` | number | Probability of a top-five finish (Premier League) |
| `p_top6` | number | Probability of a top-six finish (Premier League) |
| `p_top7` | number | Probability of a top-seven finish (Premier League) |
| `p_relegation` | number | Probability of relegation |
| `p_automatic_promotion` | number | Probability of a top-two finish (Championship) |
| `p_playoffs` | number | Probability of finishing in a play-off place (Championship: 3rd to 8th from 2026/27) |
| `p_playoff_winner` | number | Probability of winning the play-offs (Championship) |
| `p_promotion` | number | Probability of promotion, automatic or through the play-offs (Championship) |
| `remaining_opponents_elo` | number | Mean Elo of the opponents still to play |
| `simulations` | integer | Number of simulated seasons |
| `kind` | string | predictions: 'before kick-off' = a real pre-match call, 'reconstructed' = rebuilt afterwards from that morning's ratings; simulations: 'made that day' or 'reconstructed'; milestones: career, club, streak or record |

## fixture-difficulty

Every remaining match of every club as our model sees it: win, draw and loss probability, expected goals for and against, clean-sheet probability and a 1 to 5 difficulty rating (overall, for attackers, for defenders).

| column | type | description |
|---|---|---|
| `competition` | string | Premier League or Championship |
| `club` | string | Club name |
| `match_number` | integer | 1 = the club's next match, 2 = the one after ... |
| `opponent` | string | Opponent |
| `venue` | string | home or away (club-season-splits: also all = every match) |
| `matchweek` | integer | Matchweek (round of league fixtures) |
| `kickoff_utc` | string | Kick-off, UTC, ISO 8601 |
| `opponent_elo` | number | Opponent's Elo |
| `p_win` | number | Model probability of a win |
| `p_draw` | number | Model probability of a draw |
| `p_loss` | number | Model probability of a defeat |
| `model_goals_for` | number | Goals the model expects the club to score |
| `model_goals_against` | number | Goals the model expects the club to concede |
| `p_clean_sheet` | number | Probability of a clean sheet |
| `difficulty` | integer | 1 (easiest) to 5, from win probability |
| `difficulty_attack` | integer | 1 to 5 for attackers, from goals expected for |
| `difficulty_defence` | integer | 1 to 5 for defenders and goalkeepers, from goals expected against |

## form

Form and open streaks for every club: last five and ten, points and goals in them, and the current runs (unbeaten, wins, winless, losses, scoring, clean sheets, not scoring, conceding).

| column | type | description |
|---|---|---|
| `competition` | string | Premier League or Championship |
| `club` | string | Club name |
| `played` | integer | Matches played |
| `form5` | string | Last five league results, oldest to newest (W win, D draw, L defeat) |
| `form10` | string | Last ten league results, oldest to newest |
| `points_last5` | integer | Points from the last five matches |
| `points_last10` | integer | Points from the last ten matches |
| `goals_for_last5` | integer | Goals scored in the last five |
| `goals_against_last5` | integer | Goals conceded in the last five |
| `streak_unbeaten` | integer | Current run of matches without defeat |
| `streak_wins` | integer | Current run of wins |
| `streak_winless` | integer | Current run without a win |
| `streak_losses` | integer | Current run of defeats |
| `streak_scoring` | integer | Current run of matches scored in |
| `streak_clean_sheets` | integer | Current run of clean sheets |
| `streak_not_scoring` | integer | Current run without scoring |
| `streak_conceding` | integer | Current run of matches conceded in |
| `url` | string | The page on matchdaynightly.com that shows this row |

## table-history

The table after every match of every club: position, points, goals for and against, and cumulative expected points where we can compute them.

| column | type | description |
|---|---|---|
| `competition` | string | Premier League or Championship |
| `club` | string | Club name |
| `played` | integer | Matches played |
| `position` | integer | League position |
| `points` | integer | League points |
| `goals_for` | integer | Goals scored |
| `goals_against` | integer | Goals conceded |
| `expected_points` | number | Simulations: mean final points. Table history: cumulative points expected from chance quality. Fantasy: expected Fantasy points |

## head-to-head

The league head-to-head record of every pair of this season's clubs, since 1993/94: matches, wins, draws, goals, first and last meeting.

| column | type | description |
|---|---|---|
| `club_a` | string | First club of the pair |
| `club_b` | string | Second club of the pair |
| `played` | integer | Matches played |
| `a_wins` | integer | Wins of club A |
| `draws` | integer | Draws |
| `b_wins` | integer | Wins of club B |
| `a_goals` | integer | Goals of club A |
| `b_goals` | integer | Goals of club B |
| `first_meeting` | string | First league meeting in the data |
| `last_meeting` | string | Latest league meeting |
| `since_season` | integer | First season the count includes (1993 = 1993/94) |

## milestones

Milestones reached in the last fortnight and coming up: career and club totals of players, clubs and managers, open streaks and age records, each with the season our count starts from and a 1 to 100 significance score.

| column | type | description |
|---|---|---|
| `who` | string | player, club or manager |
| `name` | string | Name |
| `club` | string | Club name |
| `competition` | string | Premier League or Championship |
| `kind` | string | predictions: 'before kick-off' = a real pre-match call, 'reconstructed' = rebuilt afterwards from that morning's ratings; simulations: 'made that day' or 'reconstructed'; milestones: career, club, streak or record |
| `stat` | string | What is counted (goals, apps, wins ...) |
| `milestone` | string | The milestone in words |
| `value` | integer | The count today |
| `target` | integer | The mark being approached or reached |
| `to_go` | integer | How many short of the target |
| `status` | string | played, live, scheduled or postponed (matches); upcoming, reached or active (milestones) |
| `reached_on` | string | Date the mark was reached |
| `significance` | integer | 1 to 100: how notable the milestone is (an ordering score, not a probability) |
| `counted_from_season` | integer | First season our count includes (start year) |
| `whole_career` | boolean | True when the count certainly covers the whole career |
| `url` | string | The page on matchdaynightly.com that shows this row |

## referees

Referee records computed from the match records: matches, yellow and red cards, penalties awarded, per-match rates and home/draw/away results, by competition and season (season 0 = every season we hold).

| column | type | description |
|---|---|---|
| `referee` | string | Referee |
| `competition` | string | Premier League or Championship |
| `season` | integer | Season by its start year (2026 = 2026/27); 0 = every season held (referees) |
| `matches` | integer | Number of matches |
| `matches_with_cards_data` | integer | Matches with card detail loaded |
| `yellow_cards` | integer | Yellow cards (shown by the referee; squads: received by the player) |
| `red_cards` | integer | Red cards shown (straight and second yellow) |
| `second_yellows` | integer | Second-yellow dismissals |
| `straight_reds` | integer | Straight red cards |
| `penalties` | integer | Penalties awarded |
| `yellows_per_match` | number | Yellow cards per match |
| `reds_per_match` | number | Red cards per match |
| `penalties_per_match` | number | Penalties per match |
| `goals_per_match` | number | Goals per match in the referee's matches |
| `home_wins` | integer | Home wins |
| `draws` | integer | Draws |
| `away_wins` | integer | Away wins |
| `first_match` | string | First match in the data (manager spells: first league match of the spell) |
| `last_match` | string | Latest match in the data (manager spells: last league match of the spell) |
| `url` | string | The page on matchdaynightly.com that shows this row |

## fantasy-expected-points

Our Fantasy Premier League projections for the coming gameweeks: expected points and ceiling, expected minutes, chance of playing, model expected goals and assists, clean-sheet probability.

| column | type | description |
|---|---|---|
| `gameweek` | integer | Fantasy Premier League gameweek (empty when the row is not a single gameweek) |
| `gameweeks_ahead` | integer | 1 = the next gameweek, 2 = the one after ... |
| `player` | string | Player |
| `club` | string | Club name |
| `position` | string | League position |
| `expected_points` | number | Simulations: mean final points. Table history: cumulative points expected from chance quality. Fantasy: expected Fantasy points |
| `ceiling` | number | A good-day outcome for the player's Fantasy points |
| `expected_minutes` | integer | Minutes the model expects |
| `p_plays` | number | Probability of playing at all |
| `p_60_minutes` | number | Probability of playing 60 minutes or more |
| `model_goals` | number | Goals the model expects from the player |
| `model_assists` | number | Assists the model expects from the player |
| `p_clean_sheet` | number | Probability of a clean sheet |
| `model` | string | Model version |
| `url` | string | The page on matchdaynightly.com that shows this row |

## match-xg

Our shot-quality model summed per match, current season, both divisions: one row per played match with model expected goals for each side, with and without penalties (no shot coordinates or shot counts).

| column | type | description |
|---|---|---|
| `match_id` | integer | Match id (official Premier League / Opta id) |
| `competition` | string | Premier League or Championship |
| `season` | integer | Season by its start year (2026 = 2026/27); 0 = every season held (referees) |
| `date_uk` | string | Match date in the United Kingdom |
| `matchweek` | integer | Matchweek (round of league fixtures) |
| `home` | string | Home club |
| `away` | string | Away club |
| `home_score` | integer | Home goals at full time |
| `away_score` | integer | Away goals at full time |
| `home_model_xg` | number | Home side's expected goals from our shot-quality model (sum over its shots; penalties at 0.83) |
| `away_model_xg` | number | Away side's expected goals from our shot-quality model |
| `home_model_xg_non_penalty` | number | Home side's model expected goals without penalties |
| `away_model_xg_non_penalty` | number | Away side's model expected goals without penalties |
| `xg_model` | string | Version of our shot-quality model (mn-shot-1: logistic regression on distance, goal angle, header, situation) |
| `url` | string | The page on matchdaynightly.com that shows this row |

## player-xg

Our shot-quality model summed per player and club, current season, both divisions: model expected goals with and without penalties, goals and penalty goals from the same matches, goals minus model expected goals.

| column | type | description |
|---|---|---|
| `competition` | string | Premier League or Championship |
| `season` | integer | Season by its start year (2026 = 2026/27); 0 = every season held (referees) |
| `player` | string | Player |
| `club` | string | Club name |
| `matches_with_a_shot` | integer | Matches in which the player had at least one shot in our archive |
| `model_xg` | number | Expected goals from our shot-quality model, summed over the player's shots |
| `model_xg_non_penalty` | number | The same without penalties |
| `goals` | integer | Goals scored |
| `penalty_goals` | integer | Goals from penalties |
| `goals_minus_model_xg` | number | Goals minus model expected goals (positive = more goals than the chances were worth) |
| `url` | string | The page on matchdaynightly.com that shows this row |

## shot-model

Our shot-quality model as a table: for each situation, body part and distance band, the mean model probability that a shot becomes a goal, with the number of shots and goals in our current-season archive it is checked against.

| column | type | description |
|---|---|---|
| `situation` | string | open play, fast break, set piece (corners and indirect free kicks), direct free kick or penalty |
| `body_part` | string | foot or head |
| `distance_from_m` | integer | Lower edge of the distance band, metres from the centre of the goal |
| `distance_to_m` | integer | Upper edge of the distance band in metres (empty = no upper limit) |
| `model_xg_mean` | number | Mean probability our model gives a shot in this cell |
| `shots_in_archive` | integer | Shots of the current season in this cell |
| `goals_in_archive` | integer | Of those, goals |
| `conversion_in_archive` | number | Goals divided by shots in the cell, to compare with the model |
| `season` | integer | Season by its start year (2026 = 2026/27); 0 = every season held (referees) |
| `xg_model` | string | Version of our shot-quality model (mn-shot-1: logistic regression on distance, goal angle, header, situation) |

## ratings-by-season

Our club ratings summed up by season since 1993/94: one row per club and season with Elo at the start, at the end, peak and low, end-of-season attack, defence and power, and league matches played (every club starts 1993/94 at 1500, a seed rather than a measurement).

| column | type | description |
|---|---|---|
| `season` | integer | Season by its start year (2026 = 2026/27); 0 = every season held (referees) |
| `competition` | string | Premier League or Championship |
| `club` | string | Club name |
| `elo_start` | number | Elo before the club's first league match of the season |
| `elo_end` | number | Elo after its last league match of the season (so far, for the season in progress) |
| `elo_change_season` | number | Elo at the end minus Elo at the start |
| `elo_peak` | number | Highest Elo during the season |
| `elo_low` | number | Lowest Elo during the season |
| `attack_end` | number | Attack rating at the end of the season (goals scored against an average Premier League side on neutral ground) |
| `defence_end` | number | Defence rating at the end of the season (goals conceded; lower is better) |
| `power_end` | number | Attack minus defence at the end of the season |
| `matches_played` | integer | League matches played that season at that date |
| `last_rating_date` | string | Date of the club's last rating of the season |

## match-elo

Every league match with a full-time score since 2010/11 (Premier League; Championship from 2018/19 where held) with both clubs' Elo before kick-off and after the final whistle and the change the result caused.

| column | type | description |
|---|---|---|
| `match_id` | integer | Match id (official Premier League / Opta id) |
| `competition` | string | Premier League or Championship |
| `season` | integer | Season by its start year (2026 = 2026/27); 0 = every season held (referees) |
| `date_uk` | string | Match date in the United Kingdom |
| `home` | string | Home club |
| `away` | string | Away club |
| `home_score` | integer | Home goals at full time |
| `away_score` | integer | Away goals at full time |
| `home_elo_before` | number | Home club's Elo before kick-off (its last rating before the match day) |
| `away_elo_before` | number | Away club's Elo before kick-off |
| `home_elo_after` | number | Home club's Elo after the matches of that day |
| `away_elo_after` | number | Away club's Elo after the matches of that day |
| `home_elo_change` | number | Home club's Elo change on the match day |
| `away_elo_change` | number | Away club's Elo change on the match day |
| `url` | string | The page on matchdaynightly.com that shows this row |

## final-tables

The final league table of every completed season since 1993/94, both divisions, rebuilt by us from the results: one row per club and season with position, record, goals and points (official points deductions applied where we hold them).

| column | type | description |
|---|---|---|
| `season` | integer | Season by its start year (2026 = 2026/27); 0 = every season held (referees) |
| `competition` | string | Premier League or Championship |
| `position` | integer | League position |
| `club` | string | Club name |
| `played` | integer | Matches played |
| `won` | integer | Wins |
| `drawn` | integer | Draws |
| `lost` | integer | Defeats |
| `goals_for` | integer | Goals scored |
| `goals_against` | integer | Goals conceded |
| `goal_difference` | integer | Goals scored minus goals conceded |
| `points` | integer | League points |
| `points_deducted` | integer | Points deducted by the league |

## all-time-table

The all-time league table since 1993/94, one per division: one row per club with seasons, record, goals, points, titles and best finish (the season in progress included).

| column | type | description |
|---|---|---|
| `competition` | string | Premier League or Championship |
| `all_time_rank` | integer | Rank in the all-time table of the division (points, then goal difference, then goals) |
| `club` | string | Club name |
| `seasons` | integer | Seasons in the division in the data |
| `first_season` | integer | First season in the data (start year) |
| `last_season` | integer | Latest season in the data (start year) |
| `played` | integer | Matches played |
| `won` | integer | Wins |
| `drawn` | integer | Draws |
| `lost` | integer | Defeats |
| `goals_for` | integer | Goals scored |
| `goals_against` | integer | Goals conceded |
| `goal_difference` | integer | Goals scored minus goals conceded |
| `points` | integer | League points |
| `titles` | integer | Seasons finished first |
| `best_finish` | integer | Best final position |
| `best_finish_season` | integer | Season of the best final position (the first time) |

## season-outcomes

Who won, who went up and who went down, every season since 1993/94: one row per season with the Premier League champion and runner-up, the clubs relegated from it, the winner of the second tier (the Championship since 2004/05) and the clubs promoted to and relegated from it, as names.

| column | type | description |
|---|---|---|
| `season` | integer | Season by its start year (2026 = 2026/27); 0 = every season held (referees) |
| `premier_league_champion` | string | Premier League champion |
| `champion_points` | integer | Champion's points |
| `premier_league_runner_up` | string | Premier League runner-up |
| `relegated_from_premier_league` | string | Clubs relegated from the Premier League, separated by ; |
| `promoted_to_premier_league` | string | Clubs promoted to the Premier League, separated by ; |
| `championship_winner` | string | Championship winner (second tier) |
| `relegated_from_championship` | string | Clubs relegated from the Championship, separated by ; |
| `promoted_to_championship` | string | Clubs promoted to the Championship from the third tier, separated by ; |

## results-archive

Every league match of the past seasons we hold from the official match feed (Premier League since 2010/11, Championship 2018/19 to 2025/26 with gaps): date, clubs, full-time and half-time score, ground, attendance, referee, red cards and, in the Premier League, both managers.

| column | type | description |
|---|---|---|
| `match_id` | integer | Match id (official Premier League / Opta id) |
| `competition` | string | Premier League or Championship |
| `season` | integer | Season by its start year (2026 = 2026/27); 0 = every season held (referees) |
| `matchweek` | integer | Matchweek (round of league fixtures) |
| `date_uk` | string | Match date in the United Kingdom |
| `kickoff_utc` | string | Kick-off, UTC, ISO 8601 |
| `home` | string | Home club |
| `away` | string | Away club |
| `home_score` | integer | Home goals at full time |
| `away_score` | integer | Away goals at full time |
| `half_time_home` | integer | Home goals at half-time |
| `half_time_away` | integer | Away goals at half-time |
| `ground` | string | Stadium |
| `attendance` | integer | Attendance |
| `referee` | string | Referee |
| `home_red_cards` | integer | Red cards of the home side |
| `away_red_cards` | integer | Red cards of the away side |
| `home_manager` | string | Home manager on the official match sheet (Premier League) |
| `away_manager` | string | Away manager on the official match sheet (Premier League) |
| `url` | string | The page on matchdaynightly.com that shows this row |

## goals

Every league goal with its minute in the matches whose events add up to the final score (Premier League since 2010/11, Championship this season): club credited, opponent, minute, half, scorer and kind (goal, penalty, own goal).

| column | type | description |
|---|---|---|
| `match_id` | integer | Match id (official Premier League / Opta id) |
| `competition` | string | Premier League or Championship |
| `season` | integer | Season by its start year (2026 = 2026/27); 0 = every season held (referees) |
| `date_uk` | string | Match date in the United Kingdom |
| `club` | string | Club name |
| `opponent` | string | Opponent |
| `venue` | string | home or away (club-season-splits: also all = every match) |
| `minute` | integer | Minute of the match, stoppage time added (a goal in the 3rd minute of first-half stoppage time is 48 with half 1) |
| `half` | integer | 1 = first half, 2 = second half |
| `scorer` | string | Scorer (for an own goal, the player who put it in his own net) |
| `goal_kind` | string | goal (not a penalty), penalty or own goal; the club column is always the club credited with the goal |
| `url` | string | The page on matchdaynightly.com that shows this row |

## cards

Every yellow and red card in the league matches with event detail (Premier League since 2010/11, Championship this season): club, opponent, minute, half, player and card (yellow, second yellow, red).

| column | type | description |
|---|---|---|
| `match_id` | integer | Match id (official Premier League / Opta id) |
| `competition` | string | Premier League or Championship |
| `season` | integer | Season by its start year (2026 = 2026/27); 0 = every season held (referees) |
| `date_uk` | string | Match date in the United Kingdom |
| `club` | string | Club name |
| `opponent` | string | Opponent |
| `venue` | string | home or away (club-season-splits: also all = every match) |
| `minute` | integer | Minute of the match, stoppage time added (a goal in the 3rd minute of first-half stoppage time is 48 with half 1) |
| `half` | integer | 1 = first half, 2 = second half |
| `player` | string | Player |
| `card` | string | yellow, second yellow (the sending-off of a second yellow) or red (straight) |
| `url` | string | The page on matchdaynightly.com that shows this row |

## goal-times

When clubs score and concede, by season since 2010/11 (Premier League; Championship this season): one row per club and season with goals for and against in each 15-minute band, stoppage time counted apart.

| column | type | description |
|---|---|---|
| `competition` | string | Premier League or Championship |
| `season` | integer | Season by its start year (2026 = 2026/27); 0 = every season held (referees) |
| `club` | string | Club name |
| `matches` | integer | Number of matches |
| `goals_for_0_15` | integer | Goals scored in minutes 1-15 |
| `goals_for_16_30` | integer | Goals scored in minutes 16-30 |
| `goals_for_31_45` | integer | Goals scored in minutes 31-45 |
| `goals_for_45plus` | integer | Goals scored in first-half stoppage time |
| `goals_for_46_60` | integer | Goals scored in minutes 46-60 |
| `goals_for_61_75` | integer | Goals scored in minutes 61-75 |
| `goals_for_76_90` | integer | Goals scored in minutes 76-90 |
| `goals_for_90plus` | integer | Goals scored in second-half stoppage time |
| `goals_against_0_15` | integer | Goals conceded in minutes 1-15 |
| `goals_against_16_30` | integer | Goals conceded in minutes 16-30 |
| `goals_against_31_45` | integer | Goals conceded in minutes 31-45 |
| `goals_against_45plus` | integer | Goals conceded in first-half stoppage time |
| `goals_against_46_60` | integer | Goals conceded in minutes 46-60 |
| `goals_against_61_75` | integer | Goals conceded in minutes 61-75 |
| `goals_against_76_90` | integer | Goals conceded in minutes 76-90 |
| `goals_against_90plus` | integer | Goals conceded in second-half stoppage time |

## game-state

How clubs handle the score, by season since 2010/11 (Premier League; Championship this season), from the order of the goals: record after scoring first and after conceding first, points won from losing positions and dropped from winning positions, matches led and trailed.

| column | type | description |
|---|---|---|
| `competition` | string | Premier League or Championship |
| `season` | integer | Season by its start year (2026 = 2026/27); 0 = every season held (referees) |
| `club` | string | Club name |
| `matches` | integer | Number of matches |
| `goalless_draws` | integer | Matches that ended 0-0 |
| `scored_first` | integer | Matches in which the club scored the first goal |
| `scored_first_won` | integer | Of those, won |
| `scored_first_drawn` | integer | Of those, drawn |
| `scored_first_lost` | integer | Of those, lost |
| `conceded_first` | integer | Matches in which the club conceded the first goal |
| `conceded_first_won` | integer | Of those, won |
| `conceded_first_drawn` | integer | Of those, drawn |
| `conceded_first_lost` | integer | Of those, lost |
| `matches_led` | integer | Matches in which the club was ahead at some point |
| `matches_trailed` | integer | Matches in which the club was behind at some point |
| `won_from_behind` | integer | Matches won after being behind |
| `drawn_from_behind` | integer | Matches drawn after being behind |
| `points_won_from_losing_positions` | integer | Points won in matches in which the club was behind at some point |
| `lost_from_ahead` | integer | Matches lost after being ahead |
| `drawn_from_ahead` | integer | Matches drawn after being ahead |
| `points_dropped_from_winning_positions` | integer | Points not won (3 minus points) in matches in which the club was ahead at some point |

## half-time-full-time

Half-time against full-time, by club and season for every season we hold: record when leading, level and trailing at half-time (wins, draws, defeats), from the official half-time and full-time scores.

| column | type | description |
|---|---|---|
| `competition` | string | Premier League or Championship |
| `season` | integer | Season by its start year (2026 = 2026/27); 0 = every season held (referees) |
| `club` | string | Club name |
| `matches` | integer | Number of matches |
| `led_at_half_time_won` | integer | Ahead at half-time, won |
| `led_at_half_time_drawn` | integer | Ahead at half-time, drawn |
| `led_at_half_time_lost` | integer | Ahead at half-time, lost |
| `level_at_half_time_won` | integer | Level at half-time, won |
| `level_at_half_time_drawn` | integer | Level at half-time, drawn |
| `level_at_half_time_lost` | integer | Level at half-time, lost |
| `trailed_at_half_time_won` | integer | Behind at half-time, won |
| `trailed_at_half_time_drawn` | integer | Behind at half-time, drawn |
| `trailed_at_half_time_lost` | integer | Behind at half-time, lost |

## club-season-splits

Home, away and overall records of every club in every season we hold (Premier League since 2010/11, Championship seasons since 2018/19): one row per club, season and venue with record, goals, points per match, clean sheets, matches both sides scored, three-goal matches and half-time record.

| column | type | description |
|---|---|---|
| `competition` | string | Premier League or Championship |
| `season` | integer | Season by its start year (2026 = 2026/27); 0 = every season held (referees) |
| `club` | string | Club name |
| `venue` | string | home or away (club-season-splits: also all = every match) |
| `played` | integer | Matches played |
| `won` | integer | Wins |
| `drawn` | integer | Draws |
| `lost` | integer | Defeats |
| `goals_for` | integer | Goals scored |
| `goals_against` | integer | Goals conceded |
| `points` | integer | League points |
| `points_per_match` | number | Points per match |
| `clean_sheets` | integer | Matches without conceding |
| `failed_to_score` | integer | Matches without scoring |
| `both_scored` | integer | Matches in which both sides scored |
| `three_plus_goals` | integer | Matches with three or more goals in total |
| `half_time_goals_for` | integer | Goals scored in first halves |
| `half_time_goals_against` | integer | Goals conceded in first halves |
| `half_time_leads` | integer | Matches ahead at half-time |
| `half_time_level` | integer | Matches level at half-time |

## referee-clubs

Every referee with every club since 2010/11 (Premier League; Championship seasons we hold): matches, the club's wins, draws and defeats, and the yellow and red cards the club received where the events are held.

| column | type | description |
|---|---|---|
| `referee` | string | Referee |
| `club` | string | Club name |
| `competitions` | string | Competitions in which the pair met, separated by ; |
| `first_season` | integer | First season in the data (start year) |
| `last_season` | integer | Latest season in the data (start year) |
| `matches` | integer | Number of matches |
| `club_won` | integer | The club's wins with this referee |
| `club_drawn` | integer | The club's draws with this referee |
| `club_lost` | integer | The club's defeats with this referee |
| `matches_with_cards_data` | integer | Matches with card detail loaded |
| `club_yellow_cards` | integer | Yellow cards the club received from this referee (matches with card detail only) |
| `club_red_cards` | integer | Red cards the club received from this referee (matches with card detail only) |
| `club_yellows_per_match` | number | Yellow cards the club received per match with card detail |

## grounds

Every ground that hosted a Premier League or Championship home league match since 2010/11: name, city, coordinates (Wikidata, CC0), home clubs, first and last league match, home record and average and record league attendance.

| column | type | description |
|---|---|---|
| `ground` | string | Stadium |
| `city` | string | City |
| `latitude` | number | Latitude (Wikidata P625, CC0) |
| `longitude` | number | Longitude (Wikidata P625, CC0) |
| `wikidata_id` | string | Wikidata item of the ground |
| `home_clubs` | string | Clubs that played home league matches there since 2010/11, separated by ; |
| `current_ground` | boolean | True when a club of this season plays its home matches there |
| `opened` | integer | Year the ground opened, when known |
| `closed` | integer | Year the ground closed, when it has |
| `capacity` | integer | Stadium capacity |
| `first_league_match` | string | First home league match there in the data (since 2010/11) |
| `last_league_match` | string | Latest home league match there in the data |
| `league_matches` | integer | Home league matches there in the data |
| `home_won` | integer | Home wins |
| `home_drawn` | integer | Home draws |
| `home_lost` | integer | Home defeats |
| `home_goals_for` | integer | Goals scored at home |
| `home_goals_against` | integer | Goals conceded at home |
| `home_points_per_match` | number | Points per match of the home side |
| `matches_with_attendance` | integer | Matches with a reported attendance |
| `average_attendance` | integer | Mean reported attendance |
| `record_attendance` | integer | Highest reported league attendance in the data |
| `record_attendance_date` | string | Date of that match |
| `url` | string | The page on matchdaynightly.com that shows this row |

## attendances

League attendance by ground, home club and season since 2010/11: matches, matches with a reported crowd, average crowd and home record (attendance is thin for the Championship before 2025/26).

| column | type | description |
|---|---|---|
| `ground` | string | Stadium |
| `season` | integer | Season by its start year (2026 = 2026/27); 0 = every season held (referees) |
| `competition` | string | Premier League or Championship |
| `home_club` | string | Home club |
| `matches` | integer | Number of matches |
| `matches_with_attendance` | integer | Matches with a reported attendance |
| `average_attendance` | integer | Mean reported attendance |
| `home_won` | integer | Home wins |
| `home_drawn` | integer | Home draws |
| `home_lost` | integer | Home defeats |
| `home_points_per_match` | number | Points per match of the home side |

## squads

Every Premier League squad since 2010/11, from the team sheets and match events: one row per player, club and season with times named, appearances, starts, minutes, goals, yellow and red cards, starts as captain, first and last appearance, age on 1 September.

| column | type | description |
|---|---|---|
| `competition` | string | Premier League or Championship |
| `season` | integer | Season by its start year (2026 = 2026/27); 0 = every season held (referees) |
| `club` | string | Club name |
| `player` | string | Player |
| `player_position` | string | Player's position (Goalkeeper, Defender, Midfielder, Forward) |
| `nationality` | string | Nationality as given by the official feed |
| `age_on_1_september` | number | Age in years on 1 September of the season's start year |
| `times_named` | integer | League matches in the matchday squad (bench included) |
| `appearances` | integer | League appearances (started or came on) |
| `starts` | integer | League starts |
| `minutes` | integer | League minutes played (squads: official where held, otherwise from substitutions and dismissals; percentiles: minutes in the season) |
| `matches_with_estimated_minutes` | integer | Appearances whose minutes come from substitutions and dismissals, not the official count |
| `goals` | integer | Goals scored |
| `yellow_cards` | integer | Yellow cards (shown by the referee; squads: received by the player) |
| `red_cards` | integer | Red cards shown (straight and second yellow) |
| `starts_as_captain` | integer | Starts with the armband |
| `first_appearance` | string | First appearance of the season for the club |
| `last_appearance` | string | Latest appearance of the season for the club |
| `url` | string | The page on matchdaynightly.com that shows this row |

## squad-profiles

The make-up of every Premier League squad since 2010/11: players used, minutes-weighted age, share of minutes by age band, nationalities, and the share of minutes from players kept from the previous season.

| column | type | description |
|---|---|---|
| `competition` | string | Premier League or Championship |
| `season` | integer | Season by its start year (2026 = 2026/27); 0 = every season held (referees) |
| `club` | string | Club name |
| `matches_with_team_sheets` | integer | League matches of the club with a team sheet in the data |
| `players_used` | integer | Players who made at least one appearance |
| `named_but_unused` | integer | Players named in a squad who never came on |
| `minutes_weighted_age` | number | Average age on 1 September, weighted by minutes played |
| `minutes_share_age_under_21` | number | Share of minutes played by players under 21 |
| `minutes_share_age_21_24` | number | Share of minutes played by players aged 21 to 24 |
| `minutes_share_age_25_28` | number | Share of minutes played by players aged 25 to 28 |
| `minutes_share_age_29_32` | number | Share of minutes played by players aged 29 to 32 |
| `minutes_share_age_33_plus` | number | Share of minutes played by players aged 33 or more |
| `nationalities` | integer | Different nationalities among the players used |
| `different_scorers` | integer | Players with at least one league goal |
| `ever_present_players` | integer | Players who appeared in every match with a team sheet |
| `minutes_share_kept_from_previous_season` | number | Share of minutes played by players who also played for the club the season before (when we hold both seasons) |
| `new_players_used` | integer | Players used who did not play for the club the season before |
| `players_gone_from_previous_season` | integer | Players of the season before who did not play for the club this season |
| `managers` | string | Managers on the official match sheets that season, separated by ; |
| `url` | string | The page on matchdaynightly.com that shows this row |

## player-percentiles

Our player percentiles for the current season (players with at least 30% of the available minutes): one row per player and statistic with the percentile against the same position and against every outfield player; 100 is always best. Underlying values are not included.

| column | type | description |
|---|---|---|
| `competition` | string | Premier League or Championship |
| `season` | integer | Season by its start year (2026 = 2026/27); 0 = every season held (referees) |
| `player` | string | Player |
| `club` | string | Club name |
| `player_position` | string | Player's position (Goalkeeper, Defender, Midfielder, Forward) |
| `minutes` | integer | League minutes played (squads: official where held, otherwise from substitutions and dismissals; percentiles: minutes in the season) |
| `stat_key` | string | Statistic key (stable identifier) |
| `stat_label` | string | Statistic in words |
| `stat_group` | string | Family of the statistic |
| `percentile_position` | number | Percentile against players of the same position with enough minutes (100 = best) |
| `percentile_all` | number | Percentile against every player with enough minutes (100 = best) |
| `url` | string | The page on matchdaynightly.com that shows this row |

## player-similarity

Our player similarity for the current season: for every player with enough minutes, the ten most similar players in the same division by statistical profile, with a 0 to 100 similarity score and the statistics they share most.

| column | type | description |
|---|---|---|
| `competition` | string | Premier League or Championship |
| `season` | integer | Season by its start year (2026 = 2026/27); 0 = every season held (referees) |
| `player` | string | Player |
| `club` | string | Club name |
| `player_position` | string | Player's position (Goalkeeper, Defender, Midfielder, Forward) |
| `similarity_rank` | integer | 1 = the most similar player, 2 = the next ... |
| `similar_player` | string | The similar player |
| `similar_player_club` | string | The similar player's club |
| `similarity` | number | Similarity score, 0 to 100 (100 = identical profile) |
| `distance` | number | Distance between the two statistical profiles (lower = closer) |
| `shared_stats` | string | Statistic keys the two players share most, separated by ; |
| `url` | string | The page on matchdaynightly.com that shows this row |

## manager-spells

Every manager spell we can date since 2010/11 (official match sheets in the Premier League, Wikidata in the Championship): manager, club, first and last league match, record, points per match, and our model's expected points per match from the Elo of both clubs.

| column | type | description |
|---|---|---|
| `manager` | string | Manager |
| `club` | string | Club name |
| `first_match` | string | First match in the data (manager spells: first league match of the spell) |
| `last_match` | string | Latest match in the data (manager spells: last league match of the spell) |
| `current` | boolean | True when the spell is still going |
| `source` | string | Where the spell comes from: official match sheets (Premier League), Wikidata (Championship, can be incomplete) or the club profile |
| `started_mid_season` | boolean | True when the spell began during a season |
| `matches` | integer | Number of matches |
| `won` | integer | Wins |
| `drawn` | integer | Draws |
| `lost` | integer | Defeats |
| `goals_for` | integer | Goals scored |
| `goals_against` | integer | Goals conceded |
| `points` | integer | League points |
| `points_per_match` | number | Points per match |
| `model_expected_points_per_match` | number | Points per match our Elo model expected from the same matches (strength of both clubs and home advantage) |
| `points_above_expected_per_match` | number | Points per match minus the points our Elo model expected |
| `url` | string | The page on matchdaynightly.com that shows this row |

## fantasy-model-record

The track record of our Fantasy Premier League projections: one row per scope (all, made before the deadline, reconstructed, each position, each gameweek) with error, bias and rank correlation of the projected points against two naive baselines.

| column | type | description |
|---|---|---|
| `scope` | string | What the row covers. Prediction record: all matches, clubs with history, a competition or a season. Fantasy model record: all, made before the deadline, reconstructed, a position or a gameweek |
| `gameweek` | integer | Fantasy Premier League gameweek (empty when the row is not a single gameweek) |
| `made` | string | before the deadline = projections made before the gameweek deadline; reconstructed = rebuilt afterwards from earlier data only |
| `player_gameweeks` | integer | Player-gameweeks scored |
| `mae` | number | Mean absolute error of the projected points |
| `rmse` | number | Root mean squared error of the projected points |
| `bias` | number | Mean projected minus mean actual points |
| `spearman` | number | Rank correlation between projected and actual points |
| `mean_expected_points` | number | Mean projected points |
| `mean_actual_points` | number | Mean actual points |
| `top20_mean_expected_points` | number | Mean projected points of the top 20 projections of each gameweek |
| `top20_mean_actual_points` | number | Mean actual points of those top 20 |
| `baseline_season_average_mae` | number | Error of the naive baseline: the player's average points so far |
| `baseline_season_average_spearman` | number | Rank correlation of that baseline |
| `baseline_recent_form_mae` | number | Error of the naive baseline: the player's recent form |
| `baseline_recent_form_spearman` | number | Rank correlation of that baseline |

## desk-index

The index of the Matchday Nightly Desk: one row per published piece with date, club, kind (report, preview ...), title and link. The articles themselves are not part of the open data.

| column | type | description |
|---|---|---|
| `published_utc` | string | Publication time, UTC |
| `club` | string | Club name |
| `competition` | string | Premier League or Championship |
| `piece_kind` | string | Rubric of the piece (report, preview ...) |
| `title` | string | Title of the piece |
| `match_id` | integer | Match id (official Premier League / Opta id) |
| `words` | integer | Length of the piece in words |
| `url` | string | The page on matchdaynightly.com that shows this row |

## match-weather

Weather at kick-off for every Premier League and Championship league match since 2010/11, from Open-Meteo (ERA5 reanalysis, CC BY 4.0, credit: Weather data by Open-Meteo.com): temperature, rain during the match, wind and gusts, WMO weather code, with the score.

| column | type | description |
|---|---|---|
| `competition` | string | Premier League or Championship |
| `season` | integer | Season by its start year (2026 = 2026/27); 0 = every season held (referees) |
| `date_uk` | string | Match date in the United Kingdom |
| `home` | string | Home club |
| `away` | string | Away club |
| `ground_slug` | string | Ground identifier (as in grounds on matchdaynightly.com/grounds) |
| `kickoff_utc` | string | Kick-off, UTC, ISO 8601 |
| `kickoff_time_known` | boolean | False when the kick-off time is not known and 15:00 UK time was assumed |
| `temperature_c` | number | Temperature at half-time, degrees Celsius (Open-Meteo) |
| `rain_mm` | number | Rain in the two hours of the match, millimetres (Open-Meteo) |
| `wind_kmh` | number | Mean wind at 10 m in the three hours from kick-off, km/h (Open-Meteo) |
| `gust_kmh` | string | Strongest gust in the three hours from kick-off, km/h (Open-Meteo) |
| `weather_code` | integer | Most severe WMO weather code in the match window (Open-Meteo) |
| `home_score` | integer | Home goals at full time |
| `away_score` | integer | Away goals at full time |
| `url` | string | The page on matchdaynightly.com that shows this row |
