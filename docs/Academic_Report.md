# Data Warehousing in Enterprise Environments Milestone

## Module 8: Portfolio Project

**Adam S. Cubbage**  
Colorado State University-Global  
24FD-MIS541-1: Data Warehousing in Enterprise Environments  
Dr. Mario Missakian  
January 31, 2025

> **Portfolio edition note (December 2026):** This is a Markdown transcription of the original 31-page academic submission, not a rewritten essay. Pagination, running headers and the original page-numbered contents list are replaced by web navigation. Instructor annotations are excluded. Figures 3–14 are cropped or masked where appropriate; originals are retained privately. Original claims and SQL are preserved as historical evidence, not new verification. See [technical review](technical_review.md) for limitations and open tests. Publication permissions remain pending.

## Contents

- [1.0 Executive Summary](#10-executive-summary)

- [2.0 Business Process](#20-business-process)

- [3.0 Business Questions](#30-business-questions)

- [4.0 Grain of the Star Model](#40-grain-of-the-star-model)

- [5.0 Entity Relationship Diagram of Source OLTP](#50-entity-relationship-diagram-of-source-oltp)

- [6.0 Dimension Tables, Variables, and Attributes](#60-dimension-tables-variables-and-attributes)

- [7.0 Fact Table, Variables, and Attributes](#70-fact-table-variables-and-attributes)

- [8.0 The Final Star Model - Conceptual](#80-the-final-star-model---conceptual)

- [9.0 The Final Star Model - Physical](#90-the-final-star-model---physical)

- [10.0 SQL Code – Proof of Execution](#100-sql-code--proof-of-execution)

- [11.0 SQL Code – Complete Listing](#110-sql-code--complete-listing)

- [References](#references)

- [Appendix A: Star Model](#appendix-a-star-model)

- [Appendix B: Entity Relationship Diagram (ERD)](#appendix-b-entity-relationship-diagram-erd)

- [Appendix C: Proof of Execution](#appendix-c-proof-of-execution)

- [Appendix D: SQL Code](#appendix-d-sql-code)

## 1.0 Executive Summary

This paper provides a comprehensive overview of the Portfolio Project assignment, beginning with the Module 3 Portfolio Milestone and concluding with the Module 8 Portfolio Milestone (Missakian, 2025). The primary objective was to design a scalable data warehouse (DW) for a film rental store using the Sakila schema retrieved from GitHub (jOOQ, n.d.). The project adhered to best practices outlined in The Data Warehouse Toolkit (Kimball & Ross, 2013) and Data Warehousing and Analytics (Taniar & Rahayu, 2022).

Objectives:

- Developed the Entity Relationship Diagram (ERD) for the Sakila Online Transaction Processing (OLTP) system using DbSchema (Wise Coders GmbH, n.d.).
- Designed and refined a star schema that supports reporting and analytics of film rental transactions using Lucidchart (Lucid Software Inc., n.d.).
- Developed an ETL process to extract, transform, and load (ETL) data from the OLTP system into the data warehouse.
- Executed SQL commands in PostgreSQL using pgAdmin (pgAdmin Development Team, n.d.) to implement and validate the ETL process.

The deliverables for this project include the following: the Star Schema diagram provided in Appendix A, the ERD illustration featured in Appendix B, screenshots demonstrating proof of execution in Appendix C, and the complete SQL script for schema creation and data loading included in Appendix D.

### Data Warehousing in Enterprise Environments Project

### Module 8: Portfolio Milestone

## 2.0 Business Process

The business process for this project has evolved slightly since earlier milestones with the changes made to the star schema depicted in Appendix A. These changes are aimed at enhancing data granularity and temporal tracking and will be discussed later in this paper. However, the overall workflow of the business has remained consistent. This is reflected in the retention of the original Entity Relationship Diagram (ERD) for the Sakila OLTP database, as shown in Appendix B.

The film rental store in this database records data of film rentals at a transaction level. The key aspects of this workflow include:

1. Data Collection:
   - a. The business records transactional details such as rental information, customer details, store location, film information, payment amounts, and date/time of transactions.
2. Temporal Data Tracking:
   - a. With the updated DateDIM, metrics can now be tracked on an hourly basis instead of daily, allowing for more granular time-based analyses.
   - b. This improvement enhances reporting on trends like peak rental hours and seasonal patterns.
3. ETL Integration:
   - a. Once the data warehouse (DW) was established, the workflow expanded to include an ETL process. This process extracts transactional data from the OLTP database, transforms it into analytical structures, and loads it into the DW.
   - b. The ETL process ensures data centralization, supporting the following analytical areas:
    - i. Trend Analysis: Evaluating seasonal rental behaviors and peak hours.
    - ii. Customer Segmentation: Identifying high-value customers based on rental frequency and payment history.
    - iii. Performance Insights: Analyzing employee and store contributions to rental revenue.
    - iv. Film and Category Performance: Determining the popularity and revenue contributions of individual films and film categories.

By incorporating the ETL process and enhancing the star schema, the business has transitioned from operational reporting to advanced business intelligence (BI) capabilities. These refinements enable:

1. More detailed time-based insights with hourly granularity.
2. Comprehensive analyses of customer, store, and film performance.
3. Improved decision-making through centralized, accessible data.

The updated star schema and business process ensure the data warehouse supports both operational efficiency and strategic goals, addressing the evolving needs of the film rental business.

## 3.0 Business Questions

The business questions have remained consistent since Module 3 Milestone. However, the addition and refinement of the DateDIM table during Module 5 Milestone and this final iteration significantly enhance the ability to address these questions. The following questions are central to analyzing and improving operations at the film rental store:

1. What films generate the highest total revenue across categories and locations?
   - a. This question is answered by combining the PaymentAmount measure from RentalFACT with attributes from FilmDIM and StoreDIM to evaluate revenue across categories and locations.
2. Are film rentals higher or lower during certain times of the year?
   - a. This question leverages the DateDIM table to count total rentals over time, enabling analyses by month, day, or even hour to identify seasonal and daily trends.
3. Which customers contribute the most to total revenue?
   - a. By pairing the CustomerID from CustomerDIM with rental counts and PaymentAmount from RentalFACT, this question identifies high-value customers.
4. Are certain film categories rented more frequently than others?
   - a. Using the Category attribute in FilmDIM alongside rental counts from RentalFACT, this question assesses the popularity of different film categories.
5. How do employees' contributions to total film rentals vary?
   - a. Combining StaffID from StaffDIM with rental counts or PaymentAmount from RentalFACT, this question evaluates employee performance. Time-based tracking using DateDIM further refines performance analysis.

## 4.0 Grain of the Star Model

The star schema design has undergone significant evolution since Module 3 Milestone. Initially, the granularity of the fact table was at the transactional level, with temporal data restricted to the rental date. In Module 5 Milestone, the granularity remained at the transactional level; however, temporal measures were moved from the fact table to a dedicated dimension (DateDIM) for better organization and easier reporting. In the final iteration (Appendix A), the granularity is still at the transactional level, but temporal data has been expanded from a daily basis to an hourly basis, offering finer granularity for time-based analysis.

Characteristics of the Fact Table (RentalFACT):

- Each row represents a single rental transaction.
- The table includes:
  - A surrogate primary key (RentalFactID).
  - A natural key (RentalID).
  - Five foreign keys connecting to dimension tables.
  - One measure attribute, capturing the total revenue for the transaction (PaymentAmount).

Characteristics of the Dimension tables:

1. StoreDIM: Supports store performance tracking with details about the location and manager.
2. StaffDIM: Enables employee performance analysis with staff-specific details.
3. DateDIM: Provides support for trend analysis by capturing temporal data, now expanded to include hourly granularity.
4. CustomerDIM: Facilitates customer behavior analysis by capturing key customer details.
5. FilmDIM: Tracks film and film category performance by capturing detailed film attributes.

## 5.0 Entity Relationship Diagram of Source OLTP

The Entity Relationship Diagram (ERD) for the source OLTP system is presented in Appendix B. This diagram represents the normalized structure of the Sakila database, which is optimized for day-to-day business operations. Serving as the foundation for the star schema, the ERD organizes data into well-structured tables, adhering to normalization principles to reduce redundancy and minimize data anomalies.

The ERD employs crow’s foot notation to clearly depict relationships between tables, with primary and foreign keys distinctly marked. While the star schema is designed for reporting and analytical purposes, the ERD supports operational efficiency by capturing, maintaining, and displaying all data related to transactions, films, locations, customers, staff, and payments.

## 6.0 Dimension Tables, Variables, and Attributes

The star schema reduced the 27 tables shown in the ERD to five dimensions and one fact table. This streamlined structure optimizes data for reporting and analytical purposes by eliminating redundancy and organizing information for efficient querying. The dimensions that connect to the fact table are detailed below:

1. StoreDIM: StoreID(PK) -> Manager -> Address -> City -> Postal Code -> Country
2. StaffDIM: StaffID(PK) -> LastName -> FirstName
3. DateDIM: DateID(PK) -> Year -> Month -> Day -> Hour
4. CustomerDIM: CustomerID(PK) -> FirstName -> LastName -> Address -> City -> PostalCode -> Country -> Active -> CreateDate
5. FilmDIM: FilmID(PK) -> Title -> Description -> Release Year -> Language -> Category

## 7.0 Fact Table, Variables, and Attributes

The fact table serves as the central element that integrates the five dimensions in the star schema, capturing transactional data at its most granular level. This design maximizes the potential for detailed reporting and advanced analytical capabilities. The structure of the fact table is detailed below:

- RentalFACT: RentalFactID(PK) -> RentalID(NK) -> StoreID(FK) -> StaffID(FK) -> CustomerID(FK) -> FilmID(FK) -> DateID -> PaymentAmount

## 8.0 The Final Star Model - Conceptual

This section presents the third and final iteration of the star schema designed for the Sakila database. Over the course of this project, the star schema has undergone several refinements to improve its analytical capabilities and align with business requirements.

The initial star schema consisted of four dimensions in addition to the fact table. The fact table included three measures: RentalDate, ReturnDate, and PaymentAmount. Temporal data was directly stored as measures in the fact table, which limited flexibility for advanced time-based analyses.

In the second iteration, temporal measures such as RentalDate and ReturnDate were removed from the fact table and placed into a newly created DateDIM. However, the RentalDate and ReturnDate attributes in the DateDIM retained their original format, which introduced challenges for fine-grained temporal analysis.

The final iteration of the star schema retains PaymentAmount as the single measure in the fact table, capturing the revenue generated from each transaction. The DateDIM was further refined by replacing RentalDate and ReturnDate with granular attributes: Year, Month, Day, and Hour. This change allows for detailed trend analysis at an hourly level.

The inclusion of ReturnDate in earlier iterations was based on its availability in the source OLTP system. However, it was later removed due to its redundancy and the complications it introduced. Including ReturnDate led to RentalID duplicates in the fact table, compromising data integrity. Further analysis determined that ReturnDate did not significantly enhance the model’s analytical capabilities, as rental trends could be effectively analyzed using other attributes.

This final iteration of the star schema represents a balanced approach to data organization. The improved granularity in DateDIM supports advanced time-based analyses, enabling insights into hourly trends and seasonal variations. By focusing on PaymentAmount as the sole measure, the fact table remains streamlined and efficient for querying. Additionally, the removal of ReturnDate eliminates duplicate entries and ensures a clean, normalized structure.

The conceptual design optimally addresses the business questions outlined in earlier sections and supports strategic decision-making for the film rental store.

## 9.0 The Final Star Model - Physical

The star schema was successfully implemented in PostgreSQL using pgAdmin, with all tables and relationships accurately reflecting the conceptual design. Screenshots provided in Appendix C illustrate the physical implementation of the database, showcasing the following elements:

- The database tree structure is displayed on the left-hand side, clearly organizing the schema and its components.
- The central portion of the screenshots highlights the top sections of the dimension and fact tables, demonstrating their structure and key attributes.
- The SQL queries executed to create and populate each table are visible on the right-hand side, beginning with StoreDIM and concluding with RentalFACT.

## 10.0 SQL Code – Proof of Execution

The SQL commands used to retrieve the top ten rows from each table in the star schema are documented in Appendix C. The screenshots in Figure 9 illustrate the SQL query executed to display the top ten rows from the CustomerDIM table. This same query format was adapted and applied to the remaining tables in the schema, with the results shown in Figures 10 - 14 for DateDIM, FilmDIM, StaffDIM, StoreDIM, and RentalFACT.

## 11.0 SQL Code – Complete Listing

The SQL script used to implement the star schema follows a structured approach to ensure a seamless transition from schema definition to data population (Appendix D). The process begins with the execution of a DROP SCHEMA statement to remove any pre-existing schema and avoid conflicts. Following this, configuration parameters are set to establish optimal database settings for the execution of subsequent SQL commands.

Next, all tables are dropped to clear any prior instances of data structures before creating the new schema. Each of the dimension tables is then created first, ensuring they are properly structured and ready for foreign key references. The fact table is created last, as it relies on the previously established dimensions to maintain referential integrity.

After successfully creating the schema and tables, SQL queries were executed to verify the schema's creation and confirm the existence of all tables. Following structural validation, data population queries were run to insert records into each table, ensuring the star schema was fully populated and operational. Screenshots in Appendix C display the total number of rows for each table at the bottom of the Messages Pane. The row counts are as follows: StoreDIM contains 2 rows, StaffDIM also holds 2 rows, CustomerDIM includes 599 rows, FilmDIM has 1,000 rows, DateDIM contains 846 rows, and RentalFACT holds a total of 16,048 rows.

Finally, the SQL queries used to retrieve sample data, as seen in Appendix C, are executed to confirm data integrity. These queries display the top ten rows from each table, demonstrating that the database has been successfully implemented and is ready for analytical processing.

## References

jOOQ. (n.d.). PostgreSQL Sakila schema [SQL file]. GitHub. Retrieved January 10, 2025, from https://github.com/jOOQ/sakila/blob/main/postgres-sakila-db/postgres-sakila-schema.sql

Kimball, R., & Ross, M. (2013). The Data Warehouse Toolkit: The complete guide to dimensional modeling (3rd ed.). Wiley. https://platform.virdocs.com/read/549232/440/#/4/4

Lucid Software Inc. (n.d.). Lucidchart [Computer software]. Retrieved December 12, 2024, from https://lucid.app

Missakian, M. (2025, January). Module 8: Portfolio Project. 24WB-MIS541. Canvas Student.

pgAdmin Development Team. (n.d.). pgAdmin: PostgreSQL Tools. Retrieved from https://www.pgadmin.org/

Taniar, D., & Rahayu, W. (2022). Data warehousing and analytics: Fueling the data engine. Springer Nature.

Wise Coders GmbH. (n.d.). DbSchema (Version 9.6.4, Build 250101). Retrieved January 1, 2025, from https://dbschema.com/

## Appendices

### Appendix A: Star Model

![Figure 1: conceptual star schema](../diagrams/figure_01_conceptual_star_schema.png)

**Figure 1.** Star Schema for the Sakila Database. The Sakila Database Star Schema generated using Lucid.

### Appendix B: Entity Relationship Diagram (ERD)

![Figure 2: source oltp erd](../diagrams/figure_02_source_oltp_erd.png)

**Figure 2.** Visualization of the Sakila Database. The Sakila Database Entity Relationship Diagram generated using DbSchema.

### Appendix C: Proof of Execution

![Figure 3: store rows](../results/execution_evidence/figure_03_store_rows.png)

**Figure 3.** StoreDIM Rows. Row count of two for the StoreDIM table.

*Portfolio edition: cropped/masked historical screenshot; unmodified image retained privately.*

![Figure 4: staff rows](../results/execution_evidence/figure_04_staff_rows.png)

**Figure 4.** StaffDIM Rows. Row count of two for the StaffDIM table.

*Portfolio edition: cropped/masked historical screenshot; unmodified image retained privately.*

![Figure 5: customer rows](../results/execution_evidence/figure_05_customer_rows.png)

**Figure 5.** CustomerDIM Rows. Row count of 599 for the CustomerDIM table.

*Portfolio edition: cropped/masked historical screenshot; unmodified image retained privately.*

![Figure 6: film rows](../results/execution_evidence/figure_06_film_rows.png)

**Figure 6.** FilmDIM Rows. Row count of 1,000 for the FilmDIM table.

*Portfolio edition: cropped/masked historical screenshot; unmodified image retained privately.*

![Figure 7: date rows](../results/execution_evidence/figure_07_date_rows.png)

**Figure 7.** DateDIM Rows. Row count of 846 for the DateDIM table.

*Portfolio edition: cropped/masked historical screenshot; unmodified image retained privately.*

![Figure 8: rental rows](../results/execution_evidence/figure_08_rental_rows.png)

**Figure 8.** RentalFACT Rows. Row count of 16,048 for the RentalFACT table.

*Portfolio edition: cropped/masked historical screenshot; unmodified image retained privately.*

![Figure 9: customer top](../results/execution_evidence/figure_09_customer_top.png)

**Figure 9.** CustomerDIM Top. The first 10 rows of the CustomerDIM table.

*Portfolio edition: cropped/masked historical screenshot; unmodified image retained privately.*

![Figure 10: date top](../results/execution_evidence/figure_10_date_top.png)

**Figure 10.** DateDIM Top. The first 10 rows of the DateDIM table.

*Portfolio edition: cropped/masked historical screenshot; unmodified image retained privately.*

![Figure 11: film top](../results/execution_evidence/figure_11_film_top.png)

**Figure 11.** FilmDIM Top. The first 10 rows of the FilmDIM table.

*Portfolio edition: cropped/masked historical screenshot; unmodified image retained privately.*

![Figure 12: staff top](../results/execution_evidence/figure_12_staff_top.png)

**Figure 12.** StaffDIM Top. The first 10 rows of the StaffDIM table.

*Portfolio edition: cropped/masked historical screenshot; unmodified image retained privately.*

![Figure 13: store top](../results/execution_evidence/figure_13_store_top.png)

**Figure 13.** StoreDIM Top. The first 10 rows of the StoreDIM table.

*Portfolio edition: cropped/masked historical screenshot; unmodified image retained privately.*

![Figure 14: rental top](../results/execution_evidence/figure_14_rental_top.png)

**Figure 14.** RentalFACT Top. The first 10 rows of the RentalFACT table.

*Portfolio edition: cropped/masked historical screenshot; unmodified image retained privately.*

### Appendix D: SQL Code

> Historical listing; not a tested or safe-to-run release. Includes destructive schema recreation and known compatibility/logic issues.

```sql
--- Create Sakila_Star_Schema within database 24WB-MIS541_P-M_Sakila
--- SCHEMA: Sakila_Star_Schema
-- Drop schema if it already exists
DROP SCHEMA IF EXISTS "Sakila_Star_Schema" CASCADE;
-- Create schema
CREATE SCHEMA IF NOT EXISTS "Sakila_Star_Schema"
AUTHORIZATION postgres;
---
--- Set configuration parameters
---
SET statement_timeout = 0;
SET lock_timeout = 0;
SET client_encoding = 'UTF8';
SET standard_conforming_strings = on;
SET check_function_bodies = false;
SET client_min_messages = warning;
SET default_tablespace = '';
SET default_with_oids = false;
SET search_path TO Sakila_Star_Schema;
---
--- Drop existing tables if they exist
---
DROP TABLE IF EXISTS Sakila_Star_Schema."StoreDIM";
DROP TABLE IF EXISTS Sakila_Star_Schema."StaffDIM";
DROP TABLE IF EXISTS Sakila_Star_Schema."CustomerDIM";
DROP TABLE IF EXISTS Sakila_Star_Schema."FilmDIM";
DROP TABLE IF EXISTS Sakila_Star_Schema."DateDIM";
DROP TABLE IF EXISTS Sakila_Star_Schema."RentalFACT";
---
--- Create Dimension and Fact Tables
---
-- StoreDIM Table
CREATE TABLE "Sakila_Star_Schema"."StoreDIM" (
  "StoreID" INTEGER PRIMARY KEY,
  "Manager" INTEGER NOT NULL,
  "Address" VARCHAR(255) NOT NULL,
  "City" VARCHAR(50) NOT NULL,
  "PostalCode" VARCHAR(10),
  "Country" VARCHAR(50) NOT NULL
);
-- StaffDIM Table
CREATE TABLE "Sakila_Star_Schema"."StaffDIM" (
  "StaffID" INTEGER PRIMARY KEY,
  "LastName" VARCHAR(45) NOT NULL,
  "FirstName" VARCHAR(45) NOT NULL
);
-- CustomerDIM Table
CREATE TABLE "Sakila_Star_Schema"."CustomerDIM" (
  "CustomerID" INTEGER PRIMARY KEY,
  "FirstName" VARCHAR(45) NOT NULL,
  "LastName" VARCHAR(45) NOT NULL,
  "Address" VARCHAR(255) NOT NULL,
  "City" VARCHAR(50) NOT NULL,
  "PostalCode" VARCHAR(10),
  "Country" VARCHAR(50) NOT NULL,
  "Active" BOOLEAN DEFAULT TRUE NOT NULL,
  "CreateDate" DATE DEFAULT CURRENT_DATE NOT NULL
);
-- FilmDIM Table
CREATE TABLE "Sakila_Star_Schema"."FilmDIM" (
  "FilmID" INTEGER PRIMARY KEY,
  "Title" VARCHAR(255) NOT NULL,
  "Description" TEXT,
  "ReleaseYear" INTEGER,
  "Language" VARCHAR(50),
  "Category" VARCHAR(50)
);
-- DateDIM Table
CREATE TABLE "Sakila_Star_Schema"."DateDIM" (
  "DateID" SERIAL PRIMARY KEY,
  "Year" INTEGER NOT NULL,
  "Month" INTEGER NOT NULL,
  "Day" INTEGER NOT NULL,
  "Hour" INTEGER NOT NULL
);
-- RentalFACT Table
CREATE TABLE "Sakila_Star_Schema"."RentalFACT" (
  "RentalFactID" SERIAL PRIMARY KEY, -- Surrogate Key
  "RentalID" INTEGER NOT NULL,
  "StoreID" INTEGER NOT NULL,
  "StaffID" INTEGER NOT NULL,
  "CustomerID" INTEGER NOT NULL,
  "FilmID" INTEGER NOT NULL,
  "DateID" INTEGER NOT NULL,
  "PaymentAmount" NUMERIC(10, 2) NOT NULL,
  FOREIGN KEY ("StoreID") REFERENCES "Sakila_Star_Schema"."StoreDIM" 
("StoreID") ON DELETE RESTRICT ON UPDATE CASCADE,
  FOREIGN KEY ("StaffID") REFERENCES "Sakila_Star_Schema"."StaffDIM" 
("StaffID") ON DELETE RESTRICT ON UPDATE CASCADE,
  FOREIGN KEY ("CustomerID") REFERENCES "Sakila_Star_Schema"."CustomerDIM" 
("CustomerID") ON DELETE RESTRICT ON UPDATE CASCADE,
  FOREIGN KEY ("FilmID") REFERENCES "Sakila_Star_Schema"."FilmDIM" ("FilmID") 
ON DELETE RESTRICT ON UPDATE CASCADE,
  FOREIGN KEY ("DateID") REFERENCES "Sakila_Star_Schema"."DateDIM" ("DateID") 
ON DELETE RESTRICT ON UPDATE CASCADE
);
---
--- Confirm schema creation
---
SELECT table_schema, table_name
FROM information_schema.tables
WHERE table_schema = 'Sakila_Star_Schema';
---
--- Confirm table creation
---
-- View all rows from StoreDIM
SELECT * FROM "Sakila_Star_Schema"."StoreDIM";
-- View all rows from StaffDIM
SELECT * FROM "Sakila_Star_Schema"."StaffDIM";
-- View all rows from CustomerDIM
SELECT * FROM "Sakila_Star_Schema"."CustomerDIM";
-- View all rows from FilmDIM
SELECT * FROM "Sakila_Star_Schema"."FilmDIM";
-- View all rows from DateDIM
SELECT * FROM "Sakila_Star_Schema"."DateDIM";
-- View all rows from RentalFACT
SELECT * FROM "Sakila_Star_Schema"."RentalFACT";
----------------------------------------------------
----------------------------------------------------
----------------------------------------------------
-- Set the search path to the source schema (public)
SET search_path TO public;
-- Populate StoreDIM
INSERT INTO "Sakila_Star_Schema"."StoreDIM" ("StoreID", "Manager", "Address", 
"City", "PostalCode", "Country")
SELECT 
    s.store_id AS "StoreID",
    s.manager_staff_id AS "Manager",
    a.address AS "Address",
    c.city AS "City",
    a.postal_code AS "PostalCode",
    co.country AS "Country"
FROM 
    store s
JOIN 
    address a ON s.address_id = a.address_id
JOIN 
    city c ON a.city_id = c.city_id
JOIN 
    country co ON c.country_id = co.country_id;
-- Populate StaffDIM
INSERT INTO "Sakila_Star_Schema"."StaffDIM" ("StaffID", "LastName", 
"FirstName")
SELECT 
    staff_id AS "StaffID",
    last_name AS "LastName",
    first_name AS "FirstName"
FROM 
    staff;
-- Populate CustomerDIM
INSERT INTO "Sakila_Star_Schema"."CustomerDIM" ("CustomerID", "FirstName", 
"LastName", "Address", "City", "PostalCode", "Country", "Active", 
"CreateDate")
SELECT 
    c.customer_id AS "CustomerID",
    c.first_name AS "FirstName",
    c.last_name AS "LastName",
    a.address AS "Address",
    ci.city AS "City",
    a.postal_code AS "PostalCode",
    co.country AS "Country",
    c.activebool AS "Active",
    c.create_date AS "CreateDate"
FROM 
    customer c
JOIN 
    address a ON c.address_id = a.address_id
JOIN 
    city ci ON a.city_id = ci.city_id
JOIN 
    country co ON ci.country_id = co.country_id;
-- Populate FilmDIM
INSERT INTO "Sakila_Star_Schema"."FilmDIM" ("FilmID", "Title", "Description", 
"ReleaseYear", "Language", "Category")
SELECT 
    f.film_id AS "FilmID",
    f.title AS "Title",
    f.description AS "Description",
    f.release_year AS "ReleaseYear",
    l.name AS "Language",
    cat.name AS "Category"
FROM 
    film f
JOIN 
    language l ON f.language_id = l.language_id
LEFT JOIN 
    film_category fc ON f.film_id = fc.film_id
LEFT JOIN 
    category cat ON fc.category_id = cat.category_id;
-- Populate DateDIM
INSERT INTO "Sakila_Star_Schema"."DateDIM" ("Year", "Month", "Day", "Hour")
SELECT DISTINCT 
    EXTRACT(YEAR FROM r.rental_date) AS "Year",
    EXTRACT(MONTH FROM r.rental_date) AS "Month",
    EXTRACT(DAY FROM r.rental_date) AS "Day",
    EXTRACT(HOUR FROM r.rental_date) AS "Hour"
FROM 
    rental r
WHERE 
    r.rental_date IS NOT NULL;
-- Populate RentalFACT with surrogate key
INSERT INTO "Sakila_Star_Schema"."RentalFACT" ("RentalID", "StoreID", 
"StaffID", "CustomerID", "FilmID", "DateID", "PaymentAmount")
SELECT DISTINCT
    r.rental_id AS "RentalID",
    i.store_id AS "StoreID",
    r.staff_id AS "StaffID",
    r.customer_id AS "CustomerID",
    i.film_id AS "FilmID",
    (SELECT "DateID" FROM "Sakila_Star_Schema"."DateDIM" 
        WHERE "Year" = EXTRACT(YEAR FROM r.rental_date)
          AND "Month" = EXTRACT(MONTH FROM r.rental_date)
          AND "Day" = EXTRACT(DAY FROM r.rental_date)
          AND "Hour" = EXTRACT(HOUR FROM r.rental_date)) AS "DateID",
    COALESCE(p.amount, 0) AS "PaymentAmount"
FROM 
    rental r
JOIN 
    inventory i ON r.inventory_id = i.inventory_id
LEFT JOIN 
    payment p ON r.rental_id = p.rental_id
EXCEPT
SELECT 
    "RentalID", "StoreID", "StaffID", "CustomerID", "FilmID", "DateID", 
"PaymentAmount"
FROM 
    "Sakila_Star_Schema"."RentalFACT";
---
-- Verify the data
---
-- Check StoreDIM
SELECT * FROM "Sakila_Star_Schema"."StoreDIM";
-- Check StaffDIM
SELECT * FROM "Sakila_Star_Schema"."StaffDIM";
-- Check CustomerDIM
SELECT * FROM "Sakila_Star_Schema"."CustomerDIM";
-- Check FilmDIM
SELECT * FROM "Sakila_Star_Schema"."FilmDIM";
-- Check DateDIM
SELECT * FROM "Sakila_Star_Schema"."DateDIM";
-- Check RentalFACT
SELECT * FROM "Sakila_Star_Schema"."RentalFACT";
Display the first 10 rows of CustomerDIM
SELECT *
FROM "Sakila_Star_Schema"."CustomerDIM"
LIMIT 10;
Display the first 10 rows of DateDIM
SELECT *
FROM "Sakila_Star_Schema"."DateDIM"
LIMIT 10;
Display the first 10 rows of FilmDIM
SELECT *
FROM "Sakila_Star_Schema"."FilmDIM"
LIMIT 10;
Display the first 10 rows of StaffDIM
SELECT *
FROM "Sakila_Star_Schema"."StaffDIM"
LIMIT 10;
Display the first 10 rows of StoreDIM
SELECT *
FROM "Sakila_Star_Schema"."StoreDIM"
LIMIT 10;
Display the first 10 rows of RentalFACT
SELECT *
FROM "Sakila_Star_Schema"."RentalFACT"
LIMIT 10;
```

[Separate historical SQL transcription](../sql/original_appendix_d.sql.txt).
