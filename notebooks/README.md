# Notebooks Directory

This folder contains the Jupyter notebooks for the analysis.

## Main Analysis: analysis.ipynb

### Overview
Complete end-to-end analysis of e-commerce sales data, from data loading to business recommendations.

### Notebook Structure

The notebook is organized into logical sections:

#### 📋 Setup & Introduction
- Library imports
- Visualization configuration
- Project overview

#### 1️⃣ Business Problem Framing
- Business objectives
- Stakeholder identification
- Decision context

#### 2️⃣ Data Audit & Quality Assessment
- Dataset overview
- Data type validation
- Missing value check
- Anomaly detection

#### 3️⃣ Data Cleaning & Transformation
- Returns separation
- Feature engineering (temporal features)
- Data validation

#### 4️⃣ Deep Exploratory Data Analysis

**4.1 Time-Series Revenue Analysis**
- Monthly revenue trends
- Quarterly comparisons
- Category performance
- Geographic distribution

**4.2 Product Performance Analysis**
- Top products by revenue
- Pareto analysis (80/20 rule)
- Category performance scatter plot
- Price distribution

**4.3 Customer Behavior Analysis**
- Customer lifetime value (CLV)
- Order frequency patterns
- Customer segmentation
- Revenue by segment

#### 5️⃣ Revenue Leakage Analysis
- Returns analysis over time
- Returns by category
- Sales vs Returns comparison
- Customer concentration risk

#### 6️⃣ Sales Forecasting
- Model building (Linear Regression)
- Train/test split
- Model evaluation (MAE, MAPE, R²)
- 3-month forecast
- Residuals analysis

#### 7️⃣ Key Insights & Recommendations
- Revenue performance summary
- Product insights
- Customer behavior patterns
- Strategic recommendations
- Next steps

#### 📄 Executive Summary Generation
- Auto-generates comprehensive business summary
- Saves to `docs/EXECUTIVE_SUMMARY.txt`

---

## How to Use

### Running the Notebook

1. **Prerequisites:**
   - Python 3.8+
   - Jupyter Notebook installed
   - Dependencies from `requirements.txt`

2. **Launch:**
   ```bash
   jupyter notebook
   ```

3. **Execute:**
   - Open `analysis.ipynb`
   - Run all cells: **Cell → Run All**
   - Or run cell-by-cell with **Shift + Enter**

### Expected Runtime
- **Full execution:** 30-60 seconds
- **Memory usage:** ~50-100 MB
- **Output files:** 5 PNG images + 1 TXT summary

### Outputs Generated

**Visualizations:** (saved to `../outputs/`)
- `01_revenue_analysis.png`
- `02_product_performance.png`
- `03_customer_analysis.png`
- `04_revenue_leakage.png`
- `05_sales_forecast.png`

**Data:** (saved to `../data/`)
- `cleaned_sales_data.csv`

**Documentation:** (saved to `../docs/`)
- `EXECUTIVE_SUMMARY.txt`

---

## Customization

### Modify Analysis Parameters

**Change forecast period:**
```python
# In Section 6, modify this line:
future_months = pd.DataFrame({'MonthIndex': range(len(forecast_data), len(forecast_data) + 6)})  # 6 months instead of 3
```

**Adjust customer segments:**
```python
# In Section 4.3, modify:
customer_metrics['Segment'] = pd.qcut(customer_metrics['TotalRevenue'], q=5, 
                                      labels=['Very Low', 'Low', 'Medium', 'High', 'VIP'])
```

**Change visualization colors:**
```python
# In any visualization section:
color='#YOUR_HEX_COLOR'
```

### Add New Analysis Sections

You can extend the notebook by adding:
- Additional forecasting models (ARIMA, Prophet)
- Market basket analysis
- Customer churn prediction
- Profit margin analysis
- Seasonal decomposition

---

## Cell-by-Cell Guide

**Total Cells:** ~20 cells

**Cell Types:**
- **Markdown cells:** Documentation and section headers
- **Code cells:** Analysis and visualization

**Run Order:**
- ✅ Sequential execution required
- ⚠️ Don't skip cells (variables depend on previous cells)

---

## Troubleshooting

### Common Issues

**1. Kernel dies during execution**
- Reduce dataset size for testing
- Restart kernel: **Kernel → Restart**

**2. Plots not displaying**
- Add to first cell: `%matplotlib inline`
- Check backend: `plt.get_backend()`

**3. Import errors**
- Install missing package: `pip install <package>`
- Verify requirements: `pip list`

**4. File path errors**
- Ensure notebook is in `notebooks/` folder
- Data should be in `../data/` (relative path)

**5. Out of memory**
- Close other applications
- Restart Jupyter server
- Use `del` to free variables

---

## Best Practices

✅ **Run cells sequentially** - Don't skip cells  
✅ **Clear output before committing** - Keep repo clean  
✅ **Comment your modifications** - Document changes  
✅ **Save frequently** - Ctrl+S or Cmd+S  
✅ **Restart kernel periodically** - Fresh state  

---

## Advanced Usage

### Export Options

**1. HTML Report**
```bash
jupyter nbconvert --to html analysis.ipynb
```

**2. PDF Export**
```bash
jupyter nbconvert --to pdf analysis.ipynb
```

**3. Python Script**
```bash
jupyter nbconvert --to script analysis.ipynb
```

### Automated Execution

**Run from command line:**
```bash
jupyter nbconvert --to notebook --execute analysis.ipynb --output executed_notebook.ipynb
```

---

## Performance Tips

- **Use `%%time`** at start of cells to measure execution time
- **Sample data** for testing: `df.sample(1000)` 
- **Profile memory**: Use `%memit` magic command
- **Clear variables**: `%reset` to free memory

---

## Code Quality

**This notebook follows:**
- PEP 8 style guidelines
- Clear variable naming
- Comprehensive comments
- Modular structure
- Business-focused narrative

---

## Updates & Maintenance

To update the analysis:
1. Modify cells as needed
2. Test execution
3. Clear all output
4. Save
5. Update CHANGELOG.md

---

**Happy Analyzing! 📊**

For questions about the notebook, see the main README.md or [open an issue on GitHub](https://github.com/GUJJAR84/Ecommerce_Sales_Analysis_GitHub/issues).

---

*Created by [Preet Kumar](https://github.com/GUJJAR84)*
