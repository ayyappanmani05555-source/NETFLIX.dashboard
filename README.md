# NETFLIX.dashboard
## 1. Project objective
The primary objective of this project is to analyze Netflix's content library using Microsoft Excel and Power BI to uncover meaningful insights about movies and TV shows. The dashboard helps users explore content distribution across countries, genres, ratings, release years, and durations while enabling interactive filtering and data-driven decision-making. This project demonstrates strong skills in data cleaning, transformation, visualization, and business intelligence reporting.

## 2. Dataset used
- <a href="https://github.com/ayyappanmani05555-source/NETFLIX.dashboard/blob/main/netfilix.csv.xlsx">Dataset<a/>

## KPIs Questions
1. What is the total number of Netflix titles available in the dataset?
2. How many unique content ratings are represented?
3. How many different genres are available on Netflix?
4. How many directors are included in the dataset?
5. How many unique cast members appear across all titles?
6. What is the total duration of all Netflix content?
7. Which content rating has the highest number of titles?
8. Which genre contains the most Netflix titles?
9. Which country has the highest number of Netflix shows and movies?
10. What is the percentage split between Movies and TV Shows?
11. How has the number of Netflix titles changed by release year?
12. Which release year recorded the highest number of titles?
13. What are the top 5 genres by total number of shows?
14. Which content rating is the least common in the dataset?
15. What insights can be derived from the distribution of Netflix content by country, genre, rating, and release year?

## 3. Project process
## Data Collection 
1. Imported the Netflix Titles dataset from a CSV file.
2. Verified data quality and identified missing values, duplicates, and inconsistent records.
## Data Cleaning (Excel)
1. Removed duplicate entries.
2. Handled null values in Director, Cast, Country, and Date Added columns.
3. Standardized date formats and text fields.
4. Created helper columns for Release Year, Added Year, Duration Category, and Content Age.
## Data Transformation (Power Query)
1. Loaded the cleaned dataset into Power BI.
2. Split multi-value fields such as Country, Genre, and Cast.
3. Converted data types appropriately.
4. Optimized the data model for better performance.
## Data Modeling
1. Built relationships between tables (where applicable).
2. Created a Calendar table for time-based analysis.
3. Designed a star-schema model to improve dashboard efficiency.
## DAX Measures

Created dynamic KPIs using DAX, including:

1. Total Titles
2. Total Movies
3. Total TV Shows
4. Average Duration
5. Content Added Per Year
6. Percentage of Movies vs TV Shows
7. Country-wise Content Count
8. Genre Distribution
9. Rating Distribution
## Dashboard Development

Designed an interactive dashboard with:

1. KPI Cards
2. Line Charts
3. Bar Charts
4. Donut Charts
5. Filled Map
6. Tree Map
7. Slicers
8. Dynamic Filters
9. Drill-down Analysis
10. Cross-filtering visuals
## Dashboard Optimization
1. Improved dashboard performance.
2. Applied professional color themes.
3. Added intuitive navigation.
4. Enhanced user experience with interactive visuals.

## 4. Dashboard Interactive
- <a href="https://github.com/ayyappanmani05555-source/NETFLIX.dashboard/blob/main/netfilix%20aypzz.csv.pbix">Dashboard View<a/>

## 5. Project Insights
## Content Distribution
1. Movies account for the majority of Netflix's content library, while TV Shows represent a smaller but steadily growing segment.
## Global Reach
1. The United States contributes the highest number of titles, followed by India, the United Kingdom, Canada, and Japan.
## Genre Analysis
1. Drama, International Movies, Comedy, and Documentaries dominate the platform, indicating strong user demand for diverse entertainment.
## Content Ratings
1. TV-MA and TV-14 are the most common maturity ratings, highlighting Netflix's focus on adult and young-adult audiences.
## Release Trends
1. Content production increased significantly after 2015, reflecting Netflix's aggressive expansion strategy and investment in original programming.
## Content Addition Trends
1. The number of titles added to Netflix grew rapidly between 2017 and 2020, demonstrating continuous platform growth.
## Duration Analysis
1. Most movies have a runtime between 80–120 minutes, while TV shows commonly span 1–3 seasons.
## Regional Insights
1. International content has grown substantially, emphasizing Netflix's strategy of producing localized content for global audiences.
## Interactive Dashboard Benefits
1. Users can instantly filter data by country, genre, release year, rating, and content type to explore personalized insights.

## Tools & Technologies
1.Microsoft Excel
2. Microsoft Power BI
3. Power Query
4. DAX (Data Analysis Expressions)
5. Data Visualization
6. Business Intelligence
7. Data Cleaning
8. Dashboard Design

## 6. Business Impact

This dashboard enables stakeholders to:

1. Understand Netflix's content portfolio at a glance.
2. Identify content trends across years and regions.
3. Evaluate genre popularity and audience preferences.
4. Analyze content growth and expansion strategies.
5. Support data-driven decisions for content acquisition and production planning.
6. Improve reporting efficiency through interactive visualizations.

## 7. Final Conclusion
The Netflix Dashboard using Excel and Power BI demonstrates how raw entertainment data can be transformed into meaningful business intelligence through effective data preparation, modeling, and visualization. By leveraging Excel for data cleaning and Power BI for advanced analytics, the dashboard provides actionable insights into Netflix's content distribution, regional expansion, genre popularity, release trends, and audience targeting. This project showcases practical expertise in data analytics, dashboard development, DAX, Power Query, and storytelling with data, making it a strong portfolio project for Data Analyst and Business Intelligence roles.
