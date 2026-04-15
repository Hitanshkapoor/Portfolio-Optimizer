# Equity Portfolio Optimiser

> **Institutional-grade portfolio analytics in a single HTML file.**  
> Upload your Zerodha Holdings Statement. Get a full quantitative picture of your equity portfolio — Markowitz optimisation, CAPM alpha decomposition, stress testing, and an exact share-level transition plan. Everything runs privately in your browser. No server. No API key. No data ever leaves your device.

**[→ Live Demo](https://YOUR-USERNAME.github.io/portfolio-optimizer/)** &nbsp;|&nbsp; [LinkedIn](https://linkedin.com/in/hitansh-kapoor)

---

## What it does

You upload a Zerodha Holdings Excel file. The tool automatically fetches five years of daily adjusted close prices from Yahoo Finance for every NSE stock in your portfolio, then runs a full suite of quantitative analytics — all in real time, all client-side.

| Screen | Analytics |
|---|---|
| **Holdings** | Live CMP (updated from Yahoo), market value, unrealised P&L, per-stock estimated CAGR, LTCG / STCG / Mixed tax classification |
| **Efficient Frontier** | 6,000 Monte Carlo simulations, envelope frontier line, Capital Market Line, four portfolio profiles plotted |
| **CAPM & SML** | Security Market Line, Jensen's Alpha per stock, Treynor Ratio, Sortino Ratio, portfolio-level β and α |
| **Portfolio Profiles** | Conservative (Min Variance), Balanced (mid-frontier), Aggressive (Max Return), Optimal (Max Sharpe) — each with exact transition plan |
| **Transition Plan** | Exact shares to BUY / SELL / HOLD, trade value in ₹, LTCG / STCG tax treatment on sells, concise written rationale per stock |
| **Stress Test** | β-weighted crash scenarios at −15%, −30%, −45%; cross-profile comparison; recovery time estimates labelled with the assumed return |
| **Sector Analysis** | Current vs Optimal vs Nifty 50 benchmark; Brinson-Hood-Beebower allocation + selection attribution |
| **Risk Analytics** | Max Drawdown, Calmar, Sortino, rolling 1-year Sharpe, historical drawdown path, VaR 95% & 99%, CVaR 95%, skewness, excess kurtosis |
| **Correlation Matrix** | N×N heatmap with ρ values inside cells; teal = low correlation (diversification benefit), terracotta = high correlation (redundant exposure) |

---

## CFA Level 1 Concepts Applied

This project is a direct application of the quantitative and portfolio management curriculum from the CFA Level 1 programme. Every module below maps to a specific section of the tool.

### Portfolio Management

**Mean-Variance Optimisation (Markowitz)**  
The efficient frontier is constructed by running 6,000 Monte Carlo simulations — each a random portfolio of weights drawn from a Dirichlet distribution. The expected return vector and the annualised covariance matrix are estimated from five years of daily adjusted close prices. Four portfolios are extracted: minimum variance, maximum Sharpe, maximum return, and a balanced midpoint.

```
E[Rp] = Σ wᵢ · μᵢ                          (portfolio expected return)
σ²p   = Σᵢ Σⱼ wᵢ wⱼ σᵢⱼ                     (portfolio variance — full covariance sum)
σᵢⱼ   = ρᵢⱼ · σᵢ · σⱼ                       (covariance from correlation)
```

**Capital Market Line**  
The CML is drawn from the risk-free rate (India 10Y G-Sec, 7.0%) through the Maximum Sharpe portfolio — the tangency point on the frontier.

```
E[Rp] = Rf + [(E[Rm] - Rf) / σm] · σp      (CML equation)
```

**Capital Asset Pricing Model — CAPM (Sharpe, 1964)**  
Beta is estimated by regressing each stock's daily returns against the Nifty 50 benchmark (fetched separately from Yahoo Finance). Jensen's Alpha measures return earned above what CAPM predicts for the level of systematic risk taken.

```
E[Ri] = Rf + βᵢ · (E[Rm] - Rf)             (Security Market Line)
αᵢ    = Rᵢ - [Rf + βᵢ · ERP]               (Jensen's Alpha)
```

Parameters: Rf = 7.0% (India 10Y G-Sec), ERP = 6.5% (Damodaran India 2024).

**Security Market Line**  
Every stock is plotted against the SML. Stocks above the line (α > 0) are generating excess return relative to their systematic risk — candidates for overweighting. Stocks below (α < 0) underperform their CAPM fair compensation — candidates for reduction.

### Risk Management

**Sharpe Ratio**  
Used as the primary objective for portfolio optimisation. Maximising Sharpe is equivalent to finding the tangency portfolio in the Markowitz framework.

```
Sharpe = (Rp - Rf) / σp
```

**Sortino Ratio**  
Used as a diagnostic metric alongside Sharpe. Penalises only downside deviation (returns below Rf/252) — a fairer measure when upside volatility is large and desirable. Downside deviation is annualised by multiplying the daily downside standard deviation by √252.

```
Sortino = (Rp - Rf) / σ_downside
σ_downside = √[ (1/n) · Σ min(Rᵢ - Rf/252, 0)² · 252 ]
```

**Why Sharpe for optimisation and not Sortino?** The Markowitz framework uses variance by definition. Optimising on Sortino is a different framework (Mean-Semivariance, Estrada 2002) requiring a separate frontier construction. In Monte Carlo context, random portfolios with extreme weights can have near-zero negative-return days — producing artificially infinite Sortino values that destabilise `argmax`. Sharpe is robust across all 6,000 simulations. Sortino is reported everywhere as a richer risk diagnostic.

**Maximum Drawdown & Calmar Ratio**

```
MDD   = max[(Peak - Trough) / Peak]         (over full price history)
Calmar = Ann. Return / MDD                  (return per unit of worst loss)
```

**Value at Risk & CVaR (Expected Shortfall)**

```
VaR 95%  = 5th percentile of daily return distribution (negated)
CVaR 95% = mean of worst 5% of daily returns (negated)
```

CVaR captures tail severity that VaR misses — it answers not just "what is the threshold loss" but "how bad is it on the worst days." Both are reported for current and optimal portfolios.

**Rolling Sharpe**  
A 252-day rolling Sharpe window is plotted to show how risk-adjusted performance has varied through time — revealing regime changes, drawdown periods, and recovery.

### Equity Valuation & Fixed Income

**Treynor Ratio**

```
Treynor = (Rp - Rf) / βp                   (excess return per unit of market risk)
```

Reported at both the individual stock level and portfolio level. Treynor is appropriate when the investor holds a well-diversified portfolio and cares only about systematic risk.

**LTCG / STCG Tax Treatment (India)**  
Holdings are classified using the Zerodha `Quantity Long Term` field:
- `qty_lt >= qty` → all shares held > 12 months → **LTCG: 12.5% on gains above ₹1.25 lakh**
- `qty_lt = 0` → all shares held ≤ 12 months → **STCG: 20% flat**
- `0 < qty_lt < qty` → **Mixed** — LTCG tranche first, STCG on remainder

Tax applies **only on sale**. No tax event on purchase or while holding. The transition plan reflects this correctly — BUY actions carry no tax label; SELL actions show the applicable rate and estimated gain on the shares being sold.

**Est. CAGR Approximation**

```
Est. CAGR = (Market Value / Total Invested)^(1/5) - 1
```

This is a CAGR approximation, not true XIRR (which requires individual purchase dates not available in the Zerodha Holdings file). Clearly labelled as "Est. CAGR" in the UI.

### Quantitative Methods

**Covariance Matrix**  
Constructed as the sample covariance of daily returns, annualised by multiplying by 252. Consistent with the annualised volatility definition (sample standard deviation × √252 squared = sample variance × 252).

```
σᵢⱼ_annual = [ Σ (rᵢ - r̄ᵢ)(rⱼ - r̄ⱼ) / (T-1) ] × 252
```

**Correlation Matrix**  
Derived from the covariance matrix. Since √252 appears in both numerator and denominator it cancels — correlation is dimensionless and scale-invariant.

```
ρᵢⱼ = σᵢⱼ_annual / (σᵢ_annual · σⱼ_annual)  =  σᵢⱼ_daily / (σᵢ_daily · σⱼ_daily)
```

**Return Distribution — Skewness & Kurtosis**

```
Skewness        = (1/n) · Σ [(rᵢ - r̄) / σ]³
Excess Kurtosis = (1/n) · Σ [(rᵢ - r̄) / σ]⁴  -  3
```

Negative skewness signals a left-tailed, crash-prone return distribution. Excess kurtosis above zero indicates fatter tails than a normal distribution assumes — meaning standard VaR models understate actual loss risk.

**Brinson-Hood-Beebower Sector Attribution**

```
Selection Effect = wBenchmark × (rPortfolio_sector - rMarket)
```

Implemented with Nifty 50 sector weights as the benchmark. Measures whether stock selection within each sector adds or destroys value relative to passive index exposure.

---

## Technical Architecture

```
Single HTML file (~100KB)          No backend. No database. No login.
│
├── XLSX.js (CDN)                  Parses Zerodha Holdings .xlsx client-side
├── Plotly.js (CDN)                All charts — frontier, SML, heatmap, distributions
├── Google Fonts (CDN)             Playfair Display, Lora, JetBrains Mono
│
├── Yahoo Finance (CORS proxy)     5-year daily adjusted close prices per NSE stock
│   ├── Primary: allorigins.win
│   ├── Fallback: corsproxy.io
│   └── Direct fetch (last resort)
│
└── Nifty 50 (^NSEI)              Benchmark for beta regression and sector comparison
```

**All computation is client-side JavaScript.** The only external network requests are to Yahoo Finance (via CORS proxy) to fetch price data. No user data is ever sent to any server.

---

## Formula Reference

| Metric | Formula | Notes |
|---|---|---|
| Daily Return | `(Pₜ - Pₜ₋₁) / Pₜ₋₁` | Arithmetic return |
| Ann. Mean | `μ_daily × 252` | Arithmetic, correct for Markowitz |
| Ann. Vol | `σ_daily × √252` | Bessel correction (T−1) |
| Ann. Covariance | `cov_daily × 252` | Consistent with vol² |
| Portfolio Variance | `Σᵢ Σⱼ wᵢ wⱼ σᵢⱼ` | Full covariance sum |
| Sharpe | `(Rp - Rf) / σp` | Rf = 7.0% India 10Y |
| Sortino | `(Rp - Rf) / σ_down` | Downside dev × √252 |
| Max Drawdown | `(Peak - Trough) / Peak` | Running maximum |
| Calmar | `Ann. Return / MDD` | >1.0 = strong discipline |
| VaR 95% | `−P5(daily returns)` | 5th percentile, negated |
| CVaR 95% | `−mean(worst 5% days)` | Expected Shortfall |
| Beta | `Cov(Rstock, Rmkt) / Var(Rmkt)` | Daily, vs Nifty 50 |
| Jensen's Alpha | `Ractual − [Rf + β × ERP]` | ERP = 6.5% |
| Treynor | `(Rp - Rf) / βp` | Per unit of market risk |
| Est. CAGR | `(MktVal/Invested)^(1/5) − 1` | Approximation, labelled |
| TC (Zerodha) | `0.1% × Σ\|Δw\|` | STT both sides, no brokerage |

---

## Key Design Decisions

**Sharpe for optimisation, Sortino as diagnostic**  
The Markowitz Mean-Variance framework is defined around variance. Switching the objective to Sortino changes the framework to Mean-Semivariance (Estrada 2002) and requires rebuilding the frontier from scratch. For a Monte Carlo approach, Sortino is also numerically unstable — portfolios concentrated in a single bull-run stock can have near-zero negative days, yielding infinite Sortino values that make `argmax` meaningless. Sharpe is the correct objective; Sortino is the correct supplement.

**Transaction cost = 0.1% on turnover**  
Zerodha charges zero brokerage on equity delivery. The actual cost is STT 0.1% on buys + STT 0.1% on sells + NSE exchange charge 0.003% + SEBI fee 0.0001% + stamp duty 0.015% on buys only. Treating this as 0.1% on the full turnover (Σ|Δw|) is a conservative and accurate approximation.

**Beta via Nifty 50 regression**  
The Nifty 50 is fetched as a separate price series (`^NSEI` on Yahoo Finance). If the fetch fails, the tool falls back to an equal-weight average of portfolio returns as the market proxy. Both are noted in the methodology footnote.

**LTCG vs STCG**  
The Zerodha Holdings file includes a `Quantity Long Term` column. Any shares in this column are held longer than 12 months and qualify for LTCG treatment (12.5% on gains above ₹1.25 lakh, post-Budget 2024). Remaining shares fall under STCG (20% flat). Tax is only surfaced on SELL actions — buying and holding are tax-free events.

---

## Limitations & Disclosures

| Limitation | Detail |
|---|---|
| CAGR not XIRR | True XIRR needs individual purchase dates. Zerodha Holdings provides only average cost. |
| Linear stress test | Crash returns = β × market shock. Real crashes involve correlation spikes and liquidity effects not modelled. |
| Recovery assumption | Recovery time = \|loss\| ÷ expected return. Assumes straight-line recovery, no compounding path. Labelled in UI. |
| Brinson simplification | Market return used as benchmark sector return (Nifty sector-level indices not available via free API). |
| Yahoo Finance delay | Prices may lag by 1 trading day. Tool fetches the most recent available daily close. |
| CAPM proxy | If Nifty 50 fetch fails, equal-weight portfolio return is used as market proxy for beta regression. |

---

## Getting Started

```bash
# Clone the repository
git clone https://github.com/YOUR-USERNAME/portfolio-optimizer.git

# Open in browser — no build step, no dependencies to install
open portfolio-optimizer/index.html
```

Or visit the **[live version](https://YOUR-USERNAME.github.io/portfolio-optimizer/)** directly.

**To use with your own data:**
1. Log into Zerodha Console → Reports → Portfolio → Holdings → Download (.xlsx)
2. Upload the file on the landing screen
3. Wait ~30 seconds for prices to fetch (one API call per stock, 200ms apart)
4. Navigate the nine analytics tabs

**To use the demo:**
Click *"Load a 20-stock Nifty 50 demonstration"* on the landing screen. No file needed.

---

## Stack

- **Vanilla JavaScript** — no framework, no build tool, no transpiler
- **Plotly.js** — all charts (frontier scatter, SML, heatmap, distribution, rolling Sharpe)
- **SheetJS (XLSX.js)** — client-side Excel parsing
- **Google Fonts** — Playfair Display, Lora, JetBrains Mono
- **Yahoo Finance** (via CORS proxy) — live NSE price data

---

## Roadmap

- [ ] Support for fund holdings (NSDL CAS statement)
- [ ] True XIRR calculation if purchase date CSV is provided
- [ ] Mean-Semivariance frontier (Sortino-optimal) as an alternative optimisation mode
- [ ] Sector-level Nifty sub-index benchmarks for Brinson attribution
- [ ] Dark mode toggle

---

## Disclaimer

This tool is built for **academic and research purposes** and demonstrates how quantitative portfolio theory — Markowitz Mean-Variance optimisation, CAPM, and Monte Carlo simulation — can be applied to real holding data.

It does not constitute financial advice, investment advice, a solicitation, or a recommendation to buy or sell any security. All outputs are generated from historical price data and simplified theoretical models. They carry no guarantee of future performance. Past returns are not indicative of future results.

Before making any investment decision, consult a **SEBI-registered investment adviser** who can account for your individual financial circumstances, risk tolerance, and tax position. The creator of this tool accepts no liability for any financial decision made on the basis of its outputs.

---

## Author

**Hitansh Kapoor**  
[LinkedIn](https://linkedin.com/in/hitansh-kapoor) · [Email](mailto:hitansh@live.in)



---

## Licence

MIT — free to use, modify, and distribute with attribution.

```
MIT License · Copyright (c) 2025 Hitansh Kapoor
Permission is hereby granted, free of charge, to any person obtaining a copy
of this software to deal in the software without restriction, including the
rights to use, copy, modify, merge, publish, distribute, sublicense, and/or
sell copies of the software.
```
