# Table-standing analysis — data & charts

Companion archive for the Medium post:
**["Football Is Getting More Predictable. And That's a Problem."](https://medium.com/REPLACE-WITH-LINK)**

This repo holds the **raw data** (parquet) and **all generated charts** behind the post. It contains no code

---

## What's here

```
compare/                                  cross-league comparison charts
leagues/
  premier_league/
    charts/                               6 per-league charts
    matches.parquet                       all matches, basic columns
    matches_with_positions.parquet        + pre-match table position of both teams
  serie_a/        (same shape)
  la_liga/        (same shape)
  bundesliga/     (same shape)
  ligue_1/        (same shape)
```

Five leagues × 30 seasons (1996-97 → 2025-26) × ~5 MB total.

---

## The parquet files

Both files have one row per match. `matches.parquet` is the raw data straight from football-data.co.uk; `matches_with_positions.parquet` adds pre-match table positions computed by walking each season chronologically.

### `matches.parquet` columns

| column | type | meaning |
|---|---|---|
| `season` | int | starting year (e.g. `2024` = 2024-25 season) |
| `date` | datetime | match date |
| `home_team`, `away_team` | string | team names as they appear in the source CSVs |
| `home_score`, `away_score` | Int | full-time goals |
| `home_score_ht`, `away_score_ht` | Int | half-time goals |
| `ftr`, `htr` | string | full-time / half-time result: H / A / D |
| `winner` | string | normalised: `HOME_TEAM` / `AWAY_TEAM` / `DRAW` |

### `matches_with_positions.parquet` — additional columns

| column | meaning |
|---|---|
| `home_pre_played` / `away_pre_played` | how many league games each team had played before this match |
| `home_pre_pts` / `away_pre_pts` | cumulative points before kickoff |
| `home_pre_pos` / `away_pre_pos` | each team's league-table position before kickoff |

Positions are computed with a generic tie-break (points → GD → GF → team name). Real leagues use league-specific tie-breaks (e.g. head-to-head for Serie A and La Liga), so positions can differ from official tables for tied teams by 1-2 spots.

---

## The charts

### `compare/` — five cross-league charts

- **A** — soft-score over 30 seasons, all leagues on one chart, rolling-smoothed
- **B** — linear trend overlay (the headline of the post)
- **C** — predictiveness by table position gap, per league
- **D** — predictiveness split by top-half / mixed / bottom-half pairings
- **E** — first half vs second half of the season

### `leagues/<league>/charts/` — five per-league charts

- `01_soft_score_by_season.png` — soft score per season
- `01b_strict_score_by_season.png` — strict score per season
- `01c_strict_trend.png` — strict score with rolling avg + linear trend
- `02_strict_vs_soft.png` — both metrics per season as paired bars
- `03_position_gap.png` — strict + soft by position-gap bucket

(Premier League also has a `04_gap_by_era.png` showing how the position-gap effect grew across PL eras.)

---

## Quick examples

### Python

```python
import pandas as pd
m = pd.read_parquet("leagues/premier_league/matches_with_positions.parquet")
m.head()
```

### DuckDB (SQL directly on parquet, no loading)

```sql
SELECT season,
       AVG(CASE WHEN winner = 'HOME_TEAM' THEN 1.0 ELSE 0.0 END) AS home_win_rate
FROM 'leagues/premier_league/matches.parquet'
GROUP BY season
ORDER BY season;
```

---

## Source

All match data is sourced from [football-data.co.uk](https://www.football-data.co.uk/) under their freely-redistributable license. Pre-match positions are computed; everything else is verbatim from the source CSVs.
