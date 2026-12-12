<p align="center">
  <img src="assets/banner.svg" alt="Awesome Cloud SQL Data Warehousing Banner" width="100%"/>
</p>

# 🚀 Awesome Cloud SQL Data Warehousing

## 🏆 Top Cloud SQL Data Warehousing, Serverless Lakehouse & OLAP Tools Ecosystem

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Cloud-SQL-Data-Warehousing/stargazers"><img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-Cloud-SQL-Data-Warehousing?style=social" alt="Stars"/></a>
  <a href="https://github.com/ishandutta2007/Awesome-Cloud-SQL-Data-Warehousing/network/members"><img src="https://img.shields.io/github/forks/ishandutta2007/Awesome-Cloud-SQL-Data-Warehousing?style=social" alt="Forks"/></a>
  <a href="https://github.com/ishandutta2007/Awesome-Cloud-SQL-Data-Warehousing/issues"><img src="https://img.shields.io/github/issues/ishandutta2007/Awesome-Cloud-SQL-Data-Warehousing" alt="Issues"/></a>
  <a href="https://github.com/ishandutta2007/Awesome-Cloud-SQL-Data-Warehousing"><img src="https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat-square" alt="PRs Welcome"/></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>



---



# 🚀 Awesome Cloud SQL Data Warehousing



> 🌟 A curated directory of leading Cloud SQL Data Warehousing platforms, Elastic MPP & Serverless Lakehouse engines, and open-source columnar OLAP & MPP SQL warehouses (`ClickHouse`, `DuckDB`, `Apache Doris`, `StarRocks`, `Trino`, `Presto`, `Greenplum`, `Apache Pinot`, `Apache Druid`) and open table/transformation (`Apache Iceberg`, `Delta Lake`, `dbt Core`) repositories.



---



## 📌 Overview



Modern **Cloud SQL Data Warehousing** platforms separate elastic, serverless MPP compute clusters from durable cloud object storage (**S3**, **GCS**, **ADLS**) to deliver petabyte-scale analytical throughput, sub-second BI concurrency, and native AI/Vector SQL queries without upfront hardware sizing.



This repository tracks the modern Cloud SQL Data Warehousing landscape across two distinct layers:

- ☁️ **SaaS / Hosted Platforms**: Enterprise cloud data warehouses, serverless SQL warehouses, and federated lakehouse engines (e.g., Amazon Redshift, Google BigQuery, Databricks SQL Warehouses, Snowflake Virtual Warehouses, Starburst Galaxy, Teradata VantageCloud, ClickHouse Cloud, Dremio, Firebolt, MotherDuck).

- 🛠️ **Open-Source GitHub Projects**: Columnar OLAP & MPP SQL warehouses (`ClickHouse`, `DuckDB`, `Apache Doris`, `StarRocks`, `Apache Pinot`, `Apache Druid`, `Greenplum`), federated distributed SQL engines (`Trino`, `Presto`, `Apache Spark`, `Apache DataFusion`), open table formats (`Apache Iceberg`, `Delta Lake`, `Apache Hudi`), and warehouse transformation frameworks (`dbt Core`, `SQLMesh`).



---



## 📑 Table of Contents



- [💡 Core Cloud SQL Data Warehousing Concepts](#-core-cloud-sql-data-warehousing-concepts)

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)

