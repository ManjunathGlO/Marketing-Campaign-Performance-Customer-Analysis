# 📊 Marketing Campaign Performance & Customer Analysis

An end-to-end **Data Analyst project using Python** to analyze marketing campaign performance, customer behavior, channel effectiveness, conversion rates, revenue, and return on investment (ROI).

The project uses **Pandas, NumPy, Seaborn, Matplotlib, and SciPy** to clean and analyze marketing data, perform exploratory data analysis, conduct statistical analysis, and generate actionable business insights.

---

## 🎯 Project Objective

The primary objective of this project is to evaluate marketing campaign performance and identify the factors that influence **customer engagement, conversions, revenue, and ROI**.

### Key Business Questions

* Which marketing campaign generates the highest revenue?
* Which campaign has the highest conversion rate?
* Which campaign provides the best ROI?
* Which marketing channel performs best?
* Which channels generate the most conversions?
* How does customer age affect campaign performance?
* Is customer income associated with revenue?
* What is the relationship between impressions, clicks, and conversions?
* Which customer segments generate the most revenue?
* Are differences in revenue between channels statistically significant?

---
## Topics to analyze
1. Campaign Performance
- Campaign-wise conversions
- Conversion rate
- Revenue generated
- ROI
2. Customer Analysis
- Age groups
- Income levels
- Customer spending
- Customer segments
3. Channel Analysis
- Social Media
- Email
- Search
- Display
- Other channels
4. Campaign Comparison
- Which campaign has the highest conversion rate?
- Which campaign generates the most revenue?
- Which channel has the best ROI?
5. Statistical Analysis
- Mean, median, standard deviation
- Correlation
- Distribution analysis
- Outlier detection
- A/B campaign comparison
6. Seaborn Visualizations
- barplot()
- countplot()
- histplot()
- boxplot()
- scatterplot()
- lineplot()
- heatmap()
- pairplot()

---
## 🛠️ Tools & Technologies

| Tool / Library       | Purpose                                        |
| -------------------- | ---------------------------------------------- |
| **Python**           | Data analysis and programming                  |
| **Pandas**           | Data cleaning, transformation, and aggregation |
| **NumPy**            | Numerical calculations                         |
| **Seaborn**          | Statistical data visualization                 |
| **Matplotlib**       | Data visualization                             |
| **SciPy**            | Statistical testing                            |
| **Jupyter Notebook** | Interactive analysis                           |

---

## 📂 Dataset

The dataset contains marketing campaign and customer-level information.

### Dataset Columns

| Column                   | Description                                    |
| ------------------------ | ---------------------------------------------- |
| `Campaign`               | Marketing campaign name                        |
| `Channel`                | Marketing channel used                         |
| `Customer_ID`            | Unique customer identifier                     |
| `Age`                    | Customer age                                   |
| `Income`                 | Customer income                                |
| `Impressions`            | Number of times an advertisement was displayed |
| `Clicks`                 | Number of advertisement clicks                 |
| `Conversions`            | Number of successful conversions               |
| `Revenue_per_Conversion` | Revenue generated per conversion               |
| `Cost_per_Impression`    | Marketing cost per impression                  |

---

## 🔄 Project Workflow

```text
Raw Marketing Data
        ↓
Data Loading
        ↓
Data Understanding
        ↓
Data Quality Assessment
        ↓
Data Cleaning
        ↓
Feature Engineering
        ↓
Exploratory Data Analysis
        ↓
Campaign Analysis
        ↓
Channel Analysis
        ↓
Customer Segmentation
        ↓
Statistical Analysis
        ↓
Business Insights
        ↓
Recommendations
```
## Dataset details
- 1,510 rows — includes 1,500 generated records + 10 duplicates for cleaning practice
- 10 columns
- Missing values intentionally included for data-cleaning practice
- 5 marketing campaigns
- 5 marketing channels
-  Customer demographics
- Impressions, clicks, conversions
- Revenue per conversion
- Cost per impression
---
## Columns
- Campaign
- Channel
- Customer_ID
- Age
- Income
- Impressions
- Clicks
- Conversions
- Revenue_per_Conversion
- Cost_per_Impression

