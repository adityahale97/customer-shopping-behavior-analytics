# customer_shopping_behavior_analysis

An end-to-end data analytics project exploring 3,900 consumer purchases. This repository features Python data cleaning, PostgreSQL database migration, advanced SQL business queries, and an interactive Power BI dashboard to uncover spending patterns, customer segments, and strategic retail insights.

## 🚀 Project Pipeline & Tech Stack

1. **Data Wrangling & Feature Engineering (`Python` / `Pandas`)**:
* Cleaned and standardized 18 feature columns into clean `snake_case`.

* Handled missing data by imputing category-specific median scores for product review ratings.

* Engineered behavioral features including custom `age_group` brackets and standardized `purchase_frequency_days`.

2. Database Management & Migration (`PostgreSQL` / `SQLAlchemy`)**:
* Established a secure pipeline to stream the cleaned Pandas DataFrame straight into a PostgreSQL database.

3. Advanced Business Intelligence Queries (`SQL`)**:
* Evaluated metrics spanning revenue distribution by gender/age groups, high-spending discount consumers, discount-dependency ratios per product, and customer lifetime tier segmentation (New, Returning, Loyal).

4. Interactive Dashboarding (`Power BI`)**:
* Designed a dynamic executive dashboard tracking KPIs like total customer footprint, average purchase order values, category revenues, and demographic breakdowns.


## 📊 Key Analytical Insights

**Demographic Value Contribution:** While senior and adult cohorts steady baseline metrics, *Young Adults* pull ahead as the leading revenue-generating age bracket ($62,143 total contribution).


**Discount Vulnerability:** Items like hats, sneakers, and coats display a near 50% discount-dependency rate, signaling areas where margin controls need careful rebalancing.

**Subscription Dynamics:** Non-subscribers form the bulk of transaction volume (73%), highlighting a massive runway for conversion campaigns targeting frequent repeat buyers.


## 💡 Strategic Business Recommendations
**Incentivize Subscriptions:** Roll out tiered membership benefits to convert high-frequency non-subscribers.

**Optimize Promotional Strategies:** Restructure discount policies on high-dependency items (e.g., hats and outerwear) to safeguard profit margins without hurting volume.

**Segment-Specific Campaigning:** Direct targeted digital acquisition campaigns toward high-yield demographics (Young Adults) and streamline express-shipping logistics to capture higher basket sizes.

## 📂 Repository Structure

```text
├── data/                  # Raw and processed transactional datasets
├── notebooks/             # Python EDA and database ingestion scripts (.ipynb)
├── sql/                   # PostgreSQL analytical scripts & business queries
├── dashboard/             # Power BI layout file (.pbix) & assets
└── README.md              # Project documentation

```
