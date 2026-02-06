# 📊 Data Requirements Specification

Detailed specification of all data needed to build the NBA prediction model.

---

## 1️⃣ Priority 0 (MUST HAVE FOR MVP)

### 1.1 Game Results Data

**What:** Final game scores, dates, locations, teams

**Columns:**
```
game_id          STRING    Unique game identifier
date             DATE      Game date (YYYY-MM-DD)
season           INT       NBA season (2024-25)
week             INT       Week number in season
home_team        STRING    Home team abbreviation (LAL, BOS, etc.)
away_team        STRING    Away team abbreviation
home_score       INT       Final home team score
away_score       INT       Final away team score
location         STRING    City/Arena name
result           STRING    "HOME_WIN" or "AWAY_WIN"
spread_covered   BOOL      Did game cover the spread?
total_covered    BOOL      Did game go over/under total?
```

**Sample rows:**
```
LAL vs GSW, Feb 1 2025, Home: 110, Away: 105, Result: HOME_WIN
BOS vs MIA, Feb 2 2025, Home: 98, Away: 102, Result: AWAY_WIN
```

**Volume:** 1230 games per season (82 games × 30 teams / 2)

**Source:** ESPN API, NBA.com, Basketball Reference

---

### 1.2 Betting Market Data

**What:** Vegas lines (spread, moneyline, total)

**Columns:**
```
game_id              STRING    Links to game results
open_spread          FLOAT     Opening point spread (e.g., -3.5)
open_spread_time     TIME      When line opened
closing_spread       FLOAT     Closing point spread
closing_spread_time  TIME      When line closed
open_moneyline_home  INT       Opening moneyline home (e.g., -110)
open_moneyline_away  INT       Opening moneyline away (e.g., +110)
closing_moneyline_home INT     Closing moneyline home
closing_moneyline_away INT     Closing moneyline away
open_total           FLOAT     Opening total points (e.g., 215.5)
closing_total        FLOAT     Closing total points
home_public_pct      FLOAT     % of public bets on home (if available)
away_public_pct      FLOAT     % of public bets on away
sharp_moves          ARRAY     Sharp money movements (if known)
```

**Critical:** MUST have both opening AND closing lines
- Opening line = market's initial opinion
- Closing line = final opinion before game
- Line movement = tells you where smart money went

**Source:** Covers.com, ESPN, SBR Forum, Pinnacle

---

### 1.3 Team Statistics

**What:** Team-level game stats (PPG, rebounds, FG%, etc.)

**Columns:**
```
game_id          STRING    Links to game
team_abbr        STRING    Team ID (LAL, BOS, etc.)
side             STRING    "HOME" or "AWAY"
points           INT       Points scored
fg_made          INT       Field goals made
fg_attempts      INT       Field goal attempts
fg_pct           FLOAT     FG percentage (made/attempts)
three_made       INT       3-pointers made
three_attempts   INT       3-point attempts
three_pct        FLOAT     3-point percentage
ft_made          INT       Free throws made
ft_attempts      INT       Free throw attempts
ft_pct           FLOAT     Free throw percentage
offensive_reb    INT       Offensive rebounds
defensive_reb    INT       Defensive rebounds
total_reb        INT       Total rebounds
assists          INT       Assists
turnovers        INT       Turnovers
steals           INT       Steals
blocks           INT       Blocks
fouls            INT       Personal fouls
plus_minus       INT       Plus/minus (net points when on court)
```

**Volume:** 2 records per game (home + away team)

**Source:** Basketball Reference, NBA.com, ESPN

---

## 2️⃣ Priority 1 (NICE TO HAVE FOR V2)

### 2.1 Player Injury Data

**What:** Which players are injured/unavailable

