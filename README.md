# Impact of Monetary Policy on the Moroccan Stock Market (MASI)

Econometric study of how **Bank Al-Maghrib (BAM)** policy-rate decisions relate to the returns and volatility of the **MASI** index (Casablanca Stock Exchange), monthly data 2015–2024.
*The notebook is written in French.*

**Models**: multiple OLS · GARCH(1,1) · EGARCH(1,1) · VAR(3) · SVAR(3) (recursive / Cholesky identification) · Johansen cointegration and VECM
**Tests**: ADF, KPSS, Jarque-Bera, Durbin-Watson, Breusch-Godfrey, White, Breusch-Pagan, Ramsey RESET, VIF, Chow, Quandt-Andrews, CUSUM / CUSUMSQ, ARCH-LM, Granger causality, Portmanteau, Diebold-Mariano

> ⚠️ **Data note**: the MASI index and BAM policy rate are **real** data. The **M2 growth** and **USD/MAD exchange-rate** series are **simulated placeholders** (seeded random walks) used to build the full pipeline. Results involving M2 and the exchange rate should not be interpreted economically.

---

## Key findings

| Question | Result |
|---|---|
| Are MASI returns normal? | No. Jarque-Bera p < 0.001, skew −2.06, excess kurtosis 12, driven by the March 2020 COVID crash (log-return −0.23) |
| Does the policy rate explain monthly returns (OLS)? | No. R² = 0.006, global F-test p = 0.95 |
| Structural break at COVID (March 2020)? | Yes. Chow F = 4.88, p < 0.001. Quandt-Andrews peaks at May 2020 (F = 5.06, below the ≈ 8.85 critical value) |
| Granger causality (VAR, max lag 3) | Policy rate → MASI returns p = 0.040; MASI returns → policy rate p = 0.035 |
| Share of MASI return variance due to monetary-policy shocks (SVAR FEVD, 12 months) | **≈ 8 %**, vs 86 % from the market's own shocks |
| Out-of-sample forecast (last 24 months) | VAR(3) RMSE 0.050 vs OLS 0.071 (−30 %), Diebold-Mariano p = 0.027 |

**Takeaway**: BAM decisions have a detectable but small effect on MASI returns. The Casablanca market is mostly driven by its own shocks, and monetary policy acts more as a macro signal than as a direct price driver.

<p align="center">
  <img src="figures/fig1_overview.png" width="49%">
  <img src="figures/fig7_svar.png" width="49%">
</p>

<details>
<summary>All figures</summary>

| | |
|---|---|
| ![](figures/fig2_correlations.png) | ![](figures/fig3_ols_diagnostics.png) |
| ![](figures/fig4_structural_break.png) | ![](figures/fig5_garch.png) |
| ![](figures/fig6_var_irf_fevd.png) | ![](figures/fig8_svar_acf.png) |

![](figures/fig9_model_comparison.png)
</details>

## Repository structure

```
.
├── notebooks/
│   └── masi_monetary_policy.ipynb   # full analysis, outputs included
├── figures/                         # exported figures
├── requirements.txt
└── README.md
```

## Reproduce

Put two files next to the notebook:

- `Moroccan All Shares Historical Data.csv`: daily MASI history (Investing.com export: `Date`, `Price`, `Change %`, …)
- `bam_decisions.csv`: BAM policy-rate decisions (`date`, `taux_directeur`, `variation`)

```bash
pip install -r requirements.txt
jupyter notebook notebooks/masi_monetary_policy.ipynb
```

## Limitations and next steps

- Replace the simulated M2 and USD/MAD series with official BAM data.
- The ARCH-LM test does not reject homoskedasticity on monthly returns (p = 0.99), so evidence for volatility clustering at this frequency is weak. Daily data would be better suited to GARCH-type models.
- AIC/BIC are not comparable across model families here (GARCH is fitted on returns in %, OLS and VAR on log-returns). VAR(3) and SVAR(3) share the same reduced form, so their forecasts are identical by construction.
- Possible extensions: rate-surprise measures (market expectations), Markov-switching models for pre- and post-COVID regimes, sector-level indices.

## Author

**Salaheddine Masmoudi**, INSEA
