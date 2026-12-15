# The Kraft Heinz Company (KHC) | Financial Diagnosis (2023–2025)

> 🌐 Read in [Español](README.es.md)

## 1. Introduction and Scope

This executive report evaluates the financial health of **The Kraft Heinz Company (NASDAQ: KHC)** across fiscal years **2023–2025**, with a diagnostic focus on **2025** performance (year-over-year change `2024 → 2025` and cumulative evolution `2023 → 2025`). The analysis relies exclusively on audited consolidated financial statements filed with the SEC ([**2024 Form 10-K Annual Report**](data/KHC_SEC_10K_2024.xls?raw=true) and [**2025 Form 10-K Annual Report**](data/KHC_SEC_10K_2025.xls?raw=true), reported in $ millions). Its purpose is to provide an executive-level assessment that distinguishes between non-cash accounting distortions and the business's underlying cash generation.

[📥 **Download the Power BI Executive Dashboard**](KHC_Financial_Analysis_2023_2025.pbix?raw=true)

**Report contents:**

- **Financial Performance Analysis:** Integrated diagnosis of 24 audited financial ratios aligned 1-to-1 with the dashboard's 4 executive views (Profitability & Cash Generation, Liquidity & Operational Efficiency, Capital Returns & Impairments, and Solvency & Capital Structure), including the `GAAP` vs. `Ex-Impairment` lens and cash-based solvency cross-checks.
- **Key Takeaways:** Comprehensive assessment of Kraft Heinz's financial health at year-end 2025.
- **Strategic Recommendations:** Priority actions derived from the financial signals identified in 2025.
- **Audited Financial Backup (Power BI):** Visual reference to the 2 tabs housing the consolidated financial statements and the full matrix of 24 historical GAAP ratios.
- **Methodology and Data Sources:** Overview of official sources, data preparation, financial modeling, and analytical criteria.
- **Disclaimer:** Informational scope and limitation of liability.

---

## 2. Financial Performance Analysis (2023–2025)

The diagnosis covers **24 audited US GAAP financial ratios** organized into four thematic views aligned with the executive dashboard. Metrics that compare annual flow items against balance sheet balances are evaluated over the `2024–2025` series using interannual balance sheet averages to ensure temporal consistency.

### 2.1 Profitability and Cash Generation

![Earnings & Cash Flow — GAAP](images/01a_earnings_cash_flow_gaap.png)

![Earnings & Cash Flow — Ex-Impairment](images/01b_earnings_cash_flow_ex_impairment.png)

#### Profitability Margins (GAAP vs. Ex-Impairment)

*Metrics analyzed (4 ratios): `Gross Margin`, `Operating Margin (EBIT)`, `EBITDA Margin`, and `Net Profit Margin`.*

- **Gross margin resilience and recurring expense control:** Despite `Net Sales` declining to **$24,942M** (`-3.50%` in 2025; `-6.37%` cumulative since 2023), Kraft Heinz sustained its **Gross Margin** at **33.31%** (`-1.38 pp` in 2025; just `-0.19 pp` over the three-year period) through a proportional reduction in `COGS` (`-6.10%` cumulative). Similarly, recurring selling, general, and administrative expenses (`SG&A` excluding impairments) remained contained (**$3,672M** in 2025 vs. **$3,616M** in 2024 and **$3,692M** in 2023), while depreciation and amortization held steady (`D&A` of **$968M**).
- **Impact of non-cash impairments and tax base effect:** The sharp drop in reported profitability was driven almost entirely by surging impairment losses on `Goodwill` (**$6,734M**) and intangible assets (**$2,572M**), totaling **$9,306M** in 2025 (up from **$3,669M** in 2024 and **$662M** in 2023). Exceeding annual `Gross Profit` (**$8,309M**), these charges pushed `EBIT` (**-$4,669M**), `EBITDA` (**-$3,701M**), **Operating Margin (EBIT)** (**-18.72%**, `-25.23 pp`), **EBITDA Margin** (**-14.84%**, `-25.02 pp`), and `Net Income` (**-$5,848M**, **-$8,594M** vs. 2024) into negative territory. Likewise, the drop in **Net Profit Margin** to **-23.45%** (`-34.07 pp` YoY; `-34.13 pp` cumulative) reflected tax normalization: in 2024, a non-cash deferred tax benefit of **-$1,890M** had artificially supported net margin at **10.62%**, whereas 2025 returned to a positive tax expense (**+$403M**).
- **`Ex-Impairment` view on *pre-tax* margins:** Isolating impairment charges (`$662M` in 2023, `$3,669M` in 2024, and `$9,306M` in 2025) via the interactive selector reveals resilient underlying operating profitability: 2025 **Operating Margin (EBIT)** shifts from **-18.72%** (`GAAP`) to **18.59%** (`Ex-Impairment`, `-2.12 pp` vs. **20.71%** in 2024; `EBIT Ex-Impairment` = **$4,637M**), and **EBITDA Margin** moves from **-14.84%** (`GAAP`) to **22.47%** (`Ex-Impairment` vs. **24.38%** in 2024 and **23.25%** in 2023; `EBITDA Ex-Impairment` = **$5,605M**). In `Ex-Impairment` mode, `Net Profit Margin` is intentionally omitted to avoid mixing *pre-tax* bases with *post-tax* results whose tax deductibility depends on specific 10-K footnote disclosures.

