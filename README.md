# Sports Prediction AI Model 🏀

A collaborative project to build a machine learning model for NBA game predictions and sports betting edge.

**Status:** 🚀 In Development  
**Target Sport:** NBA (Basketball)  
**Goal:** Build a 52-55%+ win rate prediction model with consistent ROI

---

## 📋 Project Overview

This project aims to build an autonomous AI system that:
1. Collects historical & real-time NBA game data
2. Engineers predictive features from raw stats
3. Trains machine learning models (XGBoost, LightGBM)
4. Identifies betting edges through market analysis
5. Backtests strategies with proper validation
6. Calculates expected ROI using Kelly Criterion

---

## 🎯 Quick Start

**Phase 1:** Data Collection (Weeks 1-2)
- Scrape historical NBA data (2014-2025)
- Collect betting market data
- Set up data pipeline

**Phase 2:** Feature Engineering (Weeks 3-4)
- Build rolling averages (5, 10, 20-game windows)
- Create situational indicators (rest, travel, injuries)
- Calculate advanced metrics

**Phase 3:** Model Training (Weeks 5-6)
- Train baseline models (logistic regression)
- Build ensemble (XGBoost + LightGBM)
- Hyperparameter tuning

**Phase 4:** Backtesting & Validation (Weeks 7-8)
- Walk-forward validation (proper time-series testing)
- Edge calculation (win % vs odds)
- Risk analysis

**Phase 5:** Live Testing (Weeks 9+)
- Paper trade (fake money)
- Small real positions ($10-50 per bet)
- Monitor performance vs backtest

---

## 📂 Project Structure

```
sports-prediction-ai/
├── README.md                    # This file
├── DISCUSSIONS.md               # Our collaboration notes
├── DATA_REQUIREMENTS.md          # Detailed data specs
├── ARCHITECTURE.md              # System design & flow
├── FEATURES.md                  # Feature engineering guide
├── MODELS.md                    # Model specifications
├── BACKTESTING.md               # Validation methodology
│
├── data/
│   ├── raw/                     # Downloaded/scraped data
│   ├── processed/               # Cleaned & engineered data
│   └── sources.txt              # Data source documentation
│
├── scripts/
│   ├── 01_collect_data.py       # Data scraping pipelines
│   ├── 02_clean_data.py         # Data cleaning & validation
│   ├── 03_engineer_features.py  # Feature creation
│   ├── 04_train_models.py       # Model training
│   ├── 05_backtest.py           # Backtesting framework
│   └── 06_predictions.py        # Live predictions
│
├── notebooks/
│   ├── 01_EDA.ipynb             # Exploratory data analysis
│   ├── 02_Feature_Analysis.ipynb # Feature importance
│   └── 03_Backtest_Review.ipynb # Results analysis
│
├── models/
│   ├── baseline.pkl             # Logistic regression baseline
│   ├── ensemble.pkl             # XGBoost + LightGBM ensemble
│   └── performance.json         # Model metrics
│
├── config/
│   ├── data_config.yaml         # Data sources & paths
│   ├── feature_config.yaml      # Feature definitions
│   └── model_config.yaml        # Model hyperparameters
│
└── results/
    ├── backtest_results.csv     # Historical performance
    ├── edge_analysis.json       # Win rate vs odds
    └── roi_metrics.json         # ROI calculations
```

---

## 💬 How We Collaborate

### Discussions & Decisions
- **DISCUSSIONS.md** = Our shared notes, decisions, experiments
- Update it as we progress
- Document what worked, what didn't

### Questions?
- Add to DISCUSSIONS.md
- Tag sections with [QUESTION], [DECISION], [BLOCKER]
- Example:
  ```
  ## [DECISION] Which Data Source for Injuries?
  Option A: NBA.com official
  Option B: FantasyPros (aggregated)
  Decision: Use both + cross-validate
  Rationale: FantasyPros is faster, NBA is authoritative
  ```

---

## 📊 Data Overview

**What we need:**

