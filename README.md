# Earnings Implied vs. Realized Move Analysis

## Project Overview
This project analyzes the relationship between implied moves (from options prices) and realized moves (actual stock price changes) around earnings announcements for major S&P 500 stocks. The goal is to understand how well the options market predicts earnings-related volatility, and to explore if a trading strategy can be built around this information.

## Objectives
- Collect and process data for the top 10–15 liquid S&P 500 stocks.
- For each stock and each of the last 4 earnings events:
  - Extract the closing price before earnings.
  - Extract the ATM (at-the-money) straddle price for the expiry just after earnings.
  - Estimate the implied move from the straddle price.
  - Calculate the realized move after earnings.
  - Compare implied vs. realized moves.
- (Optional) Explore a trading strategy based on the difference between implied and realized moves.

## Data Requirements
- **Stock closing prices** (daily, from Yahoo Finance or Nasdaq)
- **Earnings dates** (from Yahoo Finance or Nasdaq)
- **Options chain data** (ATM call and put prices for expiry just after earnings, from Yahoo Finance or Nasdaq)
- **Implied volatility** (if available, for ATM strike/expiry)

## Tools & Libraries
- Python 3.x
- `yfinance` (for stock and options data)
- `pandas`, `numpy` (data processing)
- `matplotlib`/`seaborn` (visualization)

## Step-by-Step Workflow

### 1. Select Stocks
Pick 10–15 large, liquid S&P 500 stocks (e.g., AAPL, MSFT, AMZN, GOOGL, META, etc.).

### 2. Gather Earnings Dates
For each stock, get the last 4 earnings announcement dates.

### 3. Data Extraction
For each earnings event:
- Get the closing price the day before earnings.
- Get the ATM call and put prices for the expiry just after earnings (from Yahoo Finance/Nasdaq options chain).
- (If available) Get the implied volatility for the ATM strike/expiry.

### 4. Calculate Implied Move
- **Straddle Price = Call Price + Put Price** (ATM, same expiry)
- **Implied Move (%) = Straddle Price / Underlying Price**
- Or use the rule-of-thumb:  
  `Implied Move ≈ 0.8 × Underlying Price × Implied Volatility × sqrt(Time to Expiry in Years)`

### 5. Calculate Realized Move
- **Realized Move (%) = |(Close After Earnings - Close Before Earnings) / Close Before Earnings|**

### 6. Compare & Visualize
- Plot implied vs. realized moves for each event/stock.
- Analyze if implied moves are consistently higher/lower than realized.

### 7. (Optional) Trading Strategy
- Explore a simple strategy: e.g., sell straddles if implied > realized, or buy if implied < realized.
- Backtest and analyze results.

## Example (AAPL)
1. Get AAPL’s last 4 earnings dates.
2. For each date:
   - Get closing price before earnings.
   - Get ATM call and put prices for expiry just after earnings.
   - Calculate implied move and realized move.
   - Compare and plot.

## How to Run
1. Install dependencies:
   ```bash
   pip install yfinance pandas numpy matplotlib seaborn
   ```
2. Run the data extraction and analysis scripts (see `src/` for code).

## Notes
- Yahoo Finance/Nasdaq only provide current options chains, not historical. For past earnings, use the closest available data or focus on upcoming earnings.
- Document any assumptions or data limitations in your analysis.

---

For questions or suggestions, please contact the project maintainer. # Options-straddle
