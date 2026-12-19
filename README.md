# E-commerce Analytics Report | Microsoft Fabric + Power BI

End-to-end analytics project built in **Microsoft Fabric**: data ingestion and cleaning with **Dataflow Gen2**, storage in a **Lakehouse**, a **semantic model** with relationships, a **Power BI report**, and a **scheduled refresh**.

## Architecture

```
Source files (CSV/Excel)
        │
        ▼
Dataflow Gen2 (ECO_dataflow)  ──►  Lakehouse (ECOmerce_LH, Delta tables)
  Power Query cleaning                      │
                                            ▼
                               Semantic model (ecommerce model)
                                            │
                                            ▼
                               Power BI report (Raport_Ecomerce)
                                            │
                                            ▼
                                  Scheduled refresh
```

**Workspace:** `e_commerce`

| Item | Type | Role |
|---|---|---|
| `ECO_dataflow` | Dataflow Gen2 | Ingest + clean 5 tables |
| `ECOmerce_LH` | Lakehouse | Delta tables storage |
| `ecommerce model` | Semantic model | Relationships + measures |
| `Raport_Ecomerce` | Power BI report | E-commerce dashboard |

## Step 1: Lakehouse (`ECOmerce_LH`)

1. Created the workspace `e_commerce`.
2. Created the Lakehouse `ECOmerce_LH`, used as the **destination** of the dataflow.
3. Data lands as managed **Delta tables**: `customers`, `orders`, `payments`, `support_tickets`, `web_activities`.

## Step 2: Dataflow Gen2 (`ECO_dataflow`)

Five queries: `customers`, `orders`, `payments`, `support_tickets`, `web_activities`.

Applied steps (Power Query): Source → Navigation → Change type → Replace values, with **Lakehouse** as the data destination.

Cleaning examples:
- `device_type`: standardised values with `Table.ReplaceValue` (e.g. `iOS` → `IOS`)
- `page_viewed`: inconsistent casing (`/Home`, `/home`, `/PRODUCTS/BAGS`, `/products/bags`) to normalise
- `issue_type`: duplicates in meaning (`login issue` / `login problem`, `refund` / `refund request`) and `NA` values to handle

```m
Table.ReplaceValue(#"Replaced value", "iOS", "IOS", Replacer.ReplaceValue, {"device_type"})
```

> Note: a failed run ("Latest run failed") is visible in the screenshot; check the refresh history and fix before publishing.

## Step 3: Semantic model (`ecommerce model`)

Tables: `customers`, `orders`, `payments`, `support_tickets`, `web_activities`.

Relationships (one-to-many, from `customer_id`):
- `customers (1)` → `orders (*)`
- `customers (1)` → `payments (*)`
- `customers (1)` → `support_tickets (*)` / `web_activities (*)`

## Step 4: Power BI report (`Raport_Ecomerce`)

- **KPI cards:** number of customers (15), total order amount (2.19K), number of tickets (15)
- **Bar chart:** sum of amount by location (Surat, Pune, Chennai, San Francisco, Mumbai, Indore, Jaipur, New York, Hyderabad, Lucknow, Bangalore, Delhi)
- **Treemap:** count of status and resolution status by `issue_type` (delivery delay, payment issue, cancelled item, login issue, ...)

Data quality findings:
- Delhi shows a **negative amount** (refund or data error to verify)
- `NA` in `issue_type` and near-duplicate categories reduce the quality of the support analysis

## Step 5: Scheduled refresh

Refresh chain: **Dataflow → Lakehouse → Semantic model → Report**.

1. Schedule the **dataflow** refresh first (Workspace → `ECO_dataflow` → Settings → Refresh → On).
2. Schedule the **semantic model** refresh after the dataflow finishes.
3. Set frequency and time zone, and enable failure notifications.

| Item | Frequency | Time | Time zone |
|---|---|---|---|
| ECO_dataflow | _to fill_ | _to fill_ | _to fill_ |
| ecommerce model | _to fill_ | _to fill_ | _to fill_ |

## Screenshots

Add your images in `/images`:

![Dataflow](images/dataflow.png)
![Semantic model](images/model.png)
![Dashboard](images/dashboard.png)

## Tools

Microsoft Fabric (Lakehouse, Dataflow Gen2, Semantic model), Power Query (M), Power BI Service.

## Author

**Akram Brahem**, Data Analyst (PL-300) | [LinkedIn](https://linkedin.com/in/akram-brahem-36b203258)
