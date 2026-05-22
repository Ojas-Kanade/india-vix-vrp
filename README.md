# India VIX Volatility Risk Premium Research

Empirical analysis of the **Volatility Risk Premium (VRP)** in Indian equity markets from January 2010 to December 2024 using the **Nifty 50 Index** (`^NSEI`) and the **India VIX** (`^INDIAVIX`).

---

## Executive Summary & Research Abstract

This study investigates the Volatility Risk Premium (VRP) in Indian equity markets from January 2010 to December 2024 using daily historical pricing of the Nifty 50 Index and the India VIX. The empirical findings reveal a highly significant, systematically positive mean VRP of **3.0248%** (median: **3.4575%**), with a one-sample t-statistic of **28.7920** ($p \approx 0.000$). This strongly confirms that options-implied volatility systematically overestimates subsequent 21-day realized volatility, confirming the presence of a variance risk premium driven by risk-averse market participants willing to pay a premium for portfolio insurance. 

Correlation analysis indicates a strong positive linear relationship between the VIX level and subsequent realized volatility (Pearson correlation: **0.5931**). Ordinary Least Squares (OLS) regression shows that while the India VIX is a highly significant predictor ($p < 0.001$, intercept $\alpha = 1.7858$, slope $\beta = 0.7339$), it explains a modest **35.17%** of the variance in subsequent realized volatility. Furthermore, the VRP exhibits severe negative skewness (**-4.1427**) and high leptokurtosis (**38.7546**), reflecting significant tail risk from infrequent market crashes (e.g., the 2020 COVID-19 crash) where realized volatility spikes dramatically above implied expectations, causing a sharp contraction in the premium. These findings highlight the efficiency and risk-hedging mechanics of the Indian index options market, supporting the structural viability of systematic volatility-selling strategies.

---

## Mathematical Formulation & Methodology

### 1. Daily Log Returns
Daily price movements of the Nifty 50 index are modeled as daily log returns:
$$R_t = \ln\left(\frac{P_t}{P_{t-1}}\right)$$
Where $P_t$ is the adjusted close price of the Nifty 50 on trading day $t$.

### 2. Annualized Realized Volatility
Realized volatility is computed as the annualized standard deviation of log returns over a 21-trading-day rolling window (equivalent to approximately one calendar month):
$$\sigma_{t,\text{rolling}} = \text{std}(R_{t-20 \dots t}) \times \sqrt{252} \times 100$$
To express it on the same percentage-point scale as VIX, the standard deviation is multiplied by 100.

### 3. Forward Realized Volatility
The forward realized volatility ($RV_t^{\text{forward}}$) represents the actual volatility that occurred over the next 21 trading days. This aligns the realized window directly with the 30-calendar-day forecasting horizon of the VIX:
$$RV_t^{\text{forward}} = \sigma_{t+21,\text{rolling}} = \text{shift}(-21) \text{ of } \sigma_{t,\text{rolling}}$$

### 4. Volatility Risk Premium (VRP)
The VRP is defined as the difference between implied and subsequent realized volatility:
$$\text{VRP}_t = \text{VIX}_t - RV_t^{\text{forward}}$$

---

## Key Empirical Findings

The table below summarizes the key statistical and predictive properties of the VRP in Indian equity markets:

| Metric / Parameter | Empirical Result | Statistical & Economic Significance |
| :--- | :---: | :--- |
| **Sample Mean VRP ($\mu_{\text{VRP}}$)** | **3.0248%** | Highly significant positive premium; option pricing systematically overstates risk. |
| **Sample Median VRP** | **3.4575%** | Confirms VRP is positive on the majority of trading days (implied vol > realized vol). |
| **Standard Deviation** | **6.3236%** | Reflects substantial time-varying volatility of the premium itself. |
| **Minimum VRP** | **-64.5039%** | Severe negative premium spike during the March 2020 COVID-19 liquidity crash. |
| **Maximum VRP** | **31.3946%** | Peak premium expansion during post-crisis volatility contractions. |
| **t-statistic ($H_0: \mu_{\text{VRP}} \le 0$)** | **28.7920** | decisive reject of $H_0$; highly statistically significant. |
| **One-sided p-value** | **1.2270e-164** | $\approx 0.000$; near-zero probability that the premium is positive due to chance. |
| **OLS Intercept ($\alpha$)** | **1.7858%** | Volatility pricing floor ($p < 0.001$); baseline realized vol when VIX is near zero. |
| **OLS Slope ($\beta$)** | **0.7339** | Fractional slope ($p < 0.001$); a 1% change in VIX corresponds to a 0.73% change in RV. |
| **OLS R-squared ($R^2$)** | **35.17%** | Implied volatility explains approximately 35.17% of the variance of forward realized vol. |
| **Pearson Correlation ($VIX, RV$)** | **0.5931** | Strong positive linear association between implied and forward realized volatility. |
| **VRP Skewness** | **-4.1427** | Massive left skew, showing sharp, painful losses for volatility sellers during crashes. |
| **VRP Kurtosis** | **38.7546** | High leptokurtosis; the premium is subject to severe fat-tail events. |

