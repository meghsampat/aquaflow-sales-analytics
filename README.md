# AquaFlow Bath Solutions — Sales Analytics

End-to-end data analysis of one year of sales for a bathroom-products company:
audit, cleaning, modelling, exploratory analysis, hypothesis testing, customer
segmentation and forecasting — ending in a clean star schema ready for Power BI.

**Stack:** Python · pandas · matplotlib · seaborn · SciPy · scikit-learn
**Data:** 505 order lines, 25 products, 50 customers, 10 regions, CY2025

---

## The question

AquaFlow sells taps, toilets, showers and basins across ten Indian cities through
distributors, retailers, builders and contractors. The brief was open: *here is a
year of sales, tell us what's going on.* Framing it into answerable questions was
part of the work.

- Where does revenue actually come from, and how concentrated is it?
- Is discounting earning its cost in margin?
- Do customer types behave differently, or does it only look that way?
- Which customers matter most, and which are slipping away?

---

## Key findings

| Finding | Evidence |
|---|---|
| Revenue is highly concentrated | WCs alone are **45%** of revenue; **10 of 24** products make 80% |
| Pricing is not the growth lever | Margin flat at **39–44%** across every category, zone and brand |
| Discounts follow big orders, they don't create them | Discount↔units **r = +0.74**, but margin falls **47.2% → 39.2%** |
| Customer type drives order size, not product mix | Kruskal-Wallis **p ≈ 10⁻⁴⁰**; chi-square **p = 0.85** |
| 11 of 50 customers carry the business | Champions segment = **40.5%** of revenue |
| East zone is under-covered, not low-demand | Lowest revenue but **highest** AOV (₹73,481 vs North's ₹35,260) |

![Monthly revenue](figures/monthly_revenue_cy2025.png)

---

## The interesting problem: blanked discounts

Twelve rows had a missing `Discount`. The obvious fix is to fill with zero — and it
would have been wrong.

The arithmetic gave it away. One order was 11 units at ₹10,290, so the total should
have been ₹1,13,190. The recorded total was ₹96,211, about 15% lower. A discount had
been applied; only the field recording it was empty.

```python
recovered = (1 - sales['Total Sales'] / (sales['Quantity Sold'] * sales['Unit Selling Price']))
sales['Discount'] = sales['Discount'].fillna(recovered.clip(lower=0))
```

Ten of the twelve had real discounts; two were genuinely zero. Filling all twelve
with zero would have overstated revenue and inverted the discount analysis.

**A blank cell doesn't always mean "nothing happened" — sometimes it means "nothing
was recorded."** Check whether the rest of the row already answers the question.

---

## Data quality issues found and fixed

The source file carried six distinct problems:

| Issue | Rows | Fix | Impact if ignored |
|---|---|---|---|
| Exact duplicate orders | 5 | Drop duplicates | Revenue overstated ~₹2.3 L |
| Mixed date formats (`DD-MM-YYYY` vs `YYYY-MM-DD`) | 15 | Parse both, coalesce | 15 orders vanish from time series |
| Blank discounts | 12 | Recover from arithmetic | Revenue and margin both wrong |
| Inconsistent casing (`RETAILER` / `Retailer`) | 9 | Trim + title-case | 8 customer types instead of 4 |
| Trailing whitespace in product names | 3 | Strip | Same product splits across groupings |
| Product never sold | 1 | Flag, don't drop | Unexplained blank in product reports |

Cleaning ends with assertions, so the notebook fails loudly rather than silently:

```python
assert sales['Order ID'].is_unique
assert sales['Order Date'].notna().all()
assert sales['Discount'].between(0, 1).all()
assert np.allclose(sales['Total Sales'] - sales['Cost Price'], sales['Profit'])
```

---

## What's in the notebook

18 sections, 24 code cells.

| § | Stage | Contents |
|---|---|---|
| 1–2 | Setup & audit | Reusable profiler, referential-integrity checks, dirt detection |
| 3 | Cleaning | Dual-format dates, dedupe, discount recovery, assertion gate |
| 4 | Modelling | Star-schema merge + 9 engineered features |
| 5–7 | KPIs, trend, seasonality | MoM with 3-month moving average, category × month heatmap |
| 8–10 | Category, geography, distribution | Revenue vs margin, region by zone, skew analysis |
| 11–12 | Pareto & discounting | ABC classification, discount elasticity and margin erosion |
| 13 | Hypothesis testing | Shapiro → Levene → Kruskal-Wallis; chi-square independence |
| 14 | Segmentation | RFM quartile scoring → Champions / Loyal / Potential / At-risk |
| 15–16 | Correlation & forecast | Train/test backtest, 3-month linear trend |
| 17–18 | Insights & export | Auto-generated findings, 7-sheet clean workbook |

![Product Pareto](figures/product_pareto_revenue_contribution.png)

---

## On the forecast

The forecast has a **42.7% MAPE**. It is kept in the project with that number stated
plainly rather than tuned away.

With twelve months of data there is no way to separate a seasonal pattern from random
variation — October being up 91% could be festive demand or two large orders landing in
the same week. A model that fitted well here would be overfitted, not accurate.
Two or three years would make SARIMA viable.

---

## Known limitations

- **One year of data** — no year-on-year comparison, no reliable seasonality
- **Synthetic data** — the method transfers, but findings would need validating on real sales
- **500 rows, 50 customers** — too small for meaningful ML; none was added for its own sake
- **The discount result is correlational** — describing the relationship is not establishing cause; settling it needs a pricing experiment
- **RFM bands are hand-cut** — K-means with a silhouette-chosen *k* would be the upgrade
- **Linear notebook, not a pipeline** — not production-ready

---

## Running it

**Colab** — open `AquaFlow_Analysis.ipynb` in
[Google Colab](https://colab.research.google.com/), run all, and pick
`data/AquaFlow_Dummy_Data.xlsx` when the upload prompt appears.

**Locally**

```bash
git clone https://github.com/<your-username>/aquaflow-sales-analytics.git
cd aquaflow-sales-analytics
pip install -r requirements.txt
jupyter notebook AquaFlow_Analysis.ipynb
```

Running the notebook writes `AquaFlow_Clean.xlsx` — the cleaned star schema
(fact table, four dimensions, two aggregates) ready to load into Power BI.

---

## Repository

```
├── AquaFlow_Analysis.ipynb          # the analysis, 18 sections
├── data/
│   └── AquaFlow_Dummy_Data.xlsx     # source data, 5 sheets
├── reports/
│   └── AquaFlow_Project_Guide.pdf   # full write-up in plain language
├── figures/                         # exported charts
├── requirements.txt
└── README.md
```

`reports/AquaFlow_Project_Guide.pdf` is a 16-page walkthrough of the whole project
in non-technical language, with a glossary of every method used.
