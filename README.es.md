# The Kraft Heinz Company (KHC) | Diagnóstico Financiero (2023–2025)

> 🌐 Leer en [English](README.md)

## 1. Introducción y Alcance

Este informe ejecutivo evalúa la salud financiera de **The Kraft Heinz Company (NASDAQ: KHC)** sobre la serie histórica **2023–2025**, con foco diagnóstico en el desempeño interanual de **2025** (`2024 → 2025`). El análisis se apoya exclusivamente en los estados financieros consolidados auditados presentados ante la SEC ([**Annual Report Form 10-K 2024**](data/KHC_SEC_10K_2024.xls?raw=true) y [**Annual Report Form 10-K 2025**](data/KHC_SEC_10K_2025.xls?raw=true), expresados en millones de dólares). Su propósito es ofrecer una lectura directiva que distinga entre las distorsiones contables sin salida de efectivo y la generación real de caja del negocio.

[📥 **Descargar el Dashboard Ejecutivo en Power BI**](KHC_Financial_Analysis_2023_2025.pbix?raw=true)

**Contenido del informe:**

- **Análisis de Desempeño Financiero:** Diagnóstico integrado de 27 ratios financieros auditados, alineado 1 a 1 con las 4 vistas ejecutivas del dashboard (Rentabilidad y Generación de Caja, Liquidez y Eficiencia Operativa, Retornos sobre el Capital y Deterioros, y Solvencia y Estructura de Capital), incluyendo la lectura `GAAP` vs. `Ex-Impairment` y la validación de solvencia sobre flujos de efectivo reales.
- **Conclusiones Clave:** Diagnóstico integral de la salud financiera de Kraft Heinz al cierre de 2025.
- **Recomendaciones Estratégicas:** Prioridades clave para la toma de decisiones a partir de las señales detectadas en 2025.
- **Respaldo Contable Auditado (Power BI):** Acceso visual a las 2 pestañas de estados financieros consolidados y la matriz completa de 27 ratios históricos GAAP.
- **Metodología y Fuentes de Datos:** Síntesis de fuentes, preparación de datos, modelado financiero y criterios analíticos empleados.

---

## 2. Análisis de Desempeño Financiero (2023–2025)

El diagnóstico cubre **27 ratios financieros auditados bajo US GAAP** distribuidos en cuatro vistas temáticas alineadas al dashboard ejecutivo, evaluando la variación interanual `2024 → 2025` sobre la serie histórica `2023–2025`. Los indicadores que relacionan flujos anuales con saldos de balance utilizan promedios interanuales del balance para asegurar consistencia temporal (serie `2024–2025`). Las cifras de soporte que explican las variaciones de cada bloque y no figuran explícitamente en sus visuales ejecutivos son auditables en las pestañas de respaldo (`Core Financials` y `Financial Ratios`, Sección 5), así como a nivel de cuenta atómica en el modelo de Power BI (`.pbix`) y en los reportes `SEC 10-K` fuente.

### 2.1 Rentabilidad y Generación de Caja

![Earnings & Cash Flow — GAAP](images/01a_earnings_cash_flow_gaap.png)

![Earnings & Cash Flow — Ex-Impairment](images/01b_earnings_cash_flow_ex_impairment.png)

#### Márgenes de Rentabilidad (GAAP vs. Ex-Impairment)

*Indicadores analizados (4 ratios): `Gross Margin`, `Operating Margin (EBIT)`, `EBITDA Margin` y `Net Profit Margin`.*

