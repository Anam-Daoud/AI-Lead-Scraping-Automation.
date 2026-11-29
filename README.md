# AI Lead Scraping Automation

An automated business lead generation and enrichment system built using n8n, Apify, Jina, Google Gemini, and JavaScript. The workflow discovers businesses through Google Maps scraping, extracts website content, enriches business information using AI, and exports structured results to Google Sheets.

## Overview

This project automates the process of discovering and enriching business leads. It retrieves business information using a Google Maps scraper, checks website availability, extracts website content where available, and uses an AI Agent powered by Google Gemini to process and enrich the collected information.

The final processed results are organized and exported to Google Sheets.

## Features

- Automated business lead discovery through Google Maps scraping.
- Integration with Apify for scraper execution.
- Website availability detection using conditional logic.
- Automated website content extraction using Jina.
- Handles businesses without available website content.
- Combines business information and scraped website data.
- AI-powered lead enrichment using Google Gemini.
- JavaScript-based data processing.
- Automated export of structured lead information to Google Sheets.

## Technologies & Integrations

- **n8n:** Workflow orchestration and automation.
- **Apify:** Google Maps scraping integration.
- **Google Maps Scraper:** Business lead discovery.
- **Jina:** Website content extraction.
- **Google Gemini:** AI-powered lead enrichment through an AI Agent.
- **JavaScript:** Data processing and transformation.
- **Google Sheets:** Storage and export of processed leads.

## Workflow Architecture

1. **n8n Form:** Collects the required lead search input.
2. **Google Maps Scraper:** Fetches business leads through an Apify API request.
3. **Website Availability Check:** An IF node determines whether a business has a website.
4. **Website Scraping:** HTTP Request with Jina extracts website content when a website is available.
5. **Missing Website Handling:** A Set node handles businesses without website content.
6. **Data Merging:** Combines business information and website content into a unified dataset.
7. **AI Lead Enrichment:** An AI Agent powered by Google Gemini processes the collected information.
8. **JavaScript Processing:** Transforms and organizes the AI-generated results.
9. **Final Data Merging:** Combines the processed results.
10. **Google Sheets Export:** Appends the final lead information to a Google Sheets spreadsheet.

## Workflow Preview

### Complete Workflow

![Workflow Overview](screenshots/workflow-overview.png)

### Website Scraping and Data Handling

![Website Scraping](screenshots/website-scraping.png)

### AI-Powered Lead Enrichment

![AI Enrichment](screenshots/ai-enrichment.png)

### Final Automation Output

![Automation Output](screenshots/automation-output.png)

## Setup Instructions

1. Install or access an n8n instance.
2. Download or clone this repository.
3. Import the workflow JSON file into n8n.
4. Configure your Apify credentials and Google Maps scraper settings.
5. Configure the Jina integration and any required authentication.
6. Set up Google Gemini credentials.
7. Connect your Google Sheets account and configure the destination spreadsheet.
8. Review the JavaScript nodes and workflow parameters.
9. Test the workflow using sample business search inputs.

## Security

API keys, authentication credentials, and private business information are not included in this repository. Users must configure their own credentials before executing the workflow.

## Project Category

AI Automation | Lead Generation | Web Scraping | AI-Powered Data Enrichment | API Integration
