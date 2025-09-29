# 📊 Yelp Business Reviews Analysis (Python + SQL + Snowflake + AWS S3)

An end-to-end data pipeline project that processes and analyzes Yelp business and review data. The workflow covers data preprocessing in Python, cloud storage with AWS S3, data warehousing in Snowflake, SQL-based analytics, and sentiment analysis for actionable insights.

---

## 🚀 Project Workflow

1. **Data Preprocessing (Python)**
   - Parsed the large Yelp JSON dataset.
   - Split it into smaller, structured chunks for efficient ingestion.
   - Performed cleaning and formatting for consistency.

2. **Cloud Storage (AWS S3)**
   - Uploaded processed files to Amazon S3 for scalable, cost-effective storage.

3. **Data Warehousing (Snowflake)**
   - Loaded data from S3 into Snowflake staging tables using `COPY INTO`.
   - Created normalized Snowflake tables for businesses and reviews.

4. **Data Analytics (SQL on Snowflake)**
   - Developed SQL queries to explore and analyze business & review data.
   - Extracted insights such as:
     - Top-rated businesses
     - Customer behavior trends
     - Popular categories

5. **Sentiment Analysis (Python UDF in Snowflake)**
   - Implemented a **Snowflake Python UDF** with TextBlob.
   - Classified reviews as **positive**, **negative**, or **neutral**.
   - Integrated sentiment results back into Snowflake for combined analytics.

---

## 🧠 Skills & Tools

- **Python** → JSON parsing, data cleaning, sentiment analysis  
- **AWS S3** → Cloud storage for scalable data handling  
- **Snowflake** → Data warehousing, staging, Python UDFs  
- **SQL** → Data modeling and analytical queries  
- **End-to-End Data Pipeline** → From raw ingestion to business insights  

---

## 📂 Repository Contents

| File | Description |
|------|-------------|
| `split_yelp_json.py` | Splits and preprocesses Yelp review JSON files for faster ingestion. |
| `01_create_business_table.sql` | Creates the `yelp_businesses` Snowflake table and loads data from S3. |
| `02_create_reviews_table.sql` | Creates the `yelp_reviews` Snowflake table, loads review data, and links with sentiment results. |
| `03_sentiment_udf.sql` | Defines a **Snowflake Python UDF** for sentiment classification using TextBlob. |
| `04_analysis_queries.sql` | Contains 10+ Snowflake SQL queries for extracting insights from the dataset. |

---

## 📌 Key Features

- ✅ End-to-end **ETL pipeline** (Python → S3 → Snowflake → Analytics)  
- ✅ Handles **large JSON datasets** efficiently  
- ✅ **Cloud-native** (AWS + Snowflake)  
- ✅ **SQL-driven insights** on real-world Yelp data  
- ✅ **Sentiment analysis** integrated into Snowflake  

---
