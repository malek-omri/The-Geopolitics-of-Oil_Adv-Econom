# The Geopolitics of Oil: Impact of the 2026 Gulf Crisis on Consumer Prices

Advanced Econometrics project, Tunis Business School (University of Tunis), 2026.
Supervisor: Prof. Dr. Naceuf Khraief.

## What this project does
In late February 2026 a war in the Gulf disrupted oil shipping and pushed Brent
crude sharply higher. This project asks whether consumer prices in seven economies
behaved differently after the crisis began, and whether oil importers and exporters
reacted differently.

We use monthly data and compare three standard panel-data methods in R:
Pooled OLS, Fixed Effects and Random Effects. Two tests (Breusch-Pagan and
Hausman) choose between them, and robust standard errors are used for inference.

## Main findings
- Fixed Effects is the preferred model.
- After March 2026, price levels are about 4.6% above each country's average,
  after controlling for exchange rates, interest rates and market volatility (VIX).
- Market volatility is also linked to higher prices. Interest rates and exchange
  rates show no reliable link.
- The post-crisis gap appears for oil exporters but not importers.
- Caution: prices were already trending up, so the 4.6% should be read as an
  association, not the proven effect of the crisis.

## Repository contents
| File | Description |
|---|---|
| `panel_analysis_final (4) (1).R` | Main R script: data cleaning, charts, the three models, tests, robust standard errors, importer/exporter split |
| `ADV Econometrics Project - Panel dataset.csv` | Monthly panel data for seven economies |
| `Econometrics Interpretations (1) (1).pdf` | Write-up of the results and their interpretation, with the full R output in the appendix |
| `.gitignore` | Files excluded from version control |

## Data
One row per country and month. Columns used by the script: `country`, `date`
(YYYY-MM), `cpi`, `ipi`, `brent`, `neer`, `policy_rate`, `vix`, `oil_balance`
(importer/exporter), `group`. Numbers are stored with decimal commas; the script
converts them. Source and download date of each series: add here.

