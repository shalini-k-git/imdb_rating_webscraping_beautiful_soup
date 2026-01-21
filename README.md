# 🎬 IMDb Ratings Web Scraping using BeautifulSoup & JSON

## 📌 Project Overview
This project focuses on web scraping movie ratings data from the **IMDb Ratings page**.  
Initially, the page appeared to be **static HTML**, but only **15 rows of data** were available through direct HTML parsing.  
To overcome this limitation, the project leverages **embedded JSON data** accessed via **script nodes**, enabling extraction of the complete dataset.

---

## 🛠️ Technologies Used
- **Python**
- **BeautifulSoup (bs4)**
- **Requests**
- **JSON**
- **Pandas**

---

## 🌐 Data Source
- IMDb Ratings Page (Static HTML + Embedded JSON)

> ⚠️ Note: This project is for **educational purposes only**.

---

## 🔍 Problem Statement
- The IMDb ratings page initially loads **limited visible data (≈15 rows)**.
- Direct HTML scraping using BeautifulSoup did **not expose the full dataset**.
- The remaining data was dynamically embedded inside **JSON objects within `<script>` tags**.

---

## 🚀 Approach & Solution

### Step 1: Static HTML Scraping
- Sent HTTP requests to the IMDb page
- Parsed HTML using BeautifulSoup
- Extracted visible movie details (limited to ~15 rows)

### Step 2: Inspecting Page Source
- Analyzed `<script>` tags in the HTML
- Identified **embedded JSON data** containing complete movie listings

### Step 3: JSON Extraction
- Located the relevant `<script>` node
- Parsed JSON content using Python’s `json` module
- Navigated nested JSON structure using keys like `node` and `next`

### Step 4: Data Structuring
- Extracted fields such as:
  - Movie Title
  - IMDb Rating
  - Release Year
  - Vote Count
- Converted extracted data into a Pandas DataFrame

---

## 📊 Output
- Successfully extracted **complete IMDb ratings dataset**
- Structured and cleaned data into tabular format
- Ready for further **analysis or visualization**

---


---

## 🧠 Key Learnings
- Static HTML pages can still contain **hidden dynamic data**
- JSON embedded in script tags can be accessed without Selenium
- Understanding browser **Network & Page Source inspection** is critical for scraping
- BeautifulSoup + JSON parsing can replace heavy browser automation

---

## ✅ Future Enhancements
- Automate pagination (if applicable)
- Add error handling & retry logic
- Schedule scraping using cron or Airflow
- Store data in a database

---

## 📜 Disclaimer
This project is intended **strictly for learning and demonstration purposes**.  
Please respect IMDb’s **terms of service** and **robots.txt** when scraping.

---

## 🙌 Author
**Shalini K**

Feel free to ⭐ the repository if you find it useful!

