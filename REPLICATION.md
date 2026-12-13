
# Replication Instructions — WhatIf

**Author:** Salome Sulamanidze  
**Course:** INFO SCI 102 — Final Project  
**University:** Duke Kunshan University

## 1. Tested Development Environment

WhatIf was developed and tested locally on a MacBook Air using Visual Studio Code and Python.

The integrated application, including the AI-powered supplier finder, was successfully tested on December 12, 2026.

| Component | Version / Information |
|---|---|
| Operating System | macOS — [INSERT VERSION] |
| Hardware | MacBook Air — [INSERT CHIP AND RAM] |
| Python | 3.11.9 |
| Development Environment | Visual Studio Code |
| Virtual Environment | venv311 |
| Ollama | [INSERT VERSION] |
| Language Model | Qwen2.5:3b |
| Python Dependencies | Exact versions listed in requirements.txt |

The project has been tested on macOS. Windows and Linux may also support the application with the appropriate Python and Ollama installation, but these operating systems have not been tested.

## 2. Obtain the Project Files

Download the project from the submitted public GitHub repository.

This can be done by selecting:

Code > Download ZIP

Extract the downloaded folder and open it in Visual Studio Code.

Alternatively, the repository can be cloned using Git.

The project folder should contain:

    WhatIf_Project/
    ├── app.py
    ├── simulator.py
    ├── ai_tools.py
    ├── background.jpg
    ├── requirements.txt
    ├── README.md
    ├── REPLICATION.md
    ├── AI_DISCLOSURE.md
    ├── .gitignore
    └── .streamlit/
        ├── config.toml
        └── secrets.toml.example

The actual secrets.toml file must be created locally because it contains a private API token.

## 3. Install Python

The project was developed using Python 3.11.9.

Python can be downloaded from:
https://www.python.org/downloads/release/python-3119/

After installation, verify the Python version by opening a terminal and running:

    python3.11 --version

Expected output:

    Python 3.11.9

## 4. Create a Virtual Environment

Open the terminal inside the project folder.
Create a virtual environment:
    python3.11 -m venv venv311

Activate the virtual environment on macOS or Linux:
    source venv311/bin/activate

On Windows Command Prompt, use:
    venv311\Scripts\activate

The terminal should indicate that the virtual environment is active.

## 5. Install Python Dependencies

All required Python packages and their exact versions are included in requirements.txt.

Install them by running:
    python -m pip install -r requirements.txt

Verify that the dependencies were installed correctly:
    python -m pip check

The main dependencies include:

- Streamlit — interactive web application
- Pandas — data processing and tables
- FPDF2 — PDF report generation
- Requests — communication with external APIs and Ollama
- Apify Client — marketplace and Instagram data retrieval
- DDGS — dependency retained from earlier development, if included in the final source

No additional Python package is required specifically for Ollama because the application communicates with its local HTTP API using Requests.

## 6. Install Ollama

Ollama is required for the AI-powered supplier search.

Download Ollama from:
https://ollama.com/download

For macOS:

1. Download the macOS application.
2. Install Ollama.
3. Open the application.
4. Complete the command-line setup if prompted.
5. Restart the terminal.

Verify the installation:
    ollama --version

## 7. Download the AI Model

WhatIf uses the Qwen2.5:3b language model.

Download the model by running:
    ollama pull qwen2.5:3b

The model download requires approximately 1.9 GB of disk space. Additional memory and disk space are required for execution.

Model information:

https://ollama.com/library/qwen2.5:3b

Verify that the model has been installed:
    ollama list

The list should include qwen2.5:3b.

To test the model manually:
    ollama run qwen2.5:3b

Enter the following example question:
    If a customer searches for a smartphone, should a
    phone charging cable be accepted as the requested product?

The model should distinguish the smartphone from its accessory.

Type the following command to exit the interactive model session:
    /bye

Keep the Ollama application running.

The local Ollama server is available at:
http://localhost:11434

To verify that the server is accessible:
    curl http://localhost:11434/api/tags

The response should include the installed model.

If the server is not running, open the Ollama application or start it in a separate terminal using:

    ollama serve

Do not start a second Ollama server if one is already running.

### Why Ollama Is Required

The local language model performs two main tasks:
1. Optimizes product search queries in English and Chinese.
2. Evaluates whether marketplace listings match the requested product.

The model is executed locally rather than through a paid cloud-based language model API.

## 8. Configure Apify
To simplify project evaluation, an Apify API token
is provided separately in the assignment submission.

The instructor and teaching assistant can use this
token without creating their own Apify account.

Copy the provided token into `.streamlit/secrets.toml`:

    APIFY_TOKEN = "PROVIDED_TOKEN"