- **Resiliencia del margen bruto y control de gastos recurrentes:** Pese a la caída interanual de `Net Sales` a **$24,942M** (`-3.50%` vs. 2024, tras **$26,640M** en 2023 y **$25,846M** en 2024), Kraft Heinz contuvo la contracción de su **Gross Margin** en **33.31%** (`-1.38 pp` frente a **34.70%** en 2024), apoyada en la reducción de `COGS` (`-1.45%`, hasta **$16,633M**). En la misma línea, los gastos administrativos y comerciales recurrentes (`SG&A` excluyendo deterioros) permanecieron controlados (**$3,672M** en 2025 vs. **$3,616M** en 2024) y la depreciación y amortización se mantuvo estable (`D&A` de **$968M** vs. **$948M**).
- **Impacto de deterioros no monetarios (Impairments) y efecto base fiscal:** El desplome de la rentabilidad reportada obedeció casi íntegramente al salto en pérdidas por deterioro de `Goodwill` (**$6,734M**) y activos intangibles (**$2,572M**), que totalizaron **$9,306M** en 2025 (`+153.64%` frente a **$3,669M** en 2024, tras registrar **$662M** en 2023). Al superar el `Gross Profit` del año (**$8,309M**), este cargo llevó a terreno negativo el `EBIT` (**-$4,669M**), el `EBITDA` (**-$3,701M**), el **Operating Margin (EBIT)** (**-18.72%**, `-25.23 pp` YoY), el **EBITDA Margin** (**-14.84%**, `-25.02 pp` YoY) y el `Net Income` (**-$5,848M**, `-$8,594M` YoY frente a **$2,746M** en 2024). Asimismo, la caída de **Net Profit Margin** hasta **-23.45%** (`-34.07 pp` YoY) también reflejó la normalización impositiva: en 2024, un beneficio fiscal diferido no monetario de **-$1,890M** había sostenido artificialmente el margen neto en **10.62%**, mientras que en 2025 el impuesto retornó a un cargo positivo (**+$403M**).
- **Lectura `Ex-Impairment` en márgenes *pre-tax*:** Al aislar los cargos por deterioro (`$662M` en 2023, `$3,669M` en 2024 y `$9,306M` en 2025) mediante el selector interactivo, la rentabilidad operativa subyacente se mantiene sólida: **Operating Margin (EBIT)** pasa en 2025 de **-18.72%** (`GAAP`) a **18.59%** (`Ex-Impairment`, `-2.12 pp` vs. **20.71%** en 2024; `EBIT Ex-Impairment` = **$4,637M**) y **EBITDA Margin** pasa de **-14.84%** (`GAAP`) a **22.47%** (`Ex-Impairment`, `-1.90 pp` vs. **24.38%** en 2024; `EBITDA Ex-Impairment` = **$5,605M**). En modo `Ex-Impairment`, `Net Profit Margin` se omite deliberadamente para no mezclar bases *pre-tax* con resultados *post-tax* cuya deducibilidad fiscal depende de notas específicas del 10-K.

#### Calidad de Resultados y Generación de Caja (OCF y FCF)

- **Divergencia entre resultado GAAP y flujo de efectivo real:** Al revertirse los **$9,306M** de deterioros sin salida de caja en el estado de flujos de efectivo, la capacidad real de generación de caja creció por segundo año consecutivo: **Operating Cash Flow (OCF)** subió a **$4,462M** (`+6.64%` YoY frente a **$4,184M** en 2024) y **Free Cash Flow (FCF)** alcanzó **$3,661M** (`+15.85%` YoY frente a **$3,160M** en 2024), reforzado por un recorte de `CapEx` de **-21.78%** (de **$1,024M** a **$801M**).

---

### 2.2 Liquidez y Eficiencia Operativa

![Liquidity & Efficiency](images/02_liquidity_efficiency.png)

#### Liquidez de Corto Plazo y Posición de Tesorería

*Indicadores analizados (4 ratios): `Current Ratio`, `Quick Ratio`, `Cash Ratio` y `NWC to Sales`.*

- **Evolución de los indicadores de liquidez de corto plazo:** Los cuatro indicadores mejoraron en 2025: **Current Ratio** subió a **1.15x** (`+0.10x` YoY), **Quick Ratio** a **0.68x** (`+0.20x` YoY), **Cash Ratio** a **0.42x** (`+0.23x` YoY) y **NWC to Sales** a **5.41%** (`+3.85 pp` YoY).
- **Origen de la expansión de caja e inversiones de corto plazo:** El impulsor central fue la expansión de **+175.49%** (`+$2,341M`) en tesorería inmediata (`Cash & Marketable Securities`), que alcanzó **$3,675M** (**$2,615M** en efectivo más una nueva posición de **$1,060M** en valores negociables). Esta acumulación se financió combinando el excedente de `FCF` tras cubrir dividendos (`-$1,898M`) y recompras (`-$436M`) reportados en el flujo de financiamiento del 10-K 2025 —que dejó **+$1,327M** disponibles— con un financiamiento neto positivo de deuda (**+$942M**).
- **Presión de vencimientos corrientes y calidad del capital de trabajo neto:** La porción corriente de la deuda de largo plazo (`Current Portion of LT Debt`) casi se triplicó (**+191.74%** / `+$1,254M` hasta **$1,908M**), explicando el **82.23%** del aumento de `Current Liabilities`. Aun así, el bloque financiero neto (tesorería inmediata menos deuda corriente) aportó **+$1,087M** al capital de trabajo neto, confirmando que el incremento de `NWC to Sales` refleja liquidez preventiva y no acumulación ineficiente de cuentas comerciales.

#### Ciclo de Conversión de Efectivo y Productividad de Activos

