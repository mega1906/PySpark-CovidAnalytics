# COVID19 Data Analytics Pipeline using PySpark

## Overview
This project builds an endtoend data analytics pipeline using PySpark to process and analyze multiple COVID19 datasets. It covers data ingestion, cleaning, transformation, aggregation, timeseries analysis, window functions, and feature engineering to generate structured analytical outputs.

## Datasets Used
 full_grouped.csv  
 covid_19_clean_complete.csv  
 country_wise_latest.csv  
 day_wise.csv  
 usa_county_wise.csv  
 worldometer_data.csv  



## Modules

##  Module 1: Data Loading & Schema Handling
 Loaded all CSV datasets into PySpark DataFrames  
 Enabled schema inference and headers  
 Verified schema using printSchema()  
 Counted rows for validation  

**Key Functions:**  
spark.read.csv(), inferSchema, printSchema(), count()


##  Module 2: Data Cleaning
 Handled missing values in Province/State  
 Replaced null values with defaults  
 Standardized country names across datasets  
 Removed duplicate records based on Country + Date  

**Key Functions:**  
fillna(), dropDuplicates(), when(), col()



##  Module 3: Aggregation & KPI Generation
 Identified top 10 countries by confirmed cases  
 Calculated death rate for each country  
 Aggregated WHO regionwise totals  

**Key Functions:**  
groupBy(), agg(), sum(), orderBy(), limit()



##  Module 4: TimeSeries Analysis
 Analyzed daily global new cases trend  
 Calculated daily death growth percentage  
 Generated monthly case growth trends  

**Key Functions:**  
lag(), month(), window functions  



##  Module 5: Window Functions
 Ranked top 5 countries per WHO region  
 Computed daily case increase per country  

**Key Functions:**  
Window.partitionBy(), dense_rank(), lag()



##  Module 6: Join Operations
 Joined datasets from multiple sources  
 Compared confirmed and death counts  
 Calculated differences across datasets  
 Computed infection rate using population  

**Key Functions:**  
join(), derived columns using withColumn()



##  Module 7: Geographic Analysis
 Computed statewise US county distribution  
 Prepared latitudelongitude dataset  
 Aggregated geographic data for mapping  

**Key Functions:**  
groupBy(), avg(), sum()



##  Module 8: Advanced Analytics
 Calculated recovery rate for each country  
 Identified highrisk countries (Active > Recovered)  
 Detected peak dates for cases and deaths  

**Key Functions:**  
filter(), orderBy(), derived metrics  



##  Module 9: Feature Engineering
 Created severity categories based on confirmed cases  
 Categorized data into Low, Medium, High, Critical  

**Key Functions:**  
withColumn(), when()



##  Module 10: Final Pipeline & Output
 Combined all transformations into a single pipeline  
 Generated analytical datasets  
 Exported outputs in CSV and Parquet formats  

**Output Files:**
 severity_categories  
 region_summary  
 top10_confirmed  
 recovery_rates  
 geo_data  
