## S&P500 Strategy Backtesting
![Python](https://img.shields.io/badge/python-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54) ![Pandas](https://img.shields.io/badge/pandas-%23150458.svg?style=for-the-badge&logo=pandas&logoColor=white) ![Matplotlib](https://img.shields.io/badge/Matplotlib-%23ffffff.svg?style=for-the-badge&logo=Matplotlib&logoColor=black) ![NumPy](https://img.shields.io/badge/numpy-%23013243.svg?style=for-the-badge&logo=numpy&logoColor=white) ![Yahoo!](https://img.shields.io/badge/Yahoo!-6001D2?style=for-the-badge&logo=Yahoo!&logoColor=white) ![SciPy](https://img.shields.io/badge/SciPy-%230C55A5.svg?style=for-the-badge&logo=scipy&logoColor=%white)

### Project goal
Leveraging my background in astrophysics, I designed this python code to investigate market dynamics of the S&P500. The code can isolate signal from noise through statistical validation.
This is an object-oriented programming (OOP)-based framework that allows the user to investigate the effectiveness of different trading strategies in comparison to a control group (random stocks from the S&P500).
The following strategies can be tested: 
- "Momentum": do stocks that went up recently stay on the same trajectory?
- "Decreasing": do stocks that are below a certain percentage of their past maximum value rebound quickly?
- "Early_recovery": similar to "Decreasing", but the buy signal triggers only after the stock goes up again after a dip

### Result highlight 1: strategy test 
<b>Method:</b> Investigated the "Momentum" strategy for a buy signal that triggers if an S&P500 stock has increased by at least 30% for two successive 20 day periods. The stocks are sold two years after the buy signal triggers. For each stock, up to five control stocks were bought with a random offset of up to +/- 50 days.<br>
<b>Result:</b> 33.5% yearly increase for the 69 "Momentum" strategy stocks, and 14.1% yearly increase for the 322 control stocks. The control stocks increased more than the typical S&P500 value of ~11% because they were bought at relatively favorable times. A Kolgomorov-Smirnov test yielded a p=99.95% chance that the "Momentum" and control groups were drawn from different probability distributions. This indicates that the good performance of the "Momentum" stocks is statistically significant.

<!-- <img width="550" height="250" alt="mom_40d_f1p4_dcon100d" src="https://github.com/user-attachments/assets/23071ef3-2d5a-4a4c-9c2d-e1048c9d5339" /> -->
<img width="550" height="250" alt="Momentum vs. control stocks" src="figs/mom_20d_f1p3_dcon50d.png" />


### Result highlight 2: buying recommendations
For the strategy tested in Result highlight (1), we obtain the stocks for which a buy signal triggered in data of the last 1 year.
<b>2026-11-09:</b> Up to this week, the positives easily outweighed the negatives in this list. The spectacular early november tech sell-off changed that. The stocks in this list may be at an attractive price now..<br> 
<b>Guidelines for investors:</b> i) after the buy signal triggers, buy within a few months; ii) around 2 years after the buy signal triggers, these stocks are meant to be sold, as tests have shown that they become less profitable after that.

