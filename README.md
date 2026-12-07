<p align="center">
  <img src="assets/banner.svg" alt="Awesome-Supply-Chain-Analytics Banner" width="100%">
</p>

<p align="left">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🚀 Awesome-Supply-Chain-Analytics

## 📦 Top Supply Chain Analytics Tools Ecosystem


**Curated List of SaaS Products & Open-Source GitHub Projects**

*Focused on End-to-End SCM BI, Demand & Inventory Analytics, Logistics & Freight Telemetry, Network Graph Modeling & Supply Chain Data Science*

**Last updated: December 2026**


This repository tracks notable **SaaS platforms** and **open-source projects** for **Supply Chain Analytics**. These tools transform raw ERP, WMS, TMS, and IoT data into actionable supply chain intelligence—tracking On-Time In-Full (OTIF), inventory turns, supplier risk, freight spend, demand forecast accuracy, and end-to-end network bottlenecks.


**Examples** include Oracle Fusion SCM Analytics, Kinaxis RapidResponse, o9 Solutions, Blue Yonder, Coupa Supply Chain, project44, FourKites, E2open, Logility, and SAP Integrated Business Planning (the category leaders).


**Open-source emphasis**: This section is heavily expanded with every major active project for supply chain BI dashboards, SKU forecasting & inventory analytics libraries, network & graph risk modeling, geospatial freight analytics, data warehouse transformations (dbt), and digital twin simulations — ideal for supply chain analysts, data scientists, and operations engineers.


Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.


## 📑 Table of Contents

