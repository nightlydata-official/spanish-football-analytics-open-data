# Data dictionary: Spanish Football Analytics Open Data (Chutazo)

Version 2026.12.30. Machine-readable copy: `datapackage.json`. An empty cell means unknown or not applicable.

## team-strength

What each club is worth to our model today: one rating that moves with every match, plus an attack and a defence factor.

Coverage: 2026/27. Rows: 42. Model: `match-1`.

| column | type | description |
|---|---|---|
| `team` | string | Club name |
| `team_id` | string | Stable club key |
| `league` | string | League name |
| `league_id` | string | Stable league key |
| `day` | date | Last day in the calculation |
| `rank` | integer | Place in our list for the league |
| `rating` | number | Strength: 1500 is the average club of that league, so it does not compare clubs of different leagues |
| `attack` | number | 1 is the league average; 1.20 means 20% more goals against the same opponents |
| `defence` | number | 1 is the league average; higher means fewer goals allowed to the same opponents |
| `change_30_days` | number | Rating points gained or lost in thirty days |
| `model_version` | string | Version of our model behind the row |
| `data_to` | date | Last match day included in the data |

## season-ratings

How strong each club was at the end of every season, and the peak it reached along the way.

Coverage: LaLiga 1993/94-2026/27; Segunda 1996/97-2026/27. Rows: 1364. Model: `match-1`.

| column | type | description |
|---|---|---|
| `team` | string | Club name |
| `team_id` | string | Stable club key |
| `league` | string | League name |
| `league_id` | string | Stable league key |
| `season` | integer | First year of the season: 2016 means 2016/17 |
| `rating_at_end` | number | Rating after the last match (latest match in the current season) |
| `peak_rating` | number | Highest rating of the season |
| `peak_day` | date | Day of the peak |
| `model_version` | string | Version of our model behind the row |
| `data_to` | date | Last match day included in the data |

## expected-points

Points that the chances created and allowed are worth on average, by our shot model. Only matches with shot data count. Segunda is not included.

Coverage: 2026/27. Rows: 20. Model: `shots-1`.

| column | type | description |
|---|---|---|
| `team` | string | Club name |
| `team_id` | string | Stable club key |
| `league` | string | League name |
| `league_id` | string | Stable league key |
| `matches` | integer | Matches with shot data |
| `points` | integer | Real points in those matches |
| `expected_points` | number | Points those chances are worth on average |
| `difference` | number | Real points minus expected points |
| `xg_for` | number | Value of the club's shots |
| `xg_against` | number | Value of the opponents' shots |
| `model_version` | string | Version of our model behind the row |
| `data_to` | date | Last match day included in the data |

## streaks

Ten kinds of streak for each club: the one still open and the longest of this league season.

Coverage: 2026/27. Rows: 420.

| column | type | description |
|---|---|---|
| `team` | string | Club name |
| `team_id` | string | Stable club key |
| `league` | string | League name |
| `league_id` | string | Stable league key |
| `streak` | string | What repeats |
| `open` | integer | Matches in the streak still running; 0 if it has ended |
| `longest` | integer | Longest of the season |
| `from` | string | First day of the longest |
| `to` | string | Last day of the longest |
| `data_to` | date | Last match day included in the data |

## rare-performances

The most unusual combinations of the season: how often they had been seen before, and among how many performances. It names what makes the combination, not the figures.

Coverage: LaLiga 1993/94-2026/27; Segunda 2026/27. Rows: 55.

| column | type | description |
|---|---|---|
| `name` | string | Player, or club when the rarity is a team one |
| `team` | string | Club name |
| `team_id` | string | Stable club key |
| `league` | string | League name |
| `league_id` | string | Stable league key |
| `date` | date | Day of the match |
| `items` | string | What together makes it rare |
| `seen_before` | integer | How many times it had happened |
| `performances_checked` | integer | How many performances were searched |
| `since_season` | integer | First season counted |
| `rarity` | number | Rarity score: higher is rarer |
| `data_to` | date | Last match day included in the data |

## schedule-difficulty

How hard the next five league matches are, from 1 (easy) to 5 (very hard), from opponent strength and venue.

Coverage: 2026/27. Rows: 42.

