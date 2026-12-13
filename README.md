
# WhatIf — Business Decision Engine

**Author:** Salome Sulamanidze  
**Course:** INFOSCI 102 - Final Project  

Make sure to turn of VPN when running it

## Project Overview

WhatIf is an interactive business decision-support platform designed to help entrepreneurs and businesses make more informed decisions without having to risk real money by immediately implementing new strategies.

The application allows users to simulate different financial strategies, identify potentially cheaper suppliers, discover Instagram influencers for marketing collaborations, and compare their prices with competitors.

WhatIf is not designed exclusively for resellers. It can be useful for any business that purchases products, raw materials, ingredients, packaging, or equipment online, wants to find someone to promote its business, or simply wants to experiment with different business strategies before implementing them in real life.

The main objective of WhatIf is to combine financial calculations, algorithmic optimization, artificial intelligence, and external data into one accessible platform.

## Main Features

### 1. Strategy Simulator

The Strategy Simulator allows users to explore different ways of reaching a desired monthly profit.

**Inputs:**
- Selling price per product
- Cost per product
- Monthly sales volume
- Fixed monthly expenses
- Target monthly profit
- Maximum acceptable price increase
- Maximum acceptable cost reduction
- Maximum acceptable sales increase

**Outputs:**
- Current monthly revenue
- Current monthly profit
- Gross profit margin
- Up to five recommended business strategies
- Projected profit for each strategy
- Weighted risk scores
- Profit comparison chart
- Downloadable CSV and PDF reports

The simulator uses a grid-search algorithm to evaluate combinations of price increases, cost reductions, and sales increases in increments of five percentage points.

Only combinations that achieve the user's target profit are retained. These combinations are ranked according to a weighted risk score.

### 2. Smart Sourcing — AI Supplier Finder

The Smart Sourcing feature helps businesses discover wholesale products and potentially reduce their purchasing costs.

Users can search for products on:
- 1688
- Alibaba
- Both marketplaces

The application uses the Qwen2.5:3b language model through Ollama to understand the requested product and generate optimized search queries in English and Chinese.

Apify retrieves actual marketplace listings, after which the AI evaluates whether each listing genuinely matches the requested product.

For example, when a user searches for a smartphone, the application should exclude phone cases, chargers, and charging cables. However, if the user specifically searches for charging cables, those products should be accepted.

This approach is not restricted to a predefined list of products or industries.

Relevant products are ranked by their advertised prices after currency conversion.

**Inputs:**
- Product name
- Preferred marketplace
- Currency

**Outputs:**
- Product name
- Marketplace
- Advertised price
- Converted price
- Minimum order quantity, when available
- Supplier information, when available
- Direct product link

### 3. Instagram Influencer Finder

This feature helps businesses discover potential influencers and content creators for marketing collaborations.

**Inputs:**
- Target city
- Industry or niche

**Outputs:**
- Influencer name
- Instagram username
- Profile picture
- Follower count
- Engagement rate, when available
- Public contact information or Instagram direct messaging option
- Profile biography
- Instagram profile link

The application retrieves public Instagram profile information through Apify and ranks potential creators based on engagement and follower count.

An important limitation is that this feature specifically searches Instagram. Therefore, searching for influencers in mainland China may produce limited or less representative results because Instagram is restricted there.

Although the project was developed in China, its intended audience includes businesses operating internationally, particularly in markets where Instagram is widely used.

Chinese social media platforms such as Douyin and Xiaohongshu are not currently supported.

### 4. Competitor Analysis

The Competitor Analysis feature allows businesses to compare their current selling price with a competitor's price.

**Inputs:**
- Competitor name
- Competitor's selling price

**Outputs:**
- Absolute price difference
- Percentage price difference
- General strategic suggestions

The competitor's price is entered manually.

### 5. International Currency and Inflation Data

WhatIf supports multiple countries and currencies.

Exchange rates are retrieved through ExchangeRate-API, allowing wholesale prices to be displayed in the user's selected currency.

The application also retrieves the latest available annual inflation data for the selected country through the World Bank API.

Inflation is displayed as additional economic context.

## Example Usage

Imagine a coffee shop with the following monthly business metrics:

| Metric | Value |
|---|---:|
| Selling price per coffee | 5 GEL |
| Cost per coffee | 2 GEL |
| Monthly sales | 1,000 |
| Fixed monthly expenses | 1,500 GEL |
| Current monthly profit | 1,500 GEL |
| Target monthly profit | 2,500 GEL |

WhatIf can evaluate different combinations of price increases, cost reductions, and sales growth to identify possible strategies for achieving the target.

The business can then use Smart Sourcing to search for cheaper coffee beans or packaging supplies and the Influencer Finder to discover local creators who could promote the coffee shop.

This allows users to explore both potential strategies and practical ways of implementing them.

## Technologies Used

- Python
- Streamlit
- Pandas
- FPDF2
- Requests
- Apify
- Ollama
- Qwen2.5:3b
- World Bank API
- ExchangeRate-API
- HTML and CSS

## Project Structure

- `app.py` — User interface, visualizations, and report generation.
- `simulator.py` — Financial calculations, grid-search optimization, and risk scoring.
- `ai_tools.py` — AI integration, supplier search, influencer discovery, currency conversion, and inflation data.
- `background.jpg` — Application background image.
- `requirements.txt` — Python dependencies and their versions.
- `.streamlit/` — Streamlit configuration.
- `REPLICATION.md` — Detailed installation and replication instructions.
- `AI_DISCLOSURE.md` — AI usage and external resources disclosure.

## Running the Application

After installing the required dependencies, configuring an Apify API token, and starting Ollama with the Qwen2.5:3b model installed, run:

    python -m streamlit run app.py

Detailed setup instructions are available in REPLICATION.md

## Limitations

- Financial simulations are based on user-defined assumptions and do not guarantee real-world outcomes.
- Risk scores are based on heuristic weights.
- Advertised wholesale prices may exclude shipping, taxes, customs duties, and other purchasing expenses.
- Influencer information depends on publicly available Instagram data.
- The local AI model requires Ollama to be running.

## AI Usage

Artificial intelligence was used during the development of WhatIf and is also integrated into its supplier-search functionality.

A detailed disclosure of AI assistance, external libraries, APIs, and other resources is available in AI_DISCLOSURE.md
