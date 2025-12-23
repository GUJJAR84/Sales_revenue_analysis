# 🚀 Quick Start Guide

Get up and running with the E-Commerce Sales Analysis project in 5 minutes!

## Prerequisites

- Python 3.8 or higher
- pip (Python package manager)
- Git (optional, for cloning)

## Installation Steps

### Step 1: Get the Code

**Option A: Clone with Git**
```bash
git clone https://github.com/your-username/ecommerce-sales-analysis.git
cd ecommerce-sales-analysis
```

**Option B: Download ZIP**
1. Click the green "Code" button on GitHub
2. Select "Download ZIP"
3. Extract the ZIP file
4. Navigate to the extracted folder

### Step 2: Set Up Python Environment (Recommended)

Create a virtual environment:

```bash
# Windows
python -m venv venv
venv\Scripts\activate

# macOS/Linux
python3 -m venv venv
source venv/bin/activate
```

### Step 3: Install Dependencies

```bash
pip install -r requirements.txt
```

This will install:
- pandas
- numpy
- matplotlib
- seaborn
- scikit-learn
- jupyter

### Step 4: Launch Jupyter Notebook

```bash
jupyter notebook
```

Your browser will open automatically.

### Step 5: Run the Analysis

1. Navigate to `notebooks/` folder
2. Click on `analysis.ipynb`
3. Run all cells: **Cell → Run All** (or press **Shift + Enter** for each cell)

## Expected Results

After running the notebook, you'll see:

✅ **Console Output**
- Dataset overview
- Statistical summaries
- Key findings
- Business recommendations

✅ **Visualizations** (5 charts displayed inline)
- Revenue analysis
- Product performance
- Customer insights
- Revenue leakage
- Sales forecast

✅ **Generated Files**
- `outputs/01_revenue_analysis.png`
- `outputs/02_product_performance.png`
- `outputs/03_customer_analysis.png`
- `outputs/04_revenue_leakage.png`
- `outputs/05_sales_forecast.png`
- `data/cleaned_sales_data.csv`
- `docs/EXECUTIVE_SUMMARY.txt`

## Execution Time

- **Total Runtime:** ~30-60 seconds (depending on your machine)
- **Dataset Size:** 50,000+ records
- **Memory Usage:** ~50-100 MB

## Troubleshooting

### Issue: Jupyter doesn't open
**Solution:**
```bash
python -m notebook
```

### Issue: Module not found error
**Solution:**
```bash
pip install --upgrade -r requirements.txt
```

### Issue: Data file not found
**Solution:**
- Ensure you're running the notebook from the `notebooks/` directory
- Verify `data/ecommerce_sales_data.csv` exists

### Issue: Figures not displaying
**Solution:**
Add this to the first cell:
```python
%matplotlib inline
```

## What's Next?

1. **Customize the Analysis**
   - Modify parameters in the notebook
   - Add your own visualizations
   - Experiment with different models

2. **Export Results**
   - Use generated images in presentations
   - Share the executive summary
   - Customize recommendations

3. **Explore the Code**
   - Study the data cleaning process
   - Learn from the visualization techniques
   - Understand the forecasting model

## Pro Tips

💡 **Run cells incrementally** to understand each step  
💡 **Read code comments** for insights on methodology  
💡 **Modify visualizations** by changing parameters  
💡 **Export to PDF**: File → Download as → PDF  

## Need Help?

- **Documentation:** Check `/docs/README.md`
- **Issues:** Open a GitHub issue
- **Questions:** Review `CONTRIBUTING.md`

---

**Happy Analyzing! 📊**

Estimated time to first insight: **< 5 minutes** ⏱️