<!-- DATA_START -->
Last automatic update: 2026-12-22 22:00<br>
Buy signal trigger: at least 30% increase in two successive 20 day periods<br>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th>trigger_date</th>
      <th>stock_ticker</th>
      <th>stock_name</th>
      <th>perc_since_trigger</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>2026-12-21</td>
      <td>APP</td>
      <td>Applovin Corporation</td>
      <td>🟢 0.4%</td>
    </tr>
    <tr>
      <td>2026-12-08</td>
      <td>CHTR</td>
      <td>Charter Communications, Inc.</td>
      <td>🔴 -1.5%</td>
    </tr>
    <tr>
      <td>2026-08-19</td>
      <td>WDAY</td>
      <td>Workday, Inc.</td>
      <td>🔴 -16.7%</td>
    </tr>
    <tr>
      <td>2026-08-07</td>
      <td>ZBRA</td>
      <td>Zebra Technologies Corporation</td>
      <td>🔴 -14.4%</td>
    </tr>
    <tr>
      <td>2026-06-30</td>
      <td>KLAC</td>
      <td>KLA Corporation</td>
      <td>🔴 -54.1%</td>
    </tr>
    <tr>
      <td>2026-06-25</td>
      <td>AMAT</td>
      <td>Applied Materials, Inc.</td>
      <td>🔴 -54.8%</td>
    </tr>
    <tr>
      <td>2026-06-23</td>
      <td>MRVL</td>
      <td>Marvell Technology, Inc.</td>
      <td>🔴 -42.2%</td>
    </tr>
    <tr>
      <td>2026-06-01</td>
      <td>ORCL</td>
      <td>Oracle Corporation</td>
      <td>🔴 -52.1%</td>
    </tr>
    <tr>
      <td>2026-05-29</td>
      <td>NTAP</td>
      <td>NetApp, Inc.</td>
      <td>🟢 15.5%</td>
    </tr>
    <tr>
      <td>2026-05-29</td>
      <td>HPE</td>
      <td>Hewlett Packard Enterprise Comp</td>
      <td>🟢 13.9%</td>
    </tr>
    <tr>
      <td>2026-05-27</td>
      <td>SMCI</td>
      <td>Super Micro Computer, Inc.</td>
      <td>🔴 -32.0%</td>
    </tr>
    <tr>
      <td>2026-05-26</td>
      <td>FTNT</td>
      <td>Fortinet, Inc.</td>
      <td>🟢 46.9%</td>
    </tr>
    <tr>
      <td>2026-05-26</td>
      <td>CRWD</td>
      <td>CrowdStrike Holdings, Inc.</td>
      <td>🟢 50.9%</td>
    </tr>
    <tr>
      <td>2026-05-26</td>
      <td>PANW</td>
      <td>Palo Alto Networks, Inc.</td>
      <td>🟢 92.1%</td>
    </tr>
    <tr>
      <td>2026-05-26</td>
      <td>NXPI</td>
      <td>NXP Semiconductors N.V.</td>
      <td>🔴 -19.5%</td>
    </tr>
    <tr>
      <td>2026-05-20</td>
      <td>DDOG</td>
      <td>Datadog, Inc.</td>
      <td>🔴 -7.4%</td>
    </tr>
    <tr>
      <td>2026-05-12</td>
      <td>HUM</td>
      <td>Humana Inc.</td>
      <td>🟢 43.6%</td>
    </tr>
    <tr>
      <td>2026-05-12</td>
      <td>CNC</td>
      <td>Centene Corporation</td>
      <td>🟢 7.8%</td>
    </tr>
    <tr>
      <td>2026-05-11</td>
      <td>QCOM</td>
      <td>QUALCOMM Incorporated</td>
      <td>🔴 -30.9%</td>
    </tr>
    <tr>
      <td>2026-05-08</td>
      <td>DELL</td>
      <td>Dell Technologies Inc.</td>
      <td>🟢 34.3%</td>
    </tr>
    <tr>
      <td>2026-05-08</td>
      <td>MU</td>
      <td>Micron Technology, Inc.</td>
      <td>🟢 3.7%</td>
    </tr>
    <tr>
      <td>2026-05-04</td>
      <td>WDC</td>
      <td>Western Digital Corporation</td>
      <td>🔴 -20.4%</td>
    </tr>
    <tr>
      <td>2026-05-01</td>
      <td>ON</td>
      <td>ON Semiconductor Corporation</td>
      <td>🔴 -34.0%</td>
    </tr>
    <tr>
      <td>2026-04-29</td>
      <td>STX</td>
      <td>Seagate Technology Holdings PLC</td>
      <td>🔴 -8.2%</td>
    </tr>
    <tr>
      <td>2026-04-24</td>
      <td>AMD</td>
      <td>Advanced Micro Devices, Inc.</td>
      <td>🟢 36.8%</td>
    </tr>
    <tr>
      <td>2026-04-24</td>
      <td>INTC</td>
      <td>Intel Corporation</td>
      <td>🔴 -31.3%</td>
    </tr>
    <tr>
      <td>2026-04-02</td>
      <td>CIEN</td>
      <td>Ciena Corporation</td>
      <td>🔴 -39.4%</td>
    </tr>
    <tr>
      <td>2026-03-30</td>
      <td>LYB</td>
      <td>LyondellBasell Industries NV</td>
      <td>🔴 -40.8%</td>
    </tr>
    <tr>
      <td>2026-03-27</td>
      <td>APA</td>
      <td>APA Corporation</td>
      <td>🔴 -5.0%</td>
    </tr>
    <tr>
      <td>2026-03-04</td>
      <td>MRNA</td>
      <td>Moderna, Inc.</td>
      <td>🟢 331.6%</td>
    </tr>
    <tr>
      <td>2026-02-26</td>
      <td>GNRC</td>
      <td>Generac Holdlings Inc.</td>
      <td>🔴 -5.5%</td>
    </tr>
    <tr>
      <td>2026-02-25</td>
      <td>TER</td>
      <td>Teradyne, Inc.</td>
      <td>🔴 -34.7%</td>
    </tr>
    <tr>
      <td>2026-02-24</td>
      <td>GLW</td>
      <td>Corning Incorporated</td>
      <td>🔴 -29.1%</td>
    </tr>
    <tr>
      <td>2026-02-23</td>
      <td>SNDK</td>
      <td>Sandisk Corporation</td>
      <td>🟢 3.6%</td>
    </tr>
    <tr>
      <td>2026-02-23</td>
      <td>TPL</td>
      <td>Texas Pacific Land Corporation</td>
      <td>🔴 -44.6%</td>
    </tr>
  </tbody>
