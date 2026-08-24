#Sales Analytics Pipeline: Microsoft Fabric
A personal project exploring end-to-end data engineering and BI, built entirely in Microsoft Fabric.

`Overview`
I built an automated data pipeline that ingests raw sales data from five sources, transforms it into a clean, query-ready star schema, and surfaces it through an interactive Power BI dashboard with the entire process running on a schedule, no manual steps required.
The goal was to practice the full data lifecycle in one project: ingestion, transformation, modeling, visualization, and orchestration, rather than learning each piece in isolation.

`Architecture`
Data Factory Pipeline (5 parallel Copy Data activities)
        ↓
Lakehouse Files (raw landing zone)
        ↓
PySpark Notebook (clean, type-cast, transform)
        ↓
Lakehouse Tables (star schema: 1 fact + 4 dimensions)
        ↓
Power BI Semantic Model (relationships, DAX measures)
        ↓
Power BI Report (KPIs, trends, breakdowns)
All five stages are chained together in a single Data Factory pipeline with dependency-based sequencing, triggered on a schedule.

#What I built
`Ingestion`
Five parallel Copy Data activities pulling Sales, Customer, Product, Store, and Calendar data into a Fabric Lakehouse

`Transformation (PySpark)`
Loaded raw files, inspected inferred schemas, and corrected type mismatches (e.g., numeric and date fields that loaded as strings)
Built a DimDate dimension table with derived fields (month name, weekend flag, week of year) from a raw date column
Saved all five cleaned datasets back to the Lakehouse as managed Delta tables

`Modeling`
Designed a star schema: one fact table (factsales) with foreign keys to four dimension tables (customers, product, stores, dimdate)
Configured relationships with correct cardinality (one-to-many) and cross-filter direction in the semantic model
Wrote DAX measures for total revenue and a dynamic revenue target (Total Revenue × 1.1)

`Reporting`
Built a Power BI dashboard: KPI card (actual vs. target), revenue trend by month, revenue by store type, profit by product category, and a top-N store ranking
Fixed a chronological sorting bug where month names defaulted to alphabetical order, using a "Sort by Column" configuration against a numeric month field

`Automation`
Chained the notebook transformation and semantic model refresh into the same pipeline as the ingestion activities, using success-based dependencies so each stage only runs after the previous one completes
Diagnosed and resolved a Workspace Identity authentication failure that was blocking the automated semantic model refresh
Scheduled the pipeline to run without manual intervention
`Problems I ran into (and fixed)`
Silent type mismatches: files loaded via the UI "Load to Tables" shortcut defaulted every column to string, which would have broken date filtering and numeric aggregation downstream — caught by checking printSchema() before saving each table
Misleading trend chart: a month-name field sorted alphabetically instead of chronologically, making a seasonal pattern look like a decline — fixed via a sort-by-column configuration in the semantic model
Broken Workspace Identity: the pipeline's semantic model refresh activity failed with a token/authentication error; traced it to a workspace identity stuck in a "Failed" state, recreated it, and used an alternate authentication path to unblock the automated run
#Tech stack
Microsoft Fabric · Data Factory (pipelines) · Lakehouse (Delta tables) · PySpark · Power BI (semantic models, DAX, report design)
`What I'd explore next`
Time intelligence DAX measures (YTD, month-over-month comparisons)
Moving the transformation logic to a Fabric Warehouse for a pure-SQL alternative
Proper Workspace Identity configuration for production-grade automation (vs. the personal-account workaround used here)
