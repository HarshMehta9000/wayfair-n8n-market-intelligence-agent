# Retail Competitive Intelligence AI Agent

**Built by Harsh Mehta**

AI-powered n8n workflows for ecommerce scraping, competitor monitoring, trend discovery, and automated business reporting across retail categories.

<p align="center">
  <img src="Demo/competitor_monitoring_workflow.png" alt="Competitor Monitoring AI Agent workflow" width="100%">
</p>

The system connects product scraping, competitor analysis, AI insight generation, report creation, and downstream workflow updates into one retail intelligence pipeline.

## Project Summary

This repository contains a modular market intelligence system built in **n8n** with **Google Gemini**. It collects product and collection data from ecommerce sources, cleans and standardizes the results, compares competitor positioning, identifies market signals, and generates structured reports.

The project was built around a Wayfair retail use case and tested on home-category workflows. The architecture can be adapted to other retail categories and competitor sets.

## What This Agent Does

- Scrapes product pages and collection pages from ecommerce competitors
- Extracts product names, prices, descriptions, features, sizes, materials, patterns, and style signals
- Handles both direct product URLs and category or search result URLs
- Cleans duplicate product links and standardizes raw HTML output into structured JSON
- Compares competitors across price, product features, assortment breadth, and positioning
- Detects trend signals from marketplace pages, RSS feeds, search sources, and social or market data
- Generates downloadable HTML reports and dashboard-ready outputs

## System Architecture

```text
User Prompt / Product URL / Collection URL
        |
        v
Input Parser
        |
        v
Category Validator
        |
        v
Retailer Scraping Layer
        |
        |-- Wayfair Context
        |-- Amazon
        |-- Walmart
        |-- Target
        |-- Macy's
        |
        v
Data Cleaning and Deduplication
        |
        v
Product Attribute Standardization
        |
        v
AI Competitor and Trend Analysis
        |
        v
HTML Report / Dashboard Output
```

<p align="center">
  <img src="Demo/wayfair_workflow8.png" alt="Full market intelligence workflow map" width="100%">
</p>

`Demo/wayfair_workflow8.png` shows the full workflow map, including input routing, product scraping branches, Amazon processing, external signal collection, and the final AI analysis path.

## Workflow Breakdown

### 1. Input Routing and Category Validation

The first stage reads the user request, extracts the category or URL, validates the input, and routes the workflow to the correct scraping or analysis path.

<p align="center">
  <img src="Demo/wayfair_workflow9.png" alt="Input parser and category validator workflow" width="100%">
</p>

`Demo/wayfair_workflow9.png` shows the input parser, category validator, collection preparation stage, and a debugging example from the early routing layer.

### 2. Product and Collection Scraping

The scraping layer separates direct product URLs from collection URLs so each type can be processed correctly.

<p align="center">
  <img src="Demo/wayfair_workflow6.png" alt="Wayfair and Walmart scraping workflow" width="100%">
</p>

`Demo/wayfair_workflow6.png` shows the Wayfair and Walmart scraping paths, including product fetch, filtering, and final JSON creation for downstream processing.

### 3. Amazon Scraping

Amazon scraping supports both single product pages and collection or search result pages.

<p align="center">
  <img src="Demo/amazon_scrapper_workflow.png" alt="Amazon scraper workflow" width="100%">
</p>

`Demo/amazon_scrapper_workflow.png` shows the Amazon scraper that finds URLs, separates product links from collection links, gathers HTML, extracts item URLs, and prepares product details.

<p align="center">
  <img src="Demo/wayfair_workflow4.png" alt="Amazon collection processing workflow" width="100%">
</p>

`Demo/wayfair_workflow4.png` shows Amazon collection processing, where aisle pages are visited, product links are extracted, duplicates are removed, and item pages are scraped.

### 4. Product Detail Extraction

After product URLs are prepared, the workflow visits item pages and extracts structured product-level details.

<p align="center">
  <img src="Demo/wayfair_workflow5.png" alt="Product detail extraction workflow" width="100%">
</p>

`Demo/wayfair_workflow5.png` shows the direct product-detail path, including safety waits, product page visits, item detail reading, and final product merge logic.

### 5. Data Merge and Deduplication

Outputs from direct product pages and collection-derived product pages are merged, cleaned, and deduplicated before analysis.

<p align="center">
  <img src="Demo/wayfair_workflow3.png" alt="Merge and deduplication workflow" width="100%">
</p>

`Demo/wayfair_workflow3.png` focuses on the merge stage where collection products and direct products are combined into one clean product set.

### 6. AI Processing and Trend Analysis

The AI processing layer classifies products, removes invalid records, standardizes attributes, identifies trend signals, and prepares report-ready data.

<p align="center">
  <img src="Demo/wayfair_workflow7.png" alt="AI processing and trend segmentation workflow" width="100%">
</p>

`Demo/wayfair_workflow7.png` shows the AI processing stage, including category judgment, detail standardization, trend identification, image segment preparation, and prompt cleanup.

### 7. External Market Signals

The workflow also supports external signal collection from social, content, and market data sources.

