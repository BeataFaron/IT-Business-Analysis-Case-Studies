# Requirements (BRD / FRD / NFR)

## Business Requirements (BRD)
- **BR-01**: The system shall generate daily demand forecasts per store–SKU for D+1..D+3.
- **BR-02**: The system shall produce an order proposal using forecast, on-hand, in-transit and safety stock.
- **BR-03**: Store managers shall be able to adjust proposals within ±20% with an audit log.
- **BR-04**: Approved orders shall be sent to ERP automatically.
- **BR-05**: Daily KPI dashboard (by 07:00) shall present On-time, OOS, Waste and Forecast Accuracy.

## Functional Requirements (FRD)
- **FR-01**: Ingest POS/IoT data into Azure Blob (raw bronze) and model into Snowflake (silver/gold).
- **FR-02**: Train and run forecasting models in Databricks/Azure ML; schedule batch at 05:00.
- **FR-03**: Provide order proposal calculation: `forecast + safety_stock − on_hand − in_transit`.
- **FR-04**: Provide a UI/API to review and adjust orders within ±20%; capture change logs (who/when/what/why).
- **FR-05**: Integrate with ERP via API/secure file drop.
- **FR-06**: Publish Power BI datasets for daily KPI reporting.

## Non-Functional Requirements (NFR)
- **NFR-01**: Availability SLA ≥ 99.5% (business hours).
- **NFR-02**: Data refresh latency: from cut-off to proposal ≤ 30 minutes.
- **NFR-03**: Security: role-based access (least privilege), PII protected, audit trail retained ≥ 12 months.
- **NFR-04**: Cost controls with monthly budget alerts.
- **NFR-05**: Observability: pipeline health metrics, alerting, and runbooks.

## Acceptance Criteria (examples)
- **AC-01**: Forecast MAPE ≤ 15% for top-100 SKUs (validation period).
- **AC-02**: ≥ 95% of proposals require no manual override.
- **AC-03**: KPI dashboard refreshed by 07:00 daily (with drill-down).
- **AC-04**: Drift (PSI) alerts trigger retraining within 48 hours.
