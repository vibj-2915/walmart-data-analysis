# Walmart Data Analysis | End-to-End SQL + Python Project

## Project Overview

This project is an end-to-end data analysis solution built to extract business insights from Walmart sales data using **Python, SQL, and data analysis techniques**.

The workflow covers the complete analytics pipeline—from downloading raw data and cleaning it to loading databases and solving business problems using SQL queries.

This project demonstrates:

* Data Cleaning and Transformation
* Feature Engineering
* SQL Analysis and Business Insights
* Database Integration (MySQL)
* Data Pipeline Development

---

## Tech Stack

**Programming & Analysis**

* Python
* SQL

**Databases**

* MySQL

**Tools**

* VS Code
* Jupyter Notebook
* Git & GitHub
* Kaggle API

**Libraries**

* pandas
* numpy
* sqlalchemy
* mysql-connector-python

---

## Project Workflow

### 1. Environment Setup

Created a structured project environment in VS Code for efficient development and data handling.

### 2. Data Collection

Downloaded Walmart sales dataset using Kaggle API.

Dataset source:

* Walmart Sales Dataset (Kaggle)

### 3. Data Loading

Loaded raw dataset into Pandas DataFrames for processing and analysis.

### 4. Exploratory Data Analysis (EDA)

Performed initial exploration:

* Dataset structure
* Missing values
* Data types
* Statistical summaries

Methods used:

* `.info()`
* `.describe()`
* `.head()`

### 5. Data Cleaning

Performed:

* Duplicate removal
* Missing value handling
* Data type conversion
* Currency formatting
* Data validation

### 6. Feature Engineering

Created new analytical features:

**Total Amount**

```python
Total_Amount = unit_price * quantity
```

### 7. Database Integration

Loaded cleaned dataset into:

* MySQL
  
Automated:

* Table creation
* Data insertion
* Connection verification

### 8. SQL Business Analysis

Solved business questions such as:

* Revenue trends across branches
* Best-selling product categories
* Sales performance by city and payment method
* Peak sales periods
* Customer purchasing behavior
* Profit margin analysis

### 9. Documentation & Publishing

Published complete project to GitHub including:

* Jupyter Notebook
* SQL Scripts
* Dataset files
* Documentation

---

## Project Structure

```plaintext
PROJECT-WALMART
│
├── project.ipynb
├── walmart_sql.sql
├── Walmart.csv
├── walmart_clean_data.csv
├── requirements.txt
├── .gitignore
├── README.md
└── my_env1/ (ignored)
```
