# Consumer Financial Protection Bureau (CFPB) Consumer Complaint Data Analysis Using Python
<img width="237" height="50" alt="logo_237x50 c7c2ba6c929f" src="https://github.com/user-attachments/assets/217e0d89-fcb1-4fcc-af6b-e5dc672b24e0" />


## 📌 Project Overview

This project performs **Exploratory Data Analysis (EDA)** on the **Consumer Financial Protection Bureau (CFPB) Consumer Complaint Database** using Python.

The main goal is to clean, preprocess, analyze, visualize, and extract meaningful insights from consumer complaint data. The analysis focuses on complaint patterns, products, companies, states, submission methods, response times, and timely responses.

## 🎯 Project Objectives

* Understand the structure and characteristics of the CFPB complaint dataset.
* Clean and preprocess the data for analysis.
* Handle missing values and duplicate records.
* Correct data types and create useful derived columns.
* Analyze complaints by product, company, state, issue, and submission method.
* Study company response time and timely response performance.
* Perform univariate, bivariate, and multivariate analysis.
* Apply statistical, GroupBy, pivot-table, and geographical analysis.
* Create meaningful visualizations to communicate important findings.
* Identify key patterns and insights from the complaint data.

## 📂 Dataset Description

The dataset used for this project is the **CFPB Consumer Complaint Database**, published by the **Consumer Financial Protection Bureau (CFPB)**.

Due to the **large size of the original dataset**, the raw dataset is **not included in this GitHub repository**.

The dataset can be accessed and downloaded directly from the official CFPB website:

🔗 **CFPB Consumer Complaint Database:**
https://www.consumerfinance.gov/data-research/consumer-complaints/

The analysis in this project uses a filtered dataset based on the selected time period to make the analysis manageable.

### Key Columns

* Date received
* Product
* Sub-product
* Issue
* Sub-issue
* Company
* State
* ZIP code
* Tags
* Submitted via
* Date sent to company
* Company response to consumer
* Timely response?
* Complaint ID

Additional derived columns were created during preprocessing and analysis, including:

* Response Time
* Day of Week
* Month
* Quarter
* Weekend
* Timely Response Indicator

> **Note:** The raw dataset is intentionally excluded from this repository because of its large file size. Users can download the required data directly from the official CFPB source above.

## 🛠️ Technologies & Libraries Used

* **Python**
* **Jupyter Notebook**
* **Pandas** – Data manipulation and analysis
* **NumPy** – Numerical operations
* **Matplotlib** – Data visualization
* **Seaborn** – Statistical visualization

## 🧹 Data Cleaning & Pre-processing

The following preprocessing steps were performed:

### 1. Handling Missing Values

Missing values were examined and handled in important columns such as:

* Tags
* Sub-issue
* State

### 2. Removing Duplicates

Duplicate complaint records were identified and removed where necessary.

### 3. Correcting Data Types

Columns were converted into appropriate data types, particularly date-related fields.

### 4. Creating Derived Columns

New columns were created to support deeper analysis, including:

* Response Time
* Day of Week
* Month
* Quarter
* Weekend
* Timely Response Indicator

### 5. Filtering Data

Relevant records were filtered to focus the analysis and improve the quality of insights.

## 📊 Aggregating Data

The project includes several aggregation analyses:

* Count complaints by Product
* Count complaints by Company
* Count complaints by State
* Count complaints by Issue
* Count complaints by Submission Method
* Count Timely and Delayed Responses
* Average Response Time by Company
* Average Response Time by Product

## 📈 Exploratory Data Analysis (EDA)

### A. Univariate Analysis

The following visualizations were created:

* Complaint Distribution by Product – Bar Chart
* Top 10 Companies by Complaints – Horizontal Bar Chart
* Complaint Distribution by State – Top 10 States
* Complaint Distribution by Submission Method
* Timely Response Status – Pie Chart
* Company Response to Consumer – Bar Chart
* Response Time Distribution – Histogram

### B. Bivariate Analysis

* Product vs Response Time – Box Plot
* Product vs Timely Response – Stacked Bar Chart
* Product vs Submission Method – Heatmap

### C. Multivariate Analysis

* Product × State × Complaint Count – Heatmap
* Product × Issue × Complaint Count – Heatmap
* Correlation of Numerical Features – Correlation Heatmap

## 📌 Statistical Analysis

Statistical analysis was performed on relevant numerical features to understand:

* Central tendency
* Data distribution
* Response-time patterns
* Variation in numerical variables
* Relationships between numerical features

## 🔎 GroupBy Analysis

GroupBy operations were used to investigate:

* Average Response Time by Day of Week
* Timely Response Rate by Product
* Timely Response Rate by Submission Method

These analyses help identify differences in response performance across categories.

## 📋 Pivot Table Analysis

Pivot-table-based analysis was performed to study:

* Weekly Product Complaint Trend

Pivot tables provide a structured way to compare complaint volumes across different categories and time periods.

## 🌍 Geographical Analysis

Geographical analysis was performed using the **State** field to understand how complaints are distributed across different states.

This helps identify states with relatively higher complaint volumes and supports regional comparison.

## 💡 Key Insights

The analysis identified several important patterns, including:

* **Dominant Product:** Credit reporting or other personal consumer reports had the highest number of complaints.
* **Major Complaint Issue:** Incorrect information on your report was one of the leading complaint issues.
* **Company with Highest Complaints:** TransUnion Intermediate Holdings, Inc. recorded the highest number of complaints in the analyzed data.
* **State-wise Variation:** Complaint volumes varied significantly across states.
* **Timely Response:** The analysis examined the proportion of complaints receiving timely responses.
* **Response Performance:** Response-time analysis showed differences across products, companies, days of the week, and submission methods.

> **Note:** The exact insight values depend on the final filtered dataset used in the notebook.

## 🏆 Project Outcomes

This project demonstrates practical skills in:

* Data loading
* Data cleaning
* Data preprocessing
* Exploratory Data Analysis
* Data aggregation
* GroupBy analysis
* Pivot-table analysis
* Statistical analysis
* Univariate analysis
* Bivariate analysis
* Multivariate analysis
* Data visualization
* Insight generation

## 📁 Project Structure

```text
CFPB-Consumer-Complaint-Analysis/
│
├── PROJECT FINAL.ipynb
├── README.md
└── .gitignore
```

### Dataset

The raw CFPB dataset is **not included in this repository** because of its large file size.

It can be downloaded from the official CFPB Consumer Complaint Database:

**https://www.consumerfinance.gov/data-research/consumer-complaints/**

After downloading the dataset, the required file can be loaded into the notebook for analysis.

## 🚀 Conclusion

The CFPB Consumer Complaint Data Analysis project provides a structured understanding of consumer complaints using Python-based data analysis techniques.

Through data cleaning, aggregation, statistical analysis, EDA, and visualization, the project identifies important patterns related to products, companies, states, complaint issues, submission methods, and response performance.

The analysis demonstrates how real-world complaint data can be transformed into meaningful information to support better understanding and decision-making.

## 👩‍💻 Project

**Project Title:** Consumer Financial Protection Bureau (CFPB) Consumer Complaint Data Analysis Using Python

**Tools:** Python | Pandas | NumPy | Matplotlib | Seaborn | Jupyter Notebook

**Project Type:** Exploratory Data Analysis (EDA)
