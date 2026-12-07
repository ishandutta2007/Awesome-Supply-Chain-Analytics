# Awesome-Supply-Chain-Analytics

# Top Supply Chain Analytics Tools Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on End-to-End SCM BI, Demand & Inventory Analytics, Logistics & Freight Telemetry, Network Graph Modeling & Supply Chain Data Science*  
**Last updated: December 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Supply Chain Analytics**. These tools transform raw ERP, WMS, TMS, and IoT data into actionable supply chain intelligence—tracking On-Time In-Full (OTIF), inventory turns, supplier risk, freight spend, demand forecast accuracy, and end-to-end network bottlenecks.

**Examples** include Oracle Fusion SCM Analytics, Kinaxis RapidResponse, o9 Solutions, Blue Yonder, Coupa Supply Chain, project44, FourKites, E2open, Logility, and SAP Integrated Business Planning (the category leaders).

**Open-source emphasis**: This section is heavily expanded with every major active project for supply chain BI dashboards, SKU forecasting & inventory analytics libraries, network & graph risk modeling, geospatial freight analytics, data warehouse transformations (dbt), and digital twin simulations — ideal for supply chain analysts, data scientists, and operations engineers.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Oracle Fusion SCM Analytics](https://oracle.com)**  
  Pre-built cloud analytics application for Oracle Cloud SCM delivering KPI dashboards across procurement, inventory valuation, order fulfillment, and manufacturing.

- **[Kinaxis Maestro (formerly RapidResponse)](https://kinaxis.com)**  
  Concurrent supply chain analytics and planning platform combining real-time operational telemetry with instant what-if scenario modeling.

- **[o9 Solutions (Digital Brain)](https://o9solutions.com)**  
  AI-powered enterprise knowledge graph and supply chain analytics platform uniting commercial, demand, supply, and financial intelligence.

- **[Blue Yonder (Luminate Cognitive Platform)](https://blueyonder.com)**  
  AI/ML-driven supply chain analytics and execution suite providing predictive disruption insights, inventory optimization, and logistics visibility.

- **[Coupa Supply Chain Design & Planning](https://coupa.com)**  
  Cloud supply chain modeling and spend analytics platform (formerly LLamasoft) enabling network optimization, cost-to-serve analysis, and risk simulation.

- **[project44 (Movement)](https://project44.com)**  
  Supply chain visibility and logistics analytics platform tracking carrier performance, dwell times, predictive ETAs, and emissions across global freight.

- **[FourKites](https://fourkites.com)**  
  Real-time supply chain visibility and analytics solution offering lane-level transit insights, yard/dock bottlenecks, and predictive delay scoring.

- **[E2open](https://e2open.com)**  
  Multi-enterprise supply chain intelligence platform connecting downstream POS demand sensing, channel inventory analytics, and global trade compliance.

- **[Logility](https://logility.com)**  
  AI-first supply chain analytics and planning software specializing in demand sensing, inventory health, supplier performance, and retail allocation.

- **[SAP Integrated Business Planning (SAP IBP)](https://sap.com)**  
  Cloud supply chain planning and analytics suite offering real-time executive S&OP dashboards, forecast error tracking, and inventory analytics.

## Open-Source GitHub Projects

- **[Apache Superset](https://github.com)**  
  Enterprise-grade open-source business intelligence platform ideal for building interactive Supply Chain Control Tower dashboards, OTIF scorecards, and geospatial freight maps.

- **[Metabase](https://github.com)**  
  User-friendly open-source BI and analytics tool enabling operations and procurement teams to query ERP/WMS databases for inventory turns, lead times, and stockout alerts.

- **[Grafana](https://github.com)**  
  Leading open-source real-time observability and analytics platform used to monitor live IoT cold-chain telemetry, warehouse throughput, and fleet GPS metrics.

- **[Evidence](https://github.com)**  
  Code-driven open-source BI framework combining SQL and Markdown to publish clean, version-controlled S&OP reviews, supplier scorecards, and cost-to-serve reports.

- **[dbt Core](https://github.com)**  
  Industry-standard analytics engineering framework for transforming raw ERP, WMS, and TMS tables into standardized supply chain data marts (OTIF, ABC-XYZ, DIO).

- **[Airbyte](https://github.com)**  
  Open-source ELT data integration platform with hundreds of connectors for consolidating SAP/Odoo/ERPNext, Shopify, carrier APIs, and warehouse logs into a single data warehouse.

- **[DuckDB](https://github.com)**  
  Ultra-fast in-process analytical SQL database widely used by supply chain data scientists to analyze millions of SKU transactions, shipping manifests, and Parquet logs locally.

- **[ClickHouse](https://github.com)**  
  Blazing-fast open-source columnar OLAP database capable of real-time analytical aggregation across billions of IoT sensor events, GPS pings, and order milestones.

- **[Nixtla StatsForecast](https://github.com)**  
  High-speed open-source statistical forecasting and anomaly detection library (AutoARIMA, AutoETS, Croston) for evaluating SKU demand patterns and forecast bias.

- **[Darts](https://github.com)**  
  Unified Python library for time-series forecasting and anomaly detection enabling supply chain analysts to model seasonality, promotions, and lead-time anomalies.

- **[Stockpyl](https://github.com)**  
  Dedicated open-source Python package for supply chain inventory analytics and optimization implementing EOQ, newsvendor, (s, S), and multi-echelon (MEIO) models.

- **[SimPy](https://gitlab.com)**  
  Process-based discrete-event simulation library in Python widely used to build supply chain digital twins, simulate port/warehouse queues, and stress-test inventory policies.

- **[Google OR-Tools](https://github.com)**  
  Premier open-source operations research suite used for network flow analysis, cost-to-serve optimization, vehicle routing, and container bin-packing analytics.

- **[Neo4j Community Edition](https://github.com)**  
  Leading open-source graph database used to model multi-tier supplier networks, Bill of Materials (BOM) dependencies, and single-point-of-failure risk propagation.

- **[NetworkX](https://github.com)**  
  Foundational open-source Python graph analytics library for analyzing supply chain network centrality, shortest paths, resilience, and bottleneck nodes.

- **[Kepler.gl](https://github.com)**  
  High-performance open-source geospatial analytics web application built on deck.gl for visualizing massive freight origin-destination flows, fleet GPS traces, and warehouse coverage.

- **[Apache Sedona](https://github.com)**  
  Cluster computing framework for processing large-scale spatial data in Spark/Flink/DuckDB—ideal for geofence dwell-time analytics and regional lane clustering.

- **[Great Expectations](https://github.com)**  
  Open-source data quality framework used to validate master data hygiene (SKU dimensions, supplier lead times, unit-of-measure conversions) before analytics runs.

- **[Odoo (Inventory, Purchase & Reporting Suite)](https://github.com)**  
  Modular open-source ERP providing built-in operational reporting across stock valuation, warehouse moves, vendor lead times, and manufacturing OEE.

- **[ERPNext (Frappe Analytics & Stock Reports)](https://github.com)**  
  Comprehensive open-source ERP featuring native stock ageing, projected quantity, supplier-wise sales/purchase analytics, and landed-cost reporting.

### Additional Strong Open-Source Options

- **[OpenBoxes](https://github.com)** for open-source supply chain and inventory management featuring consumption analytics, expiration tracking, and stockout reporting.
- **[LightGBM](https://github.com)** for gradient-boosted machine learning models predicting carrier transit delays, supplier defect rates, and SKU demand.
- **[Pyomo](https://github.com)** for Python mathematical optimization modeling applied to supply chain network design and multi-echelon cost analysis.
- **[Apache NiFi](https://github.com)** for building auditable ETL pipelines ingesting EDI (X12/EDIFACT), carrier webhooks, and warehouse RFID events.
- **[Grist](https://github.com)** for a modern relational spreadsheet with Python formulas ideal for interactive ABC-XYZ segmentation and what-if cost calculators.

**Frameworks for building custom systems**: Combine **Airbyte + dbt Core + DuckDB / ClickHouse** (supply chain data ingestion & KPI modeling), **Stockpyl + SimPy + Nixtla StatsForecast** (inventory, simulation & forecast analytics), **Neo4j + Kepler.gl** (multi-tier supplier graph & geospatial freight visualization), and **Apache Superset** or **Evidence** (executive S&OP & OTIF dashboards) for a complete open-source Supply Chain Analytics stack.

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