*Indicadores analizados (9 ratios): `Inventory Turnover`, `DIO`, `Receivables Turnover`, `DSO`, `Payables Turnover`, `DPO`, `CCC (Cash Conversion Cycle)`, `Asset Turnover` y `Fixed Asset Turnover`.*

- **Desempeño del ciclo de conversión de efectivo (DIO, DSO, DPO, CCC):** El **CCC** cerró 2025 en **10.8 días** (`+0.4 d` frente a **10.3 d** en 2024), manteniendo un ciclo operativo compacto y eficiente. La aceleración en la gestión de inventarios (**Inventory Turnover** de **4.83x** a **5.08x**; **DIO** bajó **-3.8 d** hasta **71.8 d**, liberando **+$133M** de caja) compensó el alargamiento en el cobro a clientes (**Receivables Turnover** de **12.14x** a **11.33x**; **DSO** subió **+2.1 d** hasta **32.2 d**, absorbiendo **-$55M**) y un leve ajuste en el plazo promedio de pago a proveedores (**Payables Turnover** de **3.83x** a **3.92x**; **DPO** bajó **-2.1 d** hasta **93.2 d**). En conjunto, el drenaje de caja de estas tres cuentas operativas en el `Cash Flow` se redujo drásticamente de **-$453M** en 2024 a apenas **-$19M** en 2025.
- **Rotación total de activos vs. productividad real de planta (Asset Turnover vs. Fixed Asset Turnover):** El **Asset Turnover** se mantuvo plano en **0.29x** (`+1.36%`) únicamente porque los deterioros de `Goodwill` e intangibles (que aún suman **$59,708M** en el Balance 2025 del 10-K —**$22,179M** y **$37,529M**—, equivalentes al **73.01%** de `Total Assets` de **$81,786M**) achicaron los activos totales promedio (`-4.79%`) más rápido que la caída de ventas (`-3.50%`). Al aislar las instalaciones productivas físicas (`PP&E Net` de **$7,318M**, equivalente al **8.95%** del activo), el **Fixed Asset Turnover** retrocedió **-0.17x** (`-4.80%`, de **3.62x** a **3.45x**), dejando en evidencia una menor generación comercial por dólar invertido en planta pese al recorte de `CapEx`.

---

### 2.3 Retornos sobre el Capital y Deterioros

![Returns & Impairments](images/03_returns_impairments.png)

#### Desempeño de los Retornos sobre Capital (ROA, ROIC, ROE)

*Indicadores analizados (3 ratios): `ROA`, `ROIC` y `ROE`.*

- **Quiebre a terreno negativo en 2025:** Los tres retornos sobre capital pasaron a signo negativo bajo GAAP — **ROA** en **-6.88%** (`-9.95 pp` vs. `3.07%` en 2024), **ROIC** en **-7.98%** (`-13.22 pp` vs. `5.25%`) y **ROE** en **-12.84%** (`-18.39 pp` vs. `5.55%`) — como consecuencia directa de la pérdida contable generada por los deterioros.
- **Criterio de exclusión de ajustes *post-tax*:** Estos indicadores no se normalizan mecánicamente en modo `Ex-Impairment` debido a la complejidad fiscal de la deducibilidad entre goodwill e intangibles al ajustar utilidades y a que recomponer la base de balance (activos, patrimonio y capital invertido) exigiría revertir deterioros históricos acumulados, generando cifras hipotéticas sin trazabilidad directa con el 10-K.
- **Criterio de `NOPAT` contable directo en `ROIC`:** Se calcula directamente (`EBIT - Income Tax Expense`) para preservar trazabilidad con el 10-K, evitando distorsiones de tasa efectiva (beneficio fiscal diferido de 2024 y `EBIT` negativo de 2025) y de tasa estatutaria (supuesto externo que crearía un ahorro fiscal ficticio sobre deterioros no deducibles de goodwill). Pese a incluir efectos fiscales no operativos (como el escudo fiscal de intereses), asegura mayor consistencia contable histórica.

#### Erosión del Balance por Deterioros No Monetarios

- **Contracción de activos totales y patrimonio neto:** El salto de los cargos por deterioro en 2025 (**$9,306M**, `+153.64%` YoY frente a **$3,669M** en 2024, tras **$662M** en 2023) redujo **Total Assets** en **-7.36%** (de **$88,287M** a **$81,786M**) y contrajo **Total Equity** en **-15.29%** (de **$49,319M** a **$41,777M**). Esta contracción patrimonial (**-$7,542M**) se explicó por menores utilidades retenidas (`-$6,800M`), dividendos (`Additional paid-in capital` `-$848M`) y recompras (`Treasury stock` `-$418M`), amplificando la caída porcentual de `ROE` y `ROIC`.

