# The Kraft Heinz Company (KHC) | Financial Diagnosis (2023–2025)

> 🌐 Read in [Español](README.es.md)

## 1. Introduction and Scope

This executive report evaluates the financial health of **The Kraft Heinz Company (NASDAQ: KHC)** across the **2023–2025** historical series, with a diagnostic focus on **2025** year-over-year performance (`2024 → 2025`). The analysis relies exclusively on audited consolidated financial statements filed with the SEC ([**2024 Form 10-K Annual Report**](data/KHC_SEC_10K_2024.xls?raw=true) and [**2025 Form 10-K Annual Report**](data/KHC_SEC_10K_2025.xls?raw=true), reported in $ millions). Its purpose is to provide an executive-level assessment that distinguishes between non-cash accounting distortions and the business's underlying cash generation.

[📥 **Download the Power BI Executive Dashboard**](KHC_Financial_Analysis_2023_2025.pbix?raw=true)

**Report contents:**

- **Financial Performance Analysis:** Integrated diagnosis of 27 audited financial ratios, aligned 1-to-1 with the dashboard's 4 executive views (Profitability and Cash Generation, Liquidity and Operational Efficiency, Capital Returns and Impairments, and Solvency and Capital Structure), including the `GAAP` vs. `Ex-Impairment` lens and solvency validation based on actual cash flows.
- **Key Takeaways:** Comprehensive assessment of Kraft Heinz's financial health at year-end 2025.
- **Strategic Recommendations:** Priority actions for decision-making derived from the financial signals identified in 2025.
- **Audited Financial Backup (Power BI):** Visual access to the 2 tabs housing the consolidated financial statements and the full matrix of 27 historical GAAP ratios.
- **Methodology and Data Sources:** Overview of sources, data preparation, financial modeling, and analytical criteria.

---

## 2. Financial Performance Analysis (2023–2025)

The diagnosis covers **27 audited financial ratios under US GAAP** organized into four thematic views aligned with the executive dashboard, evaluating year-over-year performance (`2024 → 2025`) across the `2023–2025` historical series. Indicators linking annual flows to balance sheet stocks use interannual balance sheet averages to ensure temporal consistency (`2024–2025` series). Supporting figures explaining each section's variances that are not explicitly plotted in its executive visuals can be audited in the financial backup tabs (`Core Financials` and `Financial Ratios`, Section 5), as well as at the atomic account level within the Power BI model (`.pbix`) and the source `SEC 10-K` filings.

### 2.1 Profitability and Cash Generation

![Earnings & Cash Flow — GAAP](images/01a_earnings_cash_flow_gaap.png)

![Earnings & Cash Flow — Ex-Impairment](images/01b_earnings_cash_flow_ex_impairment.png)

#### Profitability Margins (GAAP vs. Ex-Impairment)

*Metrics analyzed (4 ratios): `Gross Margin`, `Operating Margin (EBIT)`, `EBITDA Margin`, and `Net Profit Margin`.*