| column | type | description |
|---|---|---|
| `team` | string | Club name |
| `team_id` | string | Stable club key |
| `league` | string | League name |
| `league_id` | string | Stable league key |
| `matches` | integer | Coming matches counted |
| `difficulty_avg` | number | Average, 1 to 5 |
| `difficulty_for_attack` | number | How hard it will be to score, 1 to 5 |
| `difficulty_for_defence` | number | How hard it will be to keep a clean sheet, 1 to 5 |
| `hard_matches` | integer | Matches rated 4 or more |
| `home_matches` | integer | How many are at home |
| `data_to` | date | Last match day included in the data |

## season-simulation

The season played out thousands of times by our model: final points and chances of each target. An empty cell means the model has not yet proved reliable for that target. 0 and 100 mean never and always in our runs, not a certainty.

Coverage: 2026/27. Rows: 42. Model: `match-1`.

| column | type | description |
|---|---|---|
| `team` | string | Club name |
| `team_id` | string | Stable club key |
| `league` | string | League name |
| `league_id` | string | Stable league key |
| `day` | date | Day of the calculation |
| `final_points_avg` | number | Average final points |
| `points_low` | integer | One run in ten ends below |
| `points_high` | integer | One run in ten ends above |
| `first_place_pct` | number | Chance of finishing first, % |
| `champions_league_pct` | number | Chance of a Champions League place, % |
| `promotion_pct` | number | Chance of promotion, % |
| `relegation_pct` | number | Chance of relegation, % |
| `model_version` | string | Version of our model behind the row |
| `data_to` | date | Last match day included in the data |

## model-record

How often the favourite won and how far off the model was. Backtest rows replay past seasons with only what was known before each match; live rows are forecasts published before kick-off and never changed.

Coverage: 2016/17-2026/27. Rows: 22. Model: `match-1`.

| column | type | description |
|---|---|---|
| `league` | string | League name |
| `league_id` | string | Stable league key |
| `season` | integer | First year of the season: 2016 means 2016/17 |
| `kind` | string | Backtest or live |
| `matches` | integer | Matches counted |
| `favourite_won_pct` | number | How often the likeliest result came in, % |
| `model_error` | number | Log loss: lower is better |
| `baseline_error` | number | Log loss of someone who only knows the averages |
| `model_version` | string | Version of our model behind the row |
| `data_to` | date | Last match day included in the data |

## upcoming-forecasts

Our probabilities for the league matches still to be played. They move as ratings move, and freeze at kick-off.

Coverage: 2026/27. Rows: 461. Model: `match-1`.

| column | type | description |
|---|---|---|
| `match_id` | string | Stable match key |
| `kickoff_utc` | datetime | Kick-off, UTC; empty while the time is not confirmed |
| `league` | string | League name |
| `league_id` | string | Stable league key |
| `home_team` | string | Home club |
| `home_team_id` | string | Stable key of home_team |
| `away_team` | string | Away club |
| `away_team_id` | string | Stable key of away_team |
| `p_home` | number | Probability of a home win, 0 to 1 |
| `p_draw` | number | Probability of a draw, 0 to 1 |
| `p_away` | number | Probability of an away win, 0 to 1 |
| `goals_expected_home` | number | Goals the model expects from the home side |
| `goals_expected_away` | number | Goals the model expects from the away side |
| `model_version` | string | Version of our model behind the row |
| `data_to` | date | Last match day included in the data |

## season-forecasts-checked

For every league match played this season, what the model gives using only what was known before that day, next to what happened. The forecast column says whether it was saved before kick-off or rebuilt later.

Coverage: 2026/27. Rows: 381. Model: `match-1`.

| column | type | description |
|---|---|---|
| `match_id` | string | Stable match key |
| `date` | date | Day of the match, local calendar |
| `league` | string | League name |
| `league_id` | string | Stable league key |
| `home_team` | string | Home club |
| `home_team_id` | string | Stable key of home_team |
| `away_team` | string | Away club |
| `away_team_id` | string | Stable key of away_team |
| `p_home` | number | Probability of a home win, 0 to 1 |
| `p_draw` | number | Probability of a draw, 0 to 1 |
| `p_away` | number | Probability of an away win, 0 to 1 |
| `outcome` | string | H home win, D draw, A away win |
| `p_of_outcome` | number | Probability we had given to what happened |
| `forecast` | string | Before: saved before kick-off and never touched; rebuilt: computed later with what was known that morning |
| `model_version` | string | Version of our model behind the row |
| `data_to` | date | Last match day included in the data |

## forecast-calibration

