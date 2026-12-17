# Hedging call options with real market data

How well do delta, delta-vega and delta-gamma hedging work on real option prices? We hedged call options on the Energy Select Sector SPDR ETF (XLE) over ten monthly expiries in 2026, using daily bid and ask prices from Refinitiv. We compared the strategies at three rehedging frequencies, with and without transaction costs.

This was a group project for the course TU-E2211 Financial Risk Management I at Aalto University, December 2026.

**Report:** [hedging_report.pdf](hedging_report.pdf) (18 pages)

![Hedging error by strategy and rehedging frequency](figures/5_accuracy.png)

## Main results

Average daily hedging error (RMSE) with daily rehedging, over ten expiries (nine for the butterfly):

| Position | No hedge | Delta | Delta-vega | Delta-gamma |
|---|---|---|---|---|
| At-the-money call | $0.61 | $0.22 | $0.23 | $0.30 |
| Out-of-the-money call | $0.46 | $0.15 | $0.16 | $0.26 |
| In-the-money call | $0.75 | $0.23 | $0.26 | $0.42 |
| Butterfly | $0.59 | $0.55 | $0.57 | $0.63 |

- **Delta hedging removed about two thirds of the daily risk** of a single call.
- **Delta-vega and delta-gamma hedging did not clearly improve on it.** Whether delta or delta-vega came out ahead depended on whether bid-ask midpoints or last-trade prices were used, which points to noise in the option quotes.
- **Rehedging more often helped only slightly**, contrary to what theory predicts.
- **With transaction costs of 5%, hedging was no longer worth it**: the costs removed almost all of the reduction in risk.
- **The butterfly was much harder to hedge**, because its delta is small and its value combines the price noise of three options.

## Method

- **Data:** daily closing prices of XLE and daily bid and ask prices of its options from Refinitiv Workspace. The hedges start about 45 days before expiry, for the monthly expiries from February to November 2026.
- **Pricing:** Black–Scholes. The implied volatility of every option is solved each day from the bid-ask midpoint, and the Greeks are calculated from it.
- **Strategies:** delta hedging with shares; delta-vega and delta-gamma hedging with shares and a call that expires one month later.
- **Positions:** at-the-money, out-of-the-money and in-the-money calls, and a butterfly.
- **Accuracy:** the mean squared daily difference between the change in the option position and the change in the hedge, compared across strategies, rehedging frequencies and transaction costs.

## Repository

| Path | Contents |
|---|---|
| `hedging_report.pdf` | The final report |
| `report_template.tex` | LaTeX source of the report |
| `code/FiRMa1_hedging.ipynb` | Python notebook that downloads the prices, runs the hedges and makes the tables and figures |
| `code/option_ric_tools.py` | Helper provided by the course for finding option codes in Refinitiv |
| `figures/` | All figures in the report |
| `results/` | Results as CSV: every hedge, summary, transaction costs and data quality |

## Running the code

The price data is not included, because it is licensed by Refinitiv. To download it, you need Refinitiv Workspace running and signed in, and your own app key in a file `refinitiv_app_key.txt` next to the notebook. Choose the settings in the first code cell and run all cells. Python packages: `refinitiv-dataplatform`, `pandas`, `numpy` and `matplotlib`.

To try the notebook without Refinitiv, set `DATA_SOURCE = "simulated"`. It then uses made-up prices.

## Authors

Jaakko Nyholm, Kirill Saukkonen and Kasperi Blomberg
