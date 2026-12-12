# NBA Career Longevity Analysis: Jordan vs LeBron vs Kobe

A comprehensive comparative analysis of three NBA legends — **Michael Jordan**, **LeBron James**, and **Kobe Bryant** — using statistical analysis, machine learning, and data visualization to examine career trajectories, predict hiatus performance, and quantify era-adjusted greatness.

## Project Overview

This project normalizes the careers of three NBA legends onto a shared **"Year N" timeline** (Year 1 = rookie season), explicitly accounting for Michael Jordan's hiatus years, and builds predictive models to estimate his performance during those gaps. The analysis includes data integrity audits, multi-model machine learning, era-adjusted comparisons, and advanced statistical visualizations.

## Key Questions Answered

1. **How do the three careers compare when normalized to a common timeline?**
2. **What would Jordan have produced during his hiatus years** (1993–94, 1998–2001) had he played?
3. **How do predicted hiatus stats compare to the era's actual elite performers** (Kobe Bryant)?
4. **How reliable are these predictions?** (Model validation, overfitting checks, uncertainty quantification)
5. **What does this tell us about Jordan's historical standing** relative to his era peers?

## Project Structure

```
NBA_Career_Longevity.ipynb    # Main analysis notebook (58 cells)
├── Data Loading & Cleaning           # Cells 1-4
├── Career Overview & Visualizations  # Cells 5-11
├── Data Integrity Audit              # Cells 12-18
├── ML Framework: Hiatus Prediction   # Cells 19-27
├── Era Comparison: Jordan vs Kobe    # Cells 28-33
├── Advanced Diagnostics              # Cells 34-41
├── Advanced Statistical Analyses     # Cells 38-55
│   ├── Efficiency Metrics (TS%, eFG%, PTS/100 poss)
│   ├── Correlation Heatmaps
│   ├── Aging Curves with 95% CI
│   ├── Rolling Window Performance
│   ├── Era-Adjusted Metrics
│   ├── Radar Charts
│   ├── Peak vs Longevity Trade-off
│   ├── Feature Importance (Random Forest)
│   ├── Residual Analysis
│   ├── Bootstrap Prediction Intervals
│   └── Season-by-Season Comparison
└── Summary Dashboard                 # Final cell
```

## Data Sources

- **Per-game `.xls` databanks** (Basketball-Reference-style HTML tables) for all three players
- **11 stat tables per player**: Per Game, Totals, Advanced, Adjusted Shooting, Per 36, Per 100 Poss, Shooting, All-Star Games, Game Highs, Play-by-Play, Playoffs Series
- Local files organized in player-specific databank folders

## Key Results

### Career Overview
| Player | Career Span (Year-N) | Seasons Played | Gap Years | Career PPG | Peak PPG |
|--------|---------------------|----------------|-----------|------------|----------|
| Michael Jordan | 1–19 | 15 | 4 (Y10, Y15–Y17) | 29.5 | 37.1 (Y3) |
| LeBron James | 1–24 | 24 | 0 | 26.4 | 31.4 (Y3) |
| Kobe Bryant | 1–20 | 20 | 0 | 24.2 | 35.4 (Y10) |

### Hiatus Predictions (Ridge Model, 95% CI)
| Season | Year N | PPG | RPG | APG |
|--------|--------|-----|-----|-----|
| 1993–94 | Y10 | 30.9 [28.8–33.1] | 6.4 [5.7–7.2] | 5.3 [4.4–6.2] |
| 1998–99 | Y15 | 27.9 [25.7–29.7] | 5.6 [4.7–6.8] | 3.8 [2.4–5.3] |
| 1999–00 | Y16 | 26.8 [24.8–29.3] | 5.6 [4.7–7.3] | 3.8 [1.9–5.5] |
| 2000–01 | Y17 | 25.7 [23.4–29.3] | 5.6 [4.5–7.6] | 3.7 [1.2–5.5] |

### Era Comparison (Jordan vs Kobe, 1998–2001)
| Season | Jordan Predicted PPG | Kobe Actual PPG | Difference |
|--------|---------------------|-----------------|------------|
| 1998–99 | 27.3 | 19.9 | **+7.4** |
| 1999–00 | 26.2 | 22.5 | **+3.7** |
| 2000–01 | 24.9 | 28.5 | **–3.6** (Kobe surpasses) |

