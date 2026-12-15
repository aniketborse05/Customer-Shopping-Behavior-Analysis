# Customer Shopping Behavior Analysis

## 1. Overview

This project focuses on analyzing customer shopping behavior to understand purchasing patterns, customer preferences, product performance, and revenue trends.

The project follows an end-to-end data analytics workflow, starting with data loading and cleaning in Python, performing Exploratory Data Analysis (EDA), executing SQL queries in MySQL, and building an interactive Power BI dashboard.

A project report and presentation are also prepared to communicate the findings and business insights.

## 2. Dataset

- Dataset: Customer Shopping Behavior
- **Total Records: 3,900
- **Data Type: Customer shopping and transaction data

The dataset includes information such as:
- Customer ID
- Age and Gender
- Item Purchased
- Product Category
- Purchase Amount
- Location
- Season
- Review Rating
- Subscription Status
- Shipping Type
- Discount Applied
- Payment Method
- Previous Purchases

## 3. Tools & Technologies

| Tool | Purpose |
|---|---|
| Python | Data loading, cleaning and analysis |
| Pandas & NumPy | Data manipulation |
| Jupyter Notebook | Python analysis and EDA |
| MySQL | Data storage and SQL analysis |
| Power BI | Dashboard and visualization |
| Microsoft Word / PDF | Project documentation |
| Gamma | Project presentation |

## 4. Project Steps

### Step 1: Data Loading
- Imported the dataset into Python using Pandas.
- Explored the dataset structure and columns.

### Step 2: Data Cleaning & EDA
- Checked missing values and duplicate records.
- Examined data types and statistical summaries.
- Explored customer demographics and purchasing patterns.

### Step 3: SQL Analysis
- Loaded the dataset into MySQL.
- Performed SQL queries using:
  - SELECT, WHERE and GROUP BY
  - Aggregate Functions
  - Subqueries
  - CASE Statements
  - Window Functions
- Analyzed revenue, discounts, customer segments, product ratings and shipping preferences.

### Step 4: Power BI Dashboard
- Connected MySQL data to Power BI.
- Created KPI cards and visualizations.
- Added interactive slicers for customer and purchase analysis.

### Step 5: Reporting & Presentation
- Prepared a project report highlighting the methodology and findings.
- Created a presentation using Gamma to communicate the project results.

## 5. Power BI Dashboard

The interactive dashboard provides insights into:

- Total Customers
- Average Purchase Amount
- Average Review Rating
- Revenue by Gender
- Revenue by Product Category
- Customer Age Group Analysis
- Subscription Status
## Dashboard Preview

![Customer Behavior Dashboard](Dashboard_Screenshot/Customer_Shopping_Dashboard.png.png)

Interactive slicers allow users to explore the data based on different categories and customer segments.

## 6. Key Results & Insights

- Male customers generated higher total revenue than female customers in the dataset.
- Gloves recorded the highest average review rating among the top five products.
- 2-Day Shipping had the highest average purchase amount among shipping types.
- Non-subscribers had a slightly higher average purchase amount than subscribers.
- Young Adults contributed the highest revenue share among the analyzed age groups.
- Customer segmentation identified Loyal, Returning and New Customer groups.

## 7. Project Structure

```text
Customer-Shopping-Behavior-Analysis/
│
├── Python/
│   └── customer_shopping_behavior_analysis.ipynb
│
├── Sql/
│   └── customer_shopping_analysis.sql
│
├── Power BI/
│   └── Customer_Shopping_Behavior_Analysis.pbix
│
├── Dashboard_Screenshot/
│   └── Customer_Shopping_Dashboard.png
│
├── Report/
│   └── Project_Report.pdf
│
└── README.md
```

## 8. How to Run

1. Clone or download this repository.
2. Install Python and Jupyter Notebook.
3. Install the required Python libraries:

   ```bash
   pip install pandas numpy matplotlib seaborn sqlalchemy pymysql
   ```

4. Download the dataset and update its file path in the notebook.
5. Run the Jupyter Notebook to perform data loading, cleaning and EDA.
6. Create a MySQL database and import the cleaned dataset.
7. Update your MySQL connection settings securely.
8. Execute the SQL queries from the `Sql` folder.
9. Open the `.pbix` file using Power BI Desktop.
10. Connect Power BI to your MySQL database and refresh the data.

## 9. Project Deliverables

- Python Jupyter Notebook
- MySQL SQL Queries
- Interactive Power BI Dashboard
- Dashboard Screenshot
- Project Report (PDF)
- Project Presentation (Gamma)

## 10. Author

Aniket Borse

Data Analytics | Python | SQL | Power BI

GitHub: [aniketborse05](https://github.com/aniketborse05)

---

This project was completed as part of my Data Analytics learning journey, demonstrating practical skills in data preparation, SQL analysis, visualization and business insight generation.
