# Data Sources
## Exchange rates used in the analysis 
| Data | Source | Period | Downloaded | By | Notes |
| --- | --- | --- | --- | --- | --- |
| Daily exchange rates: EUR/MAD, USD/MAD, GBP/MAD | Bank Al-Maghrib, official API(cours virement, middle rate), via its developer portal | 2015-2025 | 11/11/2026 | Salma | Middle rate = moyen where publishes ; for older dates , the average of the buying and selling rates. Matches the website's reference rates on the dates checked (29/12/2025 , 16/03/2015). 2628 dates retrieved; no rates on Moroccan public holidays or 25-26 December| 
| Daily EUR/MAD, USD/MAD , GBP/MAD | Bank Al-Maghrib, official API (cours virement, middle rate), via its developer portal | 2015-2025 | 11/11/2026 | Salma | The API returned no rates for 242 weekdays : 140 Moroccan public holidays plus 25-26 December, and 102 other days (mostly in 2020-2021) for which the API holds no data (tested on 15/04/2020 : 0 entries with any date , time or currency option)  |
| Daily EUR/MAD, USD/MAD , GBP/MAD for 102 API gaps | Bank Al-Maghrib website, cours de référence page, entered by hand ('fx_bam_manual.csv') | 2015-2025 | 12/11/2026 | Salma(2015-2020) & Rayane (2021-2025) | Rates confirmed on the website for days missing from the API (checked first on 15/04/2020). Middle rate , or the average of buying and selling rates where only those are shown |
|Final clean series (fx_rates.csv) | Built from the row above  | 2015-2025 | 13/11/2026 | Rayane | One row per weekday; holidays filled with the previous working day's rate; 1 January 2015 takes the first available rate. Flag check on the official data : to be added |
|Inflation (annual average CPI) |[HCP – IPC releases] (https://www.hcp.ma/Actualite-Indices-des-prix-a-la-consommation-IPC_r349.html) | 2015–2025 | Salma | From HCP's December CPI release of each year ("IPC annuel moyen"), one page per year. CPI base changed from 2006 to 2017 in 2020; yearly % changes remain comparable. To be checked against World Bank FP.CPI.TOTL.ZG (Rayane). |


## Trade and external date 

| Data | Source | Period | Downloaded | By | Notes 
| --- | --- | --- | --- | --- | --- |
| Exports by product group | [WITS - World Bank] (https://wits.worldbank.org) | 2023 | 17/11/2026 | Salma | Grouping "Sector" , sheet "Product"  | Grouped into 6 categories. Total US$ 42.46bn (goods only) | 
| Exports by partner | [WITS - World Bank] (https://wits.worldbank.org) | 2023 | 17/11/2026 | Salma | Sheet "Partner", grouped into eurozone (20 countries) , UK, US, rest of the world.| 
| Exports , import, remittance (% of GDP), REER| [World Bank - WDI] (https://data.worldbank.org) via 'wbgapi' |2015 - 2025 | 17/11/2026 | Salma | NE.EXP.GNFS.ZS, NE.IMP.GNFS.ZS, BX.TRF.PWKR.DT.GD.ZS, PX.REX.REER, 2015–2025.| 
| Remittances (US$ and MAD) | [World Bank – WDI] (https://data.worldbank.org) via 'wbgapi' | 2015-2025 | 17/11/2026 | Salma | BX.TRF.PWKR.CD.DT, 2015–2025. Converted to MAD with the yearly average BAM USD/MAD rate. | 
| Remittances check | [Office des Changes] (https://www.oc.gov.ma/fr/publications) | 2019 , 2023 | 17/11/2026 | Salma |"Recettes MRE", December issues: 64.86bn MAD (2019), 115.15bn MAD (2023). World Bank is 3.2% and 3.4% higher, because it also includes compensation of employees. | 


## Sources tested and not used

| Data | Source | Period | Downloaded | By | Notes |
| --- | --- | --- | --- | --- | --- |
| Daily exchange rates: EUR/MAD, USD/MAD, GBP/MAD | Yahoo Finance, using yfinance (EURMAD=X, USDMAD=X, GBPMAD=X) | 2015-2025 | 04/11/2026 | Salma and Rayane | USD/MAD flagged 399 days (EUR 6 , GBP 20) by a spike test. EUR checked against Bank-Al Maghrib by Salma; GBP rebuilt as a cross rate by Rayane; USD rebuilt as a cross rate by Salma and Rayane. Compared with Bank-AlMaghrib's offical rates (by Salma), EUR/MAD was on average about 2.9% lower on the 3 days tested, and the cross rates inherited the gap. Tests kept in 'yahoo_test.ipynb' |
| Daily EUR/GBP rate | Yahoo Finance (EURGBP=X) | 2015-2025 | 10/11/2026 | Rayane | Used to calculate GBP/MAD cross rates (EUR/MAD ÷ EUR/GBP). Flagged movements compared with Bank Al-Maghrib rates; corrections and missing official rates recorded in a cleaning log. |
| Bank Al-Maghrib website , read by code | bkam.ma, cours de référence pages | 2015-2025 | 11/11/2026 | Salma | The site blocks automated requests (403 Forbidden), so the official API was used instead. |
| Exports by product and partner | [OEC ] [oec.world](https://oec.world) | 2023 | 17/11/2026 | Salma | Detailed downloads need a paid Pro account, so WITS was used instead. | 
| CPI weights | [HCP – Brefs du Plan n° 3] (https://hcp.ma/file/230486) | 2014 survey |18/11/2026 | Salma | Weights from a 2018 note, published before the base 2017 CPI. They differ slightly from the official file (e.g. education 6.25% vs 5.64%), so the official file was used. |
| Transportation imports ÷ exports (WITS) | WITS 2023 | 2023 | Rayane | Ratio 0.906, not used as the car m: imports include finished cars, trucks and aircraft for the Moroccan market, not only inputs to car exports. Replaced by the HS 8708 parts ratio (Comtrade). |
| WTO TiVA for phosphates and clothing | [WTO TiVA profile: Morocco] (https://www.wto.org/english/res_e/statis_e/miwi_e/MA_e.pdf) | 2018 | Salma | Chemicals 30.6%, textiles 50.4%. Not used: more recent and specific sources preferred (OCP accounts 2023, Policy Center 2022, Comtrade 2023). |

## Other data

| Data | Source | Period | Downloaded | By | Notes |
| --- | --- | --- | --- | --- | --- |
| Dirham fluctuation band changes | Bank Al-Maghrib press releases | 2018, 2020 | 10/11/2026 | Rayane | Research into the effective dates and changes in the dirham fluctuation band. Official press-release links to be included. |
| USD/TND (Tunisia) | to be added  | 2015-2025 | to be added | Salma | Comparison only |
| USD/EGP (Egypt) | to be added | 2015-2025 | to be added  | Rayane | Comparison only |

## Assumptions for the scenarios (m: imported share of each sector's value)
| Data | Source | Period | Downloaded by | Notes |
|---|---|---|---|---|
| Customs ratios: imported inputs ÷ exports | [UN Comtrade](https://comtradeplus.un.org/), via `comtradeapicall` (Morocco, reporter 504) | 2023 | Salma | Cars: HS 8708 ÷ HS 8703 + 8708 = 0.31. Electrical: HS 8544 + 7408 + 8536 ÷ HS 8544 = 0.69. Phosphates: HS 2503 + 2814 ÷ HS 2510 + 2809 + 3103 + 3105 = 0.22. Clothing: HS 52, 54, 55, 60 ÷ HS 61, 62 = 0.76. Evidence cells in 03_scenarios. |
| Car industry local integration | [Amachraa & Quelin, Policy Center, PP-22/07](https://www.policycenter.ma/sites/default/files/2022-04/PP_07-22_Amachraa-Quelin_1.pdf); [Amachraa, Policy Center, PP-23/09](https://www.policycenter.ma/sites/default/files/2023-05/PP_09-23_AMACHRAA.pdf); [Automotive Manufacturing Solutions](https://www.automotivemanufacturingsolutions.com/strategy/stellantis-kenitra-moroccos-automotive-powerhouse-accelerates/2617225) | 2022, 2023, 2026 | Salma | Local integration 60–65% (Renault), "a good two-thirds" (Stellantis Kenitra). Also used for which car inputs are imported (electronics, equipment) or local (wiring, seats). Pages to confirm in the PDFs. |
| Car inputs made locally or not | [Bladi](https://en.bladi.net/stellantis-expands-morocco-operations-launches-engine-production-kenitra-plant,114728.html) (engines from May 2025); [Tyrepress](https://tyrepress.com/2024/10/sentury-morocco-factory-starts-tyre-production) (first tyre plant, Sept 2024); [Morocco World News](https://www.moroccoworldnews.com/2026/10/341754/gotion-to-launch-moroccos-first-battery-gigafactory-in-kenitra-the-week-of-october-20/) (first battery gigafactory, Oct 2026); [SteelOrbis](https://www.steelorbis.com/steel-news/latest-news/maghreb-steel-holds-talks-with-renault-for-possible-supply-agreement-884137.htm) (steel suppliers, 2015) | 2015–2026 | Salma | Engines, tyres and batteries were imported in 2023; steel sheet imported (2015 source). |
| Wiring local integration | [Vedie, Policy Center, PP-20/34](https://www.policycenter.ma/sites/default/files/PP%20-%2020-34%20(Henri-louis%20Vedie)_0.pdf), p. 13 | 2014–2020 | Salma | Local integration in wiring: 33% (2014), 48% (2017), target 66% (2020). No legal local-content requirement; targets with incentives (p. 12, 15). |
| OCP input costs and revenue | [OCP, Consolidated Financial Statements 2023](https://ocpsiteprodsa.blob.core.windows.net/media/2024-04/OCP%20FY%202023%20Consolidated%20Financial%20Statements.pdf), note 4.2.2, p. 21; [OCP FY 2023 Earnings Release](https://ocpsiteprodsa.blob.core.windows.net/media/2024-03/CP_OCP%20FY%202023%20Earnings%20Release_Website_vUK.pdf) | 2022–2023 | Salma | Revenue 91,277m MAD (2023), 114,574m (2022). Sulphur 8,088m, ammonia 10,144m, energy 2,831m, other 2,377m, all purchases 33,750m (2023). Sulphur + ammonia: 34.5% of revenue (2022), 20.0% (2023). EBITDA 29,396m, margin 32%. Used for phosphates m and the OCP case study. |
| OCP revenue 2025 | [Challenge.ma](https://www.challenge.ma/groupe-ocp-un-chiffre-daffaires-en-nette-progression-en-2025-317223/) | 2025 | Salma | About 114bn MAD, +17%. Update line in the case study only. |
| Clothing imported inputs | [Amachraa & Quelin, Policy Center, PP-22/07](https://www.policycenter.ma/sites/default/files/2022-04/PP_07-22_Amachraa-Quelin_1.pdf) | 2022 | Salma | 60–80% imported inputs (page to confirm). |
| Food: foreign value added in exports | [WTO, Trade in Value Added profile: Morocco](https://www.wto.org/english/res_e/statis_e/miwi_e/MA_e.pdf), table "Top export industries" | 2018 | Salma | Food products and beverages: 20.9% (processed food). Used only for food. |
| Food: greenhouse tomato costs | [AgriMaroc, technical sheet](https://www.agrimaroc.net/2018/07/09/fiche-technique-tomate-sous-serre/5/) (2018); [AgriMaroc, budget](https://www.agrimaroc.ma/investir-culture-tomate-maroc-budget-rentabilite/) (2025) | 2018, 2025 | Salma | Used only to show which inputs dominate (labour, local fertiliser); imported/local split is our classification. The two years bracket 2023. |
| Tourism: import leakage | [UN Atlas of the Oceans, citing UNCTAD](https://www.oceansatlas.org/subtopic/en/c/72/) | n.d. | Salma | 10–20% for diversified developing economies, 40–50% for small economies. |
| Tourism: inputs ceiling | [HCP, Compte satellite du tourisme 2024 (base 2014)](https://www.hcp.ma/Note-d-information-Compte-satellite-du-tourisme-de-2024-Base-2014_a4222.html) | 2019, 2024 | Salma | Production minus value added ≈ 45–47% of production (our calculation), a ceiling for m. |

## Background reading
| Title | Source and link | Date published | Found by | Read by | Used for |
| --- | --- | --- | --- | --- | --- |
| The Role of a Flexible Foreign Exchange System in Macroeconomic Adjustment: The Case of Morocco (policy brief, Abdelaaziz Ait Ali) | [Policy Center for the New South] (https://www.policycenter.ma/index.php/publications/role-flexible-foreign-exchange-system-macroeconomic-adjustment-case-morocco) | January 2019 | Rayane | Salma | Used for: the reasons for the reform (shock absorber; reserves fell 27% in 2010–2012), the 2015 and 2018 changes (basket 80/20 → 60/40; band ±0.3% → ±2.5%), why the transition is gradual (firms need time to adapt and hedge), and the long-term goal of a managed float over about ten years, with Chile as a model. |
| Morocco: 2026 Article IV Consultation and Review Under the Flexible Credit Line Arrangement (IMF Country Report No. 26/72) | [IMF] (https://www.imf.org/-/media/files/publications/cr/2026/english/1marea2026001-source-pdf.pdf) | March 2026 | Rayane | Salma | Used for: where the dirham stands in 2025 (near the strong end of the ±5% band, REER undervalued by 2.7%, reserves US$48.6bn, no BAM intervention), why the transition stays gradual (FX market depth, hedging tools, sticky prices), and the next step (an inflation target potentially in 2027 with the band unchanged; the IMF prefers removing the band).|
### Tourism receipts

- **Primary source:** Office des Changes – [Evolution des recettes de voyages](https://www.oc.gov.ma/sites/default/files/Evol_recettes_Voyages_16.xlsx).
- **Data collected:** Annual tourism receipts for 2015–2025, converted from MAD millions to MAD billions.
- **Output file:** `data/clean/oc_tourism.csv`.
- **Cross-check:** World Bank indicator `ST.INT.RCPT.CD` (International tourism receipts, current US$).
- **Limitation:** The World Bank API returned a missing value (`NaN`) for Morocco in 2023. Therefore, a comparison with Office des Changes could not be completed for that year.
- **Decision:** Office des Changes figures are retained as the primary tourism receipts dataset.
### Transportation imports and exports

- **Source:** World Bank WITS – Morocco trade data, 2023.
- **Import file:** `wits_imports_product_2023.xlsx`.
- **Export file:** `wits_exports_product_2023.xlsx`.
- **Method:** Compared WITS Transportation imports with Transportation exports, using USD millions.
- **Result:** Imports were $8,383.10 million and exports were $9,252.99 million. The imports-to-exports ratio was 90.60%.
- **Output:** `data/clean/transport_imports_exports_ratio.csv`.
- **Limitation:** WITS Transportation is a broad product group and does not isolate car parts or vehicle exports. Therefore, this ratio is a sector-level proxy, not an exact measure of imported car parts used in Moroccan car production.
### Trade summary

- **Source:** World Bank WITS Morocco trade data, 2023.
- **Imports:** `data/clean/imports_by_category.csv`.
- **Exports:** `data/clean/exports_by_category.csv`.
- **Additional foreign-currency earners:** Office des Changes tourism receipts and remittances data.
- **Method:** Combined merchandise imports and exports by WITS product category. Tourism receipts and remittances are included separately, converted to USD equivalents.
- **Output:** `data/clean/trade_summary.csv`.
- **Limitation:** WITS product groups are broad categories, not exact HS classifications. Transportation is used as a proxy for the automotive sector. The datasets do not identify the actual currency of payment, so the main currency is left unspecified.


