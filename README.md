# Portfolio Credit Risk

A CreditMetrics-style simulation of one-year credit losses on portfolios of 1 to 100 BBB bonds. Course project for MMF2021H (Numerical Methods in Finance), University of Toronto.

**Question:** how large is the 99th percentile credit loss, does the choice of dependence model matter, and how much does adding bonds diversify it?

## Method

- Each bond migrates to a new rating or defaults, using the BBB row of the one-year transition matrix
- Pairwise correlation of 0.5 and 1,000,000 scenarios
- Two bonds: a multivariate Gaussian compared with a Gaussian copula, plus a normal approximation on bond values
- Up to 100 bonds: a one-factor Gaussian model, checked against the large-portfolio limit

## Results

Two bonds, 100 face each:

| Model | Expected loss | 99% loss | 99.9% loss |
|---|---:|---:|---:|
| Multivariate Gaussian | 0.93 | 14.98 | 61.95 |
| Gaussian copula | 0.93 | 14.98 | 61.95 |
| Normal bond values | 0.93 | 13.00 | 16.92 |

Larger portfolios:

| Bonds | 99% loss | Share of portfolio value | Normal approximation |
|---:|---:|---:|---:|
| 1 | 9.45 | 8.79% | 7.42 |
| 10 | 76.93 | 7.15% | 56.24 |
| 50 | 319.21 | 5.94% | 271.62 |
| 100 | 627.27 | 5.83% | 540.80 |

- The multivariate Gaussian and the Gaussian copula are the same model here, so their losses match apart from Monte Carlo noise.
- The normal approximation misses the long left tail from downgrades and defaults, and understates the 99% loss at every portfolio size.
- Diversification runs out quickly: the 99% loss settles near the large-portfolio limit of 5.74% of value.

![99% loss against portfolio size](figures/loss_vs_portfolio_size.png)

## Files

| Path | Contents |
|---|---|
| `portfolio_credit_risk.ipynb` | Full analysis with code, charts and commentary |
| `figures/` | Charts from the notebook |

## Run it

```bash
pip install -r requirements.txt
jupyter notebook portfolio_credit_risk.ipynb
```

No data files are needed; the inputs are in the notebook and the random seed is fixed.

## Limits

- The Gaussian copula has no tail dependence, so it probably understates joint losses in a crisis.
- Every pair of bonds has the same correlation, and recovery values are fixed.
