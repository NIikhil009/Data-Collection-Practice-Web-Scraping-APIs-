## 📁 Project Structure

Data-Collection/
├── Web Scraping/
│   ├── scraped_data/
│   │   ├── quote1.html
│   │   ├── quote2.html
│   │   └── ...
│   ├── cleaned_data/
│   │   └── life_quotes.csv
│   └── Scraping_activity.ipynb
│
├── Working With APIs/
│   ├── Practice_APIs.ipynb
│   └── data_collection.ipynb
│
└── README.md

## 1️⃣ Web Scraping (HTML → CSV)

http://quotes.toscrape.com (practice website)

## Workflow

Sent HTTP requests using requests
Handled pagination using loops
Saved raw HTML pages locally
Parsed HTML using BeautifulSoup
Extracted quote text, author, and tags
Filtered quotes based on the "life" tag
Converted extracted data into a Pandas DataFrame
Exported cleaned data to CSV

## 🌐 2️⃣ Working With APIs (JSON → DataFrame)

## APIs Practiced
CrossRef API
Stephen King Books API

## Workflow
Sent API requests using requests
Parsed JSON responses
Normalized nested JSON using pd.json_normalize
Selected relevant fields
Converted API data into structured Pandas DataFrames

## Example Fields Extracted
Publisher
Type
Page range
Publication year
Book title
ISBN

## 🛠️ Tools & Libraries Used

Python
Requests
BeautifulSoup (bs4)
Pandas
Jupyter Notebook

## Learning Outcomes
Through this repository, I practiced:

Data collection from web pages and public APIs
Pagination handling
HTML parsing
JSON normalization
Data cleaning and structuring
Preparing datasets for EDA and ML pipelines
This repository reflects my step-by-step learning approach toward Data Science & AI Engineering fundamentals.

## 🚀 Future Improvements

Advanced EDA
Data visualization
Text preprocessing (NLP basics)
Feature engineering

## 👤 Maintained By
Nikhil Koli
Learning-focused repository documenting structured progress in data collection and analysis.
