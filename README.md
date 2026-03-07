# Python_Web_Scrapper_P1


# Competitor Price Monitoring Automation

This project is a Python-based web scraping automation tool that extracts competitor product pricing from Furlenco and compares it with internally tracked product names. The scraper navigates dynamic product pages using Selenium and stores structured pricing data into a CSV file for analysis and benchmarking.

---

## Tech Stack
- Python
- Selenium
- WebDriver Manager
- Regular Expressions (Regex)
- CSV / File Handling

Libraries used:
selenium  
webdriver-manager  
re  
csv  
os  
random  
time  

---

## Features
- Automated browser interaction using Selenium
- Handles dynamic website content
- Automatically sets pincode location
- Extracts product name and pricing
- Supports scraping multiple product URLs
- Saves structured data into CSV format
- Uses random delays to reduce scraping detection

---

## Project Workflow
1. Launch Chrome browser using Selenium
2. Set delivery pincode location
3. Loop through product URLs
4. Extract:
   - Product name
   - Rental price
5. Clean and structure the data
6. Save results to a CSV file

Output format:
CF_NAME | FUR_NAME | PRICE | LINK

Example output:
Hugo Queen Bed | Sol Queen Bed | 899 | https://www.furlenco.com/...

<img width="2560" height="1061" alt="image" src="https://github.com/user-attachments/assets/4b1cbbbf-e062-4310-9b4f-ca9d9fa25d5b" />


---

## How to Run the Project

### 1 Install dependencies
pip install selenium webdriver-manager

### 2 Run the script
python scraper.py

---

## Output
The script generates a CSV file:

CF_vs_Furlenco.csv

Location:
Downloads Folder

---

## Use Case
This scraper can be used for:
- Competitor price monitoring
- Market pricing analysis
- Competitive benchmarking
- Dynamic pricing strategy support

---

## Future Improvements
- Add multi-competitor scraping
- Store scraped data in database instead of CSV
- Schedule automated scraping using cron jobs
- Build a dashboard for price tracking

---

## Author
Aditya Kumar  
Data Analyst | SQL | Python | Power BI