The token is intentionally excluded from the public
GitHub repository for security reasons.

Or: 

Apify (free $5 credit) is used to retrieve real marketplace listings and public Instagram profile information.

Create an account at:
https://console.apify.com/

Obtain an API token from the Integrations section of the account settings:
https://console.apify.com/settings/integrations

Inside the project folder, open or create the .streamlit directory.

Copy secrets.toml.example to a new file named secrets.toml, or create secrets.toml manually.

The file must contain:
    APIFY_TOKEN = "YOUR_OWN_APIFY_TOKEN"

Replace the placeholder with your own Apify API token.

The final project uses the following Apify Actors:

### 1688 Scraper

Actor:
    unitbytes/1688-scraper

https://apify.com/unitbytes/1688-scraper
Used to retrieve wholesale product listings from 1688.

### Alibaba Scraper

Actor:
    cliqtomedia/alibaba-scraper

https://apify.com/cliqtomedia/alibaba-scraper
Used to retrieve wholesale product listings from Alibaba.

### Instagram Influencer Search

Actor:
    seemuapps/instagram-influencer-search
https://apify.com/seemuapps/instagram-influencer-search
Used to discover Instagram creators based on location and niche.

## 9. Additional External APIs

The following APIs do not require additional API credentials for the endpoints used in this project.

### World Bank API

Used to retrieve the latest available annual inflation data for a selected country.
Indicator:
    FP.CPI.TOTL.ZG
https://data.worldbank.org/indicator/FP.CPI.TOTL.ZG

### ExchangeRate-API

Used to retrieve exchange rates and convert wholesale prices into the user's preferred currency.

Example endpoint:
https://open.er-api.com/v6/latest/CNY

Documentation:
https://www.exchangerate-api.com/docs/free

Internet access is required for both services.

## 10. Launch the Application

Make sure that:

- The virtual environment is active.
- All Python dependencies are installed.
- Ollama is running.
- The Qwen2.5:3b model is installed.
- The Apify API token is configured.
- The terminal is opened inside the project directory.

Run:
    python -m streamlit run app.py

Streamlit should open the application in a web browser, make sure that VPN is turned off.

The default local address is:

http://localhost:8501

To stop the application, press Ctrl+C in the terminal.

## 11. Application Verification

The following tests can be used to verify that WhatIf is working correctly.

### Test 1: Strategy Simulator

Select Georgia as the country and GEL as the currency.

Enter the following values:

| Input | Value |
|---|---:|
| Selling price | 5 GEL |
| Unit cost | 2 GEL |
| Monthly sales | 1,000 |
| Fixed expenses | 1,500 GEL |
| Target monthly profit | 2,500 GEL |
| Maximum price increase | 20% |
| Maximum cost reduction | 10% |
| Maximum sales increase | 30% |

Click Run Simulation.

The expected financial calculations are:

Monthly Revenue:

    Revenue = Selling Price * Monthly Sales
    Revenue = 5 * 1000
    Revenue = 5000 GEL

Gross Profit:

    Gross Profit = (Selling Price - Unit Cost) * Monthly Sales
    Gross Profit = (5 - 2) * 1000
    Gross Profit = 3000 GEL

Gross Profit Margin:

    Gross Profit Margin = (Gross Profit / Revenue) * 100
    Gross Profit Margin = 60%

Profit After Fixed Expenses:

    Profit = Gross Profit - Fixed Expenses
    Profit = 3000 - 1500
    Profit = 1500 GEL

Profit Margin After Fixed Expenses:

    Profit Margin = (1500 / 5000) * 100
    Profit Margin = 30%

The application should return up to five strategies that reach or exceed the target monthly profit.

The expected lowest-scored strategy for these inputs is:

| Strategy | Value |
|---|---:|
| Price increase | 20% |
| Cost reduction | 0% |
| Sales increase | 0% |
| New selling price | 6 GEL |
| Projected monthly profit | 2,500 GEL |
| Risk score | 30 |

The application should also display a profit comparison chart and provide CSV and PDF download options.

### Grid-Search Algorithm

The Strategy Simulator uses three nested loops to evaluate different combinations of:

- Price increases
- Cost reductions
- Sales increases

Each variable changes in increments of five percentage points, within the limits specified by the user.

For each combination, the simulator calculates:

    New Price = Price * (1 + Price Increase / 100)

    New Cost = Cost * (1 - Cost Reduction / 100)

    New Sales = Sales * (1 + Sales Increase / 100)

    Projected Profit =
        (New Price - New Cost) * New Sales - Fixed Expenses

Only combinations that reach the target profit are retained.

### Risk Score