All home, draw and away probabilities of this season grouped by size: when the model says 30%, does it happen three times in ten? Includes forecasts rebuilt after the match.

Coverage: 2026/27. Rows: 14. Model: `match-1`.

| column | type | description |
|---|---|---|
| `league` | string | League name |
| `league_id` | string | Stable league key |
| `band` | string | Range of the forecast probability |
| `cases` | integer | Cases counted |
| `forecast_avg` | number | Average forecast in the band, % |
| `observed` | number | How often it happened, % |
| `model_version` | string | Version of our model behind the row |
| `data_to` | date | Last match day included in the data |

## fixture-difficulty

Each club's next ten league matches with a difficulty from 1 to 5.

Coverage: 2026/27. Rows: 420. Model: `match-1`.

| column | type | description |
|---|---|---|
| `team` | string | Club name |
| `team_id` | string | Stable club key |
| `league` | string | League name |
| `league_id` | string | Stable league key |
| `order` | integer | 1 is the next league match |
| `match_id` | string | Stable match key |
| `kickoff_utc` | datetime | Kick-off, UTC; empty while the time is not confirmed |
| `opponent` | string | Opponent |
| `opponent_id` | string | Stable key of opponent |
| `venue` | string | H home, A away |
| `difficulty` | number | 1 easy to 5 very hard |
| `basis` | string | Model: from our ratings; position: from the opponent's league place |
| `model_version` | string | Version of our model behind the row |
| `data_to` | date | Last match day included in the data |

## fixture-runs

Who has the toughest next three, five and ten league matches, and how much rest comes with them.

Coverage: 2026/27. Rows: 126. Model: `match-1`.

| column | type | description |
|---|---|---|
| `team` | string | Club name |
| `team_id` | string | Stable club key |
| `league` | string | League name |
| `league_id` | string | Stable league key |
| `next_matches` | integer | How many coming matches are in the window |
| `home_matches` | integer | How many are at home |
| `rank` | integer | 1 is the top value in the league; in Serie C fixture runs, in the group |
| `avg_rest_days` | number | Average days of rest before each match, where dates are certain |
| `basis` | string | Model: from our ratings; position: from the opponent's league place |
| `model_version` | string | Version of our model behind the row |
| `data_to` | date | Last match day included in the data |

## weekly-ratings

Every club's rating at the end of each week of the current season.

Coverage: 2026/27. Rows: 650. Model: `match-1`.

| column | type | description |
|---|---|---|
| `team` | string | Club name |
| `team_id` | string | Stable club key |
| `league` | string | League name |
| `league_id` | string | Stable league key |
| `week_start` | date | Monday of the week |
| `rating` | number | Our strength rating: 1500 is the average club of that league on that day, so it does not compare clubs of different leagues |
| `model_version` | string | Version of our model behind the row |
| `data_to` | date | Last match day included in the data |

## finishing-positions

Probability of each final position for each club, from thousands of simulated seasons. Positions below 0.1% are left out. LaLiga is not included.

Coverage: 2026/27. Rows: 361. Model: `match-1`.

| column | type | description |
|---|---|---|
| `team` | string | Club name |
| `team_id` | string | Stable club key |
| `league` | string | League name |
| `league_id` | string | Stable league key |
| `position` | integer | League position |
| `probability` | number | Probability, 0 to 1 |
| `model_version` | string | Version of our model behind the row |
| `data_to` | date | Last match day included in the data |

## simulation-calibration

The simulation run on past seasons from the same point of the year: what it said and what happened, by probability band.

Coverage: 1999/00-2025/26. Rows: 55. Model: `match-1`.

| column | type | description |
|---|---|---|
| `league` | string | League name |
| `league_id` | string | Stable league key |
| `target` | string | All, title, top places or relegation |
| `band` | string | Range of the forecast probability |
| `cases` | integer | Cases counted |
| `forecast_avg` | number | Average forecast in the band, % |
| `observed` | number | How often it happened, % |
| `model_version` | string | Version of our model behind the row |
| `data_to` | date | Last match day included in the data |

## schedule-so-far

How strong each club's opponents have been so far, and its points against what our ratings expected from those matches.

Coverage: 2026/27. Rows: 42. Model: `match-1`.

