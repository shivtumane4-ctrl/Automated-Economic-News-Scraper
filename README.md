# Automated Economic News & Sentiment Scraper

An automated Python data collection pipeline designed to extract, clean, and structure real-time financial and economic news headlines for downstream NLP and econometric modeling.

## Key Features
* **Automated Data Pipeline:** Programmatically fetches and parses raw XML feeds using `BeautifulSoup` and `requests`.
* **Data Structuring:** Transforms unstructured web content into clean Pandas DataFrames with full error-handling for missing tags.
* **CSV Export:** Automatically exports structured text datasets (`Title`, `Description`, `Publish_Date`, `URL`) ready for sentiment analysis.

## Tech Stack
* Python
* BeautifulSoup4
* Requests
* Pandas
