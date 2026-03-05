# CVaR Portfolio Optimization

Multi-part portfolio optimization using Conditional Value-at-Risk (CVaR) as the risk measure. Implements single-period and rolling re-optimization strategies on real equity return data (2019–2020), with analysis across multiple confidence levels.

## Author
Arturo Juarez Jr.

## Problem Formulation
Minimize CVaR_β of portfolio losses subject to:
- Budget constraint: Σ weights = 1
- Return floor: expected return ≥ R_floor
- Long-only positions

## Parts Implemented

| Part | Description |
|---|---|
| Part 2 | Single CVaR portfolio (LP formulation) |
| Part 3 | Beta sweep — compare portfolios across β = 0.90, 0.95, 0.99 |
| Part 4 | Minimize max monthly CVaR (epigraph formulation) |
| Part 5 | Rolling monthly re-optimization (252-day training window) |
| Part 6 | Weight stability analysis (month-to-month delta thresholds) |

## Key Results
- Higher β values produce more conservative portfolios concentrated in fewer assets
- Rolling re-optimization enables adaptive risk management at the cost of potential turnover
- Weight stability constraints are critical for realistic implementation (transaction costs)
- Benchmark: NDX index (excluded from investable universe)

## Repository Structure
```
├── cvar_project_full.ipynb     # Full implementation (Parts 2–6)
└── project-overview.pdf        # Problem specification
```

> **Note:** Stock return data (`stocks2019.csv`, `stocks2020.csv`) not included.

## Technologies
- Python, Gurobi (`gurobipy`), pandas, NumPy, Matplotlib

## Course
Optimization (OPT) — UT Austin McCombs School of Business, Fall 2025
