# A more flexible dirham: who wins and who loses?
What would a weaker , more flexible Moroccan dirham mean for Morocco's exporters, importers and households? This project looks at how the dirham moved since 2015 and estimates the first-round gains and losses of a 5% or 10% depreciation, sector by sector.

By Salma Ouachtar and Rayane Allouah. December 2026 Dashboard: link coming soon. Post : link coming soon. 

 ## Questions 
   1. How flexible has the dirham become since the band widenings of 2018 (±2.5%) and 2020 (±5%) ?
   2. If the dirham weakened by 5% or 10%, which sectors would gain and which groups would pay more ?
   3. How sensitive are the results to our assumptions?
   4. Case study: what would it mean for OCP (phosphates)?

 ### Repository structure 
 dirham-flexibility/
    ├── notebooks/        # [01_fx.ipynb], [02_trade.ipynb], 03_scenarios.ipynb, 04_analysis.ipynb, [costs notebook]
    ├── data/clean/       # cleaned, derived data (trade_summary.csv, hcp_inflation_yearly.csv, ...)
    ├── dashboard/        # files used by Tableau (p1_*.csv, scenario_revenue.csv, winners_losers.csv, ...)
    ├── charts/           # exported charts (e.g. chart4_isoprofit.png)
    ├── sources.md        # every data source, with link, period, download date and notes
    └── README.md
Raw exchange-rates files from Bank Al-Maghrib are not redistributed (see Data and sources).

#### Method in brief
**Exchange rates (page 1).** Daily official rates (Bank AL-Maghrib, middle rate), indexed to January 2018=100. Volatility = rolling standard deviation of daily % changes. Basket = 60% EUR + 40% USD. A Levene test (median-centred) compares the spread of daily basket changes in the year before and after each band widening. 

**Scenarios (pages 2-3).** Base year 2023.
  - *d* = depreciation of the dirham (5% and 10%: 0-20% on the dashboard slider)
  - *m* = imported inputs / exports , one value per sector, with a low / central / high range
  - *p* = pass-through: the share of the extra import cost that reaches consumer prices (0.20/0.35/0.50)

| Side | Formula |
|---|---|
| Exporters' gain | exports × *d* × (1 − *m*) |
| Tourism receipts, remittances | value × *d* × (1 − *m*) (*m* = 0 for remittances) |
| Extra import cost | imports × *d* (exporters' own imported inputs removed to avoid double counting) |
| Households / importers | extra import cost × *p* / × (1 − *p*) |

Flows are converted at the average annual rate, stocks at the end-of-period rate. 

**Case study (page 4).** OCP, using its 2023 consolidated financial statements. 


  