Each qualifying strategy receives a weighted risk score:

    Risk Score =
        1.5 * Price Increase
        + 1.2 * Sales Increase
        + 1.0 * Cost Reduction

The percentage changes are entered as percentage-point values in this formula.

The weights represent the following assumptions:

| Variable | Weight | Reasoning |
|---|---:|---|
| Price Increase | 1.5 | Increasing prices may reduce demand or make customers switch to competitors. |
| Sales Increase | 1.2 | Increasing sales depends on marketing effectiveness, customer behavior, and market conditions. |
| Cost Reduction | 1.0 | Reducing purchasing costs may be less disruptive if product quality is maintained. |

These weights were selected as heuristic assumptions for the simulator. They are not derived from an empirical financial study and do not represent actual probabilities of business failure.

Strategies are sorted by the lowest risk score first and, when scores are equal, by the highest projected profit.

### Test 2: Smart Sourcing

Open the Smart Sourcing tab.

Select 1688 as the marketplace.

Search for:
    phone

Expected behavior:

1. Qwen interprets the requested product.
2. The model generates optimized English and Chinese search queries.
3. Apify retrieves marketplace listings.
4. Qwen evaluates each listing for product relevance.
5. Irrelevant listings are removed.
6. Prices are converted into the selected currency.
7. Matching products are ranked by advertised price.
8. Up to five matching listings are displayed.

Phone cables, phone cases, and other accessories should be excluded when searching for actual phones.

Next, search for:
    phone cable

Charging cables should now be accepted when they match the request.

This demonstrates that the relevance filter is not based on permanently excluding specific accessories or manually defining individual product categories.

Additional example searches:
    coffee beans
    packaging boxes
    perfume bottle
    laptop

The results depend on actual marketplace availability and the AI model's classification accuracy.

If no confident matches are available, the application should display an appropriate message rather than intentionally returning unrelated products.

Repeat the search using Alibaba to test the second marketplace.

### Test 3: Instagram Influencer Finder

Open the Instagram Influencer Finder tab.

Enter:
    City: Tbilisi
    Industry / Niche: Food

Click Find Instagram Creators.

Expected output:
- Up to five Instagram creator candidates
- Names and usernames
- Profile pictures
- Follower counts
- Engagement rates, when available
- Public contact information or Instagram DM options
- Profile biographies
- Direct profile links

The exact results may change because the application retrieves external data dynamically.

Searching for mainland Chinese cities is not recommended as the primary verification test because Instagram is restricted in mainland China.

The application does not currently search Chinese social media platforms.

### Test 4: Competitor Analysis

Open the Competitor Analysis tab.

Set your product price to 5 GEL and the competitor's price to 4.50 GEL.

Expected results:

    Absolute Price Difference = 0.50 GEL

    Percentage Difference =
        ((5 - 4.50) / 4.50) * 100

    Percentage Difference = approximately 11.1%

The application should indicate that your product is more expensive than the competitor's and provide general strategic suggestions.

### Test 5: Currency and Inflation

Change the selected country and currency in the sidebar.

The application should update the relevant financial currency labels and retrieve the latest available annual inflation data for the selected country.

Supplier prices should be converted into the selected currency when exchange rates are available.

Changing the currency does not automatically convert previously entered business metrics.

## 12. Troubleshooting

### Ollama command not found

Install the Ollama application, complete the command-line setup, and restart the terminal.

### Ollama connection error

Ensure that the Ollama application is running.

Verify the server using:

    curl http://localhost:11434/api/tags

### Qwen model not found

Run:

    ollama pull qwen2.5:3b

### Python module not found

Activate the virtual environment and reinstall the dependencies:

    source venv311/bin/activate
    python -m pip install -r requirements.txt

### Apify authentication or usage error

Check that the API token in .streamlit/secrets.toml is correct and that the Apify account has sufficient available credits.

Check the corresponding actor run logs in the Apify console.

### No matching products found

Try a more specific product name.

The marketplace scraper may not retrieve suitable listings, or the AI model may classify the available listings as irrelevant.

### Slow supplier search

The supplier search involves external marketplace requests and local AI inference.

Searching one marketplace at a time may reduce processing time and API usage.

### Missing background image

Ensure that background.jpg is located in the main project directory.

### Missing inflation or exchange-rate data

Check internet connectivity and external API availability.

## 13. Replication Limitations

The application has been designed primarily for local execution.

Deploying the application to a remote hosting service would require a separately configured Ollama instance or compatible AI service accessible from the hosted environment.

External marketplace listings, influencer profiles, exchange rates, and inflation observations may change over time.

Exact live search results cannot be guaranteed to remain identical between different users or testing dates.

The financial simulator provides hypothetical results based on the user's assumptions and should not be interpreted as a guarantee of future financial performance.