---

## Research Visualizations

The generated publication-quality figures are displayed below:

### Chart A: Implied vs. Realized Volatility Time Series
*Comparison of daily India VIX against the 21-day forward annualized realized volatility of the Nifty 50 index.*
![Implied vs Realized Volatility Time Series](figures/chart_a_vix_vs_rv.png)

### Chart B: Volatility Risk Premium (VRP) Time Series
*Daily Volatility Risk Premium with a 21-day moving average overlay. Crisis annotations highlight the 2020 COVID-19 crash and the 2022 inflationary/geopolitical shocks.*
![Volatility Risk Premium Time Series](figures/chart_b_vrp_time_series.png)

### Chart C: Rolling 252-Day Mean of VRP
*Rolling one-year mean of VRP, showing the time-varying nature of the volatility risk premium, highlighting periods of positive vs. negative premium.*
![Rolling Mean VRP](figures/chart_c_rolling_vrp.png)

### Chart D: Empirical Distribution of VRP
*Histogram and Kernel Density Estimate (KDE) of VRP compared to a fitted normal distribution, showcasing significant negative skewness and fat-tailed leptokurtosis.*
![VRP Distribution](figures/chart_d_vrp_distribution.png)

### Chart E: Volatility Predictive Power (Scatter & OLS)
*Scatter plot of 21-day forward realized volatility vs. India VIX, overlaying the fitted OLS regression line and a 45-degree unbiased forecaster reference line.*
![Volatility Predictive Power](figures/chart_e_ols_scatter.png)

---

## Limitations

1. **Yahoo Finance Data Quality**: Daily data downloaded from Yahoo Finance for indices like `^INDIAVIX` is occasionally prone to data quality challenges. These include minor gaps, non-synchronous closing prints, and stale prices during specific low-liquidity sessions or during holiday schedules. While forward-filling and strict date alignment mitigate these issues, data discrepancies may introduce minor noise in estimation.
2. **21 Trading Day vs. 30 Calendar Day Horizon**: The India VIX is theoretically constructed to measure options-implied volatility over a forward-looking horizon of 30 calendar days. In this analysis, we approximate this using 21 trading days. While 21 trading days is the standard approximation for a monthly horizon, variations in calendar structures, extended holiday blocks (such as Diwali or national holidays), and varying trading days per month can cause minor temporal mismatches between VIX projections and the actual realized volatility window.
3. **Market Microstructure Effects**: Realized volatility estimation using daily closing prices is subject to market microstructure biases. First, the **bid-ask bounce** can artificially inflate closing price volatility. Second, **non-synchronous trading** and late-day price adjustments can smooth index levels, introducing a downward bias in realized volatility. Finally, our estimator assumes a zero-mean return and equal weighting, ignoring intra-day high-low spreads (e.g., Garman-Klass or Parkinson estimators) which might yield more robust volatility proxies under severe intraday stress.

---

## How to Run & Verify the Project

### Prerequisites
Ensure you have the verified Python installation (Python 3.9+) or your standard virtual environment setup.

### Installation
1. Clone this repository or open the project folder `india-vix-vrp`.
2. Install dependencies using pip:
   ```bash
   pip install -r requirements.txt
   ```

### Running the Analysis & Verification
To execute the data pipeline, compute the premium, recreate the figures, and compile the final executed notebook, run the following verification command:
```bash
jupyter nbconvert --to notebook --execute main.ipynb --output main_executed.ipynb
```
This will compile a fully executed copy named `main_executed.ipynb` with all numerical cells populated and visualizations rendered inline.
