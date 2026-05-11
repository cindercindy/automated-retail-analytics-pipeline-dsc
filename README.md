# Bruin Bodega Retail Analytics Pipeline

## Background
This project was completed as my final project for DSC-4900-01. The goal was to design and implement an automated retail analytics pipeline using Databricks for Bruin Bodega, a student-run store at Belmont University.

The pipeline transforms raw operational data into cleaned datasets, business metrics, predictive insights, and reporting tables. It is designed to run on a scheduled basis, reducing manual reporting and improving consistency.

---

## Project Objectives
- Centralize data from multiple sources (Clover POS and Google Sheets)
- Clean and standardize raw data for analysis
- Build a structured, analysis-ready dataset
- Create key business metrics (KPIs)
- Detect unusual patterns in revenue
- Build a predictive model for revenue
- Generate reporting tables for business insights

---

## Data Description

### Orders Data (Clover POS)
Transaction-level data exported from the Clover POS system.

Key variables:
- `order_date`: timestamp of order
- `order_id`: unique identifier
- `order_total`: revenue per order
- `tax_amount`: tax collected
- `discount`: discount applied
- `payment_state`: payment status
- `week_start`: derived weekly grouping variable

Sensitive information (employee names, payment notes, credit card data) was removed during the cleaning process.

---

### Weekly Metrics Data
Operational metrics tracked by the Bruin Bodega team.

Key variables:
- `week_start`
- `foot_traffic`
- `transactions`
- `revenue_goal`
- `revenue_actual`

---

### Product Data
Raw product catalog used as a foundation for future inventory and product-level analysis.

---

## Pipeline Overview

### 1. Data Cleaning (`01_cleaning.ipynb`)
- Combined multiple Clover order exports into one dataset
- Standardized column names and formats
- Converted timestamps and currency values
- Removed sensitive and unnecessary fields
- Filtered to only paid orders

Outputs:
- `orders_clean`
- `weekly_metrics_raw`
- `products_raw`

---

### 2. Feature Engineering & Dataset Building (`02_build_weekly_dataset.ipynb`)
- Aggregated order data into weekly totals
- Joined transactional data with operational metrics
- Created key business metrics:
  - Conversion rate = transactions ÷ foot traffic
  - Average order value = revenue ÷ orders
  - Goal gap = revenue − goal
- Built weekly and monthly performance datasets

Outputs:
- `weekly_performance`
- `monthly_performance`

---

### 3. Analysis & Predictive Modeling (`03_analysis_and_model.ipynb`)
- Performed anomaly detection using z-scores (±2 threshold)
- Built a linear regression model:
  - Inputs: foot traffic, transactions
  - Output: weekly revenue
- Evaluated model performance using RMSE (~$61)
- Generated visualizations to analyze trends and relationships

Outputs:
- `weekly_predictions`

---

### 4. Reporting Tables (`04_reporting_tables.ipynb`)
- Selected and organized key fields for reporting
- Created clean, dashboard-ready datasets

Outputs:
- `weekly_report`
- `monthly_report`

---

## Figures

### Weekly Revenue Over Time
Shows overall revenue trends across weeks and highlights stable performance in recent weeks.

![Weekly Revenue](figures/weekly_revenue_trend.png)

---

### Conversion Rate Over Time
Shows how effectively foot traffic converts into transactions, which helps explain revenue changes beyond traffic alone.

![Conversion Rate](figures/conversion_rate_trend.png)

---

### Foot Traffic vs Revenue
Illustrates the relationship between store traffic and revenue, showing that higher traffic does not always lead to higher revenue.

![Foot Traffic vs Revenue](figures/foot_traffic_vs_revenue.png)

---

### Monthly Revenue Over Time
Displays higher-level trends and highlights seasonal differences in performance.

![Monthly Revenue](figures/monthly_revenue_spring.png)

---

### Predicted vs Actual Revenue
Compares model predictions to actual revenue values to evaluate model accuracy.

![Predicted vs Actual](figures/predicted_vs_actual.png)

---

### Full Revenue Trend (All Data)
Shows the complete revenue history, including higher fall performance and lower but stable spring performance.

![Full Revenue Trend](figures/full_revenue_trend.png)

---

## Key Findings
- Weekly revenue remained relatively stable in recent weeks
- Conversion rate is a key driver of revenue performance
- High foot traffic does not always result in high revenue
- The store consistently missed revenue goals during the observed period
- Seasonal trends significantly impact revenue levels
- The regression model provides a reasonable baseline but struggles when conversion rate varies

---

## Advanced Topics Used

- **Database Creation (1 pt)**  
  Created structured tables in Databricks (orders_clean, weekly_performance, reporting tables) to support a centralized analytics pipeline.

- **Combining Datasets (0.5 pt)**  
  Combined multiple Clover POS exports into one dataset and joined transaction data with operational metrics.

- **Feature Selection / Engineering (0.5 pt)**  
  Applied feature engineering by transforming raw data into meaningful business metrics (conversion rate, average order value, and goal gap), improving interpretability and enabling analysis.

- **Linear Model (0.5 pt)**  
  Built a linear regression model using PySpark MLlib to predict weekly revenue from foot traffic and transactions.

- **Interactive Visualization (0.5 pt)**  
  Created visualizations (revenue trends, conversion rate, predicted vs actual) to analyze performance and communicate insights.

- **Code Parallelization (1 pt)**  
  Implemented the pipeline in Databricks using Apache Spark, enabling distributed data processing and scalable execution.

---

## Model Evaluation
The linear regression model was evaluated using RMSE (~61), which represents approximately 12% average prediction error. This provides a quantitative measure of how closely predicted revenue matches actual revenue.

Linear regression was chosen due to the relatively small dataset and the need for interpretability, allowing clear understanding of how inputs impact revenue.

---

## Skills Learned
- Building an end-to-end data pipeline in Databricks
- Cleaning and transforming real-world retail data
- Removing sensitive information from datasets
- Combining datasets using unions and joins
- Designing and calculating business KPIs
- Using PySpark for data processing and modeling
- Building and evaluating a predictive model
- Creating visualizations to communicate insights

---

## Future Improvements
- Incorporate more historical data to improve model accuracy
- Include product-level and inventory analysis
- Add cost data to analyze profit and margins
- Implement more advanced models (e.g., Random Forest)
- Build an interactive dashboard (Power BI or Tableau)
- Automate real-time data ingestion and alerts

---

## How to Run

This project was built in Databricks using PySpark.

Run notebooks in the following order:

1. `01_cleaning.ipynb`
2. `02_build_weekly_dataset.ipynb`
3. `03_analysis_and_model.ipynb`
4. `04_reporting_tables.ipynb`

The pipeline is designed to run on a scheduled weekly basis.

---