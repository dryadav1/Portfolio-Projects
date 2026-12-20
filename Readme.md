# Portfolio-Projects

A collection of data analytics projects covering SQL, Python, Excel, Power BI, and Tableau.

## About

This repository showcases my data analytics work, including data cleaning, exploratory analysis, visualization, web scraping, and interactive dashboards. Each project demonstrates a different part of the analytics workflow — from raw data to insights.

## Projects

### SQL

| Project | Description | Skills |
|---------|-------------|--------|
| Exploratory analysis of COVID-19 deaths and vaccinations — infection rates, death counts by country and continent, rolling vaccination percentages | Joins, CTEs, temp tables, window functions, aggregate functions, views, data type conversion |
| Cleaning Nashville housing data — handling missing values, standardizing formats, breaking out address columns, removing duplicates | CTEs, SUBSTRING, REPLACE, TRIM, data normalization |
| SQL queries written to power a Tableau dashboard | Aggregations, joins, filtering for visualization |

### Python

| Project | Description | Skills |
|---------|-------------|--------|
| Web scraping Amazon product data and analyzing results | BeautifulSoup, requests, pandas, Jupyter |
| Exploratory analysis of movie data — ratings, genres, revenue trends | pandas, matplotlib/seaborn, Jupyter, EDA |
| Interactive Shiny dashboard for US housing data — median list price, home inventory, new listings by state and date range | Shiny, pandas, Plotly, reactive programming |

### Excel / Power BI / Tableau

| Project | Description | Skills |
|---------|-------------|--------|
| Power BI data model and report | Power BI, DAX, data modeling |
| Data transformation and ETL queries | Power Query, M language, data cleaning |
| DAX formulas and measures | DAX, Power BI calculations |
| Excel charts and visualizations | Excel charting, conditional formatting |
| Excel conditional formatting rules | Excel formatting, data visualization |
| Data prepared for Tableau joins demonstration | Tableau, data relationships |
| Excel data model relationships | Data modeling, lookup relationships |

### Datasets

| File | Description |
|------|-------------|
| COVID-19 death data by country and date |
| COVID-19 vaccination data by country and date |
| Raw Nashville housing data used in the SQL cleaning project |
| YouTube channel statistics globally |
| Emergency food preparation dataset |
| Binned data lists |
| Drill-down data for hierarchical reporting |

## Tech Stack

- **SQL:** SQL Server (T-SQL) — joins, CTEs, temp tables, window functions, views, stored procedures
- **Python:** pandas, NumPy, Plotly, BeautifulSoup, requests, Shiny, Jupyter Notebook
- **Excel / Power BI:** Power Query, DAX, conditional formatting, data modeling
- **Tableau:** Data connections, joins, dashboards

## Getting Started

### SQL Projects

Open any `.sql` file in SQL Server Management Studio (SSMS) or Azure Data Studio. The COVID and data cleaning projects reference the accompanying Excel datasets.

### Python Projects

```bash
# Clone the repository
git clone https://github.com/dryadav1/Portfolio-Projects.git
cd Portfolio-Projects

# Create and activate a virtual environment
python -m venv venv
source venv/bin/activate   # On Windows: venv\Scripts\activate

# Install dependencies
pip install pandas numpy plotly beautifulsoup4 requests shiny

# Run the Shiny housing app
shiny run app.py
```

Open the `.ipynb` notebooks in Jupyter:

```bash
jupyter notebook
```

### Excel / Power BI Files

Open `.xlsx` files in Excel or Power BI Desktop to explore the data models, queries, and visualizations.

## Repository Structure

```
Portfolio-Projects/
├── README.md
├── app.py                              # Shiny US Housing dashboard
├── app_starting_code.py                # Shiny app starting template
├── Amazon Web Scraper Project.ipynb    # Web scraping project
├── Movie Portfolio Project.ipynb       # Movie data analysis
├── COVID Portfolio Project.sql         # COVID-19 SQL exploration
├── Data Cleaning Portfolio Project.sql # Nashville housing data cleaning
├── Tableau Portfolio Project SQL Queries.sql
├── CovidDeaths.xlsx                    # COVID deaths dataset
├── CovidVaccinations.xlsx              # COVID vaccinations dataset
├── Nashville Housing Data for Data Cleaning.xlsx
├── Power Final Project.xlsx            # Power BI project
├── Power Query Editor.xlsx             # Power Query transformations
├── DAX.xlsx                            # DAX measures
├── Visualizations.xlsx                 # Excel visualizations
├── Conditional Formatting.xlsx         # Excel formatting examples
├── Tableau Joins File.xlsx             # Tableau joins data
├── Relationship.xlsx                   # Excel data relationships
├── Global YouTube Statistics.csv       # YouTube statistics
├── Apocolypse Food Prep.xlsx           # Emergency food prep data
└── Bins Lists.xlsx                     # Binned data lists
```

## Contact

- **GitHub:** https://github.com/dryadav1
- **LinkedIn:** https://linkedin.com/in/dryadav1275
