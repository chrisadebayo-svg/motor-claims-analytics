# Motor Insurance Analytics Pipeline

> 🚧 In progress: week 1 of 8

An end-to-end analytics engineering project on UK motor insurance data. Synthetic policy and claims data is landed in AWS S3, modelled in dbt as a Kimball star schema, tested, orchestrated with Airflow, checked in CI, and built on both DuckDB and Snowflake.

## Aim

Answer four questions a motor insurer asks every month:

1. What is our loss ratio by product and region?
2. How often do policyholders claim (frequency)?
3. How much does a claim cost (severity)?
4. Which claims have been open too long?

## Stack

Python · AWS S3 · dbt · DuckDB · Snowflake · GitHub Actions · Airflow · Streamlit

## Data model

| Model | Grain |
| --- | --- |
| `dim_customer` | one row per customer per version (SCD Type 2) |
| `dim_policy` | one row per policy term |
| `dim_vehicle` | one row per vehicle |
| `dim_date` | one row per calendar day |
| `fct_claims` | one row per claim |
| `fct_policy_month` | one row per policy per month in force |

Full design notes: [`docs/design.md`](docs/design.md) *(coming in week 1)*

## Roadmap

- [ ] Week 1: Design and setup
- [ ] Week 2: Data generator and S3 landing
- [ ] Week 3: Staging models and tests
- [ ] Week 4: Dimensions and SCD Type 2
- [ ] Week 5: Facts and insurance metrics
- [ ] Week 6: Documentation and CI/CD
- [ ] Week 7: Airflow orchestration
- [ ] Week 8: Snowflake port and dashboard

## How to run

Coming soon.
