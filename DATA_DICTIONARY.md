# Data dictionary: English Football Analytics Open Data (Matchday Nightly)

Version 2026.12.11. Machine-readable copy: `datapackage.json`. Probabilities are between 0 and 1. Empty cell = not available or not applicable.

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
| `scope` | string | What the row covers: all matches, clubs with history, a competition or a season |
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
| `venue` | string | home or away |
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
| `yellow_cards` | integer | Yellow cards shown |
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
| `first_match` | string | First match in the data |
| `last_match` | string | Latest match in the data |
| `url` | string | The page on matchdaynightly.com that shows this row |

## fantasy-expected-points

Our Fantasy Premier League projections for the coming gameweeks: expected points and ceiling, expected minutes, chance of playing, model expected goals and assists, clean-sheet probability.

| column | type | description |
|---|---|---|
| `gameweek` | integer | Fantasy Premier League gameweek |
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
