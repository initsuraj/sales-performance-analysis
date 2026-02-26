# Sales Performance Data Analytics using Python

## Project Overview

This project analyzes a retail sales dataset to identify trends, evaluate business performance, and generate actionable insights using Python. The analysis includes data cleaning, preprocessing, exploratory data analysis (EDA), visualization, and business recommendations.

---

## Objective

The objective of this project is to transform raw sales data into meaningful business insights by:

- Cleaning and preprocessing the dataset
- Performing exploratory data analysis (EDA)
- Identifying sales and profit trends
- Understanding customer purchasing behavior
- Evaluating regional and category-wise performance
- Supporting data-driven decision making

---

## Dataset

- Dataset: [Sample Superstore](https://www.kaggle.com/datasets/vivek468/superstore-dataset-final)
- Source: Kaggle
- Records: 9,994
- Features: 21

The dataset contains order information, customer details, product information, sales, profit, discounts, and shipping data.

---

## Tools Used

Programming Language
- Python

Libraries
- Pandas
- NumPy
- Matplotlib
- Seaborn

Development Environment
- Jupyter Notebook
- Visual Studio Code

Version Control
- Git
- GitHub

---

## Project Workflow

1. Import libraries
2. Load dataset
3. Understand dataset structure
4. Clean and preprocess data
5. Feature engineering
6. Exploratory Data Analysis
7. Data visualization
8. Business insights
9. Business recommendations
10. Export cleaned dataset

---

## Key Visualization

- Overall business KPIs (like total sales, profit, orders, customers)
- Sales distribution
- Monthly sales trend
- Regional sales performance
- Category-wise sales
- Profit analysis
- Top-selling products
- Customer segment analysis
- Discount vs Profit
- Correlation analysis

---

## Business Insights

- Sales peaked in November and December, indicating strong year-end demand.
- Consumer customers generated over 50% of total sales, making them the largest customer segment.
- Technology recorded the highest sales and profit, making it the best-performing category.
- Furniture generated good sales but relatively low profit, suggesting lower profit margins.
- The West region contributed the highest sales, while the South region performed the weakest.
- Higher discounts were often associated with lower profits, as shown by the negative correlation and scatter plot.
- A small number of products contributed a significant share of total revenue, with the Canon imageCLASS 2200 Advanced Copier being the top-selling product.
- Sales data is right-skewed, meaning most orders are low-value while only a few generate very high revenue.

---

## Business Recommendations

- Optimize discount policies to improve overall profitability.
- Increase marketing efforts for the Consumer customer segment.
- Expand the Technology product portfolio due to its high profitability.
- Review pricing and discount strategies for Furniture products.
- Develop targeted campaigns to improve sales in the South and Central regions.
- Maintain sufficient inventory for top-selling products, especially during year-end demand.

---

## Project Structure

Sales-Performance-Analytics/

├── data/

│ ├── SampleSuperstore.csv

│ └── cleaned_sales.csv

├── notebook/

│ └── Sales_Analysis.ipynb

├── images/

│ ├── monthly_sales.png

│ ├── sales_distribution.png

│ ├── sales_by_region.png

│ ├── sales_by_category.png

│ ├── profit_by_category.png

│ ├── top_products.png

│ ├── customer_segments.png

│ ├── discount_vs_profit.png

│ └── correlation_heatmap.png

├── README.md

└── requirements.txt

---

<!-- ## Future Improvements

- Build an interactive Power BI dashboard.
- Create a Tableau dashboard.
- Perform predictive sales forecasting.
- Develop a customer segmentation model.
- Deploy the project using Streamlit. -->