- **Gross margin resilience and recurring expense control:** Despite the year-over-year decline in `Net Sales` to **$24,942M** (`-3.50%` vs. 2024, following **$26,640M** in 2023 and **$25,846M** in 2024), Kraft Heinz contained the contraction of its **Gross Margin** to **33.31%** (`-1.38 pp` vs. **34.70%** in 2024), supported by lower `COGS` (`-1.45%`, to **$16,633M**). Along the same lines, recurring selling, general, and administrative expenses (`SG&A` excluding impairments) remained disciplined (**$3,672M** in 2025 vs. **$3,616M** in 2024), and depreciation and amortization stayed steady (`D&A` of **$968M** vs. **$948M**).
- **Impact of non-cash impairments and tax base effect:** The collapse in reported profitability stemmed almost entirely from the surge in `Goodwill` (**$6,734M**) and intangible asset (**$2,572M**) impairment losses, totaling **$9,306M** in 2025 (`+153.64%` vs. **$3,669M** in 2024, following **$662M** in 2023). Exceeding full-year `Gross Profit` (**$8,309M**), this charge pushed `EBIT` (**-$4,669M**), `EBITDA` (**-$3,701M**), **Operating Margin (EBIT)** (**-18.72%**, `-25.23 pp` YoY), **EBITDA Margin** (**-14.84%**, `-25.02 pp` YoY), and `Net Income` (**-$5,848M**, `-$8,594M` YoY vs. **$2,746M** in 2024) into negative territory. Likewise, the drop in **Net Profit Margin** to **-23.45%** (`-34.07 pp` YoY) also reflected tax normalization: in 2024, a non-cash deferred tax benefit of **-$1,890M** had artificially supported net margin at **10.62%**, whereas in 2025 income taxes returned to a positive provision (**+$403M**).
- **`Ex-Impairment` lens on *pre-tax* margins:** Isolating impairment charges (`$662M` in 2023, `$3,669M` in 2024, and `$9,306M` in 2025) via the interactive selector shows that underlying operating profitability remains solid: in 2025, **Operating Margin (EBIT)** moves from **-18.72%** (`GAAP`) to **18.59%** (`Ex-Impairment`, `-2.12 pp` vs. **20.71%** in 2024; `EBIT Ex-Impairment` = **$4,637M**), and **EBITDA Margin** moves from **-14.84%** (`GAAP`) to **22.47%** (`Ex-Impairment`, `-1.90 pp` vs. **24.38%** in 2024; `EBITDA Ex-Impairment` = **$5,605M**). In `Ex-Impairment` mode, `Net Profit Margin` is deliberately omitted to avoid mixing *pre-tax* operating bases with *post-tax* earnings whose tax deductibility depends on specific 10-K footnote disclosures.

#### Earnings Quality and Cash Generation (OCF & FCF)

- **Divergence between GAAP earnings and actual cash flow:** Once the **$9,306M** in non-cash impairments are added back in the statement of cash flows, underlying cash generation expanded for the second consecutive year: **Operating Cash Flow (OCF)** rose to **$4,462M** (`+6.64%` YoY vs. **$4,184M** in 2024), and **Free Cash Flow (FCF)** reached **$3,661M** (`+15.85%` YoY vs. **$3,160M** in 2024), further supported by a **-21.78%** reduction in `CapEx` (from **$1,024M** to **$801M**).

---

### 2.2 Liquidity and Operational Efficiency

![Liquidity & Efficiency](images/02_liquidity_efficiency.png)

#### Short-Term Liquidity and Treasury Position

*Metrics analyzed (4 ratios): `Current Ratio`, `Quick Ratio`, `Cash Ratio`, and `NWC to Sales`.*

- **Short-term liquidity performance:** All four liquidity ratios strengthened in 2025: **Current Ratio** rose to **1.15x** (`+0.10x` YoY), **Quick Ratio** to **0.68x** (`+0.20x` YoY), **Cash Ratio** to **0.42x** (`+0.23x` YoY), and **NWC to Sales** to **5.41%** (`+3.85 pp` YoY).
- **Drivers of cash and short-term investment expansion:** The main catalyst was a **+175.49%** (`+$2,341M`) expansion in immediate liquidity (`Cash & Marketable Securities`), which reached **$3,675M** (**$2,615M** in cash plus a new **$1,060M** position in marketable securities). This buildup was funded by the `FCF` surplus remaining after dividends (`-$1,898M`) and share repurchases (`-$436M`) reported under financing cash flows in the 2025 Form 10-K—leaving **+$1,327M** available—combined with positive net debt financing (**+$942M**).
- **Short-term maturity pressure and net working capital quality:** The current portion of long-term debt (`Current Portion of LT Debt`) nearly tripled (**+191.74%** / `+$1,254M` to **$1,908M**), accounting for **82.23%** of the increase in `Current Liabilities`. Even so, the net financial block (immediate liquidity minus current debt) contributed **+$1,087M** to net working capital, confirming that the rise in `NWC to Sales` reflects precautionary liquidity rather than inefficient trade working capital buildup.

#### Cash Conversion Cycle and Asset Productivity

