# End-to-End Modern Data Lakehouse: Real-time Finance/Retail Insights

## 🚀 Project Overview
This project implements a **Modern Data Lakehouse** architecture using the **Medallion (Bronze-Silver-Gold) design pattern**. It automates the entire data lifecycle: from raw API ingestion into a cloud data lake to advanced analytical modeling in Snowflake.

**Key Objective:** To provide low-latency, high-quality data assets for financial analysts and product managers to drive data-informed decisions.

---

## 🛠️ Tech Stack
* **Storage:** AWS S3 (Data Lake)
* **Compute & Warehouse:** Snowflake (Snowpark Python)
* **Transformation:** dbt (Data Build Tool)
* **Language:** Python (SQL-heavy transformation)
* **Orchestration:** GitHub Actions / Airflow (Planned)
* **Visualization:** Streamlit

---

## 🏗️ Architecture (Medallion Design)
> *[Tip: Once you draw your diagram on Excalidraw, export it as a PNG and replace this line with the image]*

1.  **Bronze (Raw):** Ingests raw JSON data from APIs (e.g., CoinGecko/YFinance) into AWS S3 and mirrors it to Snowflake via External Stages.
2.  **Silver (Cleansed):** Uses **Snowpark Python** for deduplication, schema enforcement, and data cleaning.
3.  **Gold (Curated):** Leverages **dbt** to build Star Schema models (Fact & Dimension tables) for business-ready metrics.

---

## 🌟 Key Features & DE Best Practices
* **Lakehouse Architecture:** Decoupled storage (S3) and compute (Snowflake) for cost-efficiency and scalability.
* **Automated Data Quality:** Implemented **dbt tests** (uniqueness, null checks) to ensure data reliability before reaching the Gold layer.
* **Schema Evolution:** Managed semi-structured JSON data handling within Snowflake using VARIANT types.
* **CI/CD Pipeline:** Automated ingestion and transformation runs via GitHub Actions.

---

## 📈 Business Impact
* **Efficiency:** Reduced data preparation time for analysts by automating the ETL process.
* **Visibility:** Provides real-time insights into market volatility via a Streamlit dashboard.
* **Scalability:** Designed to handle increasing data volumes by leveraging Snowflake's elastic compute.