#### Earnings Quality and Cash Generation (OCF and FCF)

- **Divergence between GAAP earnings and actual cash flow:** Once the **$9,306M** in non-cash impairment charges are added back in the cash flow statement, actual cash generation expanded for the second consecutive year: **Operating Cash Flow (OCF)** rose to **$4,462M** (`+6.64%` YoY; `+12.22%` cumulative since 2023) and **Free Cash Flow (FCF)** reached **$3,661M** (`+15.85%` YoY; `+23.56%` cumulative), further supported by a **-21.78%** reduction in `CapEx` (from **$1,024M** to **$801M**).

---

### 2.2 Liquidity and Operational Efficiency

![Liquidity & Efficiency](images/02_liquidity_efficiency.png)

#### Short-Term Liquidity and Cash Position

*Metrics analyzed (4 ratios): `Current Ratio`, `Quick Ratio`, `Cash Ratio`, and `NWC to Sales`.*

- **Broad improvement across short-term liquidity ratios:** All four liquidity metrics strengthened in 2025: **Current Ratio** rose to **1.15x** (`+0.10x` YoY; `+0.17x` cumulative), **Quick Ratio** to **0.68x** (`+0.20x` YoY; `+0.24x` cumulative), **Cash Ratio** to **0.42x** (`+0.23x` YoY; `+0.24x` cumulative), and **NWC to Sales** to **5.41%** (`+3.85 pp` YoY; `+5.81 pp` cumulative).
- **Drivers of cash and short-term investment expansion:** The primary catalyst was a **+175.49%** (`+$2,341M`) expansion in immediate liquidity (`Cash & Marketable Securities`), reaching **$3,675M** (**$2,615M** in cash plus a new **$1,060M** position in marketable securities). This build-up was funded by combining excess `FCF` after dividends (`-$1,898M`) and share repurchases (`-$436M`) —leaving **+$1,327M** available— with positive net debt financing (**+$942M**).
- **Near-term maturity pressure and net working capital quality:** The current portion of long-term debt (`Current Portion of LT Debt`) nearly tripled (**+191.74%** / `+$1,254M` to **$1,908M**), accounting for **82.23%** of the increase in `Current Liabilities`. Even so, the net financial block (immediate liquidity minus current debt) contributed **+$1,087M** to net working capital, confirming that higher `NWC to Sales` reflects precautionary liquidity rather than inefficient commercial working capital build-up.

#### Cash Conversion Cycle and Asset Productivity

*Metrics analyzed (9 ratios): `Inventory Turnover`, `DIO`, `Receivables Turnover`, `DSO`, `Payables Turnover`, `DPO`, `CCC (Cash Conversion Cycle)`, `Asset Turnover`, and `Fixed Asset Turnover`.*

- **Cash conversion cycle performance (DIO, DSO, DPO, CCC):** **CCC** closed 2025 at **10.8 days** (`+0.4 d` vs. **10.3 d** in 2024), maintaining a tight and efficient operating cycle. Faster inventory management (**Inventory Turnover** up from **4.83x** to **5.08x**; **DIO** down **-3.8 d** to **71.8 d**, releasing **+$133M** in cash) offset slower customer collections (**Receivables Turnover** down from **12.14x** to **11.33x**; **DSO** up **+2.1 d** to **32.2 d**, absorbing **-$55M**) and a modest shortening in average supplier payment terms (**Payables Turnover** from **3.83x** to **3.92x**; **DPO** down **-2.1 d** to **93.2 d**). Combined, the cash outflow from these three operating working capital accounts narrowed sharply from **-$453M** in 2024 to just **-$19M** in 2025.
- **Total asset turnover vs. physical plant productivity (Asset Turnover vs. Fixed Asset Turnover):** **Asset Turnover** remained flat at **0.29x** (`+1.36%`) solely because `Goodwill` and intangible write-downs (assets that still represent **73.01%** of total assets) compressed average total assets (`-4.79%`) faster than sales declined (`-3.50%`). Isolating physical manufacturing infrastructure (`PP&E Net` of **$7,318M**, or **8.95%** of total assets), **Fixed Asset Turnover** declined **-0.17x** (`-4.80%`, from **3.62x** to **3.45x**), exposing weaker revenue generation per dollar invested in physical plants despite lower `CapEx`.