*Metrics analyzed (9 ratios): `Inventory Turnover`, `DIO`, `Receivables Turnover`, `DSO`, `Payables Turnover`, `DPO`, `CCC (Cash Conversion Cycle)`, `Asset Turnover`, and `Fixed Asset Turnover`.*

- **Cash conversion cycle performance (DIO, DSO, DPO, CCC):** **CCC** closed 2025 at **10.8 days** (`+0.4 d` vs. **10.3 d** in 2024), maintaining a compact, efficient operating cycle. Faster inventory management (**Inventory Turnover** up from **4.83x** to **5.08x**; **DIO** down **-3.8 d** to **71.8 d**, releasing **+$133M** in cash) offset slower customer collections (**Receivables Turnover** down from **12.14x** to **11.33x**; **DSO** up **+2.1 d** to **32.2 d**, absorbing **-$55M**) and a slight shortening in average supplier payment terms (**Payables Turnover** up from **3.83x** to **3.92x**; **DPO** down **-2.1 d** to **93.2 d**). Combined, cash outflows across these three operating accounts in the `Cash Flow` statement narrowed sharply from **-$453M** in 2024 to just **-$19M** in 2025.
- **Total asset turnover vs. physical plant productivity (Asset Turnover vs. Fixed Asset Turnover):** **Asset Turnover** remained flat at **0.29x** (`+1.36%`) solely because `Goodwill` and intangible asset impairments (which still total **$59,708M** on the 2025 Form 10-K balance sheet—**$22,179M** and **$37,529M**—, representing **73.01%** of **$81,786M** in `Total Assets`) reduced average total assets (`-4.79%`) faster than the drop in sales (`-3.50%`). Isolating physical production facilities (`PP&E Net` of **$7,318M**, or **8.95%** of total assets), **Fixed Asset Turnover** declined **-0.17x** (`-4.80%`, from **3.62x** to **3.45x**), exposing lower commercial output per dollar invested in plant assets despite the `CapEx` cut.

---

### 2.3 Capital Returns and Impairments

![Returns & Impairments](images/03_returns_impairments.png)

#### Capital Returns Performance (ROA, ROIC, ROE)

*Metrics analyzed (3 ratios): `ROA`, `ROIC`, and `ROE`.*

- **Shift into negative territory in 2025:** All three capital returns turned negative under GAAP — **ROA** at **-6.88%** (`-9.95 pp` vs. `3.07%` in 2024), **ROIC** at **-7.98%** (`-13.22 pp` vs. `5.25%`), and **ROE** at **-12.84%** (`-18.39 pp` vs. `5.55%`) — as a direct result of the accounting loss driven by impairments.
- **Post-tax adjustment exclusion criterion:** These indicators are not mechanically normalized under `Ex-Impairment` mode due to the tax deductibility complexity between goodwill and intangibles when adjusting earnings, and because rebuilding the balance sheet base (assets, equity, and invested capital) would require reversing cumulative historical impairments, generating hypothetical figures without direct traceability to the 10-K.
- **Direct accounting `NOPAT` criterion for `ROIC`:** Calculated directly (`EBIT - Income Tax Expense`) to preserve 10-K traceability, avoiding distortions from both the effective tax rate (2024 deferred tax benefit and negative 2025 `EBIT`) and a statutory rate (an external assumption creating a fictitious tax benefit on non-deductible goodwill impairments). Despite including non-operating tax effects (such as the interest tax shield), it ensures greater historical accounting consistency.

#### Balance Sheet Erosion from Non-Cash Impairments

- **Total assets and equity contraction:** The surge in impairment charges in 2025 (**$9,306M**, `+153.64%` YoY vs. **$3,669M** in 2024, following **$662M** in 2023) reduced **Total Assets** by **-7.36%** (from **$88,287M** to **$81,786M**) and contracted **Total Equity** by **-15.29%** (from **$49,319M** to **$41,777M**). This equity contraction (**-$7,542M**) was driven by lower retained earnings (`-$6,800M`), dividends (`Additional paid-in capital` `-$848M`), and share repurchases (`Treasury stock` `-$418M`), amplifying the percentage drop in `ROE` and `ROIC`.

