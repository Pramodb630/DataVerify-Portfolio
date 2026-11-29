
# DataVerify

### Local-First Data Validation & Reconciliation Platform

**Early Preview | Python | Snowflake | PostgreSQL | Streamlit**

DataVerify is an independently developed data validation
platform designed to automate complex data quality checks,
cross-database comparisons and reconciliation workflows.

## Key Features

- Database-to-Database validation
- File-to-File validation
- File-to-Database validation
- Database-to-File validation
- Automated batch validation
- Large-volume data comparison
- Primary and composite key validation
- Record count and schema validation
- Duplicate and null key detection
- Missing and additional record identification
- Column-level mismatch detection
- Configurable data normalization
- Automated HTML, Excel and CSV reporting

## Supported Data Sources

| Data Source | Supported |
|---|---|
| Snowflake | Yes |
| PostgreSQL | Yes |
| SQLite | Yes |
| CSV | Yes |
| Excel | Yes |


## Performance Benchmarks

All benchmarks were successfully executed locally using synthetic datasets.

| Dataset | Comparison | Execution Time |
|---|---|---:|
| 1 million rows | PostgreSQL to PostgreSQL | 69.08 sec |
| 1 million rows | PostgreSQL to Snowflake | 166.84 sec |
| 5 million rows | PostgreSQL to PostgreSQL | 316.43 sec |
| **10 million rows** | **PostgreSQL to PostgreSQL** | **508.94 sec** |
| 1 million rows, 50 columns | Composite key comparison | 256.47 sec |

### 10 Million Row Benchmark — V7.4

| Performance Metric | Result |
|---|---:|
| Source records | 10,000,000 |
| Target records | 9,999,997 |
| Total rows processed | 19,999,997 |
| Execution time | 8 minutes 29 seconds |
| Observed extraction peak RAM | 146.72 MB |
| Disk-backed comparison storage | 1,001.36 MB |
| Matched records | 9,998,997 |
| Mismatched records | 1,000 |
| Only in source | 3 |
| Only in target | 0 |
| Source extraction | VERIFIED |
| Target extraction | VERIFIED |
| Schema validation (column names) | PASS |
| Key validation | PASS |

### Large-Volume Processing Capabilities

- Adaptive chunk-based data extraction
- Memory-efficient disk-backed comparison
- Extraction completeness verification
- Composite key support
- Resource monitoring and safety controls
- Complete mismatch counts with controlled detail sampling
- Automated HTML, Excel and CSV reporting

All intentionally introduced discrepancies were successfully identified.

Benchmark results are environment-specific and do not represent guaranteed production performance. Memory figures reflect observed extraction-stage usage, not total application peak memory.


## Product Showcase

Explore DataVerify's application interface, automated
validation workflows, mismatch detection, batch execution
and large-volume performance benchmarks.

### Latest Benchmark Highlights

- 10 million source records
- Nearly 20 million total rows processed
- Execution time: 8 minutes 29 seconds
- Observed extraction peak RAM: 146.72 MB
- 1,000 intentional data mismatches detected
- 3 missing target records identified
- Source and target extraction verified

[Download the DataVerify Product Showcase (PDF)](DataVerify_Product_Showcase.pdf)

All demonstrations use synthetic test data.
Benchmark results are environment-specific.


## Technology Stack

- Python
- Streamlit
- Pandas
- Snowflake Connector
- PostgreSQL / Psycopg
- SQLite
- OpenPyXL
- Git and GitHub


## System Architecture

```mermaid
flowchart TD
    A[DataVerify User Interface - Streamlit]
    A --> B[Single Validation]
    A --> C[Batch Validation]
    A --> D[Large-Volume Validation]

    B --> E[Data Connectors]
    C --> E
    D --> E

    E --> F[Snowflake]
    E --> G[PostgreSQL]
    E --> H[SQLite]
    E --> I[CSV and Excel]

    E --> J[Data Extraction]
    J --> K[Validation Engine]
    J --> L[Disk-Based Comparison Engine]

    K --> M[Normalization and Reconciliation]
    L --> M

    M --> N[Reporting Engine]
    N --> O[Excel Reports]
    N --> P[HTML Reports]
    N --> Q[CSV Reports]
```

All validation processing and report generation take place
within the customer's local or self-hosted environment.
```


## Privacy-First Design

- Local-first, self-hosted architecture
- No external customer data uploads
- Customer-controlled database connections
- Read-only database access required
- Dynamic connection configuration
- Snowflake private-key authentication
- Local report generation

## Project Status

Early Preview - Active Development

The core validation framework, reporting engine and
large-volume comparison capabilities have been implemented
and tested using synthetic datasets.

Production readiness and independent security auditing
remain future milestones.

## About This Repository

This repository showcases DataVerify's capabilities,
architecture, performance benchmarks and product development.

The proprietary application source code is maintained
in a separate private repository.

## Contact

Open to professional collaboration, product feedback,
data engineering and data quality automation opportunities.