### Model Validation
| Model | PPG MAE (LOOCV) | PPG MAE (Comeback Check) | Status |
|-------|-----------------|--------------------------|--------|
| Ridge (poly) | 3.49 | **0.22** | ✅ Best genuine performer |
| Random Forest | 3.43 | 0.88 | Good |
| Gradient Boosting | 3.43 | 0.00* | ❌ Overfit (R²=1.000) |
| SVR (rbf) | 5.06 | 1.17 | Poor |

*GradientBoosting overfits the tiny n=14 training sample (R²=1.000 on 4 comeback seasons)

## Quick Start

### Prerequisites
```bash
pip install pandas numpy matplotlib scikit-learn scipy
```

### Data Structure
```
NBA Project/
├── Michael Jordan Databank/
│   ├── MJ Per Game.xls
│   ├── MJ Totals.xls
│   └── ... (11 files)
├── LeBron Databank/
│   └── ... (11 files)
├── Kobe Bryant Databank/
│   └── ... (11 files)
└── NBA_Career_Longevity.ipynb
```

### Run
Open `NBA_Career_Longevity.ipynb` in Jupyter and run all cells sequentially. All 58 cells execute without errors.

## Methodology

### 1. Year-N Normalization
- Year 1 = rookie season for each player
- Gap seasons (Jordan's retirements) explicitly flagged and counted in timeline
- Shared axis: Year 1–24 (LeBron's 24-year span is longest)

### 2. Data Integrity Audit
- Age progression: sequential (+1/year) ✅
- Implausible values: none (G ≤ 82, PTS ≤ 50, MP ≤ 48) ✅
- Cross-table validation: Per Game × G ≈ Totals (within 5 pts) ✅
- Missing data: confined to ancillary tables' merged-header artifacts ✅

### 3. ML Framework
- **Training**: Jordan's 14 active seasons (n=14)
- **Features**: Year, Age, Age², Year², G, MP, lag_PTS, lag_TRB, lag_AST (+ 4 efficiency metrics in extended model)
- **Validation**: LOOCV + Comeback Check (Y11–Y14)
- **Models**: Ridge (poly), Random Forest, Gradient Boosting, SVR

### 4. Era Adjustment
- League-average approximations by era (5 periods: 1984–2027)
- PPG adjusted: `Player PPG / League Avg PPG × 100`
- TS% adjusted relative to league FG%

## Key Visualizations

| Visualization | Purpose |
|--------------|---------|
| PPG Career Arc | Actual + predicted hiatus + gap shading |
| Continuity Timeline | Played vs missed vs inactive by Year-N |
| Efficiency vs Volume | TS% vs FGA, PPG vs eFG%, 3P% vs 3PA |
| Correlation Heatmaps | Stat interdependencies per player |
| Aging Curves | Quadratic fits + bootstrap 95% CI |
| Rolling 3Y Averages | Smoothed career trajectories |
| Era-Adjusted PPG | PPG relative to league average (100 = avg) |
| Radar Charts | 11-dimension skill profiles |
| Peak vs Longevity | Peak PPG vs seasons; consistency vs decline |
| Feature Importance | RF: lag_PTS, Age, Year dominate |
| Residual Analysis | Predicted vs actual, residuals vs predicted |
| Prediction Intervals | Bootstrap 95% CI for hiatus years |
| Confusion Matrices | Binned tier prediction (illustrative only) |
| Convolution Smoothing | 1D moving average + Gaussian kernels |
| Missing Data Heatmap | Top 15 columns with ≥10 missing values |

## Limitations

1. **Small sample** (n=14 active seasons) → high uncertainty in extrapolation
2. **GradientBoosting overfits** (R²=1.000 on 4 comeback seasons) — excluded from final predictions
3. **Extrapolation into gaps** → errors likely larger than comeback check (MAE ~2 PPG)
4. **No contemporary for 1993–94 gap** — prediction unverifiable
5. **Model assumes smooth aging curve** — cannot predict outlier peaks (e.g., 1995–96)
6. **Era adjustment uses rough league averages**
7. **Playoff data not available** in dataset (multi-index header parsing issues)

## Interpretation Guide

- **Year-N normalization** enables fair developmental comparison across eras
- **Ridge (poly) model** is primary predictor — regularized, stable extrapolation
- **Prediction intervals** (±5 PPG) reflect genuine uncertainty from small sample
- **Era-adjusted metrics** control for league context (pace, rule changes, offensive environment)
- **GradientBoosting's perfect R²=1.000** is a red flag — memorization, not skill

## License

This project is for educational and analytical purposes. NBA data sourced from Basketball-Reference.com.

---

*Last updated: December 2026 | Notebook: 58 cells, all passing*