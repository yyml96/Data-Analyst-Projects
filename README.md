# Data Analyst Projects

SQL, Python and Tableau projects I worked through while learning data analysis. They follow the guided portfolio projects in **Alex The Analyst's Data Analyst Bootcamp** on YouTube. The code here is my run of those projects, not original research.

## Projects

| Project | Tools | What it covers |
|---|---|---|
| [COVID data exploration](COVID%20Portfolio%20Project%20-%20Data%20Exploration.sql) | SQL Server | Joins, CTEs, temp tables, window functions (`PARTITION BY`), type conversion and a view for later visualisation. Data: `CovidDeaths.xlsx`, `CovidVaccinations.xlsx`. |
| [Tableau dashboard queries](Tableau%20Portfolio%20Project%20SQL%20Queries.sql) | SQL Server, Tableau | Aggregations that feed a COVID dashboard in Tableau. Data: `Tableau Joins File.xlsx`. |
| [Data cleaning](Data%20Cleaning%20Portfolio%20Project%20Queries.sql) | SQL Server | Cleaning the Nashville housing data set: standardising dates, filling missing addresses with a self-join, splitting address fields (`SUBSTRING`, `PARSENAME`), removing duplicates with `ROW_NUMBER()`, dropping unused columns. |
| [Movie industry analysis](Movie%20Portfolio%20Project.ipynb) | Python, pandas, seaborn | Correlation analysis of budget, gross revenue and other features, with heatmaps and scatter plots. |
| [Amazon price tracker](Amazon%20Web%20Scraper%20Project.ipynb) | Python, requests, BeautifulSoup | Scrapes a product page, appends price and date to a CSV on a schedule, and can send an email alert when the price drops. |
| [Crypto API automation](Automate%20API%20Extraction%20+%20Appending%20Data%20+%20Extra%20--%20Project.ipynb) | Python, pandas, seaborn | Pulls CoinMarketCap data on a timer, appends it to a DataFrame and charts price changes. |

## Running the Python notebooks

Secrets are read from environment variables, not stored in the notebooks:

- `CMC_API_KEY`: a free CoinMarketCap API key (crypto notebook)
- `EMAIL_APP_PASSWORD`: a Gmail app password, only needed for the optional email alert (Amazon notebook)

## Credit

Project ideas, data sets and the original walkthroughs are by [Alex The Analyst](https://www.youtube.com/@AlexTheAnalyst).
