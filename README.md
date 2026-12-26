# CSV Research Assistant

A Streamlit application that turns rows in a CSV file into targeted web research tasks and concise, locally generated summaries.

## What it does

- Upload a CSV and inspect its data.
- Select a column containing entities to research.
- Build search prompts with an `{entity}` placeholder.
- Retrieve web results using the project's Bing/ScraperAPI scraping workflow.
- Summarize collected information with a locally hosted Llama 2 model.
- Export the processed results as a CSV file.

## Technology

- Python
- Streamlit
- Pandas
- Requests and BeautifulSoup
- LangChain
- Local Llama 2 model

The pinned Python dependencies are listed in [requirements.txt](requirements.txt).

## Getting started

1. Clone the repository:

   ```bash
   git clone https://github.com/Vinayp-dev/AI-Agent.git
   cd AI-Agent
   ```

2. Create and activate a virtual environment:

   ```bash
   python -m venv .venv
   # Windows
   .venv\Scripts\activate
   # macOS / Linux
   source .venv/bin/activate
   ```

3. Install dependencies:

   ```bash
   pip install -r requirements.txt
   ```

4. Download the Llama 2 model expected by the application and configure its path in the source code. The original project documentation references `llama-2-7b-chat.ggmlv3.q6_K.bin`; model access and local hardware requirements apply.

5. Start the app:

   ```bash
   streamlit run app.py
   ```

## Typical workflow

1. Upload a CSV file.
2. Choose the column containing the entities.
3. Enter a search template such as `Find background information about {entity}`.
4. Choose how many rows to process.
5. Run the research and summarization workflow.
6. Download the resulting CSV.

## Configuration and limitations

- Configure your own ScraperAPI credentials; never commit API keys.
- Web scraping can break when the target search page changes.
- Local LLM inference is resource-intensive. Model size, quantization and available RAM affect performance.
- Review generated summaries and source material before relying on them.

## Project status

A learning project exploring the integration of data processing, web retrieval and local language models. Setup and scraping integrations may require adjustments as external services evolve.
