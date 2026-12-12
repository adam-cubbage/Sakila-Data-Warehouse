# Sakila Data Warehouse Architecture

> Draft portfolio README v0.2 — prepared from the January 2025 academic report. Not yet approved for publication. Original source files, reproducibility and rights review pending.

## Overview
Graduate-level academic project for MIS541: Data Warehousing in Enterprise Environments at Colorado State University Global. The project transforms a relational film-rental transaction database into a dimensional warehouse designed to support business intelligence and revenue analysis.

## Academic report and evidence

- [Complete academic report (Markdown)](docs/Academic_Report.md)
- [Technical review and validation plan](docs/technical_review.md)
- [Original SQL listing (historical, not executable)](sql/original_appendix_d.sql.txt)
- [Execution evidence](results/execution_evidence/)

![Original conceptual star schema](diagrams/figure_01_conceptual_star_schema.png)

[Source OLTP ERD](diagrams/figure_02_source_oltp_erd.png)

## Objectives
- Model the source operational database and design a dimensional star schema.
- Implement the warehouse in PostgreSQL and populate it using SQL-based data integration.
- Support analysis of rental activity, film categories, stores, customers and staff, with hourly time attributes.

## Technologies
PostgreSQL, SQL, pgAdmin, DbSchema, Lucidchart, Sakila sample database.

## Architecture
The source operational tables in `public` supply five dimension tables and a central fact table in `Sakila_Star_Schema`. The intended fact grain is one rental transaction; `RentalFactID` is the surrogate primary key. `DateDIM` captures year, month, day and hour of the rental.

| Table | Purpose | Historical rows |
|---|---|---:|
| `StoreDIM` | Store and location attributes | 2 |
| `StaffDIM` | Staff identifiers and names | 2 |
| `CustomerDIM` | Customer attributes | 599 |
| `FilmDIM` | Film, language and category attributes | 1,000 |
| `DateDIM` | Observed rental-hour combinations | 846 |
| `RentalFACT` | Rental identifiers, dimension keys and payment amount | 16,048 |

The original submission documents the schema creation, dimension loading, fact loading and sample-query execution through SQL and pgAdmin screenshots. These are historical documented row counts, not newly reproduced results. Unique rental coverage and revenue reconciliation remain pending.

## Business questions supported by the design
- Which films generate the most revenue across categories and locations?
- How does rental activity vary over time?
- Which customers contribute the most revenue?
- Which film categories are rented most frequently?
- How do staff contributions to rental activity differ?

The academic report defines these questions; completed query outputs answering them have not yet been recovered.

## Implementation approach
SQL statements populate the dimensions from the operational source tables and then join rental, inventory and payment records to populate the fact table. The date dimension derives hourly attributes from rental timestamps. The original design uses source identifiers for most dimensions and foreign-key constraints linking the fact table to all five dimensions.

## Reproducibility and limitations
A tested installation sequence will be added after the original SQL and source dataset version are recovered. The original appendix contains destructive schema recreation statements and legacy PostgreSQL settings; it should not be executed in a production database. Payment join cardinality, uniqueness of the intended rental grain, date-key uniqueness and revenue totals require validation. Slowly changing dimension Type 2 logic is not implemented in the supplied final SQL. No performance benchmarks or production deployment are claimed.

## Data provenance
The original academic report cites the [jOOQ PostgreSQL Sakila schema](https://github.com/jOOQ/sakila/blob/main/postgres-sakila-db/postgres-sakila-schema.sql), retrieved January 10, 2025. The exact source version and applicable file-specific licensing notices will be verified before redistribution.

## Skills demonstrated
SQL, relational and dimensional modeling, PostgreSQL, data integration, data warehousing, business requirements analysis and technical documentation.

## Academic context and disclaimer
This repository presents academic portfolio work developed for educational purposes. It is not an official university publication, commercial engagement or production deployment. Any later compatibility corrections, validation queries or new analyses will be identified separately from the original coursework.

Original report: *Data Warehousing in Enterprise Environments*, Module 8 Portfolio Project, cover dated January 31, 2025. Course term and exact completion date pending confirmation.