---

### 2.4 Solvency and Capital Structure

![Debt & Solvency — GAAP](images/04a_debt_solvency_gaap.png)

![Debt & Solvency — Ex-Impairment](images/04b_debt_solvency_ex_impairment.png)

#### Debt Structure and Accounting Leverage

*Metrics analyzed (2 ratios): `Debt-to-Equity` and `Debt-to-Assets`.*

- **Accounting leverage from balance sheet contraction vs. net deleveraging:** **Debt-to-Equity** increased to **0.51x** (`+0.11x` YoY) and **Debt-to-Assets** rose to **25.94%** (`+3.44 pp` YoY). In both cases, denominator erosion from impairments was the primary driver: the drop in `Total Equity` (`-15.29%`) explained **73.9%** of the increase in `Debt-to-Equity`, and the decline in `Total Assets` (`-7.36%`) explained **55.5%** of the rise in `Debt-to-Assets`. On the debt side, `Total Debt` grew **+6.79%** (`+$1,350M` to **$21,219M**), with **92.89%** concentrated in short-term maturities, while **Net Debt** declined **-5.35%** (`-$991M` to **$17,544M**) on the back of cash expansion.

#### Credit Multiples (GAAP vs. Ex-Impairment) and Cash-Based Solvency

*Metrics analyzed (5 ratios): `Net Debt-to-EBITDA`, `Interest Coverage`, `Net Debt-to-OCF`, `Net Debt-to-FCF`, and `OCF Interest Coverage`.*

- **`GAAP` vs. `Ex-Impairment` lens and `N/M` criterion:** Switching the selector to `Ex-Impairment` without altering official GAAP figures stabilizes the underlying credit profile:
  - **Net Debt-to-EBITDA (2025):** shifts from **-4.74x (`N/M`)** (`GAAP`) to **3.13x** (`Ex-Impairment`, `+0.19x` vs. **2.94x** in 2024).
  - **Interest Coverage (2025):** shifts from **-4.93x** (`GAAP`) to **4.90x** (`Ex-Impairment`, `-0.97x` vs. **5.87x** in 2024).

  A healthier credit profile requires a lower `Net Debt-to-EBITDA` provided **`EBITDA > 0`** and stronger interest coverage; when GAAP `EBITDA` turns negative (**-$3,701M** in 2025), the resulting multiple (**-4.74x**) loses economic meaning and is classified as **`N/M` (*Not Meaningful*)**.

- **Solvency validation based on actual cash flows:** With financing costs contained (`Interest Expense` of **$947M**, `+3.84%`, while actual cash interest paid fell to **$903M** per the 2025 Form 10-K), every cash-based solvency metric improved materially in 2025:
  - **Net Debt-to-OCF:** improved from **4.43x** to **3.93x** (`-0.50x`).
  - **Net Debt-to-FCF:** improved from **5.87x** to **4.79x** (`-1.07x`).
  - **OCF Interest Coverage:** improved from **4.59x** to **4.71x** (`+0.12x`).

---

## 3. Key Takeaways

At year-end 2025, Kraft Heinz's GAAP financial statements show a net loss of **-$5,848M** (`Net Profit Margin` of **-23.45%**) and negative accounting credit multiples. However, an integrated review of all three financial statements confirms that **this breakdown does not reflect an operational collapse**, but rather **$9,306M** in non-cash `Goodwill` and intangible asset impairments (`+153.64%` vs. 2024).

Isolating that accounting charge and cross-checking it against cash flows reveals a business with **solid cash fundamentals, yet facing top-line and debt-maturity pressures**:

