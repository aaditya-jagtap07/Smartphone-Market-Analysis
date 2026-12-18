# 📱 Smartphone Market Analysis

## 📌 Project Overview

This project focuses on analyzing smartphone data to explore pricing patterns, brand performance, hardware specifications, and market trends.

Using Python and SQL, I performed Exploratory Data Analysis (EDA) on a dataset containing **980 smartphones and 25 features** to discover meaningful insights about the smartphone market.

## 🎯 Project Objectives

- Analyze smartphone prices across different brands.
- Understand the relationship between smartphone specifications and prices.
- Compare 5G and non-5G smartphones.
- Explore smartphone distribution across price categories.
- Identify relationships between numerical features.
- Extract meaningful insights using SQL queries.

## 🛠️ Technologies Used

- **Python** – Programming language
- **Pandas** – Data manipulation and analysis
- **NumPy** – Numerical operations
- **Matplotlib** – Data visualization
- **Seaborn** – Statistical visualization
- **SQLite** – SQL-based data analysis
- **Jupyter Notebook** – Development environment
- **GitHub** – Project hosting and version control

## 📂 Project Structure

```text
Smartphone-Market-Analysis/
│
├── Smartphone_Market_Analysis.ipynb
├── smartphones.csv
├── smartphones_cleaned.csv
└── README.md
```

## 🔍 Project Workflow

### 1. Data Loading and Exploration
- Loaded the smartphone dataset using Pandas.
- Examined dataset dimensions, data types, and statistical summaries.
- Identified missing values and duplicate records.

### 2. Data Cleaning
- Created a copy of the original dataset for cleaning.
- Handled missing values using mode and median imputation where appropriate.
- Handled structurally missing values based on smartphone features.
- Preserved records with missing ratings rather than unnecessarily deleting them.

### 3. Exploratory Data Analysis (EDA)
Performed analysis to understand:
- Smartphone price distribution.
- Average price across brands.
- Average price by RAM capacity.
- Battery capacity categories.
- 5G and NFC availability.
- Correlation between smartphone specifications and prices.

### 4. Data Visualization
Created visualizations to communicate findings:
- Average smartphone price by brand.
- Smartphone price distribution histogram.
- Price category distribution pie chart.
- RAM capacity vs. smartphone price scatter plot.
- 5G vs. non-5G price box plot.
- Correlation heatmap.

### 5. SQL Analysis
Used SQLite to perform queries such as:
- Top 10 most expensive smartphones.
- Average price by brand.
- Smartphone count by price category.
- Brands with average prices above ₹30,000.
- 5G vs. non-5G smartphone counts and average prices.
- Top 5 brands by smartphone count.
- Average price by RAM capacity.
- Highly rated smartphones below ₹30,000.
- Smartphone count by operating system.

## 📊 Key Findings

1. **Price Categories:** Mid-range smartphones represent the largest category with 349 models (35.61%).

2. **Brand Distribution:** Xiaomi has the highest number of smartphones (134), followed by Samsung (132).

3. **Premium Pricing:** Vertu has the highest average smartphone price at ₹6,50,000 in this dataset.

4. **RAM and Price:** Smartphones with 18GB RAM have the highest average price of ₹82,994.50.

5. **5G Availability:** 549 smartphones (56.02%) support 5G.

6. **5G and Pricing:** 5G smartphones have an average price of ₹43,200.49, compared with ₹18,916.53 for non-5G smartphones.

7. **NFC and Pricing:** NFC-supported smartphones have an average price of ₹55,262.22, compared with ₹17,294.79 for smartphones without NFC.

8. **Battery Capacity:** Most smartphones (541) have battery capacities between 5000 and 5999 mAh.

9. **Price Correlation:** Processor speed has the strongest positive correlation with price among the selected features (0.438).

10. **Operating Systems:** Android dominates the dataset with 923 smartphones (94.18%).

*Note: These findings describe the available dataset and should not be interpreted as representing the entire Indian smartphone market.*

## 📈 Skills Demonstrated

- Data Cleaning and Preprocessing
- Exploratory Data Analysis (EDA)
- Data Manipulation using Pandas
- Statistical Analysis
- Data Visualization
- SQL Queries and Aggregations
- Data Interpretation and Insight Generation

## 🚀 How to Run the Project

1. Clone this repository:

```bash
git clone https://github.com/aaditya-jagtap07/Smartphone-Market-Analysis.git
```

2. Navigate to the project folder:

```bash
cd Smartphone-Market-Analysis
```

3. Install the required libraries:

```bash
pip install pandas numpy matplotlib seaborn jupyter
```

4. Launch Jupyter Notebook:

```bash
jupyter notebook
```

5. Open `Smartphone_Market_Analysis.ipynb` and run the cells.

## 🔮 Future Improvements

- Perform deeper analysis of customer ratings.
- Explore additional relationships between smartphone features.
- Build a machine learning model to predict smartphone prices.
- Create an interactive dashboard using Power BI or Streamlit.
- Analyze more recent smartphone market data.

## 👨‍💻 Author

**Aaditya Jagtap**

BCA Student 

[GitHub](https://github.com/aaditya-jagtap07)

---

⭐ If you find this project useful, consider giving it a star!