---

## 🧹 Data Cleaning

The following data-quality checks were performed:

* Inspected dataset dimensions
* Checked column names and data types
* Identified missing values
* Calculated missing-value percentages
* Detected duplicate records
* Removed duplicate records
* Handled missing numerical values using median imputation
* Handled missing categorical values using mode imputation
* Validated the cleaned dataset

---

## ⚙️ Feature Engineering

Several business metrics were created from the raw data.

### Revenue

```python
df["Revenue"] = (
    df["Conversions"] *
    df["Revenue_per_Conversion"]
)
```

### Marketing Cost

```python
df["Marketing_Cost"] = (
    df["Impressions"] *
    df["Cost_per_Impression"]
)
```

### Click-Through Rate (CTR)

```python
df["CTR"] = (
    df["Clicks"] /
    df["Impressions"]
) * 100
```

### Conversion Rate

```python
df["Conversion_Rate"] = (
    df["Conversions"] /
    df["Clicks"]
) * 100
```

### ROI

```python
df["ROI"] = (
    (
        df["Revenue"] -
        df["Marketing_Cost"]
    )
    / df["Marketing_Cost"]
) * 100
```

---

# 📊 Exploratory Data Analysis

## 1. Campaign Performance Analysis

Campaign-level performance was evaluated using:

* Revenue
* Marketing cost
* Clicks
* Conversions
* CTR
* Conversion rate
* ROI

This helps identify which campaigns generate the strongest business outcomes.

---

## 2. Marketing Channel Analysis

Marketing channels were compared based on:

* Total revenue
* Total conversions
* CTR
* Conversion rate
* Marketing cost
* ROI

This analysis helps determine where marketing investment should be prioritized.

---

## 3. Customer Age Analysis

Customer age distribution was analyzed using:

* Histograms
* KDE plots
* Age-group segmentation

Age groups were created to compare customer engagement and revenue contribution.

```text
18–25
26–35
36–45
46–55
56+
```

---

## 4. Customer Income Analysis

Customer income was analyzed to understand whether higher-income customers contribute more revenue.

Income segments were created:

```text
Low Income
Middle Income
High Income
Very High Income
```

---

## 5. Clicks vs Conversions

A scatter plot was used to examine the relationship between advertisement clicks and conversions.

This helps determine whether increased engagement translates into successful conversions.

---

## 6. Impressions vs Clicks

The relationship between advertisement impressions and clicks was analyzed to understand campaign engagement.

---

## 7. Revenue Analysis

Revenue was analyzed across:

* Campaigns
* Marketing channels
* Age groups
* Income segments

This identifies the customer groups and marketing strategies contributing most to revenue.

---

## 8. ROI Analysis

ROI was calculated to evaluate the financial effectiveness of campaigns and marketing channels.

The analysis compares:

```text
Revenue Generated
        vs
Marketing Cost
```

---

# 📈 Visualizations

The project uses **Seaborn and Matplotlib** to create:

* Campaign revenue bar charts
* Campaign conversion-rate charts
* Campaign ROI charts
* Channel revenue analysis
* Channel ROI analysis
* Customer age distributions
* Income distributions
* Revenue distributions
* Clicks vs conversions scatter plots
* Impressions vs clicks scatter plots
* Campaign-channel heatmaps
* Box plots for outlier detection
* Correlation heatmaps
* Pair plots

---

# 📐 Statistical Analysis

Statistical techniques were used to support data-driven conclusions.

### Descriptive Statistics

Analyzed:

* Mean
* Median
* Standard deviation
* Minimum
* Maximum
* Quartiles

### Correlation Analysis

A correlation matrix was created to analyze relationships between:

* Impressions
* Clicks
* Conversions
* Revenue
* Marketing cost
* CTR
* Conversion rate
* ROI
* Customer income
* Customer age

### T-Test

An independent two-sample t-test was used to compare revenue between two marketing channels.

The hypothesis was evaluated using:

```text
Significance Level = 0.05
```

If:

```text
p-value < 0.05
```

the revenue difference is considered statistically significant.

---

# 💡 Key Business Insights

The analysis is designed to identify insights such as:

* Highest-revenue marketing campaign
* Highest-ROI campaign
* Highest-converting campaign
* Best-performing marketing channel
* Most profitable customer segment
* Relationship between clicks and conversions
* Relationship between impressions and clicks
* Customer age groups contributing the most revenue
* Income segments generating the highest revenue
* Potential outliers in campaign performance

---

# 📌 Business Recommendations

Based on the analytical findings, businesses can:

### 1. Optimize Marketing Budget

Allocate more budget to campaigns and channels demonstrating strong **ROI and conversion rates**.

### 2. Improve Low-Performing Campaigns

Investigate campaigns with low conversion rates and high marketing costs.

### 3. Target High-Value Customers

Use customer income and behavioral segments to create targeted marketing campaigns.

### 4. Improve Conversion Funnel

Monitor the relationship between:

```text
Impressions → Clicks → Conversions
```

to identify where customers are being lost.

### 5. Optimize Channel Strategy

Prioritize channels that deliver strong combinations of:

* Revenue
* Conversion rate
* ROI

### 6. Use Data-Driven Customer Segmentation

Customize campaigns based on customer demographics and purchasing behavior.

---

# 📁 Project Structure

```text
Marketing-Campaign-Analysis/
│
├── Dataset/
│   ├── marketing_campaign.csv
│   └── marketing_campaign_cleaned.csv
│
├── Notebook/
│   └── marketing_campaign_analysis.ipynb
│
├── Images/
│   ├── campaign_revenue.png
│   ├── campaign_conversion_rate.png
│   ├── campaign_roi.png
│   ├── channel_revenue.png
│   ├── channel_roi.png
│   ├── age_distribution.png
│   ├── income_distribution.png
│   ├── correlation_heatmap.png
│   └── campaign_channel_heatmap.png
│
├── requirements.txt
└── README.md
```

---

# ▶️ How to Run the Project

### 1. Clone the Repository

```bash
git clone https://github.com/yourusername/marketing-campaign-analysis.git
```

### 2. Navigate to the Project

```bash
cd marketing-campaign-analysis
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Launch Jupyter Notebook

```bash
jupyter notebook
```

Open:

```text
Notebook/marketing_campaign_analysis.ipynb
```

---

# 📦 Requirements

Create a `requirements.txt` file containing:

```text
pandas
numpy
matplotlib
seaborn
scipy
jupyter
```

Install all dependencies with:

```bash
pip install -r requirements.txt
```

---

# 🚀 Skills Demonstrated

### Data Analysis

* Data Cleaning
* Data Preprocessing
* Exploratory Data Analysis
* Feature Engineering
* Customer Segmentation
* KPI Analysis

### Statistics

* Descriptive Statistics
* Correlation Analysis
* Hypothesis Testing
* Independent T-Test
* Outlier Analysis

### Data Visualization

* Seaborn
* Matplotlib
* Bar Charts
* Line Charts
* Histograms
* Box Plots
* Scatter Plots
* Heatmaps
* Pair Plots

### Business Analytics

* Campaign Performance
* Channel Effectiveness
* Conversion Analysis
* Revenue Analysis
* ROI Analysis
* Customer Segmentation
* Marketing Optimization

---

# 🔮 Future Enhancements

Potential improvements include:

* Build an interactive **Power BI dashboard**
* Add predictive conversion modeling
* Develop customer churn/response prediction
* Perform A/B testing across campaigns
* Add time-series campaign analysis
* Implement advanced customer segmentation using clustering
* Automate campaign performance reporting

---

# 👨‍💻 Author

**Manjunath G L**

**Data Analyst**

Python | SQL | Excel | Power BI | Data Visualization

---

## ⭐ Project Highlights

This project demonstrates how **Python-based data analysis and statistical techniques can transform raw marketing data into actionable business insights** for improving campaign performance, customer targeting, and marketing ROI.

⭐ If you find this project useful, consider giving the repository a star.
