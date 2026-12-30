# 📊 Marketing Analytics Project – ShopEasy

## 📌 Project Overview

**ShopEasy** is an e-commerce business that wants to improve its marketing performance, customer engagement, conversion rates, and customer satisfaction.

Despite investing in marketing campaigns, the business is experiencing declining customer engagement and conversion rates. Management needs data-driven insights to understand customer behaviour, evaluate marketing performance, and identify areas for improvement.

This project focuses on analysing marketing data using **SQL, Python, Natural Language Processing (NLP), and Power BI** to transform raw data into actionable business insights.

The objective is to help the business make informed decisions, optimise marketing strategies, and improve the overall customer experience.

---

## 🎯 Business Objectives

The project focuses on three major business challenges:

1. **Conversion Rate Analysis:** Understand customer purchasing behaviour and identify opportunities to improve conversion rates.
2. **Customer Engagement Analysis:** Analyse views, clicks, likes, and content performance to understand how customers interact with marketing campaigns.
3. **Customer Satisfaction Analysis:** Analyse customer ratings and reviews to identify positive experiences and areas requiring improvement.

---

## 🛠️ Tools & Technologies

| Tool / Technology | Purpose |
|---|---|
| SQL Server | Data extraction, cleaning, transformation, and preparation |
| Python | Customer review analysis and data processing |
| Pandas | Data manipulation and analysis |
| NLTK | Natural Language Processing |
| VADER | Customer review sentiment analysis |
| Power BI | Interactive dashboard development |
| DAX | KPI calculations and business metrics |
| Excel / CSV | Data storage and data handling |
| GitHub | Project documentation and version control |

---

## 📂 Project Structure

```text
Marketing-Analytics-Project/
│
├── SQL/
│   ├── dim_customers.sql
│   ├── dim_products.sql
│   ├── fact_customer_journey.sql
│   ├── fact_customer_reviews.sql
│   └── fact_engagement_data.sql
│
├── Python/
│   └── customer_reviews_enrichment.py
│
├── Data/
│   └── fact_customer_reviews_with_sentiment.csv
│
├── PowerBI/
│   └── Dashboard.pbix
│
├── Presentation/
│   └── Presentation Example.pptx
│
└── README.md
```

---

## 📊 Dataset Description

The project uses multiple datasets to analyse different aspects of marketing performance.

| Dataset | Description |
|---|---|
| Customers | Contains customer-related information |
| Geography | Contains customer geographical information |
| Products | Contains product names, IDs, and prices |
| Customer Journey | Contains customer interactions across different journey stages |
| Customer Reviews | Contains customer ratings and written feedback |
| Engagement Data | Contains marketing content views, clicks, and likes |
| Calendar | Contains date-related information for time-based analysis |

### Data Modelling

The project uses a dimensional data modelling approach, separating descriptive information into dimension tables and measurable business events into fact tables.

Key tables include:

- `dim_customers`
- `dim_products`
- `fact_customer_journey`
- `fact_customer_reviews`
- `fact_engagement_data`
- `fact_customer_reviews_with_sentiment`
- `Calendar`

This structure supports analysis across customers, products, dates, marketing engagement, and customer reviews.

---

## ⚙️ Project Workflow

### 1. Data Extraction and Cleaning Using SQL

SQL Server was used to extract, clean, and prepare raw datasets for analysis.

Key activities included:

- Joining customer and geography tables.
- Creating product price categories using CASE statements.
- Identifying duplicate customer journey records using `ROW_NUMBER()`.
- Standardising text values using `UPPER()` and `REPLACE()`.
- Handling missing journey duration values using `COALESCE()`.
- Extracting views and clicks from combined engagement data.
- Preparing clean customer review and engagement datasets.

**Business Benefit:** Improved data consistency and reliability before performing analysis.

### 2. Customer Sentiment Analysis Using Python

Python was used to analyse customer review text and understand customer opinions.

Libraries used:

- Pandas
- NLTK
- VADER
- PyODBC

#### Sentiment Analysis Process

1. Connected Python to SQL Server.
2. Retrieved customer review records.
3. Applied VADER sentiment analysis to review text.
4. Generated compound sentiment scores ranging from -1 to +1.
5. Combined sentiment scores with customer star ratings.
6. Categorised reviews into five sentiment groups.
7. Exported the enriched dataset into CSV format.

#### Sentiment Categories

- Positive
- Negative
- Mixed Positive
- Mixed Negative
- Neutral

#### Sentiment Score Interpretation

| Compound Score | Interpretation |
|---|---|
| +0.05 to +1.00 | Positive |
| -0.05 to +0.05 | Neutral |
| -1.00 to -0.05 | Negative |

The sentiment categories also consider the numerical customer rating to identify mixed feedback.

**Business Benefit:** Helps identify customer dissatisfaction and understand the emotional tone of customer feedback.

### 3. Data Modelling Using Power BI

The prepared datasets were imported into Power BI.

Key activities included:

- Creating relationships between dimension and fact tables.
- Building a Calendar table using DAX.
- Organising the data model.
- Creating measures for important business KPIs.
- Implementing interactive slicers and filters.

The Calendar table supports year, quarter, month, and date-based analysis.

### 4. Dashboard Development

An interactive Power BI dashboard was developed with four analytical sections.

#### Page 1: Overview Dashboard

Provides a high-level summary of marketing performance.

