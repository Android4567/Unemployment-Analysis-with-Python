# 🇮🇳 Unemployment Analysis with Python

## 📌 Project Overview

This project performs **Exploratory Data Analysis (EDA)** on unemployment data from India to identify regional and temporal unemployment trends, with a particular focus on the impact of the **COVID-19 pandemic**.

The project was developed using **Python in Google Colab** and uses Pandas, NumPy, Matplotlib, and Seaborn for data cleaning, analysis, and visualization.

The analysis explores unemployment rates across different Indian regions, monthly trends, relationships between employment indicators, and changes in unemployment before and during the COVID-19 period.

---

## 🎯 Objectives

- Analyze unemployment trends across different regions of India.
- Identify regions with the highest average unemployment rates.
- Study monthly and time-series unemployment trends.
- Compare unemployment rates across selected states/regions.
- Analyze the relationship between unemployment, employment, and labour participation.
- Compare Pre-COVID and COVID/Post-COVID unemployment conditions.
- Present insights using clear data visualizations.

---

## 🛠️ Tech Stack

- 🐍 **Python**
- ☁️ **Google Colab**
- 🐼 **Pandas**
- 🔢 **NumPy**
- 📊 **Matplotlib**
- 📈 **Seaborn**

---

## 📂 Dataset

The project uses the **"Unemployment in India"** dataset obtained from Kaggle.

The dataset contains information about:

- Region
- Date
- Frequency
- Estimated Unemployment Rate (%)
- Estimated Employed
- Estimated Labour Participation Rate (%)
- Area

The dataset covers the period from **May 2019 to June 2020**.

---

## 🔍 Data Cleaning & Preprocessing

The following preprocessing steps were performed:

- Loaded the CSV dataset using Pandas.
- Inspected the dataset shape and structure.
- Checked data types.
- Checked for missing values.
- Removed completely empty rows.
- Removed unnecessary spaces from column names.
- Converted the `Date` column to datetime format.
- Converted numerical columns to appropriate numeric data types.
- Removed remaining invalid or missing records.

---

## 📊 Exploratory Data Analysis

The project includes analysis of:

### Regional Analysis
Calculated the average unemployment rate for each Indian region to identify areas with higher and lower unemployment.

### Monthly Analysis
Analyzed monthly unemployment trends to understand how unemployment changed over the observed period.

### Time-Series Analysis
Compared unemployment rates over time for:

- Haryana
- Delhi
- Maharashtra

### Top 10 Regions
Identified the top 10 regions with the highest average unemployment rates.

### Rural vs Urban Analysis
Examined the distribution of observations between rural and urban areas.

---

## 📈 Visualizations

The project includes the following visualizations:

- 📊 Rural vs Urban distribution
- 📊 Average unemployment rate by region
- 📈 Month-wise unemployment trend
- 📈 Time-series unemployment comparison
- 🏆 Top 10 regions with highest average unemployment
- 🔥 Correlation heatmap
- 🦠 Pre-COVID vs COVID/Post-COVID comparison
- 📉 Overall unemployment trend over time

---

## 🔥 Correlation Analysis

A correlation heatmap was created to examine relationships between:

- **Estimated Unemployment Rate (%)**
- **Estimated Employed**
- **Estimated Labour Participation Rate (%)**

This helps understand how different labour-market indicators are related to each other.

---

## 🦠 COVID-19 Analysis

The dataset covers **May 2019 to June 2020**, so it does not contain a long-term post-COVID period.

For this analysis, the data was divided into two periods:

| Period | Date |
|---|---|
| Pre-COVID | Before March 1, 2020 |
| COVID/Post-COVID | March 1, 2020 onwards |

The following indicators were compared:

- Average unemployment rate
- Estimated employment
- Labour participation rate

This comparison helps identify the immediate impact of the COVID-19 pandemic and lockdown restrictions on India's labour market.

---

## 💡 Key Insights

- Unemployment rates varied considerably across different regions of India.
- Some regions experienced significantly higher average unemployment than others.
- Unemployment showed noticeable fluctuations over time.
- A sharp increase in unemployment was observed during the initial COVID-19 period.
- Employment and labour participation also changed during the pandemic.
- The analysis demonstrates the importance of regional and temporal factors when studying unemployment.

---

## 📁 Project Structure

```text
Unemployment-Analysis-Python/
│
├── 📓 Unemployment Analysis.ipynb
├── 📊 Unemployment in India.csv
└── 📄 README.md
▶️ How to Run

This project was created using Google Colab.

Clone or download this repository.
Open Unemployment Analysis.ipynb in Google Colab.
Upload Unemployment in India.csv when prompted.
Run the notebook cells sequentially.
View the generated analysis, tables, charts, and observations.
🎓 Learning Outcomes

Through this project, I gained practical experience in:

Python programming
Pandas data manipulation
NumPy
Data cleaning and preprocessing
Exploratory Data Analysis
Time-series analysis
Data visualization
Correlation analysis
Working with real-world datasets
Interpreting data-driven insights
🏁 Conclusion

This project demonstrates how Python and data visualization techniques can be used to analyze real-world unemployment data and identify important regional, temporal, and COVID-19-related trends in India's labour market.

The analysis provides a practical example of how Exploratory Data Analysis can transform raw data into meaningful insights and support a better understanding of economic and employment trends.

👨‍💻 Project Details

Task: Task 2 — Unemployment Analysis with Python
Environment: Google Colab
Language: Python
Domain: Data Science & Exploratory Data Analysis

⭐ If you find this project useful, consider giving the repository a star!
