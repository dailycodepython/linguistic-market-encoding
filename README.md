# Linguistic Market Encoding: A Markov Bigram Barbell Strategy

[![Python 3.9+](https://shields.io)](https://python.org)
[![Methodology](https://shields.io)]()
[![Strategy Type](https://shields.io)]()
[![License: MIT](https://shields.io)](https://opensource.org)

An empirical quantitative research project exploring **Symbolic Aggregate Approximation (SAX)** with non-uniform, density-mapped quantile bins modeled after the natural character frequencies of the English alphabet.

By transforming continuous daily equity returns into discrete "market text," this framework uncovers statistically significant 2-letter transition patterns (**bigrams**) across 99 liquid U.S. equities. Combined with overlapping 2-day tranches and strict position capping, the model produces a low-volatility **Portable Alpha / Barbell strategy** (~90% risk-free cash + ~10% high-expectancy tactical exposure).

---

## 1. Core Hypothesis & "Bell-Curve" Alphabet Mapping

Standard symbolic discretization divides time series into uniform intervals. However, financial returns exhibit strong leptokurtosis ("fat tails") and dense clustering around zero.

To mirror the natural information density of human language, we map the 26 letters of the English alphabet onto the empirical distribution of daily returns in a symmetric **"Bell-Curve" layout**:
* **The Center (High Frequency = Low Volatility):** The most frequent English letter, **`E` (12.70%)**, is anchored directly around the median (~0.00% daily return), capturing quiet market sessions within a tight ~0.20% corridor. Subsequent high-frequency letters (`T`, `A`, `O`, `I`, `N`) expand outward symmetrically.
* **The Tails (Low Frequency = Extreme Shocks):** Rare letters are pushed to the extremes of the distribution. **`Q` (0.10%)** and **`J` (0.15%)** encode severe market crashes (left tail), while **`X` (0.15%)** and **`Z` (0.07%)** capture extreme relief rallies (right tail).

### Cross-Asset Volatility Normalization
Quantile boundaries are computed **individually for each stock** using only historical data available up to day \(t\). Consequently, the letter `V` for a low-volatility consumer staple (`KO`) and the letter `V` for a high-beta tech stock (`NVDA`) represent the exact same statistical rarity (~1% left-tail event). This enables **cross-sectional data pooling** across 99 equities (~300,000 trading days) to populate a unified \(26 \times 26\) (676-state) Markov transition matrix.

---

## 2. Experimental Progression & Empirical Validation

All experiments were conducted using strict **daily expanding-window Walk-Forward validation** (2015–2026, with out-of-sample trading starting at the midpoint in 2021), incorporating transaction costs and slippage (`2 bps` per turnover) alongside a risk-free cash yield (`4.0%` annualized).

### A. Ablation Study 1: Sequence Memory Depth (\(N\)-Gram Order)
Testing 1-grams (\(26\) states), 2-grams (\(676\) states), and 3-grams (\(17,576\) states) on the 99-stock universe (`Hold 2d`, `4%` per tranche) reveals a classic bias-variance trade-off peaking sharply at **2-grams**:

| Model Complexity | State Space | Out-of-Sample CAGR | Max Drawdown | Sharpe Ratio (\(R_f=4\%\)) | Calmar Ratio | Avg. Capital Deployed | Avg. Active Positions | Diagnosis |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **Equal-Weight B&H** | — | 16.44% | -18.42% | 0.84 | 0.89 | 100.0% | 99.0 | Passive Benchmark |
| **1-Gram (1-Day)** | \(26\) | 2.57% | -7.85% | -0.33 | 0.33 | 5.2% | 1.3 | **Underfitting:** Insufficient context |
| **2-Gram (Bigram)** | **\(676\)** | **6.94%** | **-3.98%** | **0.72** | **1.75** | **9.6%** | **2.4** | **Optimal Sweet Spot** |
| **3-Gram (Trigram)** | \(17,576\) | 0.87% | -9.91% | -0.63 | 0.09 | 43.4% | 10.6 | **Overfitting:** Curse of dimensionality |

### B. Ablation Study 2: Horizon, Sizing & Regime-Switching Tests
To follow the principle of parsimony (Occam's razor), we also tested alternative holding periods, position sizing rules, and a 20-day volatility regime switcher:

| Research Iteration | Universe | Holding Period | Position Sizing | Out-of-Sample CAGR | Max Drawdown | Sharpe Ratio (\(R_f=4\%\)) | Calmar Ratio | Avg. Capital Deployed |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **1. Uncapped Pooled** | 25 Stocks | 1 Day | \(100\% / N_{\text{signals}}\) | 8.12% | -24.60% | 0.24 | 0.33 | 42.0% |
| **2. Capped Pooled (25)** | 25 Stocks | 1 Day | 4% per signal | 4.36% | -1.36% | 0.20 | 3.22 | 3.6% |
| **3. Capped Pooled (99)** | 99 Stocks | 1 Day | 4% per signal | 5.03% | -4.37% | 0.33 | 1.15 | 5.3% |
| **4. Regime-Switching** | 99 Stocks | 2 Days | 4% per tranche | 5.26% | -8.13% | 0.27 | 0.65 | 15.2% |
| **5. Final Barbell Model** | **99 Stocks** | **2 Days** | **4% per tranche** | **6.94%** | **-3.98%** | **0.72** | **1.75** | **9.6%** |

### Key Takeaways
1. **The 48-Hour Alpha Half-Life:** Extending the holding period from 1 day to **2 overlapping trading days** more than doubled the Sharpe Ratio (`0.33` → `0.72`) and nearly tripled excess return over cash (`+1.03%` → `+2.94%` net alpha).
2. **Why Regime-Switching Was Rejected:** Splitting historical observations into separate low- and high-volatility matrices halved sample density and degraded out-of-sample Sharpe (`0.72` → `0.27`). Because individual stock quantile grids already adapt dynamically to volatility via rare tail letters, a single unified transition matrix is superior.
3. **Synthetic Bond / Barbell Profile:** Deploying an average of just **9.6%** of capital (leaving **90.4%** in risk-free cash) yields a **1.75 Calmar Ratio**—nearly double the passive equity benchmark (`0.89`)—making it ideal as a **Portable Alpha overlay**.

---
<img width="1086" height="485" alt="image" src="https://github.com/user-attachments/assets/505270a4-8b26-4a63-9e25-1ce793140100" />

## 3. Final Strategy Specification

1. **Daily Re-Estimation (At Close of Day \(t\)):**
   * Update expanding quantile boundaries for each of the 99 equities using the English letter frequency distribution (`Q` to `Z`).
   * Encode historical returns into integers \(0 \dots 25\) and compute the unified 676-state bigram transition table.
2. **Signal Generation:**
   * **Long Entry (`+4%` tranche):** Triggered if historical bigram expected next-day return \(E[R_{t+1} \mid \text{Bigram}_t] > +0.50\%\) and sample count \(N \ge 15\).
   * **Short Entry (`-4%` tranche):** Triggered if \(E[R_{t+1} \mid \text{Bigram}_t] < -0.50\%\) and sample count \(N \ge 15\).
3. **Portfolio & Tranche Management:**
   * Each signal opens a `4%` tranche held for **2 trading days** (\(t+1\) and \(t+2\)). Consecutive signals on the same ticker stack up to `8%`.
   * Gross portfolio exposure is hard-capped at `100%` (no leverage); uninvested cash earns the daily risk-free rate.

---

## 4. Repository Structure

```text
├── notebooks/
│   ├── 01_density_alphabet_mapping.ipynb       # Bell-curve quantile mapping & Markov heatmaps
│   ├── 02_bigram_stat_significance.ipynb       # Bigram EV, standard deviation & Profit Factor
│   ├── 03_walkforward_sp100_barbell.ipynb      # Multi-asset Walk-Forward backtest (Hold 1d–5d)
│   └── 04_ablation_ngrams_and_regimes.ipynb    # 1/2/3-Gram comparison & regime-switching tests
├── src/
│   └── backtester.py                           # Vectorized Walk-Forward & tranche engine
├── requirements.txt
└── README.md
```

---

## 5. Quick Start

### Installation
```bash
git clone /github.com](https://github.com/dailycodepython/
cd linguistic-market-encoding
pip install -r requirements.txt
```

### Dependencies
* `numpy`
* `pandas`
* `yfinance`
* `matplotlib`
* `seaborn`

### Running the Backtest
```bash
python src/backtester.py
```

---

## Disclaimer
*This repository is strictly for educational and quantitative research purposes. Past performance in Walk-Forward simulations does not guarantee future results. Nothing in this project constitutes financial or investment advice.*

