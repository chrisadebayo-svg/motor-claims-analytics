# Design: Motor Insurance Analytics Pipeline

## Business questions

The pipeline answers four questions a UK motor insurer asks every month:

| # | Question | Typical asker | Answered by |
| --- | --- | --- | --- |
| 1 | What is our loss ratio by product and region? | Underwriting, finance | `fct_policy_month` + `fct_claims` |
| 2 | How often do policyholders claim (frequency)? | Pricing, actuarial | `fct_claims` ÷ exposure from `fct_policy_month` |
| 3 | How much does a claim cost (severity)? | Pricing, claims management | `fct_claims` |
| 4 | Which claims have been open too long? | Claims operations | `fct_claims` |

Frequency × severity = expected claims cost per policy-year. Pricing teams split it this way because each part has different drivers: frequency depends mostly on the driver, severity on the vehicle and claim type.

## Source data

Synthetic data is generated in Python (Faker + numpy, fixed seed for reproducibility) and landed in S3 as Parquet, partitioned as `raw/<source>/extract_date=YYYY-MM-DD/`.

| Source | One row per | Key | Changes over time? |
| --- | --- | --- | --- |
| `customers` | customer, as at extract date | `customer_id` | Yes: postcode can change (`updated_at`) |
| `vehicles` | vehicle | `vehicle_id` | No |
| `policies` | policy term | `policy_id` | No (renewals are new terms) |
| `claims` | claim | `claim_id` | Yes: status, reserve and closed date update |
| `claim_payments` | payment | `payment_id` | No (append-only) |

Volume: roughly 5,000 customers, 8,000 policies and 1,200 claims over 2 years.

## Data model

Layers: **staging** (one model per source: rename, cast, deduplicate) → **intermediate** (reusable logic) → **marts** (Kimball star schema).

### Grain

| Model | Type | One row per | Primary key |
| --- | --- | --- | --- |
| `dim_customer` | Dimension, SCD Type 2 | customer per version | `customer_sk` |
| `dim_policy` | Dimension, Type 1 | policy term | `policy_sk` |
| `dim_vehicle` | Dimension, Type 1 | vehicle | `vehicle_sk` |
| `dim_date` | Dimension, date spine | calendar day | `date_day` |
| `fct_claims` | Fact, accumulating snapshot | claim | `claim_id` |
| `fct_policy_month` | Fact, periodic snapshot | policy per calendar month in force | `policy_id` + `month_start` |

Every primary key has a `unique` and `not_null` test, so the declared grain is enforced, not just documented.

### Bus matrix

| Fact | dim_customer | dim_policy | dim_vehicle | dim_date |
| --- | --- | --- | --- | --- |
| `fct_claims` | ✓ version at incident date | ✓ | ✓ | ✓ incident, reported, closed (role-playing) |
| `fct_policy_month` | ✓ version at month end | ✓ | ✓ | ✓ month start |

Both facts share all four conformed dimensions, so claims and premium can be compared on the same product, region and month.

## Metrics

| Metric | Definition | Why |
| --- | --- | --- |
| Written premium | Premium charged for the whole policy term | Source value |
| Earned premium (month) | Written premium × (days in force in the month ÷ days in the term) | Premium is only "earned" as cover is provided; comparing claims to written premium overstates profitability early in a term |
| Exposure | Days in force ÷ 365 (policy-years) | Puts policies of different lengths on the same footing |
| Incurred | Paid to date + outstanding reserve | Paid alone understates the cost of open claims |
| Loss ratio | Incurred ÷ earned premium | Core profitability measure; below 100% means claims cost less than premium earned |
| Claim frequency | Claim count ÷ exposure | Claims per policy-year |
| Claim severity | Incurred ÷ claim count | Average cost per claim |
| Days open | Today (or closed date) − reported date | Drives the open-claims ageing view |

**Reconciliation rule:** for every policy, earned premium summed across all months must equal written premium. This is a singular dbt test.

## Key design decisions

1. **SCD Type 2 on customer, Type 1 on vehicle and policy.** Region comes from the customer's postcode, and customers move. Overwriting the postcode would rewrite history and shift past claims and premium into the wrong region. Vehicle and policy attributes don't change within a policy term, so history adds complexity for no benefit.
2. **Point-in-time join from claims to customer.** Each claim joins to the customer version valid on the incident date, so a claim stays with the region the customer lived in when it happened.
3. **`fct_claims` as an accumulating snapshot.** A claim moves through milestones (incident, reported, first payment, closed). One row per claim with a date per milestone makes lifecycle and ageing questions simple to answer.
4. **`fct_policy_month` as a periodic snapshot.** Earned premium and exposure are time-based, so the fact needs a time grain. Monthly matches how insurers report.
5. **Incremental `fct_claims` with a 60-day lookback.** Claims can be reported weeks after the incident and keep updating until closed. Reprocessing the last 60 days of updates on each run catches late arrivals without a full refresh.
6. **Surrogate keys on dimensions.** Required for SCD Type 2 (one customer, many rows), and they make joins independent of source system IDs.
7. **DuckDB for development, Snowflake for the final build.** DuckDB is free and fast locally and in CI; building on Snowflake proves the project isn't tied to one warehouse.
8. **Raw data partitioned by extract date in S3.** Each run overwrites a single partition, which makes reruns idempotent.

## Edge cases built into the data

| Edge case | Share of data | What it tests |
| --- | --- | --- |
| Customers who change postcode mid-policy | ~5% of customers | SCD Type 2 history and point-in-time joins |
| Claims reported 30+ days after the incident | ~10% of claims | Late-arriving data in the incremental model |

## Out of scope (known simplifications)

- Mid-term adjustments and cancellations with refunds (earned premium assumes the policy runs its full term)
- History of reserve changes (only the current reserve is held)
- IBNR (incurred but not reported) reserves
- Reopened claims

## Open questions

- Should region come from the customer's postcode or the vehicle's overnight postcode? (Currently customer.)
- Should open-claims ageing count from incident date or reported date? (Currently reported date.)