| column | type | description |
|---|---|---|
| `team` | string | Club name |
| `team_id` | string | Stable club key |
| `league` | string | League name |
| `league_id` | string | Stable league key |
| `matches` | integer | Matches counted |
| `opponents_rating` | number | Average rating of the opponents already met, on the day of each match |
| `rank` | integer | 1 is the top value in the league; in Serie C fixture runs, in the group |
| `points_per_match` | number | Points per match |
| `expected_points_per_match` | number | Points per match our ratings expected in the same matches |
| `difference` | number | First value minus second |
| `model_version` | string | Version of our model behind the row |
| `data_to` | date | Last match day included in the data |

## points-versus-goals

Every club season: points won, and the points those goals usually bring. A large positive gap is a season of narrow wins.

Coverage: LaLiga 1993/94-2026/27; Segunda 1996/97-2026/27. Rows: 1364.

| column | type | description |
|---|---|---|
| `team` | string | Club name |
| `team_id` | string | Stable club key |
| `league` | string | League name |
| `league_id` | string | Stable league key |
| `season` | integer | First year of the season: 2016 means 2016/17 |
| `matches` | integer | Matches counted |
| `points` | integer | Points won on the pitch, three for a win |
| `points_from_goals` | number | Points that the goals scored and conceded usually bring |
| `difference` | number | First value minus second |
| `data_to` | date | Last match day included in the data |

## league-balance

One row per league season: how far apart the clubs finished, on points won on the pitch at three per win.

Coverage: LaLiga 1993/94-2025/26; Segunda 1996/97-2025/26. Rows: 63.

| column | type | description |
|---|---|---|
| `league` | string | League name |
| `league_id` | string | Stable league key |
| `season` | integer | First year of the season: 2016 means 2016/17 |
| `clubs` | integer | Clubs in the league |
| `matches` | integer | Matches counted |
| `points_spread` | number | Standard deviation of points per match among clubs: lower means a tighter league |
| `gap_first_second` | integer | Points between first and second |
| `gap_first_last` | integer | Points between first and last |
| `data_to` | date | Last match day included in the data |

## home-advantage

Share of home wins, draws and away wins in every league season.

Coverage: LaLiga 1993/94-2025/26; Segunda 1996/97-2025/26. Rows: 63.

| column | type | description |
|---|---|---|
| `league` | string | League name |
| `league_id` | string | Stable league key |
| `season` | integer | First year of the season: 2016 means 2016/17 |
| `matches` | integer | Matches counted |
| `home_wins_pct` | number | Home wins, % |
| `draws_pct` | number | Draws, % |
| `away_wins_pct` | number | Away wins, % |
| `home_points_share` | number | Share of all points won by home sides, % |
| `data_to` | date | Last match day included in the data |

## half-time-to-full-time

What a lead at half-time turned into. Share is within the same half-time situation.

Coverage: LaLiga 1993/94-2026/27; Segunda 1996/97-2026/27. Rows: 18.

| column | type | description |
|---|---|---|
| `league` | string | League name |
| `league_id` | string | Stable league key |
| `since_season` | integer | First season counted |
| `half_time` | string | Who led at the break: H home, D level, A away |
| `outcome` | string | H home win, D draw, A away win |
| `matches` | integer | Matches counted |
| `share_pct` | number | Share of the total, % |
| `data_to` | date | Last match day included in the data |

## points-by-position

Points of the clubs that finished in each place, at three points per win, split by number of clubs in the league.

Coverage: LaLiga 1993/94-2025/26; Segunda 1996/97-2025/26. Rows: 84.

| column | type | description |
|---|---|---|
| `league` | string | League name |
| `league_id` | string | Stable league key |
| `clubs` | integer | Clubs in the league |
| `position` | integer | League position |
| `seasons` | integer | Seasons counted |
| `average` | number | Average |
| `lowest` | integer | Lowest value seen |
| `highest` | integer | Highest value seen |
| `data_to` | date | Last match day included in the data |

## leaders-at-each-stage

After each number of matches, how often the club on top went on to finish first. Finished seasons only.

Coverage: LaLiga 1993/94-2025/26; Segunda 1996/97-2025/26. Rows: 84.

| column | type | description |
|---|---|---|
| `league` | string | League name |
| `league_id` | string | Stable league key |
| `matches_played` | integer | League matches played at that point |
| `seasons` | integer | Seasons counted |
| `finished_first_pct` | number | Leaders at that point who finished first, % |
| `average_lead` | number | Average lead over second at that point, points |
| `data_to` | date | Last match day included in the data |

## after-ten-matches

Clubs grouped by their points after ten matches, and where they finished. Finished seasons only.

