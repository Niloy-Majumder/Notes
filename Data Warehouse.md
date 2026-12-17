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