| Category | Details | Source | Priority |
|----------|---------|--------|----------|
| Game Results | Scores, dates, locations | NBA.com, ESPN | P0 |
| Team Stats | PPG, FG%, rebounds, etc. | Basketball Reference | P0 |
| Betting Lines | Opening, closing, spread | Covers.com | P0 |
| Player Stats | Individual performance | NBA.com | P1 |
| Injuries | Player status, return dates | FantasyPros | P1 |
| Advanced Metrics | TS%, Usage, Rating+/- | NBA.com/stats | P2 |

**Current Status:**
- ⬜ Not started
- 🟡 In progress
- ✅ Complete

---

## 🚀 Getting Started

### 1. Clone & Setup
```bash
git clone https://github.com/miltosgm/sports-prediction-ai.git
cd sports-prediction-ai
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

### 2. Configure Data Sources
```bash
cp config/data_config.yaml.example config/data_config.yaml
# Edit with your API keys, data paths
```

### 3. Run Data Collection
```bash
python scripts/01_collect_data.py --season 2024-25
```

### 4. Check Progress
```bash
python scripts/00_status.py  # Shows what's been collected
```

---

## 📈 Success Metrics

**Phase 1 (Data):**
- ✅ Collect 1000+ historical games
- ✅ 98%+ data completeness
- ✅ Validate data accuracy vs official sources

**Phase 2 (Features):**
- ✅ Create 50+ features
- ✅ Feature correlation analysis
- ✅ Identify non-correlated features to remove

**Phase 3 (Model):**
- ✅ Baseline accuracy: 50%+
- ✅ Ensemble accuracy: 52%+
- ✅ Model stability across time periods

**Phase 4 (Backtest):**
- ✅ Win rate: 53%+
- ✅ Consistency: No >20% drawdowns
- ✅ Edge vs odds: Positive expected value

**Phase 5 (Live):**
- ✅ Paper trading performance matches backtest (±2%)
- ✅ Real money performance ≥ 50% of backtest ROI
- ✅ Monthly profit > 5% of starting bankroll

---

## 🛠️ Tech Stack

- **Language:** Python 3.9+
- **Data:** Pandas, NumPy, Polars
- **ML:** XGBoost, LightGBM, Scikit-learn
- **Backtesting:** Walk-forward validation (custom)
- **Visualization:** Matplotlib, Plotly, Seaborn
- **APIs:** ESPN, NBA.com, Covers.com

---

## 📚 Resources

- [NBA.com/stats API](https://stats.nba.com)
- [Basketball Reference](https://www.basketball-reference.com)
- [Covers.com](https://www.covers.com/sport/basketball/nba)
- [StatsBomb](https://statsbomb.com)
- [Pinnacle Odds](https://www.pinnacle.com)

---

## ⚠️ Important Notes

1. **Backtesting ≠ Reality**
   - Historical data has look-ahead bias
   - Must use walk-forward validation
   - Real trading will vary

2. **No Guarantee of Profit**
   - Past performance ≠ future results
   - Risk management is critical
   - Start with small positions

3. **Bankroll Management**
   - Never bet more than 2% per game
   - Use Kelly Criterion for sizing
   - Accept variance (monthly swings normal)

4. **Legal Considerations**
   - Check local laws on sports betting
   - Responsible gambling
   - Tax implications

---

## 📝 Next Steps

1. ✅ Create this repo
2. ⬜ Create DISCUSSIONS.md (start collaborating)
3. ⬜ Create DATA_REQUIREMENTS.md (detailed specs)
4. ⬜ Create ARCHITECTURE.md (system design)
5. ⬜ Write data collection scripts
6. ⬜ Begin Phase 1 (data)

---

## 👥 Contributors

- **Milton** (Lead)
- **You** (Collaborator)

---

## 📞 Questions?

Open DISCUSSIONS.md and add your question there!

---

**Last Updated:** Feb 6, 2026  
**Phase:** Planning  
**Status:** 🟡 Ready to start Phase 1