- **Operational and cash resilience:** Gross margin held at **33.31%** (`-1.38 pp` YoY), **Operating Cash Flow (OCF)** grew to **$4,462M** (`+6.64%` YoY), and **Free Cash Flow (FCF)** reached **$3,661M** (`+15.85%` YoY).
- **Net deleveraging and credit solvency:** Net debt decreased **-5.35%** to **$17,544M**, strengthening cash-based solvency ratios (**Net Debt-to-OCF** improved from **4.43x** to **3.93x**, `-0.50x`, and **Net Debt-to-FCF** from **5.87x** to **4.79x**, `-1.07x`). On an `Ex-Impairment` basis, the underlying credit profile remains stable albeit with mild year-over-year pressure (**Net Debt-to-EBITDA** moved from **2.94x** to **3.13x**, `+0.19x`, and **Interest Coverage** from **5.87x** to **4.90x**, `-0.97x`).
- **Priority watchpoints:** Top-line contraction (`Net Sales` **-3.50%** YoY, declining consecutively since 2023), lower productivity on physical assets (`Fixed Asset Turnover` **-0.17x** / **-4.80%**), and the **+191.74%** jump in short-term debt maturities (`$1,908M`) demand commercial discipline and proactive treasury management.

---

## 4. Strategic Recommendations

1. **Short-term maturity profile management:** Address the surge in current debt to **$1,908M** by leveraging the immediate liquidity cushion (**$3,675M**) and recurring `FCF` generation (**$3,661M**) to refinance or retire maturities without straining operating liquidity.
2. **Commercial recovery and physical asset productivity:** Reverse the contraction in `Net Sales` (`-3.50%` in 2025, its second consecutive annual decline) and restore fixed asset turnover (`Fixed Asset Turnover` at **3.45x**) while preserving the cost discipline that sustained `Gross Margin` at **33.31%**.
3. **Capital allocation and equity preservation:** Balance shareholder distributions (`$1,898M` in dividends and `$436M` in share repurchases in 2025) with industrial reinvestment (`CapEx` of **$801M** vs. `D&A` of **$968M**), while monitoring the remaining weight of `Goodwill` and intangibles (**73.01%** of total assets) against the risk of further equity-eroding impairments.

---

## 5. Audited Financial Backup (Power BI)

As comprehensive backing for the executive diagnosis, the final two tabs of the interactive report preserve the consolidated financial statements and the full matrix of 27 historical GAAP ratios intact (unaffected by the `Ex-Impairment` selector).

### Core Financials

Audited 2023–2025 financial statements in $ millions (`Income Statement`, `Balance Sheet`, `Cash Flow`, and derived stock/average metrics).

![Core Financials](images/05_core_financials.png)

### Financial Ratios

Full matrix of 27 historical GAAP financial ratios grouped across the four diagnostic categories.

![Financial Ratios](images/06_financial_ratios.png)

---

## 6. Methodology and Data Sources

- **Audited sources (SEC Form 10-K):** Direct extraction from The Kraft Heinz Company's official **SEC Form 10-K** consolidated annual filings ([2024](data/KHC_SEC_10K_2024.xls?raw=true) and [2025](data/KHC_SEC_10K_2025.xls?raw=true)), maintaining US GAAP accounting integrity as the baseline.
- **Data preparation and modeling (Power Query ETL):** Standardization, cleansing, and account harmonization across fiscal years using **Power Query**, consolidating all three financial statements into a structured analytical model that ensures exact reconciliation without manually modifying the source files.
- **Financial calculations and dynamic view (DAX & Ex-Impairment layer):** Implementation of the 27 financial ratios and year-over-year variations in **DAX**, applying interannual balance sheet averages to flow-over-stock ratios and isolating an interactive layer (`GAAP` vs. `Ex-Impairment`) to evaluate *pre-tax* operating profitability and solvency without altering official figures.
- **Executive dashboard design (Power BI):** Interactive **Power BI** report tailored for executive decision-making, combining KPI summaries (year-over-year `2024 → 2025` change), `2023–2025` historical views, and direct access to the audited financial backup tables.

---

### Disclaimer

This financial diagnosis is strictly for informational and portfolio demonstration purposes. It does not constitute financial advice or an investment recommendation regarding The Kraft Heinz Company (KHC). All metrics and conclusions are based exclusively on publicly available historical data from official SEC Form 10-K filings (2023–2025). The author assumes no responsibility for any use of this material or decisions made based on its content.
