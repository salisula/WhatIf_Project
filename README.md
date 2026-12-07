# WhatIf - Business Decision Engine

**INFO SCI 102 Final Project**  
**Author:** Salome Sulamanidze

## Project Overview
WhatIf is a comprehensive, web-based decision engine designed for small business owners (like cafe or shop owners). Users input their current business metrics and a financial goal, and the application calculates the safest, most profitable strategies to reach that goal. 

To help users practically execute these strategies, the app includes AI-powered tools and live API integrations to find cheaper suppliers and local social media influencers.

## Features
1. **Strategy Simulator:** Uses a grid-search algorithm to test hundreds of combinations of price increases, cost cuts, and sales increases. It filters for the user's goal and ranks the strategies by a custom "Risk Score" to prioritize the safest options.
2. **AI Price Finder:** Connects to the Apify API to scrape global wholesale markets (like 1688/Alibaba) for the cheapest product suppliers. It automatically converts prices to the user's local currency using live exchange rates.
3. **AI Influencer Finder:** Identifies local social media creators (Instagram/TikTok) based on the user's city and niche. It extracts profile photos, follower counts, and contact emails to help with marketing outreach.
4. **Competitor Mockup:** Allows the user to input a competitor's price and instantly generates a strategy tip on how to position themselves in the market.
5. **PDF Report Generation:** Users can download a formatted PDF report of their business metrics and recommended strategies.

## Tech Stack
*   **Language:** Python 3.11
*   **Frontend Framework:** Streamlit (100% pure Python UI)
*   **Data Processing:** Pandas
*   **External APIs:** Apify (Web Scraping), DuckDuckGo Search, World Bank (Inflation), Open ER API (Exchange Rates)
*   **PDF Generation:** fpdf2

## How to Run Locally
1. Clone this repository.
2. Install the required packages:
   ```bash
   pip install -r requirements.txt