**Columns:**
```
game_id          STRING    Affected game
player_name      STRING    Player name
team_abbr        STRING    Team
status           STRING    "OUT", "QUESTIONABLE", "DAY_TO_DAY"
reason           STRING    "Ankle", "Back spasm", "Load management"
expected_return  DATE      Estimated return date
impact_level     INT       1-10 importance (All-Star = 10, bench = 1)
minutes_per_game FLOAT     Typical minutes when healthy
player_id        STRING    NBA.com player ID
```

**Why important:** Missing LeBron James > Missing role player

**Source:** FantasyPros, NBA official, Woj/Shams reports

---

### 2.2 Advanced Team Stats

**What:** Efficiency ratings and advanced metrics

**Columns:**
```
game_id              STRING
team_abbr            STRING
side                 STRING
offensive_rating     FLOAT    Points per 100 possessions
defensive_rating     FLOAT    Points allowed per 100 possessions
net_rating           FLOAT    OffRtg - DefRtg
pace                 FLOAT    Possessions per 48 minutes
true_shooting_pct    FLOAT    TS% (quality of scoring)
assist_ratio         FLOAT    % of FGs that were assisted
turnover_ratio       FLOAT    Turnovers per 100 plays
rebound_pct          FLOAT    % of available rebounds grabbed
```

**Source:** NBA.com/stats, Basketball Reference

---

## 3️⃣ Priority 2 (ADVANCED, CAN SKIP FOR MVP)

### 3.1 Player-Level Stats
- Individual PPG, RPG, APG by player
- Bench vs starter splits
- Advanced metrics (TS%, Usage%, Box Plus/Minus)

### 3.2 Tracking Data
- Speed, distance traveled per player
- Defensive pressure metrics
- Shot efficiency by zone

### 3.3 Play-by-Play Data
- Detailed possession-by-possession breakdown
- Can calculate advanced metrics
- Useful for deep analysis

---

## 📋 Data Format & Schema

### CSV Format (for Phase 1)

**games.csv:**
```csv
game_id,date,season,home_team,away_team,home_score,away_score
2025_02_01_LAL_GSW,2025-02-01,2025,LAL,GSW,110,105
2025_02_02_BOS_MIA,2025-02-02,2025,BOS,MIA,98,102
```

**lines.csv:**
```csv
game_id,open_spread,closing_spread,open_total,closing_total
2025_02_01_LAL_GSW,-3.5,-3.0,215.5,216.0
2025_02_02_BOS_MIA,+2.5,+2.0,210.0,209.5
```

**stats.csv:**
```csv
game_id,team_abbr,side,points,fg_pct,three_pct,ft_pct,rebounds,assists
2025_02_01_LAL_GSW,LAL,HOME,110,0.451,0.333,0.750,45,28
2025_02_01_LAL_GSW,GSW,AWAY,105,0.439,0.318,0.714,43,26
```

### Later: Parquet Format
- More efficient storage
- Built-in compression
- Faster queries
- Better for large datasets

---

## 🔗 Data Dictionary

### Team Abbreviations
```
LAL (Los Angeles Lakers)
BOS (Boston Celtics)
GSW (Golden State Warriors)
MIA (Miami Heat)
NYK (New York Knicks)
... (all 30 NBA teams)
```

### Season Codes
```
2024-25 = 2025 (current)
2023-24 = 2024 (last year)
2022-23 = 2023
... (go back as needed)
```

### Status Codes
```
"OUT" = Player unavailable
"QUESTIONABLE" = Uncertain, may play
"DAY_TO_DAY" = Available but limited
"GAME_TIME_DECISION" = Decision made day-of
"HEALTHY" = Available for full minutes
```

---

## 📥 Data Sources Detailed

### ESPN API
```
Endpoint: api.espn.com/site/api/site/v2/sports/basketball/nba/scoreboard
Auth: Free (no key needed)
Rate limit: Reasonable for our purposes
Data: Game scores, dates, lineups
```

### Basketball Reference
```
URL: basketball-reference.com
Auth: Free, public
Method: Web scraping (BeautifulSoup)
Data: Historical stats, advanced metrics
Volume: Full seasons available
```

