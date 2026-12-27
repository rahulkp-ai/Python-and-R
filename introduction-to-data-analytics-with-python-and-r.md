# Data Analytics

- **Topic:** Data Analytics

- **Instructor: RAHUL KP**

## What Is Data Analytics?

**Data analytics** is the process of collecting, cleaning, transforming, and examining raw data to answer questions, spot patterns, forecast outcomes, and guide decisions. In practice, it spans four levels:

- **Descriptive:** What happened? (KPIs, sales reports, dashboards)
- **Diagnostic:** Why did it happen? (funnel drop-offs, cohort comparisons, root-cause analysis)
- **Predictive:** What is likely to happen next? (churn, demand forecasting, risk scoring)
- **Prescriptive:** What should we do about it? (pricing rules, inventory allocation, experiment rollouts)

---

## Why Data Analytics Needs Python and R

Spreadsheets and drag-and-drop BI tools hit limits fast once datasets get messy, large, or repeatable. Python and R complement each other rather than competing head-to-head:

| Dimension                 | Python                                                              | R                                                                |
| :------------------------ | :------------------------------------------------------------------ | :--------------------------------------------------------------- |
| **Core strength**         | General-purpose programming, automation, pipelines, ML/AI           | Statistical modeling, econometrics, publication-grade graphics   |
| **Ecosystem highlights**  | `pandas`, `NumPy`, `scikit-learn`, APIs, SQL/cloud connectors       | `tidyverse` (`dplyr`, `tidyr`), `ggplot2`, R Markdown/Quarto     |
| **Where teams prefer it** | Productionizing models, backend integrations, large-scale workflows | Academia, biostatistics, clinical trials, survey/social research |

Having both in your `Python-and-R` repo shows you can pick the right tool for the question instead of forcing every task into one stack.

---

## Job Positions in Data Analytics

Roles sit along a spectrum from reporting to modeling and infrastructure:

- **Data Analyst / Junior Analyst:** Cleans data, writes SQL, builds recurring reports, and answers business questions.
- **Business Intelligence (BI) Analyst:** Owns executive dashboards, semantic metrics, and KPI tracking (heavy SQL + Power BI/Tableau).
- **Product / Marketing / Financial Analyst:** Applies analytics to a specific domain—user funnels, campaigns, or forecasting.
- **Analytics Engineer:** Bridges raw warehouse tables and BI tools by modeling, testing, and documenting transformations (SQL, dbt, Git).
- **Data Scientist:** Runs hypothesis tests and A/B experiments, and builds statistical or machine learning models.
- **Data Engineer:** Designs ingestion pipelines, warehouses, and reliability checks so analysts have clean data to query.
- **ML / AI Engineer:** Takes trained models and ships them as reliable production services.

---

## Actual End-to-End Workflow

Real analytics rarely starts with `model.fit()`. A typical loop looks like this:

1. **Frame the question & metric:** Agree with stakeholders on what success means, grain (row level), and edge cases before pulling data.
2. **Extract & ingest:** Pull from databases, warehouses, APIs, CSVs, or logs (usually SQL first; Python for APIs/automation).
3. **Clean & validate:** Handle nulls, duplicates, time zones, schema drift, and join explosions; verify row counts against source totals.
4. **Transform & feature:** Reshape tables, compute ratios/windows, and build clean analysis-ready datasets (`pandas` or `dplyr`).
5. **Exploratory Data Analysis (EDA):** Check distributions, outliers, missingness, and segments before assuming relationships.
6. **Analyze, test, or model:** Run cohort cuts, statistical tests, or baselines (often R for specialized stats; Python for ML pipelines).
7. **Communicate & ship:** Deliver a dashboard, notebook, or memo with caveats, next actions, and versioned code in Git.
   A Simple Example: Python vs. R Side-by-Side

## A Simple Example: Python vs. R Side-by-Side

Suppose a store wants to know the **average daily sales** from a week of transactions (with one missing value `None` / `NA`). Both languages solve it in just a few lines:

### Python (`pandas`)

```python
import pandas as pd

sales = pd.DataFrame({
    "day": ["Mon", "Tue", "Wed", "Thu", "Fri"],
    "revenue": [120, 150, None, 180, 200]
})

avg_revenue = sales["revenue"].mean()  # ignores None automatically
print(f"Average daily revenue: ${avg_revenue:.2f}")
```

### R (`dplyr`)

```r
library(dplyr)

sales <- data.frame(
  day = c("Mon", "Tue", "Wed", "Thu", "Fri"),
  revenue = c(120, 150, NA, 180, 200)
)

avg_revenue <- sales |>
  summarise(avg = mean(revenue, na.rm = TRUE))

print(sprintf("Average daily revenue: $%.2f", avg_revenue$avg))
```

Both output: **`Average daily revenue: $162.50`**—demonstrating how Python and R follow the exact same analytical logic with slightly different syntax.
