A **Data Warehouse (DWH)** is a centralized storage system that collects, integrates, and stores large amounts of historical data from multiple sources so that businesses can analyze it and make better decisions.

In simple terms:

> A Data Warehouse stores data from different applications and databases in one place, organizes it for analysis, and helps answer business questions.

## Goals of Data Warehouse

- Centralized and Consistent location for Data
- Data must be accessible Fast (Query Performance)
- User Friendly (Easy To Understand)
- Must load data quickly and repeatedly ([[#ETL Pipeline |ETL]])
- Reporting and Visualization built on top

## Main reasons to use a Data Warehouse

| Reason                | Explanation                                          |
| --------------------- | ---------------------------------------------------- |
| Centralized data      | Combines data from multiple sources.                 |
| Historical analysis   | Stores historical data for long-term analysis.       |
| Better performance    | Optimized for analytical queries.                    |
| Data integration      | Combines data with different formats and structures. |
| Business intelligence | Supports dashboards, reports, and analytics.         |
| Decision-making       | Helps identify trends and business opportunities.    |

### Business Intelligence

Take Raw Data and Transform into meaningful Insights for better decisions and strategies

## Data Lake/Data Warehouse

|              | Data Lake       | Data Warehouse                |
| ------------ | --------------- | ----------------------------- |
| Data         | Raw             | Processed                     |
| Technologies | Big Data        | Database                      |
| Structure    | Unstructured    | Structured                    |
| Usage        | Not Defined Yet | Specific and ready to be used |
| Users        | Data Scientist  | Business and IT               |


## OLTP vs OLAP

**Online Transaction Processing :** Used by application databases to process day-to-day transactions. *Examples:* Creating an account,Placing an order, Updating payment information,  Transferring money.

**Online Analytical Processing :** Used by Data Warehouses to analyze large amounts of data. *Examples:* Calculate yearly revenue, Analyze customer behavior, Generate monthly sales reports, Identify top-performing products.


## ETL Pipeline

A Data Warehouse generally follows an ETL or ELT pipeline.

Extract ----------------------------------> Transform --------------------------------->  Load

Extract data from different sources --->Clean and prepare the data --->Load the transformed data into the Data Warehouse

## Data Warehouse Layers

The general flow is:

> Data Sources→ Ingestion→ Staging → Integration → Data Warehouse → Data Marts → Presentation


![[Pasted image 20261216220220.png|623]]


### Staging Layer

The Staging Layer is a temporary storage area where extracted data is stored before further processing. Its primary purpose is to separate data extraction from data transformation.
Basically Data in tables and on a separate database before processing.

This provides several benefits:

- Preserves the extracted data for processing.
- Allows data validation before loading.
- Makes it easier to troubleshoot pipeline failures.
- Supports reprocessing without extracting everything again.
- Reduces the load on source systems.

Two Types of Staging Layer: 

- **Temporary Staging Layer :** After every ETL it is truncated.
- **Persistent Staging Layer :** Never Truncating the Staging layer

### Data Marts

A Data Mart is a smaller, subject-oriented subset of a Data Warehouse designed for a particular department or business function.

Why use Data Marts?

- Department-specific reporting.
- **Different Datasets for Different Tools, Departments, Regions**
- Simplified data access.
- Better organization of analytical datasets.
- Controlled access to business information.

## Dimensional Modelling

Dimensional Modelling is a data modelling technique/method used in Data Warehouses to organize data in a way that makes it easier to query, analyze, and generate business reports.

It focuses on organizing data into two major types of tables:

1. **Fact Tables** – Store measurable business events and metrics.
2. **Dimension Tables** – Store descriptive information that provides context to those events.

![[Pasted image 20261219123228.png|654]]

### Facts

- Foundation of DWH
- Key Measurements
- Aggregated and Analyzed

It is not very easy to understand which is fact table and which is dimension table But, Usually in a Fact Table
- Data is Aggregatable(numeric values), meaning if we add the data it makes sense. Like if we add all the sales(price) it will give the overall sell of the time period, or total sold units etc.
- They are measurable rather than descriptive
- These are event or transactional data
- Usually have date/time in the fact table but the date/time is not a fact

> Fact Table Consists: Primary Key, Multiple Foreign Key and Facts

**Grain :** This is the most atomic level in our fact table. It defines the level of detail represented by each row in a Fact Table

### Dimensions

- Categorizes Facts
- Supportive and Descriptive
- Filtering, Grouping and Labeling

In a Dimension Table Usually, 
- There are Non Aggregabale Data. Meaning, Suppose we add products, that doesn't makes sense.
- These are descriptive in nature supporting the fact table
- The data here is more static

### Star Schema

In a Star Schema, one central Fact Table is directly connected to multiple Dimension Tables.

![[Pasted image 20261219132141.png|651]]

Star Schema will usually have data redundancy as they are mostly de-normalized
### Snowflake Schema

In a Snowflake Schema, Dimension Tables are further normalized into related tables.

![[Pasted image 20261219132737.png|661]]

*We can say that a star schema is a special case of snowflake schema (where normalization is not needed)* 