<p align="center">
  <img src="Demo/wayfair_workflow1.png" alt="Social and market signal workflow" width="100%">
</p>

`Demo/wayfair_workflow1.png` shows the social and market signal branch, including Instagram, Pinterest, blogs, and market data merging.

### 8. Final Report Generation

The final stage converts cleaned data and AI analysis into HTML reports, downloadable outputs, and optional downstream workflow updates.

<p align="center">
  <img src="Demo/wayfair_workflow2.png" alt="AI report generation workflow" width="100%">
</p>

`Demo/wayfair_workflow2.png` shows the report-generation sequence that produces cleaned AI output, downloadable HTML, and optional workflow updates.

## Reports Included

The repository includes generated reports that show the business output of the system.

| Report | Purpose |
|---|---|
| [`Reports/Final_Market_Intelligence_Report.pdf`](Reports/Final_Market_Intelligence_Report.pdf) | End-to-end market intelligence report with category findings, buyer profile, trend risks, and recommendations |
| [`Reports/Competitor_Analysis_Reports.pdf`](Reports/Competitor_Analysis_Reports.pdf) | Competitor comparison report covering pricing, assortment, features, and whitespace opportunities |
| [`Reports/Wayfair_Rugs_Market_Intelligence_HarshMehta.pdf`](Reports/Wayfair_Rugs_Market_Intelligence_HarshMehta.pdf) | Demo report summarizing the connected agents, dashboard concept, insights, and future improvements |
| [`Wayfair_Area_Rug_Content_Strategy_Report.html`](Wayfair_Area_Rug_Content_Strategy_Report.html) | HTML content strategy output generated from market and competitor insights |

## Core Agents

| Agent | Role | Output |
|---|---|---|
| Input Parser | Reads prompts and extracts category or URL intent | Routing variables |
| Scraper Agent | Collects product and collection data | Product JSON |
| Competitor Monitor | Compares price, features, assortment, and positioning | Competitive insights |
| Trend Discovery Agent | Detects repeated market and product signals | Trend findings |
| AI Insights Agent | Converts data into recommendations | Strategy summaries |
| Report Generator | Produces business-ready reports | HTML and PDF outputs |

## Tech Stack

| Layer | Technology |
|---|---|
| Workflow Automation | n8n |
| AI Reasoning | Google Gemini |
| Data Processing | JavaScript |
| Web Collection | HTTP Request nodes, HTML extraction, custom parsing |
| Data Format | JSON |
| Reporting | HTML, CSS, PDF |
| Output | Reports, structured data, dashboard-ready insights |

## Repository Structure

```text
Wayfair/
├── README.md
├── .gitignore
├── wayfair proj 2 json code.docx
├── Wayfair_Area_Rug_Content_Strategy_Report.html
├── Reports/
│   ├── Final_Market_Intelligence_Report.pdf
│   ├── Competitor_Analysis_Reports.pdf
│   └── Wayfair_Rugs_Market_Intelligence_HarshMehta.pdf
└── Demo/
    ├── competitor_monitoring_workflow.png
    ├── amazon_scrapper_workflow.png
    ├── wayfair_workflow1.png
    ├── wayfair_workflow2.png
    ├── wayfair_workflow3.png
    ├── wayfair_workflow4.png
    ├── wayfair_workflow5.png
    ├── wayfair_workflow6.png
    ├── wayfair_workflow7.png
    ├── wayfair_workflow8.png
    └── wayfair_workflow9.png
```

## Example Outputs

- Competitor analysis report
- Product comparison summary
- Category trend report
- Pricing and feature table
- Assortment gap analysis
- Content strategy report
- Downloadable HTML market intelligence report
- Dashboard-ready structured data

## Example Prompts

```text
Compare Amazon, Walmart, Target, and Macy's for this product category.
```

```text
Analyze these competitor product pages and summarize pricing, features, and positioning.
```

```text
Find current product trends from these ecommerce collection URLs.
```

```text
Generate a market intelligence report from the scraped product data.
```

## Setup

1. Clone the repository.

```bash
git clone https://github.com/your-username/retail-competitive-intelligence-ai-agent.git
cd retail-competitive-intelligence-ai-agent
```

2. Import the n8n workflow JSON or source workflow document.

3. Configure Google Gemini credentials in n8n.

4. Replace placeholder URLs, webhook IDs, API keys, and credential references.

5. Run the main market intelligence workflow from the n8n editor.

## Security Notes

Before publishing workflow files, remove API keys, webhook IDs, credential IDs, private URLs, internal tokens, and test data that should not be public.

## Future Improvements

- Scheduled competitor monitoring
- Price-change alerts
- Stronger Target and Macy's parsing
- Review mining for customer pain points
- Confidence scores for AI-generated recommendations
- Dashboard filters by retailer, category, price range, and date
- Historical trend tracking
- SKU-level matching against internal assortment data

## Disclaimer

This project is for portfolio and demonstration purposes. Web scraping should be done responsibly and in compliance with applicable website terms, robots.txt guidance, and laws.

## Author

**Harsh Mehta**