Coverage: LaLiga 1993/94-2025/26; Segunda 1996/97-2025/26. Rows: 53.

| column | type | description |
|---|---|---|
| `league` | string | League name |
| `league_id` | string | Stable league key |
| `points_after_10` | integer | Points after ten matches |
| `cases` | integer | Cases counted |
| `average_finish` | number | Average final position |
| `top_three_pct` | number | Finished in the top three, % |
| `bottom_three_pct` | number | Finished in the bottom three, % |
| `data_to` | date | Last match day included in the data |

## season-halves

Points in the first and second half of every finished club season, with the position at halfway and at the end.

Coverage: LaLiga 1993/94-2025/26; Segunda 1996/97-2025/26. Rows: 1322.

| column | type | description |
|---|---|---|
| `team` | string | Club name |
| `team_id` | string | Stable club key |
| `league` | string | League name |
| `league_id` | string | Stable league key |
| `season` | integer | First year of the season: 2016 means 2016/17 |
| `first_half_points` | integer | Points in the first half of the season |
| `second_half_points` | integer | Points in the second half of the season |
| `difference` | integer | First value minus second |
| `position_at_halfway` | integer | Position at halfway, from points on the pitch |
| `position_at_end` | integer | Final position, from points on the pitch |
| `data_to` | date | Last match day included in the data |

## rounds-on-top

After how many matches of each season a club was first. Ties on points are split by goal difference, then goals scored.

Coverage: LaLiga 1993/94-2026/27; Segunda 1996/97-2026/27. Rows: 300.

| column | type | description |
|---|---|---|
| `team` | string | Club name |
| `team_id` | string | Stable club key |
| `league` | string | League name |
| `league_id` | string | Stable league key |
| `season` | integer | First year of the season: 2016 means 2016/17 |
| `rounds_on_top` | integer | Match counts after which the club was first |
| `position_at_end` | integer | Final position, from points on the pitch |
| `data_to` | date | Last match day included in the data |

## league-archive-table

Every club in the archive, ranked by points per match at three points per win. At least 30 matches.

Coverage: LaLiga 1993/94-2026/27; Segunda 1996/97-2026/27. Rows: 142.

| column | type | description |
|---|---|---|
| `rank` | integer | 1 is the top value in the league; in Serie C fixture runs, in the group |
| `team` | string | Club name |
| `team_id` | string | Stable club key |
| `league` | string | League name |
| `league_id` | string | Stable league key |
| `since_season` | integer | First season counted |
| `seasons` | integer | Seasons counted |
| `matches` | integer | Matches counted |
| `points_per_match` | number | Points per match |
| `win_pct` | number | Matches won, % |
| `goal_difference_per_match` | number | Goal difference per match |
| `data_to` | date | Last match day included in the data |

## head-to-head

The balance between pairs of clubs that have met at least six times in the archive, all covered leagues together.

Coverage: LaLiga 1993/94-2026/27; Segunda 1996/97-2026/27. Rows: 1380.

| column | type | description |
|---|---|---|
| `team_a` | string | First club, alphabetical |
| `team_a_id` | string | Stable key of team_a |
| `team_b` | string | Second club |
| `team_b_id` | string | Stable key of team_b |
| `since_season` | integer | First season counted |
| `matches` | integer | Matches counted |
| `wins_a` | integer | Won by team_a |
| `draws` | integer | Draws |
| `wins_b` | integer | Won by team_b |
| `points_edge_a` | number | Points per match of team_a minus team_b in their meetings |
| `data_to` | date | Last match day included in the data |

## longest-runs

The 25 longest runs of each kind in each league, counted inside a single season.

Coverage: LaLiga 1993/94-2026/27; Segunda 1996/97-2026/27. Rows: 350.

| column | type | description |
|---|---|---|
| `league` | string | League name |
| `league_id` | string | Stable league key |
| `run` | string | What repeats |
| `rank` | integer | 1 is the top value in the league; in Serie C fixture runs, in the group |
| `team` | string | Club name |
| `team_id` | string | Stable club key |
| `season` | integer | First year of the season: 2016 means 2016/17 |
| `length` | integer | Matches in a row, inside one season |
| `from` | date | First match of the run |
| `to` | date | Last match of the run |
| `data_to` | date | Last match day included in the data |

## newcomers

Clubs that were not in the league the season before, and how their first year went.

