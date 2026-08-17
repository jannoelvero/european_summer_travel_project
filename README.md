# European Summer Travel Analytics

## Project Overview

This project analyzes travel destinations to identify suitable options for summer travel based on affordability, climate, crowd level, destination type, hotel prices, and overall summer suitability.

The analysis combines Python, MySQL, SQL, and Tableau to create a complete data analytics workflow from data preparation and exploratory analysis to database analysis and interactive visualization.

The final dataset contains 106 travel destinations with information about travel budgets, recommended travel periods, summer weather conditions, hotel prices, crowd levels, and destination characteristics.

## Business Question

The main question addressed by this project is:

**Which travel destinations provide the best combination of summer suitability, affordability, climate conditions, and manageable crowd levels?**

The analysis also explores how destination characteristics influence travel costs and summer travel conditions.

## Project Objectives

The project aims to:

1. Clean and prepare travel destination data using Python.
2. Analyze destination affordability and summer travel conditions.
3. Compare destinations based on summer suitability.
4. Evaluate travel costs using daily budgets and hotel prices.
5. Analyze summer temperature and precipitation.
6. Compare destination types and crowd levels.
7. Identify affordable destinations with favorable summer conditions.
8. Store and analyze the cleaned data using MySQL.
9. Validate key Python findings using SQL.
10. Present the main findings through an interactive Tableau dashboard.

## Dataset

The dataset contains information about 106 travel destinations.

The analytical dataset contains 26 variables covering:

* Destination name
* Country
* State or region
* Destination type
* Travel style
* Average daily budget
* Minimum recommended stay
* Maximum recommended stay
* Crowd level
* Best travel months
* Summer suitability
* Recommended traveler type
* June average temperature
* June precipitation
* June weather description
* July average temperature
* July precipitation
* July weather description
* August average temperature
* August precipitation
* August weather description
* Average three star hotel price
* Median three star hotel price
* Minimum three star hotel price
* Maximum three star hotel price
* Hotel sample size

All monetary values used in the analysis are expressed in EUR.

## Project Structure

```text
european_summer_travel_project/
│
├── data/
│   ├── raw/
│   └── clean/
│       └── european_summer_travel_enriched.csv
│
├── figures/
│
├── notebooks/
│   ├── 01_data_cleaning.ipynb
│   ├── 02_exploratory_data_analysis.ipynb
│   └── 03_sql_analysis.ipynb
│
├── sql_scripts/
│   ├── travel_analysis.sql
│   └── european_summer_travel_model.mwb
│
├── European Summer Travel.twb
├── README.md
├── .gitignore
├── config.yaml
└── pyproject.toml
```

## Analytical Workflow

The project follows a simple and reproducible analytics workflow:

```text
Raw Travel Dataset
        ↓
Python Data Cleaning
        ↓
Data Enrichment
        ↓
Clean Analytical Dataset
        ↓
Exploratory Data Analysis
        ↓
MySQL Database
        ↓
SQL Analysis
        ↓
ERD and Database Validation
        ↓
Tableau Dashboard
        ↓
Business Insights
```

## Python Analysis

Python was used for data preparation, validation, exploratory analysis, and the creation of analytical variables.

The main libraries used include:

```python
pandas
numpy
matplotlib
seaborn
mysql.connector
```

### Derived Metrics

Three important metrics were calculated during the analysis.

**Estimated Daily Cost**

```text
Average Daily Budget + Median Three Star Hotel Price
```

This provides an approximate daily travel cost combining general daily expenses with accommodation.

**Summer Average Temperature**

```text
June Temperature + July Temperature + August Temperature
---------------------------------------------------------
                            3
```

**Summer Average Precipitation**

```text
June Precipitation + July Precipitation + August Precipitation
---------------------------------------------------------------
                               3
```

These metrics were also reproduced in SQL and Tableau to maintain consistency across the project.

## Research Questions

The analysis addresses ten research questions.

### RQ1

How are destinations distributed across summer suitability categories?

### RQ2

How do travel costs differ across summer suitability categories?

### RQ3

Which High summer suitability destinations are the most affordable?

### RQ4

Which High summer suitability destinations provide favorable summer climate conditions?

### RQ5

How do crowd levels compare in terms of travel cost and summer climate?

