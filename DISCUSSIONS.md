# 💬 Discussions & Decisions

This is our collaborative workspace. Add questions, decisions, and insights here as we build the model together.

---

## 🎯 Core Decisions

### [DECISION] Target Sport & Betting Type
**Question:** Which sport/bet type to start with?

**Options:**
- A) NBA Moneylines (what we discussed)
- B) NBA Spreads
- C) NBA Totals
- D) Multiple simultaneously

**Decision:** NBA Moneylines
**Rationale:** 
- Simplest to model
- Lower odds variance
- Easier to backtest
- Can expand to spreads/totals later
**Date:** Feb 6, 2026

---

### [DECISION] Backtesting Methodology
**Question:** How do we validate without look-ahead bias?

**Options:**
- A) Standard train/test split (❌ biased)
- B) Walk-forward validation (✅ correct)
- C) K-fold cross-validation (❌ wrong for time series)

**Decision:** Walk-forward validation
**Details:**
- Train on 2014-2023 data
- Test on 2024 (out-of-sample)
- Retrain monthly with new data
- Never use future data to predict past

---

### [DECISION] Model Selection
**Question:** Which algorithm(s) to use?

**Options:**
- A) Logistic Regression (baseline, interpretable)
- B) XGBoost (strong tabular learner)
- C) LightGBM (faster, handles missing values)
- D) Ensemble (combine A+B+C)

**Decision:** Start with A, move to D
**Timeline:**
- Week 5: Baseline logistic regression
- Week 6: Train XGBoost
- Week 6: Train LightGBM
- Week 6: Build ensemble (vote or blend)

---

### [DECISION] Data Sources Priority
**Question:** Which data sources first?

**Must-have (P0):**
- Game results (ESPN API)
- Vegas lines (Covers.com)
- Team stats (Basketball Reference)

**Nice-to-have (P1):**
- Player injuries (FantasyPros)
- Advanced stats (NBA.com)

**Can-wait (P2):**
- Tracking data (StatsBomb)
- Detailed injury severity

**Decision:** P0 only for MVP (minimum viable product)
**Reason:** Get working model fast, iterate with better data

---

## ❓ Open Questions

### [QUESTION] How many seasons of historical data?
**Status:** NEEDS DECISION

Options:
- A) 1 season (2024-25 only)
- B) 3 seasons (2022-25)
- C) 5 seasons (2020-25)
- D) 10+ seasons (2014-25)

**Considerations:**
- More data = better patterns BUT older styles change
- NBA changes rules & teams significantly every 3-5 years
- Sweet spot: 5 seasons (enough samples, recent trends)

**Recommendation:** 5 seasons (2020-2025)

---

### [QUESTION] How to handle injuries?
**Status:** NEEDS DECISION

Options:
- A) Binary flag (player in/out)
- B) Impact score (how important is this player?)
- C) Both A + B
- D) Skip injuries for MVP, add later

**Considerations:**
- Missing All-Star = bigger impact than missing bench player
- Hard to quantify impact precisely
- Can start simple, improve later

**Recommendation:** Start with (A), upgrade to (B) in Phase 2

---

### [QUESTION] What win rate is "good"?
**Status:** ANSWERED

**Calculation:**
```
Moneyline odds ≈ -110 (standard)
This means you need to risk $110 to win $100

Breakeven: 52.4% win rate
50% win rate = -4.5% ROI (losing money)
52% win rate = +0.9% ROI (barely profitable)
53% win rate = +2.8% ROI (good)
55% win rate = +6.5% ROI (very good)
```

**Target:** 53%+ win rate (2-3% monthly ROI potential)

---

### [QUESTION] How to size bets (Kelly Criterion)?
**Status:** NEEDS DECISION

**Kelly Formula:** `bet_size = (edge / odds) * bankroll`

Example:
```
Edge: 55% win rate vs 52.4% needed = 2.6% edge
Bankroll: $10,000
Bet size: (0.026 / 1.10) * $10,000 = $236 per game
Fractional Kelly: Use 25-50% of Kelly size (safer)
Recommended: $50-100 per game to start
```

**Decision:** Use 25% Kelly size for conservative approach
**Rationale:** Reduces variance, easier to stomach downswings

---

## 📊 Progress Tracking

