# 📚 Amazon Best Sellers Books Analysis

A full end-to-end data analysis project on Amazon Best Sellers Books dataset using Excel, Python, SQL, and Power BI.

## 📁 Dataset
- Books data including: Name, Author, User Rating, Reviews, Price, Year, Genre
- Total Books: **735** | Total Authors: **305** | Total Sales: **233K** | Total Reviews: **194M**

## 🔄 Data Analysis Process

| Stage | Description |
|-------|-------------|
| Data Collection | Obtained dataset and reviewed structure |
| Cleaning | Handled missing values, fixed types, removed duplicates, standardized formats |
| Analysis | Applied Python, Excel, and SQL to extract insights |
| Visualization | Built dashboards using Power BI |

## 🛠️ Tools & Steps

### Excel
- Removed rows with missing Genre, Author, Rating, and Price
- Corrected spelling mistakes in author names and genre categories
- Standardized text formatting (spaces, capitalization)
- Pivot Table Analysis: top authors by books count, total sales, genre stats, yearly trends

### Python & EDA
- Imported and cleaned dataset using Pandas
- Removed duplicates and invalid values
- Standardized Genre column (20+ spelling variants → Fiction / Non Fiction)
- Visualizations: genre distribution, rating distribution, reviews distribution, books per year, total sales per year, price vs rating, reviews vs rating, top rated books, correlation heatmap

### SQL
- Queried top authors by book count → **J.K. Rowling (42 books)**
- Identified highest total sales year → **2011 (18,028)**
- Found most reviewed book → **The Girl On The Train (79,446 reviews)**
- Most reviewed author → **J.K. Rowling (1,099,056 total reviews)**
- Classified books by rating category using CASE WHEN

### Power BI
- Average Reviews per Book
- Total Sales per Year
- Number of Books per Year
- Average Rating by Genre
- Total Sales per Author
- Top 10 Highest Rated Books

## 📊 Key Insights
- **2011** achieved the highest total sales
- **J.K. Rowling** leads in both book count and total reviews
- **Non Fiction** slightly dominates with 50.86% of books
- Top rated books all scored **5.0**
- Weak correlation between price and user rating

## 🛠️ Tech Stack
![Excel](https://img.shields.io/badge/Excel-217346?style=flat&logo=microsoft-excel&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat&logo=mysql&logoColor=white)
![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=flat&logo=powerbi&logoColor=black)

## 🔗 Connect
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/shahd-safwat-mohamed-965213262)
[![GitHub](https://img.shields.io/badge/GitHub-100000?style=flat&logo=github&logoColor=white)](https://github.com/Shahdsafwat)