---

### 2.3 Capital Returns and Impairments

![Returns & Impairments](images/03_returns_impairments.png)

#### Capital Return Performance (ROA, ROIC, ROE)

*Metrics analyzed (3 ratios): `ROA`, `ROIC`, and `ROE`.*

- **Shift into negative territory in 2025:** All three GAAP capital return metrics turned negative — **ROA** at **-6.88%** (`-9.95 pp` vs. `3.07%` in 2024), **ROIC** at **-7.98%** (`-13.22 pp` vs. `5.25%`, calculated using direct accounting NOPAT), and **ROE** at **-12.84%** (`-18.39 pp` vs. `5.55%`) — as a direct consequence of the impairment-driven net loss.
- **Exclusion of *post-tax* adjustments:** These ratios are not mechanically adjusted in `Ex-Impairment` mode due to the tax complexity surrounding deductibility across `Goodwill` versus intangible assets, as well as the upward distortion caused by dividing adjusted earnings by an already impaired book equity and invested capital base.

#### Balance Sheet Erosion from Non-Cash Impairments

- **Contraction in total assets and shareholders' equity:** Cumulative impairment charges (`$662M` in 2023, `$3,669M` in 2024, and `$9,306M` in 2025) reduced **Total Assets** by **-7.36%** in 2025 (from **$88,287M** to **$81,786M**) and eroded **Total Equity** by **-$7,542M** (**-15.29%**, to **$41,777M**), driven by lower retained earnings (`-$6,800M`), dividends (`Additional paid-in capital` `-$848M`), and buybacks (`Treasury stock` `-$418M`), amplifying the percentage-point drops in `ROE` and `ROIC`.

---

### 2.4 Solvency and Capital Structure

![Debt & Solvency — GAAP](images/04a_debt_solvency_gaap.png)

![Debt & Solvency — Ex-Impairment](images/04b_debt_solvency_ex_impairment.png)

#### Debt Structure and Book Leverage

*Metrics analyzed (2 ratios): `Debt-to-Equity` and `Debt-to-Assets`.*

- **Book leverage increase from balance sheet shrinkage vs. real net deleveraging:** **Debt-to-Equity** rose to **0.51x** (`+0.11x` YoY; `+0.10x` cumulative) and **Debt-to-Assets** to **25.94%** (`+3.44 pp` YoY; `+3.77 pp` cumulative). In both cases, denominator erosion caused by impairments was the primary driver: the decline in `Total Equity` (`-15.29%`) explained **73.9%** of the `Debt-to-Equity` increase, while the drop in `Total Assets` (`-7.36%`) explained **55.5%** of the `Debt-to-Assets` rise. On the debt side, `Total Debt` grew **+6.79%** (`+$1,350M` to **$21,219M**), with **92.89%** of that increase concentrated in short-term debt, whereas **Net Debt** fell **-5.35%** (`-$991M` to **$17,544M**) on the back of cash accumulation.

#### Credit Multiples (GAAP vs. Ex-Impairment) and Cash-Based Solvency

*Metrics analyzed (2 ratios + 3 cash cross-checks): `Net Debt-to-EBITDA`, `Interest Coverage`, `Net Debt / OCF`, `Net Debt / FCF`, and `OCF / Interest Expense`.*

- **`GAAP` vs. `Ex-Impairment` view and `N/M` criterion:** Switching to `Ex-Impairment` mode without altering official GAAP figures shows a stable underlying credit profile:
  - **Net Debt-to-EBITDA (2025):** shifts from **-4.74x (`N/M`)** (`GAAP`) to **3.13x** (`Ex-Impairment` vs. **2.94x** in 2024 and **3.01x** in 2023).
  - **Interest Coverage (2025):** shifts from **-4.93x** (`GAAP`) to **4.90x** (`Ex-Impairment`, `-0.97x` vs. **5.87x** in 2024).

  A stronger credit profile requires a lower `Net Debt-to-EBITDA` strictly when **`EBITDA > 0`** and higher interest coverage; when GAAP `EBITDA` turns negative (**-$3,701M** in 2025), the resulting multiple (**-4.74x**) loses economic validity and is classified as **`N/M` (*Not Meaningful*)**.

- **Solvency validation through actual cash flows:** With financing costs contained (`Interest Expense` of **$947M**, `+3.84%`, while actual cash interest paid declined to **$903M**), all cash-based solvency indicators improved tangibly in 2025:
  - **Net Debt / OCF:** improved from **4.43x** to **3.93x**.
  - **Net Debt / FCF:** improved from **5.87x** to **4.79x**.
  - **OCF / Interest Expense:** improved from **4.59x** to **4.71x**.