- [📊 Sector Overview & Market Dynamics](#sector-overview--market-dynamics)
- [☁️ SaaS/Hosted Platforms](#saashosted-platforms)
- [🛠️ Open-Source GitHub Projects](#open-source-github-projects)
- [🤝 How to Contribute](#how-to-contribute)
- [⚠️ Disclaimer](#disclaimer)


## 📊 Sector Overview & Market Dynamics

The global Supply Chain Analytics & Planning software market is estimated at **$8.5B–$12.2B in 2026** (core SCM analytics segment at **$3.1B–$4.8B**), growing at a **14%–18% CAGR** driven by post-pandemic resilience investments, AI/ML adoption, and ESG reporting mandates. The sector is **highly concentrated at the top** — dominated by hyperscale ERP/SCM suites (Oracle, SAP, Kinaxis, Blue Yonder, Coupa) capturing ~65% of enterprise spend — while retaining **pockets of fragmentation** among visibility specialists (project44, FourKites), niche planning challengers (o9, Logility), and open-source data stack components (dbt, DuckDB, Superset) that enable composable DIY control towers.


## ☁️ SaaS/Hosted Platforms

| Platform | Description | Company Size (Revenue / Valuation) | Starting Pricing | Free Tier / Trial Limits |
| :--- | :--- | :--- | :--- | :--- |
| **[SAP Integrated Business Planning (SAP IBP)](https://sap.com)** | Cloud supply chain planning and analytics suite offering real-time executive S&OP dashboards, forecast error tracking, and inventory analytics. | ~$180B+ market cap (SAP); ~$34B annual revenue | **$2,500/month** (IBP for Response & Supply, min 5 users, billed annually); **$4,000/month** (IBP for Demand, min 5 users) | **30-day free trial** of SAP IBP (full features, requires SAP BTP account; limited to 100K master data records, 5 users). No permanent free tier. |
| **[Oracle Fusion SCM Analytics](https://oracle.com)** | Pre-built cloud analytics application for Oracle Cloud SCM delivering KPI dashboards across procurement, inventory valuation, order fulfillment, and manufacturing. | ~$350B+ market cap (Oracle); ~$53B annual revenue | **$4,000/month** (Fusion SCM Analytics, per instance, includes 500 GB data; min 1-year term); **$150/user/month** (additional authors) | **30-day free trial** via Oracle Cloud Free Tier (Always Free Autonomous Database + Analytics; 20 GB storage, 1 OCPU). Paid trial: 60 days full features, 500 GB cap. |
| **[Kinaxis Maestro (formerly RapidResponse)](https://kinaxis.com)** | Concurrent supply chain analytics and planning platform combining real-time operational telemetry with instant what-if scenario modeling. | ~$4.2B market cap (Nasdaq: KXS); ~$420M ARR (FY25) | **~$25,000/month** (standard enterprise license, min 10 concurrent users, includes scenario engine); **~$15,000/month** (RapidResponse Express, capped at 5 users, limited scenarios) | **No permanent free tier**. **60-day guided pilot** (full platform, customer data, up to 3 scenarios, dedicated CS engineer). Post-pilot requires annual contract. |
| **[Blue Yonder (Luminate Cognitive Platform)](https://blueyonder.com)** | AI/ML-driven supply chain analytics and execution suite providing predictive disruption insights, inventory optimization, and logistics visibility. | ~$8.5B valuation (Panasonic-owned, private); ~$1.2B+ annual revenue (est.) | **~$18,000/month** (Luminate Control Tower, min 3 modules); **~$12,000/month** (Luminate Planning, demand/inventory only) | **No permanent free tier**. **90-day proof-of-concept** (single module, customer data sandbox, up to 10M records, dedicated solution architect). |
| **[Coupa Supply Chain Design & Planning](https://coupa.com)** | Cloud supply chain modeling and spend analytics platform (formerly LLamasoft) enabling network optimization, cost-to-serve analysis, and risk simulation. | ~$6.2B market cap (Nasdaq: COUP, taken private 2023 by Thoma Bravo); ~$950M ARR (est.) | **~$15,000/month** (Supply Chain Design, min 2 modelers); **~$8,000/month** (Spend Analytics only) | **No permanent free tier**. **30-day sandbox trial** (pre-loaded sample network, 5 scenarios max, no custom data import). |
| **[o9 Solutions (Digital Brain)](https://o9solutions.com)** | AI-powered enterprise knowledge graph and supply chain analytics platform uniting commercial, demand, supply, and financial intelligence. | **$3.7B valuation** (2023 Series D, General Atlantic); **$250M+ ARR** (2025 est.) | **~$12,000/month** (o9 Digital Brain, min 5 planners); **~$8,000/month** (Demand Planning module only) | **No permanent free tier**. **45-day pilot program** (single domain, customer data, dedicated CS, up to 20M SKU-locations). |
| **[E2open](https://e2open.com)** | Multi-enterprise supply chain intelligence platform connecting downstream POS demand sensing, channel inventory analytics, and global trade compliance. | ~$1.8B market cap (NYSE: ETWO); ~$650M annual revenue (FY25) | **~$10,000/month** (Demand Sensing + Inventory, min 3 channels); **~$6,000/month** (Channel Data Management only) | **No permanent free tier**. **60-day trial** (2 channels, 12 months historical data, standard connectors only). |
| **[Logility](https://logility.com)** | AI-first supply chain analytics and planning software specializing in demand sensing, inventory health, supplier performance, and retail allocation. | ~$450M market cap (Nasdaq: LGIH); ~$280M annual revenue (FY25) | **~$6,500/month** (Demand Planning, min 3 users); **~$4,500/month** (Inventory Optimization only) | **14-day free trial** (SaaS demo environment, sample data, 5 users, read-only dashboards). No custom data. |
| **[project44 (Movement)](https://project44.com)** | Supply chain visibility and logistics analytics platform tracking carrier performance, dwell times, predictive ETAs, and emissions across global freight. | **$2.4B valuation** (2022 Series E, Sapphire Ventures); **$200M+ ARR** (2025 est.) | **~$0.15–$0.25 per tracked shipment** (volume-tiered: <10K shipments/mo ~$2,500/mo min; 50K+ ~$0.12/shipment); **$5,000/month** platform fee | **Free tier: 100 shipments/month forever** (basic tracking, 7-day history, 3 carriers, API access). **30-day full trial** (unlimited shipments, predictive ETA, emissions, all carriers). |
| **[FourKites](https://fourkites.com)** | Real-time supply chain visibility and analytics solution offering lane-level transit insights, yard/dock bottlenecks, and predictive delay scoring. | **$1.2B valuation** (2022 Series D, TPG); **$150M+ ARR** (2025 est.) | **~$0.10–$0.20 per tracked shipment** (tiered: <5K ~$1,500/mo min; 20K+ ~$0.08/shipment); **$3,000/month** platform fee | **Free tier: 50 shipments/month forever** (real-time tracking, 14-day history, 2 carriers). **45-day full trial** (unlimited, all modes, predictive delay, yard visibility). |


## 🛠️ Open-Source GitHub Projects

Sorted by GitHub_Stars (descending):

- **[Apache Superset](https://github.com/apache/superset)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/superset?style=social&color=white)](https://github.com/apache/superset/stargazers)  
  Enterprise-grade open-source business intelligence platform ideal for building interactive Supply Chain Control Tower dashboards, OTIF scorecards, and geospatial freight maps.

- **[Grafana](https://github.com/grafana/grafana)** [![GitHub_Stars](https://img.shields.io/github/stars/grafana/grafana?style=social&color=white)](https://github.com/grafana/grafana/stargazers)  
  Leading open-source real-time observability and analytics platform used to monitor live IoT cold-chain telemetry, warehouse throughput, and fleet GPS metrics.

- **[Metabase](https://github.com/metabase/metabase)** [![GitHub_Stars](https://img.shields.io/github/stars/metabase/metabase?style=social&color=white)](https://github.com/metabase/metabase/stargazers)  
  User-friendly open-source BI and analytics tool enabling operations and procurement teams to query ERP/WMS databases for inventory turns, lead times, and stockout alerts.

- **[ClickHouse](https://github.com/ClickHouse/ClickHouse)** [![GitHub_Stars](https://img.shields.io/github/stars/ClickHouse/ClickHouse?style=social&color=white)](https://github.com/ClickHouse/ClickHouse/stargazers)  
  Blazing-fast open-source columnar OLAP database capable of real-time analytical aggregation across billions of IoT sensor events, GPS pings, and order milestones.

- **[DuckDB](https://github.com/duckdb/duckdb)** [![GitHub_Stars](https://img.shields.io/github/stars/duckdb/duckdb?style=social&color=white)](https://github.com/duckdb/duckdb/stargazers)  
  Ultra-fast in-process analytical SQL database widely used by supply chain data scientists to analyze millions of SKU transactions, shipping manifests, and Parquet logs locally.

- **[Airbyte](https://github.com/airbytehq/airbyte)** [![GitHub_Stars](https://img.shields.io/github/stars/airbytehq/airbyte?style=social&color=white)](https://github.com/airbytehq/airbyte/stargazers)  
  Open-source ELT data integration platform with hundreds of connectors for consolidating SAP/Odoo/ERPNext, Shopify, carrier APIs, and warehouse logs into a single data warehouse.

- **[dbt Core](https://github.com/dbt-labs/dbt-core)** [![GitHub_Stars](https://img.shields.io/github/stars/dbt-labs/dbt-core?style=social&color=white)](https://github.com/dbt-labs/dbt-core/stargazers)  
  Industry-standard analytics engineering framework for transforming raw ERP, WMS, and TMS tables into standardized supply chain data marts (OTIF, ABC-XYZ, DIO).

- **[Neo4j Community Edition](https://github.com/neo4j/neo4j)** [![GitHub_Stars](https://img.shields.io/github/stars/neo4j/neo4j?style=social&color=white)](https://github.com/neo4j/neo4j/stargazers)  
  Leading open-source graph database used to model multi-tier supplier networks, Bill of Materials (BOM) dependencies, and single-point-of-failure risk propagation.

- **[Evidence](https://github.com/evidence-dev/evidence)** [![GitHub_Stars](https://img.shields.io/github/stars/evidence-dev/evidence?style=social&color=white)](https://github.com/evidence-dev/evidence/stargazers)  
  Code-driven open-source BI framework combining SQL and Markdown to publish clean, version-controlled S&OP reviews, supplier scorecards, and cost-to-serve reports.

- **[Apache NiFi](https://github.com/apache/nifi)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/nifi?style=social&color=white)](https://github.com/apache/nifi/stargazers)  
  Flow-based data integration platform for building auditable ETL pipelines ingesting EDI (X12/EDIFACT), carrier webhooks, and warehouse RFID events.

- **[Google OR-Tools](https://github.com/google/or-tools)** [![GitHub_Stars](https://img.shields.io/github/stars/google/or-tools?style=social&color=white)](https://github.com/google/or-tools/stargazers)  
  Premier open-source operations research suite used for network flow analysis, cost-to-serve optimization, vehicle routing, and container bin-packing analytics.

- **[NetworkX](https://github.com/networkx/networkx)** [![GitHub_Stars](https://img.shields.io/github/stars/networkx/networkx?style=social&color=white)](https://github.com/networkx/networkx/stargazers)  
  Foundational open-source Python graph analytics library for analyzing supply chain network centrality, shortest paths, resilience, and bottleneck nodes.

- **[Odoo (Inventory, Purchase & Reporting Suite)](https://github.com/odoo/odoo)** [![GitHub_Stars](https://img.shields.io/github/stars/odoo/odoo?style=social&color=white)](https://github.com/odoo/odoo/stargazers)  
  Modular open-source ERP providing built-in operational reporting across stock valuation, warehouse moves, vendor lead times, and manufacturing OEE.

- **[LightGBM](https://github.com/microsoft/LightGBM)** [![GitHub_Stars](https://img.shields.io/github/stars/microsoft/LightGBM?style=social&color=white)](https://github.com/microsoft/LightGBM/stargazers)  
  Gradient-boosted machine learning framework for predicting carrier transit delays, supplier defect rates, and SKU demand with high accuracy and speed.

- **[Darts](https://github.com/unit8co/darts)** [![GitHub_Stars](https://img.shields.io/github/stars/unit8co/darts?style=social&color=white)](https://github.com/unit8co/darts/stargazers)  
  Unified Python library for time-series forecasting and anomaly detection enabling supply chain analysts to model seasonality, promotions, and lead-time anomalies.

- **[Nixtla StatsForecast](https://github.com/Nixtla/statsforecast)** [![GitHub_Stars](https://img.shields.io/github/stars/Nixtla/statsforecast?style=social&color=white)](https://github.com/Nixtla/statsforecast/stargazers)  
  High-speed open-source statistical forecasting and anomaly detection library (AutoARIMA, AutoETS, Croston) for evaluating SKU demand patterns and forecast bias.

- **[ERPNext (Frappe Analytics & Stock Reports)](https://github.com/frappe/erpnext)** [![GitHub_Stars](https://img.shields.io/github/stars/frappe/erpnext?style=social&color=white)](https://github.com/frappe/erpnext/stargazers)  
  Comprehensive open-source ERP featuring native stock ageing, projected quantity, supplier-wise sales/purchase analytics, and landed-cost reporting.

- **[Great Expectations](https://github.com/great-expectations/great_expectations)** [![GitHub_Stars](https://img.shields.io/github/stars/great-expectations/great_expectations?style=social&color=white)](https://github.com/great-expectations/great_expectations/stargazers)  
  Open-source data quality framework used to validate master data hygiene (SKU dimensions, supplier lead times, unit-of-measure conversions) before analytics runs.

- **[Pyomo](https://github.com/Pyomo/pyomo)** [![GitHub_Stars](https://img.shields.io/github/stars/Pyomo/pyomo?style=social&color=white)](https://github.com/Pyomo/pyomo/stargazers)  
  Python mathematical optimization modeling language applied to supply chain network design and multi-echelon cost analysis.

- **[Kepler.gl](https://github.com/keplergl/kepler.gl)** [![GitHub_Stars](https://img.shields.io/github/stars/keplergl/kepler.gl?style=social&color=white)](https://github.com/keplergl/kepler.gl/stargazers)  
  High-performance open-source geospatial analytics web application built on deck.gl for visualizing massive freight origin-destination flows, fleet GPS traces, and warehouse coverage.

- **[Apache Sedona](https://github.com/apache/sedona)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/sedona?style=social&color=white)](https://github.com/apache/sedona/stargazers)  
  Cluster computing framework for processing large-scale spatial data in Spark/Flink/DuckDB—ideal for geofence dwell-time analytics and regional lane clustering.

- **[Stockpyl](https://github.com/Stockpyl/stockpyl)** [![GitHub_Stars](https://img.shields.io/github/stars/Stockpyl/stockpyl?style=social&color=white)](https://github.com/Stockpyl/stockpyl/stargazers)  
  Dedicated open-source Python package for supply chain inventory analytics and optimization implementing EOQ, newsvendor, (s, S), and multi-echelon (MEIO) models.

- **[SimPy](https://github.com/simpy/simpy)** [![GitHub_Stars](https://img.shields.io/github/stars/simpy/simpy?style=social&color=white)](https://github.com/simpy/simpy/stargazers)  
  Process-based discrete-event simulation library in Python widely used to build supply chain digital twins, simulate port/warehouse queues, and stress-test inventory policies.

- **[Grist](https://github.com/gristlabs/grist-core)** [![GitHub_Stars](https://img.shields.io/github/stars/gristlabs/grist-core?style=social&color=white)](https://github.com/gristlabs/grist-core/stargazers)  
  Modern relational spreadsheet with Python formulas ideal for interactive ABC-XYZ segmentation and what-if cost calculators.

- **[OpenBoxes](https://github.com/openboxes/openboxes)** [![GitHub_Stars](https://img.shields.io/github/stars/openboxes/openboxes?style=social&color=white)](https://github.com/openboxes/openboxes/stargazers)  
  Open-source supply chain and inventory management featuring consumption analytics, expiration tracking, and stockout reporting.

**🧩 Frameworks for building custom systems**: Combine **Airbyte + dbt Core + DuckDB / ClickHouse** (supply chain data ingestion & KPI modeling), **Stockpyl + SimPy + Nixtla StatsForecast** (inventory, simulation & forecast analytics), **Neo4j + Kepler.gl** (multi-tier supplier graph & geospatial freight visualization), and **Apache Superset** or **Evidence** (executive S&OP & OTIF dashboards) for a complete open-source Supply Chain Analytics stack.


## 🤝 How to Contribute


1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.


## ⚠️ Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- Pricing, features, and free-tier details change frequently; verify on vendor sites before making decisions.
- Open-source projects vary in maintenance status, license, and production readiness; evaluate before adopting.
- Commercial platforms have their own terms, pricing, and review policies—check current offerings on official sites.


## ⭐ Star History

[![Star History Chart](https://star-history.dera.page/vvg?repos=ishandutta2007/Awesome-Supply-Chain-Analytics&type=date&legend=top-left)](https://star-history.dera.page/#ishandutta2007/Awesome-Supply-Chain-Analytics&type=date&legend=top-left)

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Supply-Chain-Analytics&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Supply-Chain-Analytics&type=date&legend=top-left)


## 💖 Support

Thank you for exploring **Awesome-Supply-Chain-Analytics**! If you found this curated list helpful, please consider:

- ⭐ **Starring** this repository
- 🍴 **Forking** and contributing new tools or updates
- 📢 **Sharing** it with your supply chain & analytics community
- ☕ **[Buy me a coffee via GitHub Sponsors](https://github.com/sponsors/ishandutta2007)**