### RQ6

Which High summer suitability destinations have Low or Medium crowd levels?

### RQ7

How do destination types compare in terms of affordability and summer climate?

### RQ8

Which destinations combine affordability, comfortable summer temperatures, and relatively low precipitation?

### RQ9

How do recommended travel months align with summer suitability?

### RQ10

Which High summer suitability destinations offer strong value below the group median estimated daily cost?

## Key Findings

### Summer Suitability

The 106 destinations are distributed as follows:

| Summer Suitability | Destinations |
|---|---:|
| Low | 73 |
| High | 18 |
| Moderate | 15 |

Most destinations in the dataset are therefore classified as Low for summer suitability.

### Cost by Summer Suitability

High suitability destinations have the highest average daily budget.

| Summer Suitability | Destinations | Average Daily Budget EUR |
|---|---:|---:|
| High | 18 | 88.72 |
| Moderate | 15 | 72.73 |
| Low | 73 | 42.30 |

This suggests that destinations considered more suitable for summer travel tend to require larger travel budgets.

### Affordable High Suitability Destinations

Several High summer suitability destinations provide comparatively low estimated daily costs.

| Destination | Estimated Daily Cost EUR |
|---|---:|
| Bangalore | 42.00 |
| Hoi An | 47.00 |
| Tawang | 48.00 |
| Spiti Valley | 54.00 |
| Bali | 59.00 |
| Leh Ladakh | 66.00 |
| Machu Picchu | 133.00 |
| Zanzibar | 133.50 |
| Prague | 188.00 |

These destinations form the main value oriented shortlist identified by the analysis.

### Crowd Level Comparison

| Crowd Level | Destinations | Average Estimated Daily Cost EUR | Average Summer Temperature C | Average Summer Precipitation MM |
|---|---:|---:|---:|---:|
| Low | 17 | 89.44 | 21.92 | 217.21 |
| Medium | 47 | 100.48 | 23.90 | 160.27 |
| High | 42 | 115.80 | 25.97 | 151.02 |

Higher crowd destinations are associated with higher average estimated daily costs in this dataset.

However, Low crowd destinations also show higher average summer precipitation.

### Destination Type Comparison

| Destination Type | Destinations | Average Estimated Daily Cost EUR |
|---|---:|---:|
| Desert | 2 | 52.50 |
| Forest | 5 | 67.50 |
| Mountain | 19 | 86.37 |
| Heritage | 25 | 92.44 |
| Beach | 22 | 92.69 |
| City | 33 | 141.70 |

City destinations have the highest average estimated daily cost.

Desert and Forest destinations appear less expensive on average, although these categories contain much smaller samples and should therefore be interpreted cautiously.

## MySQL Database

The cleaned analytical dataset was loaded into MySQL.

Database:

```sql
european_summer_travel_db
```

Main table:

```sql
travel_destinations
```

The table contains:

```text
106 rows
27 database columns
```

The additional database column is:

```text
destination_id
```

This field was created as an auto incrementing primary key.

Example:

```sql
SELECT
    destination_name,
    country,
    summer_suitability,
    median_3star_hotel_eur
FROM travel_destinations
LIMIT 10;
```

## Entity Relationship Diagram

An EER diagram was created in MySQL Workbench to document the database structure.

The current project uses one analytical table:

```text
travel_destinations
```

The primary key is:

```text
destination_id
```

The remaining fields contain destination characteristics, budget information, weather conditions, hotel pricing, crowd information, and summer suitability.

Because the project uses a single analytical dataset, the ERD focuses on documenting the table structure rather than introducing unnecessary relational tables.

## SQL Analysis

The ten research questions were reproduced using MySQL.

The SQL analysis is stored in:

```text
sql_scripts/travel_analysis.sql
```

SQL techniques used include:

```sql
SELECT
WHERE
GROUP BY
ORDER BY
COUNT
AVG
ROUND
IN
BETWEEN
IS NOT NULL
```

The SQL analysis intentionally uses clear and readable queries so the workflow can be easily understood and reproduced.

## Tableau Dashboard

The final Tableau workbook is:

`European Summer Travel.twb`

The dashboard uses the cleaned and enriched dataset:

`data/clean/european_summer_travel_enriched.csv`

### Summer Suitability Overview

