# AI-Agent 📊

[![Python](https://img.shields.io/badge/Python-3.8%2B-blue.svg)](https://www.python.org/)
[![Streamlit](https://img.shields.io/badge/Framework-Streamlit-red.svg)](https://streamlit.io/)
[![Status](https://img.shields.io/badge/Status-Active-success.svg)](#)
[![License](https://img.shields.io/badge/License-Not%20Specified-lightgrey.svg)](#license)

A Streamlit-based AI dashboard that enriches CSV data with live web search context and generates concise summaries using a local LLM.

## Overview

AI-Agent helps you explore tabular data by combining CSV-driven entity selection, Bing web scraping, and local LLM summarization. It is useful for lightweight research workflows where you want quick, contextual insights without relying on hosted LLM APIs.

## Key Features

- Upload and preview CSV files in a Streamlit UI
- Select a source column and generate entity-based web search queries
- Scrape Bing results through ScraperAPI
- Clean and truncate scraped text before LLM processing
- Summarize aggregated results with a local Llama 2 model
- Export generated search results as CSV

## Technology Stack

- **Language:** Python
- **Framework/UI:** Streamlit
- **Data Processing:** pandas
- **Web Scraping:** requests, BeautifulSoup
- **LLM Integration:** langchain, langchain-community (CTransformers)

## Quick Start

### 1) Clone the repository

```bash
git clone https://github.com/Vinayp-dev/AI-Agent.git
cd AI-Agent
```

### 2) Install dependencies

```bash
pip install -r requirements.txt
```

### 3) Configure required values

Configure environment variables before running:

```bash
export SCRAPER_API_KEY="your_scraperapi_key"
export LLAMA_MODEL_PATH="/absolute/path/to/llama-2-7b-chat.ggmlv3.q6_K.bin"
```

`querycsv.py` reads these values via `os.getenv(...)` and falls back to the current defaults if they are not set.

### 4) Run the app

```bash
streamlit run querycsv.py
```

## Project Structure

```text
AI-Agent/
├── querycsv.py         # Main Streamlit app and data/LLM workflow
├── requirements.txt    # Python dependencies
└── README.md           # Project documentation
```

## Usage Example

1. Upload a CSV file
2. Select a column containing entities (e.g., company names)
3. Use a query template such as:

```text
Get me the latest details of {entity}
```

4. Click **Generate Web Searches and Response**
5. Review summaries and download results as CSV

## Contributing

Contributions are welcome.

1. Fork the repository
2. Create a feature branch
3. Make focused changes
4. Open a pull request with a clear description

## License

No license file is currently present in this repository. Add a `LICENSE` file to define usage terms.

## Author

**Vinayp-dev**  
GitHub: https://github.com/Vinayp-dev
