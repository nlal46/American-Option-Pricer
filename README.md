# American Option Pricer (AAPL, LSMC + BAPM)

This repo contains my FE620 project on pricing American call and put options on Apple (AAPL) using a Binomial American Pricing Model (BAPM), Least-Squares Monte Carlo (LSMC), and a Control Variate correction. The code is implemented in a single Jupyter notebook: `LSMC_BAPM_American_Option_Pricer.ipynb` and the full written report is included as a PDF. [file:71]

---

## Project overview

- Underlying: AAPL equity options as of 2025-11-03.  
- Goal: Compare theoretical American option prices from BAPM, LSMC, and Control Variate models against Bloomberg market quotes. [file:71]  
- Data: AAPL prices, dividend yield, and 4-week T-bill rates; historical volatility from 1–12 month windows. [file:71]

---

## Models implemented

### 1. Binomial American Pricing Model (BAPM)

- Cox–Ross–Rubinstein style tree built under the risk-neutral GBM dynamics. [file:71]  
- Up/down factors \(u = e^{\sigma \sqrt{\Delta t}}, d = e^{-\sigma \sqrt{\Delta t}}\) with risk‑neutral probability \(p = \frac{e^{(r-q)\Delta t} - d}{u-d}\). [file:71]  
- Prices American calls and puts by backward induction allowing early exercise at each node. [file:71]

### 2. Least-Squares Monte Carlo (LSMC)

- Simulates \(N = 10{,}000\) GBM paths for AAPL using risk‑neutral dynamics with dividend yield. [file:71]  
- At each exercise date, regresses discounted future cash flows on polynomial basis functions \(1, S_t, S_t^2\) to estimate the continuation value. [file:71]  
- Early exercise rule: exercise when intrinsic value exceeds continuation value; price is the discounted average over optimal exercise cashflows. [file:71]

### 3. Control Variate (CV) adjustment

- Uses the European option as a control variate to reduce binomial error. [file:71]  
- Adjusted American price:  
  \[
  P^{CV}_{US} = P^{Tree}_{US} - \left(P^{Tree}_{EU} - P^{BSM}_{EU}\right)
  \]
  where the European price under BSM is known in closed form. [file:71]

---

## Key inputs and calibration

- Spot price \(S_0 = 269.05\): AAPL close on 2025-11-03. [file:71]  
- Risk‑free rate \(r \approx 3.9\%\): 4‑week T-bill rate. [file:71]  
- Dividend yield \(q = 0.37\%\): AAPL dividend yield on that date. [file:71]  
- Volatility \(\sigma \approx 24\%\): annualized from 1‑month daily log returns. [file:71]  
- Strikes \(K\): 260–280, expiries around 2025‑11‑07 (short‑dated options). [file:71]

These parameters are used consistently in both the tree and LSMC implementations.

---

## Results highlights

- **Convergence:** Binomial prices exhibit oscillatory convergence but stabilize for \(N \ge 200\); we use \(N = 200\) for production prices. [file:71]  
- **Market comparison:**  
  - Model prices for near‑ATM options are close to Bloomberg bid/ask.  
  - OTM puts are significantly underpriced relative to market, revealing a strong downside volatility skew. [file:71]  
- **Put–call parity:** For \(K = 270\), the model difference \(C - P\) is within a few cents of the theoretical \(S_0 - Ke^{-rT}\), confirming no‑arbitrage consistency. [file:71]  
- **Volatility smile:** A flat historical \(\sigma\) cannot match the higher implied vols in deep OTM puts; calibration to an implied volatility surface would improve fit. [file:71]

For detailed tables and plots (convergence, QQ‑plot of returns, volatility term structure, market vs model prices), see the PDF report. [file:71]

---

## Files in this repo

- `LSMC_BAPM_American_Option_Pricer.ipynb` – main notebook implementing BAPM, LSMC, and CV pricing for AAPL American options. [file:71]  
- `FE620-Team-17-Project-Report-2.pdf` – full project report with methodology, data analysis, and result discussion. [file:71]

---

## How to run

1. Clone or download this repository.  
2. Install dependencies (example environment):  
   ```bash
   pip install jupyter numpy scipy pandas matplotlib