Key metrics:
- Conversion Rate
- Average Customer Rating
- Views
- Clicks
- Likes

#### Page 2: Conversion Details

Focuses on customer purchasing behaviour.

Visualisations:
- Conversion Rate KPI
- Monthly Conversion Trend
- Product-wise Conversion Analysis
- Customer Journey Funnel
- Month and Product Comparison

**Objective:** Identify conversion trends and understand where customers drop off during the purchasing journey.

#### Page 3: Social Media Details

Focuses on digital marketing engagement.

Visualisations:
- Views Analysis
- Clicks Analysis
- Likes Analysis
- Monthly Engagement Trends
- Content Type Performance
- Engagement Funnel

**Objective:** Understand which content formats generate better audience engagement.

#### Page 4: Customer Review Details

Focuses on customer satisfaction and feedback.

Visualisations:
- Average Customer Rating
- Rating Distribution
- Monthly Rating Trends
- Sentiment Distribution
- Customer Review Details
- Customer-level Review Analysis

**Objective:** Understand customer opinions, identify dissatisfaction, and evaluate customer experience.

---

## 🔍 Key Business Insights

### 1. Conversion Rate Analysis

The project presentation reported the following findings:

- January recorded the highest reported monthly conversion rate of 18.5%.
- May recorded the lowest reported conversion rate of 4.3%.
- Conversion improved from 5.0% in October to 10.2% in December.
- Kayaks, Ski Boots, and Baseball Gloves were identified as high-performing products in the presentation.

**Business Recommendation:**

Investigate seasonal performance, analyse customer drop-off points, optimise the purchase journey, and evaluate product-specific marketing strategies.

### 2. Customer Engagement Analysis

Key findings reported in the project presentation:

- Views peaked in February and July.
- Views declined from August onwards.
- Blog content generated comparatively higher views.
- Click-through rate was reported as 15.37%.

**Business Recommendation:**

Improve content strategies, experiment with engaging formats, optimise calls to action, and monitor clicks in addition to views.

### 3. Customer Satisfaction Analysis

Analysis of the enriched customer review dataset identified:

- Total customer reviews: 1,363
- Average customer rating: Approximately 3.69/5
- Positive reviews: 840
- Negative reviews: 226
- Mixed-negative reviews: 196
- Mixed-positive reviews: 86
- Neutral reviews: 15

**Business Recommendation:**

Investigate recurring negative feedback, identify products requiring improvement, and monitor customer satisfaction over time.

---

## 📈 Business Impact and Recommendations

The analysis provides management with insights into areas requiring attention.

| Identified Challenge | Recommended Action | Expected Benefit |
|---|---|---|
| Declining conversion | Optimise the customer journey | Improved purchase conversion |
| Declining engagement | Refresh content strategies | Better audience interaction |
| Low click engagement | Improve calls to action | Increased click-through |
| Negative reviews | Investigate customer complaints | Improved customer experience |
| Product performance differences | Evaluate product-specific strategies | Better marketing allocation |

**Note:** These are analytical recommendations and potential business benefits. Actual revenue improvements, financial losses, and marketing ROI have not been established because complete campaign expenditure and revenue data were not available in the project dataset.

---

## 💡 Key Learnings

Through this project, I gained practical experience in:

- Working with multiple relational datasets.
- Writing SQL queries for data extraction and transformation.
- Applying window functions for duplicate identification.
- Handling missing and inconsistent data.
- Performing sentiment analysis using Python and NLP.
- Building dimensional data models in Power BI.
- Creating DAX measures and KPIs.
- Designing interactive business intelligence dashboards.
- Translating analytical findings into business recommendations.
- Communicating technical findings to business stakeholders.

---

## 🚀 How to Run This Project

### Prerequisites

Install or have access to:

- Microsoft SQL Server
- SQL Server Management Studio (SSMS)
- Python 3.x
- Power BI Desktop

### Step 1: Set Up SQL Server

1. Import the required raw datasets into SQL Server.
2. Execute the SQL scripts in the `SQL` folder.
3. Verify that the cleaned tables are created successfully.

### Step 2: Run Python Sentiment Analysis

Install the required libraries:

```bash
pip install pandas nltk pyodbc
```

Download the required VADER lexicon:

```python
import nltk

nltk.download('vader_lexicon')
```

Configure the SQL Server connection in the Python script and execute:

```bash
python customer_reviews_enrichment.py
```

The script generates the enriched customer review CSV.

### Step 3: Open the Power BI Dashboard

1. Open `Dashboard.pbix` using Power BI Desktop.
2. Configure the data source connections if required.
3. Refresh the datasets.
4. Explore the four dashboard pages.
5. Use slicers to analyse marketing performance across different dimensions.

---

## 📌 Conclusion

The ShopEasy Marketing Analytics project demonstrates how data analytics can support business decision-making.

By combining SQL, Python, NLP, and Power BI, the project transforms raw marketing information into meaningful insights related to customer conversion, marketing engagement, and customer satisfaction.

The interactive dashboard provides a consolidated view of marketing performance and helps management identify improvement opportunities.

**The ultimate goal is to move from simply collecting marketing data to making smarter, evidence-based business decisions.**

---

## 👩‍💻 Project Category

**End-to-End Data Analytics | Marketing Analytics | Business Intelligence | Customer Sentiment Analysis**

**Technologies:** SQL Server | Python | Pandas | NLTK | VADER | Power BI | DAX

**Project Type:** Portfolio Project
