
# Product Pipeline Visibility Dashboard

## Overview
The Product Pipeline Visibility Dashboard is designed to track product lifecycles from warehouses to store shelves. It helps identify bottlenecks, monitor delivery times, and analyze KPIs like shipping costs and profit margins.

## Features
- **Delivery Time Analysis**: Visualize delivery times and flag delays.
- **Shipping Cost Insights**: Monitor and optimize shipping expenses.
- **Profit Margin Tracking**: Analyze profitability by product and stage.
- **Customer Satisfaction Metrics**: Understand customer sentiment with KPI trends.

## How It Works
1. The Python script extracts and transforms product data, adding relevant KPIs and flags for late products.
2. The SQL scripts aggregate lifecycle data and calculate average delivery times.
3. Outputs include:
   - A visualization highlighting key KPIs.
   - Flags for late products for focused analysis.

## Files
- `updated_pipeline_dashboard_with_chart.py`: Python script for data processing and visualization.
- `pipeline_aggregation.sql`: SQL script for aggregating product lifecycle data.

## Visualization
![Product KPI Chart](product_kpi_chart.png)

---

# Getting Started
### Requirements
- Python 3.x
- Libraries: pandas, seaborn, matplotlib
- A SQL database (e.g., PostgreSQL, MySQL) for running SQL queries.

### Instructions
1. Clone the repository.
2. Run the Python script to generate insights.
3. Use the SQL queries to analyze product lifecycle data.

## Contributions
Contributions are welcome! Feel free to open an issue or submit a pull request.
