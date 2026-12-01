

# LSEG Binomial Option Pricing

**Analytical Finance I – Seminar Project**

This project investigates binomial option pricing, convergence towards Black–Scholes values, and early exercise of American put options.

The project uses historical Amazon stock prices obtained from LSEG Workspace and implements the pricing models in Python.

## Project overview

The application uses the Cox–Ross–Rubinstein (CRR) binomial model to calculate European call and put prices and American put prices.

The binomial results are compared with the Black–Scholes model as the number of time steps increases.

The project also includes:

- Risk-neutral probabilities and option pricing.
- European and American option valuation.
- Early-exercise decisions for American puts.
- Option Delta and hedge ratios.
- Replicating portfolios at individual tree nodes.
- Convergence graphs and numerical validation checks.

## Market data

The underlying asset is Amazon.com, Inc.

| Data field | Description |
|---|---|
| Company | Amazon.com, Inc. |
| RIC | `AMZN.O` |
| Exchange | NASDAQ |
| Price field | `TRDPRC_1` (Close) |
| Currency | USD |
| Frequency | Daily |
| Price type | Absolute Price |
| Observation period | 2023-11-30 to 2026-11-30 |

The historical prices were exported from LSEG Workspace to an Excel workbook and imported into Google Colab.

The dataset contains 752 daily closing prices and 751 daily log returns.

**The original Excel dataset is not included in this repository.** Users must obtain their own authorised access to LSEG Workspace and export the required data. Licensed raw market data, credentials and application keys should not be uploaded to the repository.

## Running the application

The application is designed to run in Google Colab.

1. Download `LSEG_project_no_raw_data.ipynb` from this repository.
2. Open [Google Colab](https://colab.research.google.com/).
3. Select **File → Upload notebook** and upload the downloaded notebook.
4. Obtain the Amazon historical price data from LSEG Workspace.
5. Upload the Excel workbook to the Colab session using the filename AMZN_Daily_Close_2023_2026.xlsx. Use the Files panel on the left side of the notebook to upload it.

7. Run the notebook cells from top to bottom.

The notebook uses Python libraries including NumPy, pandas, SciPy, Matplotlib and ipywidgets. Google Colab provides the notebook environment and interactive widget support.

## Base-case model assumptions

The main model uses:

| Parameter | Value |
|---|---:|
| Initial stock price | 258.74 USD |
| Strike price | 258.74 USD |
| Maturity | 1 year |
| Historical volatility | 32.23% |
| Continuously compounded risk-free rate | 4.587% |
| Dividend yield | 0% |

The number of time steps is varied between 10 and 1,000.

The zero dividend yield is a simplifying model assumption.

## Validation

The implementation includes checks of:

- No-arbitrage price bounds.
- Put-call parity.
- Terminal option payoffs.
- Replicating portfolio values.

## Disclaimer

This project was developed for educational purposes as part of Analytical Finance I. The model prices are theoretical estimates and are not investment recommendations or observed market option quotes.
