# P02 — Technical Review (December 2026)

**Status:** Historical source verified; live reproducibility and publication review pending. This is later portfolio documentation, not original coursework.

## Verified evidence
The supplied 31-page Module 8 report contains the original conceptual diagram (p. 18), source ERD (p. 19), execution evidence (pp. 20–25), and SQL listing (pp. 26–31). The historical reported row counts are 2 stores, 2 staff, 599 customers, 1,000 films, 846 observed rental hours, and 16,048 fact rows. No new database execution was performed.

## Open technical findings
- The intended grain is one rental per row. `RentalID` has no uniqueness constraint; a one-to-many payment join can duplicate rentals or collapse identical payment amounts under `DISTINCT`. Validate distinct rental count, payment aggregation and reconciliation before revising logic.
- `DateDIM` does not enforce uniqueness of year/month/day/hour. The scalar lookup assumes one match per hour. The dimension represents observed rental hours, not a complete calendar.
- `FilmDIM` assumes no more than one category per film. Verify source cardinality.
- The listing uses destructive schema recreation, a legacy `default_with_oids` setting, inconsistent quoting of mixed-case schema names, a hard-coded `postgres` owner, and uncommented sample-query headings. Do not execute as supplied.
- No SCD Type 2 logic appears in the final SQL. The original report's claims about duplicate elimination and data integrity require stronger validation; sample rows alone are not proof.
- Business questions are documented; analytical query results and performance benchmarks were not recovered.

## Next validation steps
Recover original SQL and exact source schema/data version; use an isolated disposable PostgreSQL database; record version, execution logs, row counts, distinct rental coverage, unmatched rentals, duplicate date keys, foreign-key integrity and source-to-target payment totals (distinguish payments associated with rentals from unrelated payments). Date and label all new corrections and tests as later portfolio enhancements.

## Publication review
Confirm institutional permission and third-party rights (including jOOQ/Sakila file-specific licensing and screenshots/diagrams). No source dataset is bundled. Confirm course term (`24FD` cover vs `24WB` elsewhere) and exact date if needed. Screenshots are derivative crops/masks, not new execution outputs. Review them before changing repository visibility. Keep the original annotated PDF and annotation-free derivative in the private archive. No instructor comments or grading claims are included in the repository draft.