Coverage: LaLiga 1993/94-2026/27; Segunda 1996/97-2026/27. Rows: 314.

| column | type | description |
|---|---|---|
| `team` | string | Club name |
| `team_id` | string | Stable club key |
| `league` | string | League name |
| `league_id` | string | Stable league key |
| `season` | integer | First year of the season: 2016 means 2016/17 |
| `seasons_away` | integer | Seasons since the club was last in this league, as far as the archive goes; empty if never seen before |
| `points` | integer | Points won on the pitch, three for a win |
| `position_at_end` | integer | Final position, from points on the pitch |
| `clubs` | integer | Clubs in the league |
| `still_there` | integer | 1 if the club was in the same league the season after |
| `data_to` | date | Last match day included in the data |

## seasons-in-the-league

How many seasons each club has spent in each league, as far as the archive goes.

Coverage: LaLiga 1993/94-2026/27; Segunda 1996/97-2026/27. Rows: 143.

| column | type | description |
|---|---|---|
| `team` | string | Club name |
| `team_id` | string | Stable club key |
| `league` | string | League name |
| `league_id` | string | Stable league key |
| `since_season` | integer | First season counted |
| `seasons` | integer | Seasons counted |
| `seasons_in_a_row` | integer | Seasons in a row in this league, up to the current one; 0 if not there now |
| `last_season` | integer | Last season in this league |
| `best_finish` | integer | Best final position |
| `data_to` | date | Last match day included in the data |

## rest-and-points

Points per match by days since the previous league match, next to what our ratings expected. Cups and internationals are not counted as matches.

Coverage: LaLiga 1993/94-2026/27; Segunda 1996/97-2026/27. Rows: 14. Model: `match-1`.

| column | type | description |
|---|---|---|
| `league` | string | League name |
| `league_id` | string | Stable league key |
| `since_season` | integer | First season counted |
| `rest_days` | string | Days since the previous league match |
| `matches` | integer | Matches counted |
| `points_per_match` | number | Points per match |
| `expected_points_per_match` | number | Points per match our ratings expected in the same matches |
| `difference` | number | First value minus second |
| `model_version` | string | Version of our model behind the row |
| `data_to` | date | Last match day included in the data |

## form

Points in the last five and ten league matches, and how they compare with the season average.

Coverage: 2026/27. Rows: 42.

| column | type | description |
|---|---|---|
| `team` | string | Club name |
| `team_id` | string | Stable club key |
| `league` | string | League name |
| `league_id` | string | Stable league key |
| `points_last_5` | integer | Points in the last five |
| `points_last_10` | integer | Points in the last ten |
| `points_per_match` | number | Points per match |
| `trend` | number | Points per match in the last ten minus the season average |
| `data_to` | date | Last match day included in the data |

## goal-timing

Goals scored and conceded by each club in six parts of the match, this season.

Coverage: 2026/27. Rows: 252.

| column | type | description |
|---|---|---|
| `team` | string | Club name |
| `team_id` | string | Stable club key |
| `league` | string | League name |
| `league_id` | string | Stable league key |
| `minutes` | string | Part of the match |
| `goals_for` | integer | Goals scored |
| `for_share_pct` | number | Share of the club's goals scored in that part, % |
| `goals_against` | integer | Goals conceded |
| `against_share_pct` | number | Share of the goals conceded in that part, % |
| `data_to` | date | Last match day included in the data |

## leads-and-comebacks

What each club does this season after going ahead and after falling behind.

Coverage: 2026/27. Rows: 42.

| column | type | description |
|---|---|---|
| `team` | string | Club name |
| `team_id` | string | Stable club key |
| `league` | string | League name |
| `league_id` | string | Stable league key |
| `matches_led` | integer | Matches in which the club led |
| `points_per_match_led` | number | Points per match in those |
| `points_dropped_from_ahead` | integer | Points lost after leading |
| `matches_trailed` | integer | Matches in which the club trailed |
| `points_per_match_trailed` | number | Points per match in those |
| `points_won_from_behind` | integer | Points won after trailing |
| `data_to` | date | Last match day included in the data |

## results-by-opponent-level

Points per match this season against the top, middle and bottom of today's table.

Coverage: 2026/27. Rows: 126.