### NBA.com/Stats
```
URL: stats.nba.com
Auth: Free, public
Method: JSON API
Data: Detailed stats, play-by-play
Volume: Current season + archive
Note: Requires careful rate limiting
```

### Covers.com
```
URL: covers.com/sport/basketball/nba
Auth: Free, public
Method: Web scraping or API
Data: Vegas lines, results
Volume: Historical database available
Note: May need selenium for dynamic content
```

### FantasyPros
```
URL: fantasypros.com/nba/injuries
Auth: Free for basic, premium available
Method: Web scraping
Data: Injury reports, impact scores
Volume: Daily updates
```

---

## 🧹 Data Quality Checklist

Before using any data:

- [ ] No NULL values in critical columns (game_id, date, score)
- [ ] Dates are valid (not future dates, proper format)
- [ ] Scores are positive integers (0-150)
- [ ] Percentages are 0-1 range (not 0-100)
- [ ] Team abbreviations match our dictionary
- [ ] No duplicate game records
- [ ] Closing lines exist before game (not after)
- [ ] Opening < Closing line spread magnitude
- [ ] Stats sum correctly (rebounds = off + def)
- [ ] Cross-validate with 2+ sources

---

## 📈 Data Volume Targets

### Historical Volume
```
5 seasons × 1230 games = 6,150 games
× 2 (home/away) = 12,300 team-game records
× ~50 stats per record = 615,000 data points
```

### Current Season Volume
```
82 games per team × 30 teams / 2 = 1,230 games
Updated nightly
```

### Time Required
```
Scraping: ~2-3 hours (automated)
Cleaning: ~1-2 hours
Validation: ~1 hour
Total: 4-6 hours per complete refresh
```

---

## 🚨 Common Data Issues & Fixes

| Issue | Cause | Fix |
|-------|-------|-----|
| Missing stats | Player DNP (Did Not Play) | Fill with 0s or team average |
| Negative plus/minus | Rounding in ESPN | Normal, keep as-is |
| Lines don't exist | Cancelled game | Drop record |
| Score zeros | Data entry error | Verify manually |
| Duplicate rows | Scraping twice | Deduplicate by game_id |
| Injury missing | Report not published | Mark as "UNKNOWN" |

---

## 📝 Data Collection Checklist

### Phase 1: Setup
- [ ] Create data directories (raw/, processed/)
- [ ] Set up CSV templates
- [ ] Document column names
- [ ] Create validation rules

### Phase 2: Scraping
- [ ] Write ESPN API collector
- [ ] Write Basketball Reference scraper
- [ ] Write NBA.com/stats scraper
- [ ] Write Covers.com line scraper
- [ ] Test each on 5 games

### Phase 3: Validation
- [ ] Check for NULL values
- [ ] Validate number ranges
- [ ] Cross-validate multiple sources
- [ ] Document any discrepancies

### Phase 4: Storage
- [ ] Save to CSV
- [ ] Create backup
- [ ] Version control (git)
- [ ] Document collection date/time

---

## 🔄 Ongoing Data Maintenance

### Daily
- Fetch new game results
- Update Vegas lines (if betting live)
- Update injury reports

### Weekly
- Validate data quality
- Check for gaps
- Recompute rolling stats

### Monthly
- Archive old data
- Recalculate all features
- Update model training data

---

## 💾 Storage & Access

### Local Development
```
~/sports-prediction-ai/data/
├── raw/
│   ├── games_2020-2024.csv
│   ├── games_2024-25.csv
│   ├── lines_historical.csv
│   └── stats_historical.csv
└── processed/
    ├── games_cleaned.parquet
    ├── features_engineered.parquet
    └── train_test_split/
```

### Backup Strategy
- Git commit (small CSVs)
- Cloud storage (AWS S3 for large files)
- Versioning (keep last 5 versions)

---

**Questions about data?** Add to DISCUSSIONS.md!

**Last Updated:** Feb 6, 2026
