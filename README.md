# Web Scraping and Exploratory Data Analysis -- Assignment 3

**Student:** M. Jishnu Teja\
**Roll Number:** 250200147\
**Section:** 2\
**Platform:** Google Colab\
**Language:** Python

## Project Overview

This assignment demonstrates web scraping, data collection, data
cleaning, exploratory data analysis (EDA), and data visualization using
Python. Data is collected from different public e-commerce, travel, and
rental websites. The extracted information is organized into Pandas
DataFrames, cleaned, analysed through task-based questions, and
visualized using Matplotlib.

## Tasks Covered

The notebook contains the following eight tasks:

1.  **Used Cars -- CarDekho:** Scrapes used-car listings from the
    Chennai section of CarDekho. The analysis includes car prices,
    manufacturing years, kilometres driven, model information, and
    related comparisons.
2.  **Men's Watches -- Just Watches:** Collects men's watch listings
    from the under-₹20,000 collection. The notebook analyses prices,
    brands, star ratings, and review counts.
3.  **Televisions -- Flipkart:** Scrapes television product information
    from Flipkart's smart-TV listings and analyses product prices,
    ratings, warranty details, and model information.
4.  **Hotels -- OYO:** Collects hotel listings in Chennai and examines
    hotel prices, ratings, and rating counts.
5.  **Bike Hire -- Chennai:** Extracts bike rental information and
    analyses daily rental rates.
6.  **5G Mobiles -- Flipkart:** Collects 5G mobile phone listings and
    compares prices and other available product details.
7.  **Furniture -- Secondhand Bazaar:** Scrapes second-hand furniture
    listings and analyses categories, prices, and addresses.
8.  **Best-Selling Books -- Flipkart:** Collects best-selling book
    information and analyses prices, star ratings, and rating counts.

Each task includes data extraction and a set of analysis questions.
Several tasks also create Matplotlib dashboards containing multiple
visualizations.

## Technologies and Libraries

-   **Python** -- Main programming language
-   **Requests** -- Sends HTTP requests to webpages
-   **BeautifulSoup (bs4)** -- Parses HTML and extracts webpage
    information
-   **Pandas** -- Stores, cleans, transforms, and analyses tabular data
-   **NumPy** -- Numerical operations
-   **Matplotlib** -- Charts and dashboards
-   **Regular Expressions (`re`)** -- Extracts structured values such as
    prices, years, and other text patterns
-   **Google Colab** -- Notebook execution environment

## How to Run the Notebook

1.  Open [Google Colab](https://colab.research.google.com/).
2.  Upload `250200147_M_Jishnuteja_Sec_2_assignment3_.ipynb`, or open it
    from Google Drive.
3.  Connect to a Colab runtime.
4.  Run the installation cell to install the required libraries.
5.  Execute the notebook cells in order, from top to bottom.
6.  Review the generated DataFrames, analysis results, and charts.
7.  Where prompted by the notebook, download the generated CSV files
    using the Colab download interface.

> **Important:** Run the cells in sequence because later cells use
> variables and DataFrames created in earlier cells.

## Data Processing Workflow

The notebook generally follows this workflow:

1.  Send an HTTP request to the selected webpage.
2.  Parse the returned HTML using BeautifulSoup.
3.  Identify relevant product or listing elements.
4.  Extract fields such as names, prices, ratings, dates, locations, and
    other available attributes.
5.  Create a Pandas DataFrame from the extracted records.
6.  Remove duplicate records and handle missing or invalid values where
    applicable.
7.  Convert numeric fields into appropriate data types.
8.  Answer the task-specific analysis questions.
9.  Generate charts and dashboards using Matplotlib.
10. Export datasets to CSV files.

## Output Files

The notebook contains code to export task datasets as CSV files. The
filenames used include:

  Task                 CSV output
  -------------------- --------------------------------------
  Used Cars            `FDE_Assignment3/Task1_CarDekho.csv`
  Men's Watches        `JustWatches_Men_Under_20000.csv`
  Flipkart TVs         `Flipkart_Televisions.csv`
  OYO Hotels           `OYO_Chennai_Hotels.csv`
  Bike Hire Chennai    `Bike_Hire_Chennai_Dataset.csv`
  5G Mobiles           `Flipkart_5G_Mobiles_Dataset.csv`
  Furniture            `Furniture_Dataset.csv`
  Best-Selling Books   `Best_Selling_Books_Dataset.csv`

The actual number of records and available columns depend on the webpage
response at the time the notebook is executed.

## Notes and Limitations

-   Webpage layouts and HTML element names can change. If a website
    changes its structure, the CSS selectors or extraction logic may
    need to be updated.
-   Some websites may block automated requests, return incomplete pages,
    or require JavaScript to load product information. This can affect
    the number of records extracted.
-   Prices, ratings, availability, and listings are time-sensitive and
    may differ between executions.
-   The notebook uses the information returned by the websites at
    execution time; scraped results should not be treated as permanent
    or guaranteed to be complete.
-   Run web scraping responsibly and follow each website's terms of
    service, robots.txt guidance, and applicable data-use rules.

## Conclusion

This assignment applies Python-based web scraping and exploratory data
analysis to eight real-world datasets covering cars, watches,
televisions, hotels, bike rentals, mobile phones, furniture, and books.
It demonstrates how webpage data can be extracted, structured, cleaned,
analysed, visualized, and exported for further use.
