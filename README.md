# Azure Data Engineering Project using Databricks

An end-to-end data engineering project built with Azure Data Factory (ADF), Azure SQL Database, Azure Data Lake Storage Gen2, and Azure Databricks.

The project ingests a car sales dataset from GitHub into Azure SQL Database, loads only new records into the ADLS Gen2 bronze container using a watermark, and invokes a Databricks notebook for silver-layer processing.

## Architecture

```text
GitHub (CSV data)
        |
        | HTTP
        v
Azure Data Factory
        |
        | source_prep pipeline
        v
Azure SQL Database
source_cars_data
        |
        | Incremental Load
        | Lookup old + latest Date_ID
        v
ADLS Gen2 / bronze / rawdata
        |
        | After watermark update
        v
Azure Databricks
silver_notebook
```

## Data Flow

### 1. Source preparation

The `source_prep` pipeline downloads `IncrementalSales.csv` from the configured GitHub raw-data location and copies it into the `source_cars_data` table in Azure SQL Database.

The ADF dataset maps source fields such as:

- Branch ID and branch name
- Dealer ID and dealer name
- Model ID and product name
- Revenue and units sold
- Date components

### 2. Incremental loading

The `incremental_load` pipeline:

1. Reads the last loaded date from `water_table`.
2. Reads the maximum `Date_Id` from `source_cars_data`.
3. Copies records where `Date_Id` is greater than the watermark and less than the current maximum.
4. Writes the selected records as Snappy-compressed Parquet files to the `bronze` container at `rawdata`.
5. Calls `dbo.UpdatedWatermarkTable` to advance the watermark.
6. Runs the `silver_notebook` Databricks notebook after a successful watermark update.

This approach avoids repeatedly copying records that have already been processed.

## Azure Data Factory Resources

| Resource | Name | Purpose |
| --- | --- | --- |
| Pipeline | `source_prep` | Copies CSV data from GitHub to Azure SQL Database |
| Pipeline | `incremental_load` | Performs the watermark-based incremental load |
| Dataset | `ds_git` | Reads delimiter-separated data over HTTP |
| Dataset | `ds_sqldb` | Represents `dbo.source_cars_data` |
| Dataset | `ds_bronze` | Writes Parquet data to ADLS Gen2 |
| Linked service | `ls_git` | Connects to raw GitHub data |
| Linked service | `ls_SqlDatabase` | Connects to Azure SQL Database |
| Linked service | `ls_datalake` | Connects to ADLS Gen2 |
| Linked service | `ls_databricks` | Runs the Databricks notebook |

## Repository Structure

```text
.
|-- dataset/
|   |-- ds_bronze.json
|   |-- ds_git.json
|   `-- ds_sqldb.json
|-- factory/
|   `-- deadfakhil.json
|-- linkedService/
|   |-- ls_databricks.json
|   |-- ls_datalake.json
|   |-- ls_git.json
|   `-- ls_SqlDatabase.json
|-- pipeline/
|   |-- incremental_load.json
|   `-- source_prep.json
|-- publish_config.json
`-- README.md
```

This repository contains an Azure Data Factory ARM-style export for source control. The Databricks notebook and SQL database objects are referenced by the pipelines but are not included in this repository.

## Prerequisites

- An Azure subscription
- Azure Data Factory
- Azure SQL Database
- Azure Data Lake Storage Gen2 with a `bronze` container
- An Azure Databricks workspace and cluster
- A Databricks notebook at the path referenced by `incremental_load`, or an updated equivalent path
- Azure SQL objects:
  - `dbo.source_cars_data`
  - `dbo.water_table`
  - `dbo.UpdatedWatermarkTable`

## Setup

1. Create the Azure SQL database and source tables.
2. Create a `bronze` container in ADLS Gen2.
3. Create an Azure Databricks workspace and cluster.
4. Import this repository into an Azure Data Factory instance through Git integration or publish the resources manually.
5. Update the linked services with your own:
   - SQL server, database, and credentials
   - Storage account
   - Databricks workspace and cluster
   - HTTP source URL, if needed
6. Confirm that `source_cars_data` matches the mappings in `ds_sqldb.json` and `source_prep.json`.
7. Create `water_table` with the initial last-load date and create `dbo.UpdatedWatermarkTable`.
8. Create or import the referenced Databricks silver notebook.
9. Update the notebook path in `pipeline/incremental_load.json`.

> [!IMPORTANT]
> The exported linked-service files contain environment-specific configuration and encrypted credential metadata. Recreate credentials through Azure Data Factory's authentication configuration rather than committing real secrets. Use managed identity or Azure Key Vault-backed secrets where possible.

## Running the Project

1. Run `source_prep` to populate `source_cars_data`.
2. Verify the initial record range and watermark in Azure SQL Database.
3. Run `incremental_load`.
4. Confirm that a Parquet file appears under `bronze/rawdata`.
5. Confirm that the watermark has been updated.
6. Confirm that the Databricks silver notebook runs successfully.

The pipeline uses `Date_Id` as the incremental key. A record should have a strictly newer value than the stored watermark to be included in the next load.

## Technologies

- Azure Data Factory
- Azure SQL Database
- Azure Data Lake Storage Gen2
- Azure Databricks
- Apache Spark / PySpark
- Parquet
- SQL stored procedures

## Notes

- The pipeline performs a watermark update only after `Copy_incremental` succeeds.
- The Databricks notebook is run only after the watermark update succeeds.
- The project stores source data in SQL and incremental extracts in the ADLS Gen2 bronze layer.
- The exact silver transformation performed by Databricks is not available in this repository and may require recreating the notebook.