| column | type | description |
|---|---|---|
| `team` | string | Club name |
| `team_id` | string | Stable club key |
| `league` | string | League name |
| `league_id` | string | Stable league key |
| `opponents` | string | Top, middle or bottom of the table today |
| `matches` | integer | Matches counted |
| `points` | integer | Points won on the pitch, three for a win |
| `points_per_match` | number | Points per match |
| `data_to` | date | Last match day included in the data |

## half-time-table

This season's table if every match had ended at the break. Penalties ignored in both.

Coverage: 2026/27. Rows: 42.

| column | type | description |
|---|---|---|
| `team` | string | Club name |
| `team_id` | string | Stable club key |
| `league` | string | League name |
| `league_id` | string | Stable league key |
| `position_at_half_time` | integer | Place in that imaginary table |
| `points_at_half_time` | integer | Points if every match had ended at the break |
| `points` | integer | Points won on the pitch, three for a win |
| `difference` | integer | First value minus second |
| `data_to` | date | Last match day included in the data |

## coaches

Points per match under each head coach this season, next to what our ratings expected from the same matches.

Coverage: 2026/27. Rows: 58. Model: `match-1`.

| column | type | description |
|---|---|---|
| `team` | string | Club name |
| `team_id` | string | Stable club key |
| `league` | string | League name |
| `league_id` | string | Stable league key |
| `coach` | string | Head coach |
| `order` | integer | 1 is the first of the season |
| `matches` | integer | Matches counted |
| `points_per_match` | number | Points per match |
| `expected_points_per_match` | number | Points per match our ratings expected in the same matches |
| `difference` | number | First value minus second |
| `model_version` | string | Version of our model behind the row |
| `data_to` | date | Last match day included in the data |

## referees

How each referee's yellow cards compare with the league average this season. At least five matches; a small sample is not a verdict.

Coverage: 2026/27. Rows: 42.

| column | type | description |
|---|---|---|
| `referee` | string | Referee |
| `referee_id` | string | Stable referee key |
| `league` | string | League name |
| `league_id` | string | Stable league key |
| `matches` | integer | Matches counted |
| `card_index` | number | Yellow cards per match against the league average: 100 is the average |
| `away_card_share_pct` | number | Share of the yellow cards shown to away sides, % |
| `home_wins_pct` | number | Home wins, % |
| `data_to` | date | Last match day included in the data |

## goals-that-matter

How many points each scorer's goals added at the moment they were scored. A fifth goal in a rout is worth nothing here. At least three goals.

Coverage: 2026/27. Rows: 138.

| column | type | description |
|---|---|---|
| `player` | string | Player name |
| `player_id` | string | Stable player key |
| `team` | string | Club name |
| `team_id` | string | Stable club key |
| `league` | string | League name |
| `league_id` | string | Stable league key |
| `goals` | integer | League goals this season, own goals excluded |
| `goals_that_changed` | integer | Goals that turned a defeat into a draw or a draw into a win, at that moment |
| `points_gained` | integer | Points his goals added: each goal is worth the points the score gave after it minus those before it |
| `rank` | integer | 1 is the top value in the league; in Serie C fixture runs, in the group |
| `data_to` | date | Last match day included in the data |

## where-goals-come-from

How each club spreads its goals this season, including those by players who came on.

Coverage: 2026/27. Rows: 42.

| column | type | description |
|---|---|---|
| `team` | string | Club name |
| `team_id` | string | Stable club key |
| `league` | string | League name |
| `league_id` | string | Stable league key |
| `goals_for` | integer | Goals scored |
| `scorers` | integer | Different scorers |
| `top_scorer_share_pct` | number | Share of the club's goals by its top scorer, % |
| `even_scorers` | number | How many equally prolific scorers would give the same spread |
| `bench_goals` | integer | Goals by players who came on |
| `bench_share_pct` | number | Share of goals by players who came on, % |
| `data_to` | date | Last match day included in the data |

## scoring-rate

Minutes per goal and share of the club's goals, for players with at least four league goals this season. Rank 1 is the fastest.

Coverage: 2026/27. Rows: 77.

| column | type | description |
|---|---|---|
| `player` | string | Player name |
| `player_id` | string | Stable player key |
| `team` | string | Club name |
| `team_id` | string | Stable club key |
| `league` | string | League name |
| `league_id` | string | Stable league key |
| `goals` | integer | League goals this season, own goals excluded |
| `without_penalties` | integer | Goals without penalties |
| `minutes_per_goal` | number | Minutes played per goal |
| `share_pct` | number | Share of the total, % |
| `rank` | integer | 1 is the top value in the league; in Serie C fixture runs, in the group |
| `data_to` | date | Last match day included in the data |

