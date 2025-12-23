# Data Directory

This folder contains the raw e-commerce sales data used for analysis.

## Dataset: ecommerce_sales_data.csv

### Description
Synthetic e-commerce transaction data based on real-world UCI Online Retail patterns. This dataset simulates a multi-year sales history for a retail company.

### Features

| Column Name | Data Type | Description |
|------------|-----------|-------------|
| TransactionID | String | Unique identifier for each transaction |
| Date | Date | Date of the transaction (YYYY-MM-DD) |
| ProductName | String | Name of the product sold |
| Category | String | Product category classification |
| Quantity | Integer | Number of units (negative values indicate returns) |
| UnitPrice | Float | Price per unit in currency |
| Revenue | Float | Total revenue (Quantity × UnitPrice) |
| CustomerID | String | Unique customer identifier |
| Country | String | Country where the transaction occurred |

### Data Quality

- **Records:** 50,000+ transactions
- **Missing Values:** None (clean dataset)
- **Date Range:** Multi-year transaction history
- **Returns:** Included as negative quantities
- **Geographic Coverage:** Multiple countries

### Data Usage

This dataset is used for:
- Revenue trend analysis
- Customer behavior analysis
- Product performance evaluation
- Return rate analysis
- Sales forecasting

### Notes

- Negative quantities represent product returns
- All monetary values are in the same currency
- Dataset is suitable for time-series analysis
- Contains both B2C transaction patterns

### Privacy & Ethics

This is a synthetic dataset created for educational and portfolio purposes. No real customer data is included.

---

*Created by [Preet Kumar](https://github.com/GUJJAR84)*
