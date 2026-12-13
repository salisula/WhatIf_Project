
# AI Use and External Resources Disclosure

## 1. Overview

Artificial intelligence and external resources were used throughout the development of WhatIf.

AI was used both as a development assistant and as a functional component of the application itself.

The purpose of this document is to transparently disclose the tools, resources, generated code, external data, and assistance used during the development process.

## 2. AI Tools Used During Development

### ChatGPT — OpenAI

Website:

https://chatgpt.com/

ChatGPT assisted with:

- Project planning and brainstorming.
- Organizing the application structure.
- Learning about streamlit.
- Brainstorming different financial calculations.
- Brainstorming risk scoring calculations.
- Asking about bugs in programming errors and learning from them.
- Integrating external APIs.
- Finding the best and cheap Instagram Influencer Finder rescourses.
- Brainstorming how to improving marketplace search accuracy.
- Integrating Ollama and Qwen.
- Helping with writing to explain better my project.

I used ChatGPT as a programming and learning assistant throughout the development of WhatIf. It helped me understand programming concepts, explore different implementation approaches, generate and revise code, integrate external APIs, and troubleshoot technical issues.

Throughout this process, I made decisions about the application's functionality, tested different implementations, identified problems, and refined the application based on the results. I also used AI explanations to better understand the algorithms and technologies implemented in the project.

### ChatGPT Image Generation

An AI-generated dark-blue technological background image was used for the visual appearance of the application.
The resulting image is included in the project as background.jpg.

### Ollama and Qwen2.5:3b

Ollama:
https://ollama.com/

Model:
https://ollama.com/library/qwen2.5:3b

Model repository:
https://github.com/QwenLM/Qwen2.5

Model version:
    qwen2.5:3b

Qwen is directly integrated into the final application.

The model is used to:

1. Interpret the user's requested product.
2. Generate optimized English search queries.
3. Generate optimized Simplified Chinese search queries.
4. Analyze retrieved marketplace listings.
5. Identify relevant products.
6. Exclude unrelated products and accessories.
7. Return structured JSON responses that can be processed by Python.

The model runs locally through Ollama.
The pretrained model weights were downloaded rather than trained as part of this project.

## 3. Development of AI-Powered Product Filtering

One of the main technical challenges encountered during development was the accuracy of marketplace product searches.

Initially, the supplier finder retrieved marketplace listings and sorted them directly by price, but this caused a problem because inexpensive accessories could appear before the actual requested products.

For example, searching for a phone could return phone charging cables instead of phones.
Since manually defining products and accessories would limit the application to predefined categories and would not be practical for businesses searching for arbitrary products, I decided to use a language model capable of interpreting product descriptions across different industries.The final implementation uses Qwen2.5:3b through Ollama.

The final supplier-search process consists of the following steps:

1. The user enters a product name.
2. Qwen interprets the request.
3. Qwen generates English and Chinese search queries.
4. Apify retrieves actual marketplace listings.
5. Qwen evaluates the relevance of the retrieved listings.
6. Python validates and processes the structured AI response.
7. Irrelevant listings are removed.
8. Product prices are converted into the selected currency.
9. Duplicate listings are removed.
10. Matching products are ranked by price.

The AI does not generate fictional suppliers or determine the final price ranking.

The supplier data is retrieved from external marketplaces, while currency conversion and price sorting are performed using Python.

## 4. Financial Algorithm and AI Usage

The financial simulator does not use a language model to predict business profits, they are performed using deterministic Python functions.

The optimization process uses a grid-search algorithm that evaluates combinations of price increases, cost reductions, and sales increases.

The risk score uses the following weights:

- Price increase: 1.5
- Sales increase: 1.2
- Cost reduction: 1.0

These weights were selected as assumptions for this project.

ChatGPT assisted with discussing these calculations and the optimization process.

## 5. External Libraries and Resources

### Python

https://www.python.org/

Python is the main programming language used throughout the application.
Standard Python libraries were used for tasks including JSON processing, mathematical calculations, file handling, and text processing.

### Streamlit

https://docs.streamlit.io/
Streamlit was used to create the interactive web application, including:
- Input widgets
- Sidebar controls
- Application tabs
- Data tables
- Charts
- Session state
- Download buttons
- Application configuration and secrets management

### Pandas
https://pandas.pydata.org/docs/
Pandas was used to organize financial simulation results, create data tables, prepare chart data, and export CSV files.

### FPDF2
https://py-pdf.github.io/fpdf2/
FPDF2 was used to generate downloadable PDF reports containing financial simulation results.

### Requests
https://requests.readthedocs.io/
Requests was used to communicate with external APIs and the local Ollama server through HTTP requests.

### Apify Python Client
https://docs.apify.com/api/client/python/
The Apify Python Client was used to execute external Apify Actors and retrieve their datasets.

### Apify — 1688 Scraper
https://apify.com/unitbytes/1688-scraper
This external scraper was used to retrieve actual wholesale product listings from 1688.

### Apify — Alibaba Scraper
https://apify.com/cliqtomedia/alibaba-scraper
This external scraper was used to retrieve actual wholesale product listings from Alibaba.

### Apify — Instagram Influencer Search
https://apify.com/seemuapps/instagram-influencer-search
This external actor was used to retrieve publicly available Instagram creator information, including profile details, follower counts, engagement rates, and public contact information when available.

### Ollama
https://ollama.com/
https://docs.ollama.com/api
Ollama was used to download, host, and execute the Qwen2.5:3b language model locally.

The application communicates with Ollama through its local HTTP API.

### Qwen2.5:3b
https://ollama.com/library/qwen2.5:3b
https://github.com/QwenLM/Qwen2.5
Qwen is a pretrained language model used for multilingual search-query optimization and semantic product relevance classification.

### World Bank API
https://data.worldbank.org/indicator/FP.CPI.TOTL.ZG
The World Bank API was used to retrieve the latest available annual consumer-price inflation data for selected countries.

### ExchangeRate-API
https://www.exchangerate-api.com/docs/free
ExchangeRate-API was used to retrieve currency exchange rates and convert advertised wholesale prices into the user's selected currency.

### DDGS
https://pypi.org/project/ddgs/
DDGS was included during earlier stages of web-search development. The final marketplace and Instagram search functionalities primarily use Apify.
All installed Python dependencies and their exact versions are recorded in requirements.txt.

## 6. External Data

The following information is retrieved from external sources during application execution:

- Marketplace product listings
- Wholesale prices
- Supplier information
- Instagram creator profiles
- Public Instagram statistics
- Currency exchange rates
- Annual inflation data

These datasets are not original datasets collected or manually created by me.
The availability, completeness, and accuracy of this information depend on the corresponding external service.

