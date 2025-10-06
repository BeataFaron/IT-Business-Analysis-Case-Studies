# Glossary of Terms & Acronyms

This glossary provides definitions of the most common acronyms and technical terms used across the Supply Chain AI Use Case.  
It helps ensure consistent understanding between business stakeholders, analysts, engineers, and data scientists.

---

## Business / Operations

- **SKU (Stock Keeping Unit)** – Unique identifier for a product (e.g., milk 1L brand X).  
- **Safety Stock** – Buffer stock maintained to avoid Out-of-Stock.  
- **OOS (Out of Stock)** – Product not available on shelf.  
- **Waste** – Expired or unsold products that must be discarded.  
- **Planner** – Person responsible for reviewing and approving order proposals.  

---

## IoT Systems

- **IoT (Internet of Things)** – Devices connected to the internet sending data (sensors, RFID, smart devices).  
- **POS (Point of Sale)** – Checkout/cash register system scanning products at stores.  
- **RFID (Radio-Frequency Identification)** – Technology for product tracking using radio waves.  
- **Gate signals** – Store gates sending operational signals (openings, transactions, security).  
- **Temperature Sensors** – IoT devices measuring cold chain integrity (fridges, freezers).  
- **GPS** – Tracking deliveries in transport vehicles.  

---

## Data Engineering (Azure / Snowflake)

- **Azure Blob Storage** – Microsoft cloud storage for raw files (bronze layer).  
- **Snowflake** – Cloud data warehouse used for analytics and transformations.  
- **ELT (Extract, Load, Transform)** – Data pipeline method: raw load first, transformation after.  
- **Snowpipe** – Snowflake service for automatic ingestion of data streams.  
- **Bronze Layer** – Raw unprocessed data storage.  
- **Silver Layer** – Cleaned and joined data.  
- **Gold Layer** – Aggregated, business-ready data (KPIs, features).  

---

## Data Science (Databricks / Azure ML)

- **ML (Machine Learning)** – Algorithms for predictions (e.g., demand forecast).  
- **MAPE (Mean Absolute Percentage Error)** – Metric measuring forecasting accuracy.  
- **PSI (Population Stability Index)** – Metric for detecting data/model drift.  
- **Drift** – Change in data distribution or model predictions over time.  
- **Retrain** – Re-training a model with new data.  
- **Backtest** – Testing model predictions on historical data.  
- **Scoring** – Generating predictions for new/unseen data.  

---

## Logistics / Transport

- **Routing SaaS (Software as a Service)** – External software for optimizing delivery routes.  
- **Time Windows** – Defined time slots when deliveries must occur.  
- **Cold Chain** – Logistics ensuring perishable goods remain within safe temperature.  
- **Dispatch** – Assignment of delivery orders to vehicles.  

---

## BI / Reporting

- **BI (Business Intelligence)** – Tools and processes for reporting & analysis.  
- **Power BI** – Microsoft platform for interactive data visualization.  
- **Dashboard** – Visual summary of KPIs for decision making.  
- **KPI (Key Performance Indicator)** – Metrics used to evaluate performance (e.g., OOS%, Waste%, MAPE).  

---

# Notes
- This glossary is project-specific and should be updated if new acronyms or tools are introduced.  
- Standard practice: maintain as a **separate page in Confluence/SharePoint** or as a **Glossary.md** file in the GitHub repository.  