---

### 2.4 Solvencia y Estructura de Capital

![Debt & Solvency — GAAP](images/04a_debt_solvency_gaap.png)

![Debt & Solvency — Ex-Impairment](images/04b_debt_solvency_ex_impairment.png)

#### Estructura de Deuda y Apalancamiento Contable

*Indicadores analizados (2 ratios): `Debt-to-Equity` y `Debt-to-Assets`.*

- **Apalancamiento contable por contracción del balance vs. desapalancamiento neto:** **Debt-to-Equity** aumentó a **0.51x** (`+0.11x` YoY) y **Debt-to-Assets** a **25.94%** (`+3.44 pp` YoY). En ambos casos, el principal responsable fue la erosión del denominador provocada por los deterioros: la baja de `Total Equity` (`-15.29%`) explicó el **73.9%** del incremento en `Debt-to-Equity`, y la caída de `Total Assets` (`-7.36%`) explicó el **55.5%** del alza en `Debt-to-Assets`. Por el lado de la deuda, `Total Debt` creció **+6.79%** (`+$1,350M` hasta **$21,219M**), concentrada en un **92.89%** en deuda de corto plazo, mientras que **Net Debt** se redujo **-5.35%** (`-$991M` hasta **$17,544M**) gracias a la expansión de caja.

#### Múltiplos Crediticios (GAAP vs. Ex-Impairment) y Solvencia en Caja

*Indicadores analizados (5 ratios): `Net Debt-to-EBITDA`, `Interest Coverage`, `Net Debt-to-OCF`, `Net Debt-to-FCF` y `OCF Interest Coverage`.*

- **Lectura `GAAP` vs. `Ex-Impairment` y criterio `N/M`:** Al alternar el selector hacia `Ex-Impairment` sin modificar las cifras oficiales GAAP, el perfil crediticio subyacente se estabiliza:
  - **Net Debt-to-EBITDA (2025):** pasa de **-4.74x (`N/M`)** (`GAAP`) a **3.13x** (`Ex-Impairment`, `+0.19x` vs. **2.94x** en 2024).
  - **Interest Coverage (2025):** pasa de **-4.93x** (`GAAP`) a **4.90x** (`Ex-Impairment`, `-0.97x` vs. **5.87x** en 2024).

  Un perfil crediticio más saludable implica un menor `Net Debt-to-EBITDA` siempre que **`EBITDA > 0`** y una mayor cobertura de intereses; cuando el `EBITDA` GAAP se vuelve negativo (**-$3,701M** en 2025), el múltiplo resultante (**-4.74x**) pierde significado económico y se clasifica como **`N/M` (*Not Meaningful*)**.

- **Validación de solvencia mediante flujos de efectivo reales:** Con un gasto financiero contenido (`Interest Expense` de **$947M**, `+3.84%`, mientras los intereses efectivamente pagados en caja bajaron a **$903M** según el 10-K 2025), todos los indicadores de solvencia medidos en efectivo real mostraron una mejora tangible en 2025:
  - **Net Debt-to-OCF:** bajó de **4.43x** a **3.93x** (`-0.50x`).
  - **Net Debt-to-FCF:** bajó de **5.87x** a **4.79x** (`-1.07x`).
  - **OCF Interest Coverage:** subió de **4.59x** a **4.71x** (`+0.12x`).

---

## 3. Conclusiones Clave

Al cierre del ejercicio 2025, los estados contables GAAP de Kraft Heinz exhiben una pérdida neta de **-$5,848M** (`Net Profit Margin` de **-23.45%**) y múltiplos crediticios contables negativos. Sin embargo, el análisis integrado de los tres estados financieros confirma que **ese quiebre no responde a un colapso operativo del negocio**, sino a cargos por deterioro no monetario (*impairments*) de `Goodwill` e intangibles por **$9,306M** (`+153.64%` frente a 2024).

Al aislar ese ajuste contable y contrastarlo contra el flujo de efectivo, el diagnóstico muestra un negocio con **fundamentos de caja sólidos, pero bajo presión comercial y de calendario financiero**:

- **Resiliencia operativa y de caja:** El margen bruto se sostuvo en **33.31%** (`-1.38 pp` YoY), el **Operating Cash Flow (OCF)** creció a **$4,462M** (`+6.64%` YoY) y el **Free Cash Flow (FCF)** alcanzó **$3,661M** (`+15.85%` YoY).
- **Desapalancamiento neto y solvencia crediticia:** La deuda neta disminuyó **-5.35%** hasta **$17,544M**, mejorando los múltiplos de solvencia sobre efectivo (**Net Debt-to-OCF** bajó de **4.43x** a **3.93x**, `-0.50x`, y **Net Debt-to-FCF** de **5.87x** a **4.79x**, `-1.07x`). En base `Ex-Impairment`, el perfil crediticio subyacente se mantiene estable aunque con leve presión interanual (**Net Debt-to-EBITDA** pasó de **2.94x** a **3.13x**, `+0.19x`, e **Interest Coverage** de **5.87x** a **4.90x**, `-0.97x`).
- **Alertas prioritarias:** La contracción de ventas (`Net Sales` **-3.50%** YoY, en descenso consecutivo desde 2023), la menor productividad sobre activos físicos (`Fixed Asset Turnover` **-0.17x** / **-4.80%**) y el salto de **+191.74%** en los vencimientos de deuda de corto plazo (`$1,908M`) exigen disciplina comercial y una gestión financiera precisa.

---

## 4. Recomendaciones Estratégicas

1. **Gestión del perfil de vencimientos de corto plazo:** Administrar el salto de deuda corriente a **$1,908M** aprovechando la holgura del colchón de tesorería inmediata (**$3,675M**) y la generación recurrente de `FCF` (**$3,661M**) para refinanciar o cancelar vencimientos sin comprometer la liquidez operativa.
2. **Recuperación comercial y productividad de activos físicos:** Revertir la contracción de `Net Sales` (`-3.50%` en 2025, segundo año consecutivo a la baja) y recuperar la rotación de activos fijos (`Fixed Asset Turnover` en **3.45x**) preservando la disciplina de costos que sostuvo el `Gross Margin` en **33.31%**.
3. **Asignación de capital y preservación del patrimonio:** Balancear la retribución al accionista (`$1,898M` en dividendos y `$436M` en recompras en 2025) con la reinversión industrial (`CapEx` de **$801M** frente a `D&A` de **$968M**), monitoreando el peso remanente de `Goodwill` e intangibles (**73.01%** del activo total) frente al riesgo de nuevos deterioros sobre el patrimonio.

---

## 5. Respaldo Contable Auditado (Power BI)

Como soporte integral del diagnóstico ejecutivo, las dos últimas pestañas del reporte interactivo conservan intactos los estados contables consolidados y la matriz completa de los 27 ratios históricos GAAP (sin afectación por el selector `Ex-Impairment`).

### Core Financials

Respaldo contable auditado 2023–2025 en millones de dólares (`Income Statement`, `Balance Sheet`, `Cash Flow` y métricas derivadas/promedios).

![Core Financials](images/05_core_financials.png)

### Financial Ratios

Matriz completa de los 27 ratios financieros históricos GAAP agrupados en las cuatro categorías del diagnóstico.

![Financial Ratios](images/06_financial_ratios.png)

---

## 6. Metodología y Fuentes de Datos

- **Fuentes auditadas (SEC Form 10-K):** Extracción directa de los reportes anuales consolidados **SEC Form 10-K** ([2024](data/KHC_SEC_10K_2024.xls?raw=true) y [2025](data/KHC_SEC_10K_2025.xls?raw=true)) de The Kraft Heinz Company, preservando la integridad contable bajo US GAAP como línea base.
- **Preparación y modelado de datos (ETL en Power Query):** Estandarización, limpieza y homologación de cuentas entre ejercicios fiscales mediante **Power Query**, consolidando los tres estados financieros en un modelo analítico estructurado que garantiza cuadratura exacta sin manipulación manual de los archivos fuente.
- **Cálculo financiero y vista dinámica (DAX y capa Ex-Impairment):** Implementación de los 27 indicadores financieros y variaciones interanuales mediante **DAX**, aplicando promedios interanuales de balance en ratios de flujo sobre stock y aislando una capa interactiva (`GAAP` vs. `Ex-Impairment`) para evaluar la rentabilidad operativa y la solvencia *pre-tax* sin alterar las cifras oficiales.
- **Diseño del tablero ejecutivo (Power BI):** Diseño del dashboard interactivo en **Power BI** orientado a la toma de decisiones directivas, combinando síntesis de KPIs (variación interanual `2024 → 2025`), lectura histórica `2023–2025` y acceso directo a los estados financieros auditados de respaldo.

---

### Disclaimer

Este diagnóstico tiene fines estrictamente informativos y de demostración para portafolio. No constituye asesoría financiera ni recomendación de inversión sobre The Kraft Heinz Company (KHC). Todas las métricas y conclusiones se basan exclusivamente en información histórica pública proveniente de los informes oficiales SEC Form 10-K (2023–2025). El autor no asume responsabilidad alguna por el uso de este material ni por las decisiones tomadas a partir de su contenido.
