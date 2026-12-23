# World GDP Analytics (1960–2020): Scale, Citizen Welfare & Macroeconomic Stability


## Project Overview
When evaluating national economies, relying on a single metric like Nominal Total GDP creates major analytical blind spots: it conflates population size with productivity, distorts domestic living standards via currency swings, and ignores the risk of boom-and-bust volatility.

This project builds a reproducible Python data pipeline that merges historical World Bank CSV panels (1960–2020) with direct API pulls (`wbgapi`) to answer four core economic questions:
1. Global Distribution: How has the global median income shifted since 1980?
2. Scale vs. Welfare: How much of a nation's macroeconomic growth actually reaches the average citizen after accounting for demographic change?
3. Purchasing Power Parity (PPP): How much do USD exchange rates underestimate real domestic living standards in emerging markets like Indonesia, India, and China?
4. Speed vs. Stability: Which economies achieve rapid growth without suffering severe boom-and-bust crashes?


## Key Insights & Visual Highlights

 1. Growth Velocity vs. Stability (2000–2020)

![Growth vs Stability](images/growth_vs_stability.png)

* **The Fast & Steady Sweet Spot:** Evaluating 180 economies with complete 21-year records against global medians (**3.17% growth**, **3.45 pp std. dev.**) places **China** (`8.7%`, `σ = 2.5`) and **Indonesia** (`4.9%`, `σ = 1.7`) firmly in the high-growth, low-volatility quadrant. Driven by resilient domestic consumption, Indonesia experienced less annual growth variance than G7 benchmarks including the **US** (`σ = 1.9`), **Japan** (`σ = 2.2`), and **Germany** (`σ = 2.5`).
* **Commodity & Debt Fragility:** Resource- and tourism-heavy economies (**Azerbaijan**, **Maldives**) exhibited high growth paired with extreme volatility (`σ > 10 pp`), whereas **India** (`5.8%`, `σ = 3.5`) sat right on the global median volatility fault line.

 2. Demographic Dilution: The Welfare Capture Ratio (`2000 = 100`)
By indexing both Total GDP and GDP per Capita to `100` in the year 2000, we define the **Welfare Capture Ratio** (`Per Capita Index / Total GDP Index`):

| Economy | 2020 Total GDP Index | 2020 GDP per Capita Index | Welfare Capture Ratio | Demographic Driver |
| :--- | :---: | :---: | :---: | :--- |
| **China** | 1,215.4 | 1,087.7 | **0.89** | Slow population growth preserved ~90% of macro gains per citizen |
| **India** | 567.9 | 434.8 | **0.77** | Rapid population expansion diluted per-capita capture |
| **Germany** | 197.9 | 195.5 | **0.99** | Near-flat population translated macro growth 1:1 to citizens |
| **United States** | 204.4 | 175.0 | **0.86** | Steady population growth moderated per-capita velocity |
| **Japan** | 101.8 | 102.6 | **1.01** | Shrinking population raised per-capita index faster than total GDP |

### 3. The Exchange-Rate Illusion (Nominal vs. PPP)
* **Emerging Market Multipliers:** In 2020, adjusting for local price levels via Purchasing Power Parity (PPP) triples **Indonesia’s** effective per-capita income (**~3.1x** nominal USD) and boosts **India’s** by **~3.4x**, reflecting lower domestic service and housing costs (the *Balassa-Samuelson effect*).
* **Currency Artifacts:** While Japan's nominal USD GDP appeared to drop nearly 30% between 2012 and 2015 due to Yen depreciation, its PPP GDP per capita steadily *increased* from \$38.0k to \$41.7k.

---

## Data Engineering & Methodology
* **Dynamic Multi-Table Ingestion:** Automated removal of trailing malformed CSV columns, wide-to-long reshaping (`.melt()`), and outer relational merging via `functools.reduce`, enforced with `assert` sanity checks to prevent column-duplication bugs.
* **ISO-3166 Entity Filtering:** Separated sovereign countries (`n = 211` with valid data) from 51 World Bank regional/income aggregates using `pycountry`, with custom overrides to preserve non-standard World Bank territory codes (`XKX` for Kosovo, `CHI` for Channel Islands).
* **Time-Series Integrity:** Preserved `NaN` values without artificial zero/mean imputation, and enforced complete 21-year balanced panels (`n = 180`) when computing cross-country volatility rankings.

---