- [☁️ SaaS / Hosted Platforms](#️-saas--hosted-platforms)

- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)

  - [Top Open-Source Repositories (Ranked by Stars)](#-top-open-source-repositories-ranked-by-stars)

- [📈 Star History](#-star-history)

- [💖 Support](#-support)

- [🤝 How to Contribute](#-how-to-contribute)

- [⚖️ Disclaimer](#️-disclaimer)



---



## 💡 Core Cloud SQL Data Warehousing Concepts



| Concept / Mechanism | Full Form / Standard | Primary Focus |

|:---|:---|:---|

| **Separation of Storage & Compute** | Stateless Elastic Virtual Warehouses + Cloud Object Storage (`S3 / GCS / ADLS`) | ⚡ Independently scaling multi-cluster compute nodes up, down, or to zero without copying or sharding underlying data. |

| **Vectorized Columnar & SIMD Execution** | Column-Oriented Compression + LLVM / C++ Vectorized Query Engines (`Photon`, `Velox`) | 🚀 Scanning billions of rows per second using CPU cache locality, late materialization, and zone-map pruning. |

| **Open Lakehouse Interoperability** | `Apache Iceberg`, `Delta Lake`, `Apache Parquet` & Zero-ETL Streaming | 🧊 Querying open object-storage tables directly alongside managed warehouse tables with ACID transactions and time travel. |



---



## 📊 Sector Overview & Market Dynamics



> The global Cloud Data Warehousing and Lakehouse analytics market exceeds **$36 billion+** in 2026 and is projected to surpass **$88 billion by 2033** (**13.6%+ CAGR**), propelled by AI/RAG analytical pipelines, Apache Iceberg standardization, and real-time sub-second BI requirements. The sector is **moderately concentrated** at the top—anchored by hyperscalers and cloud-native leaders (**Snowflake**, **Databricks**, **Google BigQuery**, **Amazon Redshift**)—yet **moderately fragmented** across specialized real-time OLAP, federated lakehouse, and open-source SQL engines (**ClickHouse**, **DuckDB**, **Apache Doris**, **StarRocks**, **Trino**, **Apache Iceberg**, **dbt Core**).



---



## ☁️ SaaS / Hosted Platforms



Below is a detailed comparison of commercial Cloud SQL Data Warehousing and Serverless Lakehouse platforms. Platforms are **sorted by size (market cap/valuation/parent scale, descending)**:



| Product | Company Size (Valuation / Funding / Scale) | Focus & Core Features | Architecture, Formats & SQL Capabilities | Pricing & Starting Tiers | Free Tier & Free Trial Limits |

|:---|:---|:---|:---|:---|:---|

| **[Amazon Redshift (& Redshift Serverless)](https://amazon.com)** | **~$2T+ Parent Market Cap** (NASDAQ: AMZN) | 🟧 AWS's petabyte-scale cloud data warehouse featuring Redshift Serverless, RA3 managed storage, Zero-ETL from Aurora/DynamoDB, and Redshift Spectrum. | MPP Columnar, RA3 S3-backed storage, Apache Iceberg, Parquet, Zero-ETL, Redshift ML | **Pay-as-you-go** (Serverless from **$0.375/RPU-hr**; `ra3.large` nodes from **~$0.54/hr** + managed storage) | **Permanent Free Tier**: **$300 in free Redshift Serverless credits** (90 days) + 750 hrs/mo `dc2.large` trial |

| **[Google BigQuery](https://google.com)** | **~$2T+ Parent Market Cap** (NASDAQ: GOOGL) | ☁️ Fully managed, serverless enterprise data warehouse with decoupled Colossus storage, BI Engine in-memory acceleration, and BigQuery ML. | Dremel MPP execution, Capacitor columnar, Apache Iceberg, Delta Lake, Parquet, BigQuery Omni | **On-demand ($6.25/TiB scanned)** or **Capacity Editions** (from **$0.04/slot-hour**; storage ~$20/TB/mo) | **Permanent Free Tier**: **1 TiB query processing/mo** + **10 GB active storage/mo** free forever (+$300 GCP trial) |

| **[Databricks SQL Warehouses](https://databricks.com)** | **$190B Valuation** ($7B+ revenue run-rate; private decacorn) | 🧱 Serverless data warehouse built on the Databricks Data Intelligence Platform, powered by the C++ **Photon** vectorized engine and Unity Catalog. | Photon C++ Vectorized Engine, Delta Lake, Apache Iceberg, Parquet, AI/BI Genie, Lakehouse Federation | **Consumption-based (DBUs)** (Serverless SQL starting around **$0.22–$0.70/DBU** + cloud compute/storage) | **Permanent Free Tier / Trial**: Databricks Free Edition + **14-day full enterprise free trial** |

| **[Snowflake Virtual Warehouses](https://snowflake.com)** | **~$90B–$120B Public Market Cap** (NYSE: SNOW) | ❄️ Multi-cloud SQL data warehouse renowned for instant-scaling isolated Virtual Warehouses, zero-copy data sharing, Iceberg tables, and Cortex AI. | Multi-Cluster Shared Data Architecture, ANSI SQL, Apache Iceberg, Snowpark, Dynamic Tables | **Consumption-based** (Compute from **$2.00/credit** Standard; Storage pass-through **~$23/TB-month**) | **No permanent free tier**; **30-day free trial** with **$400 in free compute and storage credits** |

| **[Starburst Galaxy](https://starburst.io)** | **$3.35B Valuation** ($414M+ raised, Series D unicorn; Trino creators) | 🌟 Fully managed **Trino** MPP SQL warehouse & lakehouse engine querying S3, GCS, ADLS, Iceberg, and 50+ enterprise databases without data movement. | Distributed Trino MPP, Apache Iceberg, Delta Lake, Hive, Parquet, Warp Speed indexing | **Credit-based** (Starts at **$0.25/credit** on-demand; Enterprise custom-quoted with private networking) | **Permanent Free Tier**: Up to **$500 in free usage credits** / ongoing free developer tier for small clusters |

| **[Teradata VantageCloud](https://teradata.com)** | **~$2.5B–$3.5B+ Public Market Cap** (NYSE: TDC) | 🟠 Enterprise multi-cloud data warehouse and analytics platform uniting ClearScape Analytics™, workload management, and hybrid cloud deployment. | Teradata MPP SQL, ClearScape Analytics, Apache Iceberg, Delta Lake, S3/Azure/GCP object stores | **Consumption / Capacity-based** (VantageCloud Lake metered by compute units & storage; Enterprise quoted) | **No permanent free tier**; **30-day free trial** with sample datasets and ClearScape Analytics sandbox |

| **[ClickHouse Cloud](https://clickhouse.com)** | **$2B+ Valuation** ($300M+ raised, Series B/C unicorn) | ⚡ Serverless real-time columnar SQL warehouse backed by S3/GCS object storage, engineered for sub-second analytical queries and high-concurrency BI. | ClickHouse MergeTree on S3/GCS, Apache Iceberg, Delta Lake, Parquet, Vector Search, Materialized Views | **Usage-based** (Basic tier from **~$50–$65/mo** metered per compute unit-hr & compressed object storage) | **Permanent Free Tier / Trial**: **30-day free trial** with **$300 in cloud credits** (plus free developer tiers) |

---

## 🛠️ Open-Source GitHub Projects

### Top Open-Source Repositories (Ranked by Stars)

- **[ClickHouse](https://github.com/ClickHouse/ClickHouse)** [![GitHub Repo stars](https://img.shields.io/github/stars/ClickHouse/ClickHouse?style=social&color=white)](https://github.com/ClickHouse/ClickHouse/stargazers) — High-performance, column-oriented SQL database management system (DBMS) for online analytical processing (OLAP).
- **[Apache Spark](https://github.com/apache/spark)** [![GitHub Repo stars](https://img.shields.io/github/stars/apache/spark?style=social&color=white)](https://github.com/apache/spark/stargazers) — Unified analytics engine for large-scale distributed data processing and Spark SQL lakehouse workloads.
- **[DuckDB](https://github.com/duckdb/duckdb)** [![GitHub Repo stars](https://img.shields.io/github/stars/duckdb/duckdb?style=social&color=white)](https://github.com/duckdb/duckdb/stargazers) — Fast, in-process analytical SQL database engine supporting Parquet, Iceberg, and vectorized execution.
- **[Presto](https://github.com/prestodb/presto)** [![GitHub Repo stars](https://img.shields.io/github/stars/prestodb/presto?style=social&color=white)](https://github.com/prestodb/presto/stargazers) — Distributed SQL query engine for running interactive analytic queries against data sources of all sizes.
- **[Apache Doris](https://github.com/apache/doris)** [![GitHub Repo stars](https://img.shields.io/github/stars/apache/doris?style=social&color=white)](https://github.com/apache/doris/stargazers) — MPP-based real-time analytical data warehouse known for sub-second queries and high concurrency.
- **[dbt Core](https://github.com/dbt-labs/dbt-core)** [![GitHub Repo stars](https://img.shields.io/github/stars/dbt-labs/dbt-core?style=social&color=white)](https://github.com/dbt-labs/dbt-core/stargazers) — SQL-first data transformation framework for building modular, tested, and version-controlled warehouse models.
- **[Apache Druid](https://github.com/apache/druid)** [![GitHub Repo stars](https://img.shields.io/github/stars/apache/druid?style=social&color=white)](https://github.com/apache/druid/stargazers) — Real-time analytics database designed for fast slice-and-dice OLAP queries on streaming and batch data.
- **[Trino](https://github.com/trinodb/trino)** [![GitHub Repo stars](https://img.shields.io/github/stars/trinodb/trino?style=social&color=white)](https://github.com/trinodb/trino/stargazers) — Distributed SQL query engine for federated lakehouse analytics across S3, Iceberg, Delta Lake, and RDBMSs.
- **[StarRocks](https://github.com/StarRocks/starrocks)** [![GitHub Repo stars](https://img.shields.io/github/stars/StarRocks/starrocks?style=social&color=white)](https://github.com/StarRocks/starrocks/stargazers) — Next-generation sub-second MPP analytical database with vectorized execution and lakehouse query support.
- **[Apache DataFusion](https://github.com/apache/datafusion)** [![GitHub Repo stars](https://img.shields.io/github/stars/apache/datafusion?style=social&color=white)](https://github.com/apache/datafusion/stargazers) — Extensible, Rust-based query execution framework using Apache Arrow as its in-memory format.
- **[Apache Iceberg](https://github.com/apache/iceberg)** [![GitHub Repo stars](https://img.shields.io/github/stars/apache/iceberg?style=social&color=white)](https://github.com/apache/iceberg/stargazers) — Open table format for huge analytic datasets with ACID transactions, schema evolution, and time travel.
- **[Delta Lake](https://github.com/delta-io/delta)** [![GitHub Repo stars](https://img.shields.io/github/stars/delta-io/delta?style=social&color=white)](https://github.com/delta-io/delta/stargazers) — Open-source storage framework enabling ACID transactions and scalable metadata handling on cloud object storage.
- **[Apache Pinot](https://github.com/apache/pinot)** [![GitHub Repo stars](https://img.shields.io/github/stars/apache/pinot?style=social&color=white)](https://github.com/apache/pinot/stargazers) — Distributed OLAP datastore built to deliver low-latency, user-facing analytical SQL queries at scale.

---

## 📈 Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Cloud-SQL-Data-Warehousing&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Cloud-SQL-Data-Warehousing&type=date&legend=top-left)

---

## 💖 Support

🙏 **Thank you** for exploring **Awesome Cloud SQL Data Warehousing**! If you find this curated directory helpful for your data engineering, analytics, or cloud architecture workflows:

- ⭐ **Star** this repository to bookmark it and help others discover it.
- 🍴 **Fork** and **Share** it with your team and the broader data community.
- ☕ **Buy me a coffee / Sponsor** on [GitHub Sponsors](https://github.com/sponsors/ishandutta2007) to support ongoing curation and updates!

---

## 🤝 How to Contribute

Contributions are welcome! Feel free to open a Pull Request or Issue to add new Cloud SQL Data Warehousing platforms, update pricing/free-tier details, or suggest additional open-source OLAP and lakehouse projects.

---

## ⚖️ Disclaimer

Pricing, free-tier limits, valuations, and market figures are compiled from publicly available sources and may change over time. Always verify current pricing and terms directly with each vendor.
