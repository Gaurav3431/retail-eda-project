# 🛒 Retail Sales — Exploratory Data Analysis (EDA)

![Python](https://img.shields.io/badge/Python-3.10-blue?logo=python)
![Pandas](https://img.shields.io/badge/Pandas-2.0-150458?logo=pandas)
![Matplotlib](https://img.shields.io/badge/Matplotlib-3.7-orange)
![Seaborn](https://img.shields.io/badge/Seaborn-0.12-4C72B0)
![Status](https://img.shields.io/badge/Status-Complete-brightgreen)

---

## 📌 Project Overview

This project performs a complete **Exploratory Data Analysis (EDA)** on a retail sales dataset of **9,500 transactions** spanning 2021–2023 across India. The goal is to extract actionable business insights from raw transactional data using Python's data analysis and visualization stack.

**Key Questions Answered:**
- Which product categories and regions drive the most revenue?
- How do discounts impact profitability?
- Are there seasonal patterns in sales?
- Which customer segments are most profitable?

---

## 📁 Project Structure

```
retail-eda-project/
│
├── data/
│   ├── retail_sales_data.csv        ← Raw dataset (9,500 rows)
│   └── summary_statistics.csv       ← Exported summary after analysis
│
├── notebooks/
│   └── retail_eda.ipynb             ← Main analysis notebook (12 steps)
│
├── images/
│   ├── 01_sales_by_category.png
│   ├── 02_regional_sales_pie.png
│   ├── 03_monthly_trend.png
│   ├── 04_discount_profit_heatmap.png
│   ├── 05_top_subcategories.png
│   ├── 06_profit_by_segment.png
│   └── 07_quarterly_by_category.png
│
└── README.md
```

---

## 🗂️ Dataset Description

| Column | Description |
|---|---|
| Order ID | Unique transaction identifier |
| Order Date | Date of purchase (2021–2023) |
| Ship Date | Delivery date |
| Ship Mode | Standard / Second / First Class / Same Day |
| Customer Segment | Consumer / Corporate / Home Office |
| Region | North / South / East / West |
| State | Indian state of delivery |
| City | City of delivery |
| Category | Furniture / Technology / Office Supplies |
| Sub-Category | 14 product sub-categories |
| Product Name | Individual product |
| Sales | Revenue per transaction (₹) |
| Quantity | Units ordered |
| Discount | Discount rate applied (0–0.4) |
| Profit | Net profit per transaction (₹) |

---

## 🔧 Steps Performed

| Step | Task |
|------|------|
| 1 | Import Libraries |
| 2 | Load Dataset |
| 3 | Data Cleaning — Handle nulls, remove duplicates, parse dates, feature engineering |
| 4 | Sales by Category — Bar Chart |
| 5 | Regional Distribution — Pie Chart |
| 6 | Monthly Sales Trend — Multi-year Line Chart |
| 7 | Discount vs Profit — Scatter + Correlation Heatmap |
| 8 | Top 10 Sub-Categories — Horizontal Bar |
| 9 | Profit by Segment — Box Plot |
| 10 | Quarterly Sales by Category — Grouped Bar |
| 11 | Export Summary Statistics to CSV |
| 12 | Key Findings & Recommendations |

---

## 📊 Key Visualizations

### Sales by Category
![Sales by Category](images/01_sales_by_category.png)

### Monthly Sales Trend (2021–2023)
![Monthly Trend](images/03_monthly_trend.png)

### Discount vs Profit + Correlation Heatmap
![Heatmap](images/04_discount_profit_heatmap.png)

### Top Sub-Categories by Revenue
![Sub Categories](images/05_top_subcategories.png)

---

## 💡 Key Findings

| Finding | Insight |
|---------|---------|
| 📦 Technology highest revenue | Computers & Phones = 35%+ of total sales |
| 📉 Discount > 20% = Loss | Profit turns negative beyond 20% discount |
| 📅 Q4 always peaks | Festive season (Oct–Dec) drives max sales |
| 🏢 Corporate segment | Highest average order value but widest profit variance |
| 🗺️ Balanced regions | No single region dominates — even spread |

---

## ✅ Business Recommendations

1. **Cap discounts at 20%** — deeper discounts consistently result in losses
2. **Focus Q4 marketing on Technology** — highest ROI in festive season
3. **Prioritize Corporate segment** for high-value B2B deals
4. **Review Office Supplies pricing** — high discount abuse leads to thin margins

---

## ⚙️ How to Run

```bash
# 1. Clone the repo
git clone https://github.com/gaurav-kumar/retail-eda-project.git
cd retail-eda-project

# 2. Install dependencies
pip install pandas numpy matplotlib seaborn jupyter

# 3. Launch Jupyter Notebook
jupyter notebook notebooks/retail_eda.ipynb
```

---

## 🛠️ Tech Stack

| Tool | Version | Purpose |
|------|---------|---------|
| Python | 3.10+ | Core language |
| Pandas | 2.0 | Data loading, cleaning, aggregation |
| NumPy | 1.24 | Numerical operations |
| Matplotlib | 3.7 | Base charting |
| Seaborn | 0.12 | Statistical visualizations |
| Jupyter | Latest | Interactive analysis environment |

---

## 👤 Author

**Gaurav Kumar**  
Data Analyst | MIS Executive  
📧 gkp638625@gmail.com  
🔗 [LinkedIn](https://www.linkedin.com/in/gaurav-kumar-467592413)