Shows the distribution of destinations classified as High, Moderate, and Low summer suitability.

### High Suitability Cost

Compares the estimated daily cost of the 18 High summer suitability destinations.

### Cost vs Summer Climate

Uses a scatter plot to compare estimated daily cost and average summer precipitation.

Color represents summer suitability.

### Cost by Destination Type

Compares average estimated daily cost across City, Beach, Heritage, Mountain, Forest, and Desert destinations.

### Best Value Summer Destinations

Highlights High summer suitability destinations with estimated daily costs below the selected value benchmark.

The final shortlist includes Bangalore, Hoi An, Tawang, Spiti Valley, Bali, Leh Ladakh, Machu Picchu, Zanzibar, and Prague.

## Main Business Insights

The analysis produces several practical travel planning insights.

**Summer suitability has a cost tradeoff.**

High summer suitability destinations have a higher average daily budget than Moderate and Low suitability destinations.

**High suitability does not always mean expensive.**

Destinations such as Bangalore, Hoi An, Tawang, Spiti Valley, Bali, and Leh Ladakh combine High summer suitability with relatively low estimated daily costs.

**Cities are the most expensive destination category on average.**

City destinations have an average estimated daily cost of approximately 141.70 EUR, higher than the other destination types in the dataset.

**Crowd level and cost appear to move together.**

High crowd destinations have the highest average estimated daily cost, while Low crowd destinations have the lowest.

**Climate should be considered together with affordability.**

Some inexpensive destinations have less favorable summer temperature or precipitation conditions. Cost alone is therefore not sufficient when selecting a summer destination.

## Limitations

The project has several limitations that should be considered when interpreting the results.

Hotel prices are based on available hotel samples and may vary depending on booking dates, demand, availability, and season.

One destination, Lakshadweep, does not have a valid hotel price observation and therefore cannot be assigned a complete estimated daily cost.

Destination type sample sizes are uneven. For example, the Desert category contains only two destinations, while the City category contains 33.

Estimated daily cost is a simplified analytical metric based on average daily budget plus median three star hotel price. It should not be interpreted as an exact travel quotation.

Weather conditions are summarized using monthly averages and do not represent daily weather forecasts.

Summer suitability is a categorical variable from the analytical dataset and should be interpreted together with temperature, precipitation, cost, crowd level, and recommended travel months.

## Tools and Technologies

| Tool | Purpose |
|---|---|
| Python | Data cleaning, enrichment and analysis |
| pandas | Data manipulation and aggregation |
| NumPy | Numerical operations |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| Jupyter Notebook | Interactive analysis |
| MySQL | Relational database |
| MySQL Connector | Python to MySQL connection |
| MySQL Workbench | SQL development and ERD |
| Tableau | Interactive dashboard |
| Git | Version control |
| GitHub | Project repository |

## How to Run the Project

### 1. Clone the repository

```bash
git clone YOUR_REPOSITORY_URL
cd european_summer_travel_project
```

### 2. Install the project dependencies

Using the project's Python environment, install the dependencies defined in:

```text
pyproject.toml
```

### 3. Run the notebooks in order

```text
01_data_cleaning.ipynb
02_exploratory_data_analysis.ipynb
03_sql_analysis.ipynb
```

### 4. Create the MySQL database

```sql
CREATE DATABASE european_summer_travel_db;
```

### 5. Run the SQL analysis

Use:

```text
sql_scripts/travel_analysis.sql
```

in MySQL Workbench after the cleaned data has been loaded into the database.

### 6. Open the Tableau workbook

Open the Tableau workbook and connect it to the cleaned project dataset if Tableau requests a new data source location.

## Conclusion

This project demonstrates an end to end data analytics workflow combining Python, SQL, database design, exploratory data analysis, and Tableau.

The results show that selecting a summer travel destination involves several tradeoffs. Destinations with strong summer suitability are generally more expensive, but several locations provide a favorable balance between cost and summer conditions.

The final shortlist demonstrates that relatively affordable summer travel options remain available when destination suitability, climate, crowd level, and accommodation costs are evaluated together rather than independently.

The project also demonstrates how the same analytical questions can be investigated across Python, SQL, and Tableau while maintaining consistent definitions and calculations.# european_summer_travel_project