### Phase 1: Data Collection
- [ ] Set up GitHub repo ✅ Done
- [ ] Create documentation ✅ Done
- [ ] Write data collection script
- [ ] Scrape historical game data (2020-2025)
- [ ] Collect Vegas lines
- [ ] Validate data accuracy
- **ETA:** 2 weeks

### Phase 2: Feature Engineering
- [ ] Design feature pipeline
- [ ] Build rolling stat calculators
- [ ] Add situational features (rest, travel, etc.)
- [ ] Feature correlation analysis
- [ ] Remove redundant features
- **ETA:** 2 weeks

### Phase 3: Model Training
- [ ] Baseline model (logistic regression)
- [ ] XGBoost model
- [ ] LightGBM model
- [ ] Ensemble combination
- [ ] Hyperparameter tuning
- **ETA:** 2 weeks

### Phase 4: Backtesting
- [ ] Walk-forward validation setup
- [ ] Edge calculation (win % vs odds)
- [ ] ROI analysis
- [ ] Drawdown analysis
- [ ] Generate backtest report
- **ETA:** 2 weeks

### Phase 5: Live Testing
- [ ] Paper trading (fake money)
- [ ] Monitor daily predictions
- [ ] Compare to backtest
- [ ] Small real positions ($10-50/game)
- [ ] Document lessons learned
- **ETA:** Ongoing

---

## 🔧 Technical Decisions

### [DECISION] Data Format
**Format:** CSV (simple) → Parquet (later for efficiency)
**Reason:** CSV for quick start, Parquet for scale

### [DECISION] Python Libraries
**Core:**
- pandas (data manipulation)
- numpy (calculations)
- scikit-learn (baseline models)
- xgboost (primary model)
- lightgbm (secondary model)

### [DECISION] Project Structure
```
sports-prediction-ai/
├── data/raw/        (downloaded data)
├── data/processed/  (cleaned & features)
├── scripts/         (Python pipelines)
├── notebooks/       (analysis & exploration)
├── models/          (trained models)
├── results/         (backtest output)
└── config/          (settings & parameters)
```

---

## 📝 Lessons Learned

*(We'll fill this as we go)*

### What Worked
- [To be added after experiments]

### What Didn't Work
- [To be added after experiments]

### Gotchas to Watch For
- Look-ahead bias in backtesting
- Market moving after line prediction
- Data quality issues (missing values)
- Overfitting to historical data

---

## 🎯 Next Immediate Actions

**This week:**
1. ✅ Create GitHub repo
2. ✅ Write documentation
3. ⬜ Finalize data sources
4. ⬜ Write first data collection script
5. ⬜ Run backtest on 5 games (proof of concept)

**Questions for you:**
1. Do these decisions align with your vision?
2. Any data sources you prefer?
3. Any models you've used before?
4. Bankroll size for live testing?
5. Risk tolerance (how big downswings can you handle)?

---

## 💡 Ideas & Brainstorms

### Feature Ideas to Test
- [ ] Last 5 vs last 10 game averages
- [ ] Team strength of schedule
- [ ] Vegas move analysis (how much lines moved)
- [ ] Public betting percentages (if available)
- [ ] Player rest days distribution
- [ ] Back-to-back game effect
- [ ] Scoring trends (trending up/down)
- [ ] Defensive improvements/decline

### Model Improvements (Later)
- [ ] Ensemble voting
- [ ] Stack models (meta-learner)
- [ ] Bayesian optimization for hyperparams
- [ ] Neural networks (if we have volume)
- [ ] Separate models for home/away
- [ ] Separate models by season (to adapt)

---

## 📞 Communication

**How to add to this document:**
1. Use [DECISION] for finalized choices
2. Use [QUESTION] for things needing input
3. Use [IDEA] for brainstorms
4. Use [ISSUE] for problems/blockers
5. Add timestamp when possible
6. Tag sections clearly

**Format template:**
```markdown
### [TAG] Short Title
**Status:** OPEN / IN PROGRESS / DECIDED / BLOCKED

**Context:**
[Explain the situation]

**Options:**
- A) Option 1 (pros/cons)
- B) Option 2 (pros/cons)

**Decision:** [Your choice]
**Rationale:** [Why this choice]
**Next Steps:** [What happens now]
```

---

**Last Updated:** Feb 6, 2026  
**Owner:** Milton + You  
**Status:** 🟡 Active Discussion
