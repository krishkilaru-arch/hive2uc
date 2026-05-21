# Hive Metastore to Unity Catalog Migration Accelerator

A structured, step-by-step accelerator for migrating Hive Metastore (HMS) databases, tables, and views to Unity Catalog (UC). Implements official Databricks migration patterns (SYNC, DEEP CLONE, CTAS) with UCX-style assessment, automated planning, execution, and validation.

## Notebooks

| Notebook | Description |
| --- | --- |
| `00_Migration_Overview` | README with prerequisites, workflow, configuration, UCX guide, and Upgrade Wizard reference |
| `01_Discovery_Assessment` | Scans hive_metastore for all databases/tables/views. Detects DBFS root vs external storage. UCX-style upgradability assessment. |
| `02_Migration_Planning` | Generates prioritized migration plan with strategy per table (DEEP_CLONE, SYNC, SYNC_AS_EXTERNAL, CTAS, RECREATE_VIEW) |
| `03_Migration_Execution` | Executes migration with dry-run mode, official SYNC TABLE FROM syntax, SET OWNER, error handling, and resumable runs |
| `04_Validation_Reporting` | Post-migration validation: row counts, schema diff, sample data hash comparison, final report |
| `05_UCX_Guide` | Complete guide to using UCX (Databricks Labs) as an alternative/complement to this accelerator |

## Quick Start

```
1. Set widget values: target_catalog, output_catalog
2. Run 01_Discovery_Assessment
3. Run 02_Migration_Planning
4. Review plan, set dry_run=False, run 03_Migration_Execution
5. Run 04_Validation_Reporting
```

## Migration Strategy (per official docs)

| Source Table Type | Strategy | UC Table Created |
| --- | --- | --- |
| External Hive table (any format) | `SYNC TABLE target FROM source` | External |
| Managed on DBFS root (Delta/Parquet) | `CREATE TABLE target DEEP CLONE source` | Managed |
| Managed outside DBFS root | `SYNC TABLE target AS EXTERNAL FROM source` | External |
| Non-Delta on DBFS root (CSV/JSON/ORC) | `CREATE TABLE target AS SELECT * FROM source` | Managed |
| View | Recreate with updated catalog references | View |

Reference: https://docs.databricks.com/aws/en/data-governance/unity-catalog/migrate

## Features

- **UCX-style assessment** — DBFS root detection, upgradability scoring, blocker identification
- **Official SYNC syntax** — `SYNC TABLE target FROM source [SET OWNER] [DRY RUN]`
- **Dry-run mode** — Preview all SQL before executing (uses native SYNC DRY RUN)
- **Resumable** — Tracking tables persist state; re-run skips completed tables
- **Validation** — Row count, schema comparison, and MD5 hash-based data integrity checks
- **View handling** — Extracts SELECT statement, replaces hive_metastore refs, strips Hive-specific clauses

## Prerequisites

- Unity Catalog enabled on workspace
- Target catalog created in UC
- Permissions: CREATE TABLE, USE CATALOG, USE SCHEMA on target
- Cluster/serverless with access to both hive_metastore and UC catalog

## Tracking Tables

All migration state is stored in `{output_catalog}.{output_schema}`:

| Table | Purpose |
| --- | --- |
| `discovery_inventory` | Full metadata for every discovered HMS object |
| `migration_plan` | Strategy, priority, and status for each table |
| `migration_log` | Execution log with SQL, duration, errors |
| `validation_results` | Row count, schema, and data comparison results |

## Alternative Tools

- **UCX** (Databricks Labs): `databricks labs install ucx` — comprehensive workspace upgrade (see `05_UCX_Guide`)
- **Upgrade Wizard**: Catalog Explorer UI → hive_metastore → schema → Upgrade button
- **SYNC SCHEMA**: `SYNC SCHEMA target FROM hive_metastore.source` — bulk schema-level sync

## References

- https://docs.databricks.com/aws/en/data-governance/unity-catalog/migrate
- https://docs.databricks.com/aws/en/data-governance/unity-catalog/ucx
- https://docs.databricks.com/aws/en/sql/language-manual/sql-ref-syntax-aux-sync
- https://github.com/databrickslabs/ucx