---

## 3. Key Takeaways

At year-end 2025, Kraft Heinz's GAAP financial statements report a net loss of **-$5,848M** (`Net Profit Margin` of **-23.45%**) and negative book credit multiples. However, an integrated reading of the three financial statements confirms that **this downturn does not reflect an operational collapse**, but rather **$9,306M** in non-cash `Goodwill` and intangible asset impairments (`+153.64%` vs. 2024).

Isolating that accounting adjustment against actual cash flows reveals a business with **solid cash fundamentals, though facing top-line pressure and near-term debt maturities**:

- **Operational and cash resilience:** Gross margin held steady at **33.31%** (`-1.38 pp` YoY), **Operating Cash Flow (OCF)** expanded to **$4,462M** (`+6.64%` YoY; `+12.22%` over 2023–2025), and **Free Cash Flow (FCF)** reached **$3,661M** (`+15.85%` YoY; `+23.56%` cumulative).
- **Genuine net deleveraging:** Net debt fell **-5.35%** to **$17,544M**, strengthening cash-based solvency multiples (`Net Debt / OCF` down from **4.43x** to **3.93x**, and `Net Debt / FCF` down from **5.87x** to **4.79x**).
- **Priority watchpoints:** Sustained revenue contraction (`Net Sales` **-3.50%** in 2025 and **-6.37%** over the three-year period), declining physical plant productivity (`Fixed Asset Turnover` **-4.80%**), and the **+191.74%** surge in short-term debt maturities (`$1,908M`) demand commercial discipline and tight financial execution.

---

## 4. Strategic Recommendations

1. **Short-term maturity profile management:** Address the jump in current debt to **$1,908M** by leveraging the immediate liquidity buffer (**$3,675M**) and recurring `FCF` generation (**$3,661M**) to refinance or retire maturities without straining operating liquidity.
2. **Top-line recovery and physical asset productivity:** Reverse the contraction in `Net Sales` (`-6.37%` across 2023–2025) and rebuild fixed asset utilization (`Fixed Asset Turnover` at **3.45x**) while preserving the cost discipline that protected `Gross Margin` at **33.31%**.
3. **Capital allocation and equity preservation:** Balance shareholder returns (`$1,898M` in dividends and `$436M` in share repurchases in 2025) with industrial reinvestment (`CapEx` of **$801M** vs. `D&A` of **$968M**), closely monitoring the remaining concentration of `Goodwill` and intangibles (**73.01%** of total assets) against the risk of further equity-eroding impairments.

---

## 5. Audited Financial Backup (Power BI)

To provide full traceability for the executive diagnosis, the final two tabs of the interactive report preserve the consolidated financial statements and the complete 24-ratio historical matrix on a **100% GAAP** basis (unaffected by the `Ex-Impairment` selector).

1. **Core Financials** — Audited 2023–2025 financial statements in $ millions (`Income Statement`, `Balance Sheet`, `Cash Flow`, and derived metrics/averages).

   ![Core Financials](images/05_core_financials.png)

2. **Financial Ratios** — Full matrix of the 24 historical GAAP financial ratios organized across the four diagnostic categories.

   ![Financial Ratios](images/06_financial_ratios.png)

---

## 6. Methodology and Data Sources

- **Audited sources (SEC Form 10-K):** Direct extraction from The Kraft Heinz Company's official **SEC Form 10-K** consolidated annual filings ([2024](data/KHC_SEC_10K_2024.xls?raw=true) and [2025](data/KHC_SEC_10K_2025.xls?raw=true)), maintaining 100% US GAAP accounting integrity as the baseline.
- **Data preparation and modeling (Power Query ETL):** Standardization, cleaning, and cross-year account harmonization in **Power Query**, consolidating all three financial statements into a structured analytical model that ensures exact reconciliation without manual overrides.
- **Financial calculations and dynamic view (DAX & Ex-Impairment layer):** Implementation of the 24 financial ratios and year-over-year variances in **DAX**, applying interannual balance sheet averages for flow-to-stock metrics and isolating an interactive layer (`GAAP` vs. `Ex-Impairment`) to evaluate *pre-tax* operating profitability and solvency without altering official figures.
- **Executive dashboard design (Power BI):** Interactive **Power BI** reporting built for executive decision-making, combining KPI synthesis, 2023–2025 comparative visuals, and direct access to audited supporting financial statements.

---

### Disclaimer

This financial diagnosis is strictly for educational and portfolio demonstration purposes. It does not constitute financial advice or an investment recommendation regarding The Kraft Heinz Company (KHC). All metrics and conclusions are based exclusively on publicly available historical data from official SEC Form 10-K filings (2023–2025). The author assumes no responsibility for any use of this material or decisions made based on its content.