</table>
<!-- DATA_END -->

### Software Architecture
The framework is built with a modular, OOP approach following the Separation of Concerns principle:
- src/data_loader.py: Loads the stocks that were in the S&P500 at the start of the lookback period. Loads time-series data for these stocks.
- src/feature_engineer.py: Transformation of raw time-series data into technical indicators and signals.
- src/analyse_stocks.py: The buying signal generation engine and performance calculator for individual stocks.
- src/eval_results.py: Evaluates the performance of an ensemble of stocks (strategy or control).
- src/plotter.py: Visualization engine for side-by-side comparison of strategy vs. control equity curves.
- run_tests.py: Puts the modules above to use by testing a strategy. Example: Result highlight (1).
- buy_signal_generator.py: Creates a table of stocks for which a buy signal triggered recently. This is shown under Result highlight (2).<br>The table is updated daily. This is fully automated with Cron.

### Bias mitigation
<!-- - Survivorship Bias Mitigation: Stock tickers are filtered based on their historical index inclusion dates. The engine only tests stocks that were part of the S&P 500 at the start of the lookback period, preventing the "selection of winners" fallacy. -->
- Survivorship Bias Mitigation: Stock tickers are selected that were part of the S&P 500 at the start of the lookback period (using a local file with historical S&P 500 constituents). This prevents the infamous "selection of winners" fallacy. 
- Statistical Control Groups: Every strategy run is benchmarked against a randomly sampled control group (Monte Carlo style) to distinguish Alpha (outperformance) from Beta (market returns). It is possible to add a random offset in the buying date of the control stock, to make the moment of buying more random.

### Caveats
- The presented annual return rates are calculated without taking into account taxes and transaction costs, which depend on your country of residence and broker, respectively.
- These results depend on the market conditions of the backtest period and may be driven by hidden correlations between assets. Past performance does not guarantee future results.

<!-- ### Future work
- The result presented above contains many stocks for which the buy signal triggered in the post-covid-plunge (stock) recovery period. Would the result hold if the year 2020 is excluded from the analysis?
- Some stocks have been taken out of the S&P500 over time. One can include these by using the log of changes to the Wikipedia S&P500 website. I expect especially the analysis of "Declining" and "Early_recovery" strategy stocks to benefit from this.
- Thanks to the OOP design of the code, it is straightforward to extend it to systematically explore the variables used for buy signal generation (e.g., for the "Momentum" strategy, these variables are how much the stock price increases and in which time period). All that is needed for this is adding one line with a for loop after the "if __name__ is '__main__':" line (per explored variable). This allows for the optimization of these strategies.-->

### Getting started
- Clone the repository and install the dependencies: `pip install pandas numpy scipy matplotlib yfinance requests lxml`
- Run a backtest: `python3 run_tests.py` (the settings are at the top of the script)
- Find recent buy signals: `python3 buy_signal_alarm.py` (set `do_alter_readme = False` if you don't want it to update the README)

<b>Note on the stock list.</b> For the results above, I used a local file of historical S&P500 members (one list per month since 2008), which is not part of this repository. Without it, `run_tests.py` automatically falls back to today's S&P500 from Wikipedia. That list misses the companies that left the index since then, which are often the ones that performed badly (survivorship bias), so results will be somewhat more optimistic than the ones shown above. To use your own list: make a CSV with a `date` column and one ticker per column, one row per month, and set its path in `SP500_MONTHLY_FILE` in `src/data_loader.py`. The same goes for the optional European stock list (`eur600.csv`), which is only used by `buy_signal_alarm.py` when `do_eur_stocks_instead = True`.

<!-- One can simply change:
if __name__ == '__main__':
    momtest = BackTester( strategy, years_back, track_time, momentum_factor, momentum_interval_in_days,
                          frac_remaining, frac_bump, n_control, control_offset_in_d )
    momtest.run_test()
into:
if __name__ == '__main__':
    for momentum_factor in [1.3, 1.35, 1.4, 1.45, 1.5]:
        for momentum_interval_in_days in [30, 60, 90, 120]:
            momtest = BackTester( strategy, years_back, track_time, momentum_factor, momentum_interval_in_days,
                          frac_remaining, frac_bump, n_control, control_offset_in_d )
            momtest.run_test()
            -->
