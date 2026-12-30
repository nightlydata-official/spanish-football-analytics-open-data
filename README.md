
# Spanish Football Analytics Open Data (Chutazo)

Weekly analytics for Spanish football: club ratings since 1993, match and season models with their track record, our own expected goals, goal timing, comebacks, scorers whose goals moved points, streaks, head-to-head balance and more than thirty seasons of league history. LaLiga since 1993/94, Segunda since 1996/97. Rebuilt every week by [Chutazo](https://chutazo.com).

Last update: **2026-12-30** · data up to 2026-12-21 · 48 tables · 11,981 rows · License: **CC BY 4.0**

En español: [README.es.md](README.es.md)

## Quick start

```python
import pandas as pd
base = "https://raw.githubusercontent.com/nightlydata-official/spanish-football-analytics-open-data/main/data/"
df = pd.read_csv(base + "goals-that-matter.csv")
df.sort_values("points_gained", ascending=False).head(10)
```

Each table is also a config on Hugging Face: `load_dataset("nightlydata/spanish-football-analytics-open-data", "goals-that-matter")`.

## Where to get it

- GitHub: https://github.com/nightlydata-official/spanish-football-analytics-open-data
- Hugging Face: https://huggingface.co/datasets/nightlydata/spanish-football-analytics-open-data
- Kaggle: https://www.kaggle.com/datasets/nightlydata/spanish-football-analytics-open-data
- Column types and descriptions: `datapackage.json` and `DATA_DICTIONARY.md`

## Tables

| file | rows | coverage | what it is |
|---|---|---|---|
| `team-strength` | 42 | 2026/27 | Team strength. What each club is worth to our model today: one rating that moves with every match, plus an attack and a defence factor. |
| `season-ratings` | 1364 | LaLiga 1993/94-2026/27; Segunda 1996/97-2026/27 | Ratings season by season. How strong each club was at the end of every season, and the peak it reached along the way. |
| `expected-points` | 20 | 2026/27 | Expected points. Points that the chances created and allowed are worth on average, by our shot model. Only matches with shot data count. Segunda is not included. |
| `streaks` | 420 | 2026/27 | Streaks. Ten kinds of streak for each club: the one still open and the longest of this league season. |
| `rare-performances` | 55 | LaLiga 1993/94-2026/27; Segunda 2026/27 | Rare performances. The most unusual combinations of the season: how often they had been seen before, and among how many performances. It names what makes the combination, not the figures. |
| `schedule-difficulty` | 42 | 2026/27 | Schedule difficulty. How hard the next five league matches are, from 1 (easy) to 5 (very hard), from opponent strength and venue. |
| `season-simulation` | 42 | 2026/27 | Season simulation. The season played out thousands of times by our model: final points and chances of each target. An empty cell means the model has not yet proved reliable for that target. 0 and 100 mean never and always in our runs, not a certainty. |
| `model-record` | 22 | 2016/17-2026/27 | The model's record. How often the favourite won and how far off the model was. Backtest rows replay past seasons with only what was known before each match; live rows are forecasts published before kick-off and never changed. |
| `upcoming-forecasts` | 461 | 2026/27 | Upcoming match forecasts. Our probabilities for the league matches still to be played. They move as ratings move, and freeze at kick-off. |
| `season-forecasts-checked` | 381 | 2026/27 | This season's forecasts, checked. For every league match played this season, what the model gives using only what was known before that day, next to what happened. The forecast column says whether it was saved before kick-off or rebuilt later. |
| `forecast-calibration` | 14 | 2026/27 | Are the forecasts honest?. All home, draw and away probabilities of this season grouped by size: when the model says 30%, does it happen three times in ten? Includes forecasts rebuilt after the match. |
| `fixture-difficulty` | 420 | 2026/27 | Fixture difficulty, match by match. Each club's next ten league matches with a difficulty from 1 to 5. |
| `fixture-runs` | 126 | 2026/27 | Hardest runs ahead. Who has the toughest next three, five and ten league matches, and how much rest comes with them. |
| `weekly-ratings` | 650 | 2026/27 | Ratings week by week. Every club's rating at the end of each week of the current season. |
| `finishing-positions` | 361 | 2026/27 | Every possible finish. Probability of each final position for each club, from thousands of simulated seasons. Positions below 0.1% are left out. LaLiga is not included. |
| `simulation-calibration` | 55 | 1999/00-2025/26 | Testing the season simulation. The simulation run on past seasons from the same point of the year: what it said and what happened, by probability band. |
| `schedule-so-far` | 42 | 2026/27 | The road already travelled. How strong each club's opponents have been so far, and its points against what our ratings expected from those matches. |
| `points-versus-goals` | 1364 | LaLiga 1993/94-2026/27; Segunda 1996/97-2026/27 | Points against goals. Every club season: points won, and the points those goals usually bring. A large positive gap is a season of narrow wins. |
| `league-balance` | 63 | LaLiga 1993/94-2025/26; Segunda 1996/97-2025/26 | How even was the league. One row per league season: how far apart the clubs finished, on points won on the pitch at three per win. |
| `home-advantage` | 63 | LaLiga 1993/94-2025/26; Segunda 1996/97-2025/26 | Home advantage over the years. Share of home wins, draws and away wins in every league season. |
| `half-time-to-full-time` | 18 | LaLiga 1993/94-2026/27; Segunda 1996/97-2026/27 | From the break to the end. What a lead at half-time turned into. Share is within the same half-time situation. |
| `points-by-position` | 84 | LaLiga 1993/94-2025/26; Segunda 1996/97-2025/26 | What each position costs. Points of the clubs that finished in each place, at three points per win, split by number of clubs in the league. |
| `leaders-at-each-stage` | 84 | LaLiga 1993/94-2025/26; Segunda 1996/97-2025/26 | Do leaders stay first?. After each number of matches, how often the club on top went on to finish first. Finished seasons only. |
| `after-ten-matches` | 53 | LaLiga 1993/94-2025/26; Segunda 1996/97-2025/26 | What ten matches tell you. Clubs grouped by their points after ten matches, and where they finished. Finished seasons only. |
| `season-halves` | 1322 | LaLiga 1993/94-2025/26; Segunda 1996/97-2025/26 | Two halves of a season. Points in the first and second half of every finished club season, with the position at halfway and at the end. |
| `rounds-on-top` | 300 | LaLiga 1993/94-2026/27; Segunda 1996/97-2026/27 | Time spent on top. After how many matches of each season a club was first. Ties on points are split by goal difference, then goals scored. |
| `league-archive-table` | 142 | LaLiga 1993/94-2026/27; Segunda 1996/97-2026/27 | The long table. Every club in the archive, ranked by points per match at three points per win. At least 30 matches. |
| `head-to-head` | 1380 | LaLiga 1993/94-2026/27; Segunda 1996/97-2026/27 | Head to head. The balance between pairs of clubs that have met at least six times in the archive, all covered leagues together. |
| `longest-runs` | 350 | LaLiga 1993/94-2026/27; Segunda 1996/97-2026/27 | The longest runs in the archive. The 25 longest runs of each kind in each league, counted inside a single season. |
| `newcomers` | 314 | LaLiga 1993/94-2026/27; Segunda 1996/97-2026/27 | Newly arrived clubs. Clubs that were not in the league the season before, and how their first year went. |
| `seasons-in-the-league` | 143 | LaLiga 1993/94-2026/27; Segunda 1996/97-2026/27 | Who has been there longest. How many seasons each club has spent in each league, as far as the archive goes. |
| `rest-and-points` | 14 | LaLiga 1993/94-2026/27; Segunda 1996/97-2026/27 | Does rest matter?. Points per match by days since the previous league match, next to what our ratings expected. Cups and internationals are not counted as matches. |
| `form` | 42 | 2026/27 | Current form. Points in the last five and ten league matches, and how they compare with the season average. |
| `goal-timing` | 252 | 2026/27 | When goals come. Goals scored and conceded by each club in six parts of the match, this season. |
| `leads-and-comebacks` | 42 | 2026/27 | Leads kept and lost. What each club does this season after going ahead and after falling behind. |
| `results-by-opponent-level` | 126 | 2026/27 | Against the best, against the rest. Points per match this season against the top, middle and bottom of today's table. |
| `half-time-table` | 42 | 2026/27 | The half-time table. This season's table if every match had ended at the break. Penalties ignored in both. |
| `coaches` | 58 | 2026/27 | Coaches against expectations. Points per match under each head coach this season, next to what our ratings expected from the same matches. |
| `referees` | 42 | 2026/27 | Referees against the league average. How each referee's yellow cards compare with the league average this season. At least five matches; a small sample is not a verdict. |
| `goals-that-matter` | 138 | 2026/27 | Goals that move points. How many points each scorer's goals added at the moment they were scored. A fifth goal in a rout is worth nothing here. At least three goals. |
| `where-goals-come-from` | 42 | 2026/27 | Where goals come from. How each club spreads its goals this season, including those by players who came on. |
| `scoring-rate` | 77 | 2026/27 | Scoring rate. Minutes per goal and share of the club's goals, for players with at least four league goals this season. Rank 1 is the fastest. |
| `partnerships` | 72 | 2026/27 | Who sets up whom. Pairs with at least two goals together this season, passer first. |
| `squad-age` | 42 | 2026/27 | Age on the pitch. Average age of who actually plays, weighted by minutes. Rank 1 is the oldest. |
| `expected-goals-by-match` | 590 | 2024/25-2026/27 | Expected goals, match by match. Our own expected goals for every match with shot data. They come from our model of distance, angle and type of chance, not from any provider. Segunda is not included. |
| `finishing` | 161 | 2024/25-2026/27 | Finishing against expectation. Goals and our expected goals for players with at least four expected goals in a season. Segunda is not included. |
| `shot-model-calibration` | 6 | 2026/27 | Testing the shot model. This season's Serie A and LaLiga shots, kept out of training, grouped by the chance we gave them: what we said and how many went in. Segunda is not included. |
| `milestones` | 38 | LaLiga 1993/94-2026/27; Segunda 1996/97-2026/27 | Milestones reached and near. Round numbers reached this season or within reach, counted from our archive only: not career totals. |

Seasons are named by the year they start: 2026 is 2026/27.

## What is in, what is out

**In**: numbers we compute. Ratings, forecasts, simulations, expected goals from our own shot model, and counts we add up ourselves from match results, goals and cards.

**Out**: raw statistics collected by others, player ratings, injuries, line-ups, TV listings, betting prices, photos and club crests. Match results and dates come from official and public sources.

## Before you use it

- **Coverage.** LaLiga results start in 1993/94, Segunda in 1996/97. Shot-based tables cover LaLiga only, from 2024/25. A record here is a record since those seasons, not an all-time one.
- **Points are points won on the pitch**, three for a win in every season, with no deductions. A position can therefore differ from the official one.
- **Rebuilt is not live.** In `season-forecasts-checked` the `forecast` column separates probabilities saved before kick-off from those computed later with what was known that morning. In `model-record`, backtests and live forecasts are separate rows.
- **A table can miss a league.** When a model has not yet passed its test in a league, its forecasts are not published there.
- **Small samples.** This season's tables rest on half a season. Read the match counts next to the rates.
- **Expected goals are ours** (distance, angle and type of chance) and differ from any provider's.
- Kick-off times are UTC. Match dates follow the local calendar. An empty cell means unknown or not applicable, never zero.
- `team_id`, `player_id`, `match_id`, `league_id` and `referee_id` are stable: use them to join tables.

## Versions

Built 2026-12-30T07:07:33+00:00 (UTC). Data up to 2026-12-21. Model versions: `match-1`, `shots-1`. Every row carries `data_to`, and `model_version` where a model is involved.

## How to cite

> Source: Chutazo, https://chutazo.com (CC BY 4.0)

You may use, share and adapt the data, also commercially, if you credit Chutazo with a link and say what you changed. The licence covers our calculations, not match facts or the names and marks of clubs and leagues.

```bibtex
@dataset{spanish_football_analytics_open_data,
  title     = {Spanish Football Analytics Open Data (Chutazo)},
  author    = {Chutazo},
  year      = {2026},
  publisher = {Chutazo},
  url       = {https://chutazo.com}
}
```

Independent project, not affiliated with any league or club.
