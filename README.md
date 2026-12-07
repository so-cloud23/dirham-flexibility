# A more flexible dirham: who wins and who loses?
What would a weaker , more flexible Moroccan dirham mean for Morocco's exporters, importers and households? This project looks at how the dirham moved since 2015 and estimates the first-round gains and losses of a 5% or 10% depreciation, sector by sector, with a case study of OCP.

By Salma Ouachtar & Rayane Allouah.
**Live dashboard:** [Dirham flexibility on Tableau Public](https://public.tableau.com/app/profile/salma.ouachtar/viz/dirham-flexibility)
<img width="1468" height="892" alt="page3_winners_losers" src="https://github.com/user-attachments/assets/97354497-a294-4040-b150-24a7e2a75876" />

Post : link coming soon. 

 ## Questions 
   1. How flexible has the dirham become since the band widenings of 2018 (±2.5%) and 2020 (±5%) ?
   2. Where does Morocco's foreign currency come from, and where does it go?
   3. If the dirham weakened by 5% or 10%, which sectors would gain and which groups would pay more? How sensitive are the results to our assumptions?
   4. Case study: what would it mean for OCP (phosphates)?


## Main results

| Page | Finding |
|---|---|
| 1. How flexible? | The band went from ±0.3% to ±2.5% (2018) and ±5% (2020). Each widening made the basket more volatile: about ×8 after 2018 and ×2.3 after 2020 (Levene test, p < 0.001). Since mid-2025 the dirham has traded near the strong edge of its band (IMF, 2026). |
| 2. Trade map | In 2023 Morocco earned about $64.8bn in foreign currency (exports, tourism, remittances) and spent about $70.6bn on imports: a gap of $5.8bn. 60% of exports go to the eurozone, but only 44% of imports come from it. In real terms, the dirham is about 6% dearer than in 2015. |
| 3. Who wins, who loses? | At 5%, gains of about +23.5bn MAD and extra import costs of about −27.5bn MAD: a net cost of about −4bn MAD (−8bn at 10%). Households pay 9–22bn MAD depending on pass-through, about 66 MAD more per month for a typical family. Only the size of the depreciation really moves the net result. |
| 4. OCP case study | A weaker dirham helps OCP: about +3.4bn MAD at 5% and +6.8bn MAD at 10% (central m = 0.25), net of imported inputs. Its dollar debt, not modelled here, is the main risk. |

All results are first-round effects at 2023 levels, not forecasts.

 ### Repository structure 
 | Folder / file | What's in it |
|---|---|
| `notebooks/` | 01_fx.ipynb (exchange rates, volatility, Levene test) · 02_trade.ipynb (trade, tourism, remittances, prices) · 03_scenarios.ipynb (gains, costs, winners and losers) · 04_analysis.ipynb (sensitivity, OCP case study, iso-profit curves) |
| `data/clean/` | Cleaned, derived data, e.g. `trade_summary.csv`, `hcp_inflation_yearly.csv` |
| `dashboard/` | Files used by Tableau: p1_*.csv, levene_results.csv (page 1) · earned_spent.csv, tourism_remittances.csv, p2_partners_dumbbell.csv (page 2) · winners_losers.csv, cost_split.csv, sensitivity.csv, sector_m.csv (page 3) · ocp_scenarios.csv, ocp_decisions.csv (page 4) |
| `charts/` | Charts kept outside the dashboard: iso-profit curves (chart4_isoprofit.png), daily volatility (chart2_volatility.png) |
| `sources.md` | Every data source, with link, period, download date and notes |
| `README.md` | This file |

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
| Households | household consumption × d × p |
|Importers and firms |	extra import cost − households|
|Family Cost per Month |	7,950 MAD average household spending × 47.5% on food and transport × d × p|

The sensitivity analysis changes ones assumption at a time ((low → high) and records how much each result move.Flows are converted at the average annual rate, stocks at the end-of-period rate. 

**Case study (page 4).** OCP, using its 2023 consolidated financial statements.Gain = export revenue × d × (1 − m), with m = 0.25 (central: main imported inputs, note 4.2.2), 0.18 (low) and 0.35 (high: 2022, when sulphur and ammonia prices spiked). Scenarios: dirham 5% weaker, 10% weaker and 5% stronger.

### Assumptions and limits
**Exchange rates**
- Band lines on the basket chart are approximate: they are centred on our index (Jan 2018 = 100), not on Bank Al-Maghrib's central rate, which is not published.
- The 60/40 basket weights are applied as fixed over the whole period.
- The 2020 Levene comparison overlaps with COVID-19, so the effect of the band widening can't be separated from the shock.

**Scenarios**
- First-round effect only: export volumes and behaviour don't adjust to the depreciation.
- Base year 2023 (latest complete free trade data); the exchange-rate analysis covers 2015–2025.
- Each sector's m was estimated from its main products (selected HS codes) and applied to the whole WITS category (e.g. the car m comes from HS 8703 and 8708 but is applied to the whole Transportation category). "Other goods" uses the average of the goods sectors (0.41).
- Customs data can't show who used the imported inputs: imported car parts also go to garages, cables to construction, fabric to clothes sold in Morocco.
- Currency of trade is approximated by partner (eurozone → euro, others → dollar); the last official invoicing data is from 2016.
- Tourism and remittance outflows (Moroccans travelling or sending money abroad) are not included.
- One pass-through p is applied to all imports (central 0.35), although food and fuel are passed on to prices more than machinery. The range 0.20–0.50 is supported by Egypt's devaluations (2016, 2023, 2024), which were much larger than any likely dirham move. [Add the Morocco-specific source.]
- p and goods m change who pays, not the net result for Morocco.
- The family figure is an average household: 2023 household consumption (HCP) divided by the number of households in the 2024 census (RGPH).
- Remittances come from the World Bank (personal remittances), a broader measure than the Office des Changes MRE transfers (about 122bn MAD in 2025).
- For OCP, m moves with world commodity prices: sulphur and ammonia cost 34% of revenue in 2022 but 20% in 2023 (OCP consolidated financial statements 2023, note 4.2.2, p. 21). OCP's dollar debt and its own hedging are not modelled.


##### Data and sources 
Full list with links, periods, download dates and page references: sources.md.

Main sources: Bank Al-Maghrib (exchange rates, band dates), World Bank WITS and UN Comtrade (trade), World Bank WDI (real effective exchange rate, remittances), Office des Changes (tourism), HCP (household consumption, CPI weights, 2024 census), OCP (2023 financial statements), IMF Country Report No. 26/72 (2026), Central Bank of Egypt (pass-through check).

Exchange-rate data: Bank Al-Maghrib, official exchange rates; authors' calculations. Raw data not redistributed.

#### How to run 
1. Install the packages in requirements.txt (in Colab, most are already installed; wbgapi and comtradeapicall are installed by the notebooks).
2. Open the notebooks in Google Colab and mount Google Drive.
3. Set PROJECT_DIR in the setup cell to your copy of the project folder.
4. Run the notebooks in order: 01_fx → 02_trade → 03_scenarios → 04_analysis. Each one reads files saved by the ones before it.
5. The Bank Al-Maghrib API key is read from Colab Secrets and is not included in this repository.
6. Raw files (data/raw/) are not included. 01_fx downloads the Bank Al-Maghrib rates only if data/raw/fx_bam_raw.csv is missing, using your own key saved in Colab Secrets as BAM_KEY. The WITS files can be downloaded from wits.worldbank.org (see sources.md).




  