## partnerships

Pairs with at least two goals together this season, passer first.

Coverage: 2026/27. Rows: 72.

| column | type | description |
|---|---|---|
| `assist_by` | string | Who gave the last pass |
| `assist_by_id` | string | Stable key of the passer |
| `goal_by` | string | Who scored |
| `goal_by_id` | string | Stable key of the scorer |
| `team` | string | Club name |
| `team_id` | string | Stable club key |
| `league` | string | League name |
| `league_id` | string | Stable league key |
| `goals_together` | integer | Goals made by the pair, that way round |
| `data_to` | date | Last match day included in the data |

## squad-age

Average age of who actually plays, weighted by minutes. Rank 1 is the oldest.

Coverage: 2026/27. Rows: 42.

| column | type | description |
|---|---|---|
| `team` | string | Club name |
| `team_id` | string | Stable club key |
| `league` | string | League name |
| `league_id` | string | Stable league key |
| `average_age` | number | Average age weighted by minutes |
| `under_21_share_pct` | number | Minutes played by under-21s, % |
| `over_30_share_pct` | number | Minutes played by players aged 30 or more, % |
| `minutes_covered_pct` | number | Minutes of players whose birth date we know, % |
| `rank` | integer | 1 is the top value in the league; in Serie C fixture runs, in the group |
| `data_to` | date | Last match day included in the data |

## expected-goals-by-match

Our own expected goals for every match with shot data. They come from our model of distance, angle and type of chance, not from any provider. Segunda is not included.

Coverage: 2024/25-2026/27. Rows: 590. Model: `shots-1`.

| column | type | description |
|---|---|---|
| `match_id` | string | Stable match key |
| `date` | date | Day of the match, local calendar |
| `league` | string | League name |
| `league_id` | string | Stable league key |
| `season` | integer | First year of the season: 2016 means 2016/17 |
| `home_team` | string | Home club |
| `home_team_id` | string | Stable key of home_team |
| `away_team` | string | Away club |
| `away_team_id` | string | Stable key of away_team |
| `xg_home` | number | Our expected goals, home side |
| `xg_away` | number | Our expected goals, away side |
| `model_version` | string | Version of our model behind the row |
| `data_to` | date | Last match day included in the data |

## finishing

Goals and our expected goals for players with at least four expected goals in a season. Segunda is not included.

Coverage: 2024/25-2026/27. Rows: 161. Model: `shots-1`.

| column | type | description |
|---|---|---|
| `player` | string | Player name |
| `player_id` | string | Stable player key |
| `team` | string | Club name |
| `team_id` | string | Stable club key |
| `league` | string | League name |
| `league_id` | string | Stable league key |
| `season` | integer | First year of the season: 2016 means 2016/17 |
| `goals` | integer | League goals this season, own goals excluded |
| `expected_goals` | number | Our expected goals |
| `difference` | number | First value minus second |
| `model_version` | string | Version of our model behind the row |
| `data_to` | date | Last match day included in the data |

## shot-model-calibration

This season's Serie A and LaLiga shots, kept out of training, grouped by the chance we gave them: what we said and how many went in. Segunda is not included.

Coverage: 2026/27. Rows: 6. Model: `shots-1`.

| column | type | description |
|---|---|---|
| `band` | string | Range of the forecast probability |
| `cases` | integer | Cases counted |
| `forecast_avg` | number | Average forecast in the band, % |
| `observed` | number | How often it happened, % |
| `model_version` | string | Version of our model behind the row |
| `data_to` | date | Last match day included in the data |

## milestones

Round numbers reached this season or within reach, counted from our archive only: not career totals.

Coverage: LaLiga 1993/94-2026/27; Segunda 1996/97-2026/27. Rows: 38.

| column | type | description |
|---|---|---|
| `name` | string | Club or player |
| `name_id` | string | Stable key of the club or player |
| `team` | string | Club name |
| `team_id` | string | Stable club key |
| `league` | string | League name |
| `league_id` | string | Stable league key |
| `what` | string | What is counted |
| `count` | integer | How many so far |
| `milestone` | integer | The mark |
| `to_go` | integer | Still missing; 0 if reached |
| `reached_on` | date | Day it was reached |
| `since_season` | integer | First season counted |
| `data_to` | date | Last match day included in the data |
