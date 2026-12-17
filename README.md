# Healthcare-Data-Analysis-and-Insights-Excel

## 📌 Project Overview

The **Healthcare Data Analysis and Insights** project focuses on analyzing healthcare data to identify patterns in patient health conditions, medical histories, hospitalization details, and healthcare expenses.

The project involves data cleaning, data transformation, data integration, exploratory data analysis (EDA), and visualization using Microsoft Excel. Three different tables are combined into a single dataset using Customer ID as the common key. Pivot Tables, charts, and an interactive dashboard are used to explore relationships between health indicators and healthcare charges.

The main objective is to transform raw healthcare data into meaningful insights that can support better understanding of patient health profiles and healthcare cost patterns.

## 🎯 Project Objectives

- Clean and handle missing values in the healthcare dataset.
- Transform raw data into a structured and meaningful format.
- Combine multiple tables using Customer ID.
- Analyze patient health conditions and medical histories.
- Explore relationships between age, BMI, HbA1C, and healthcare charges.
- Identify patterns in healthcare expenses across different patient categories.
- Develop an interactive Excel dashboard to present key insights.

## 🛠️ Tools and Technologies

- **Microsoft Excel**
- VLOOKUP
- Pivot Tables and Pivot Charts
- Excel Functions and Formulas
- Data Cleaning and Transformation
- Data Visualization
- Interactive Dashboard and Slicers

## 📂 Project Workflow

### 1. Data Cleaning

- Identified and counted missing values represented by '?' in Medical Examinations and Hospitalization Details tables.
- Replaced missing month values with September.
- Filled missing year values using the average year rounded to the nearest integer.
- Handled missing values in Smoker, Hospital Tier, and City Tier columns using the most frequently occurring values (Mode).
- Handled missing State ID values appropriately.

### 2. Data Transformation

- Split customer names into Title, First Name, and Last Name.
- Converted NumberOfMajorSurgeries into numerical values.
- Checked inconsistencies in Heart Issues and Smoker columns.
- Created a new **Weight Status** column based on BMI categories:
  - Underweight
  - Normal Weight
  - Overweight
  - Obesity
- Created a new **Diabetes Status** column based on HbA1C levels:
  - Normal
  - Prediabetes
  - Diabetes
- Combined Year, Month, and Date into a Date of Birth column.
- Calculated customer age based on the dataset collection date (8 June 2023).
- Formatted healthcare charges as currency ($).

### 3. Data Integration

Combined the following three tables into a single worksheet named **Healthcare** using VLOOKUP and Customer ID as the common column.

- Customer Names
- Medical Examinations
- Hospitalization Details

The final dataset contains the necessary columns for further analysis, including customer details, BMI, HbA1C, medical history, smoking status, weight status, diabetes status, age, healthcare charges, hospital tier, city tier, and state ID.

## 📊 Data Analysis and Business Questions

The project explores the following healthcare-related questions using Pivot Tables, Pivot Charts, and other Excel visualizations.

### A. Analysis Using Pie / Donut Charts

1. What is the distribution of cancer history among smokers and non-smokers?
2. How does the total number of major surgeries and average HbA1C differ between patients with and without a history of transplants?

### B. Analysis Using Column / Bar Charts

3. How do healthcare charges vary based on different weight statuses and diabetes statuses?
4. Can you compare the average healthcare charges for each hospital tier within different states?

### C. Analysis Using Line / Scatter Plots

5. Is there any correlation between age and BMI?
6. Is there any correlation between age and HbA1C?
7. What is the relationship between age and healthcare charges?

### D. Correlation Analysis

Used Excel's CORREL function to measure the linear relationship between age and different health indicators.

| Relationship | Correlation | Interpretation |
|---|---:|---|
| Age vs BMI | 0.2739 | Weak Positive Correlation |
| Age vs HbA1C | 0.5675 | Moderate Positive Correlation |

The analysis indicates that age has a stronger positive linear relationship with HbA1C than with BMI in the given dataset.

## 📈 Dashboard Creation

Developed an interactive Excel dashboard to consolidate the key findings and visualizations from the healthcare data analysis.

**Dashboard Features:**

- Visual representation of patient health conditions.
- Comparison of healthcare charges across weight and diabetes categories.
- Analysis of hospital tiers and state-wise healthcare expenses.
- Visualization of relationships between age and health indicators.
- Interactive slicers for Weight Status and Diabetes Status.
- Dynamic filtering to explore and compare different patient categories.

## 💡 Key Skills Demonstrated

- Data Cleaning and Preprocessing
- Data Transformation
- Data Integration using VLOOKUP
- Exploratory Data Analysis (EDA)
- Pivot Table Analysis
- Data Visualization
- Correlation Analysis
- Interactive Dashboard Development
- Analytical Thinking and Problem Solving

## 🏁 Conclusion

This project demonstrates how Microsoft Excel can be used to transform raw healthcare data into meaningful information through data cleaning, transformation, analysis, and visualization.

By analyzing patient health indicators, medical histories, and healthcare expenses, the project provides insights into healthcare patterns and cost variations. The interactive dashboard makes it easier to explore the findings and compare different patient categories.

---

**Project Title:** Healthcare Data Analysis and Insights  
**Tool Used:** Microsoft Excel  
**Project Category:** Data Analytics  
**Dataset:** Healthcare Dataset
