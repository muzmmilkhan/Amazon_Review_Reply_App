# Amazon Review Reply App

A Streamlit app that analyzes an Amazon product review, classifies its sentiment, and drafts a seller response. Negative reviews also receive an issue diagnosis with a tone and urgency assessment.

## Requirements

- Python 3.13 or newer
- [uv](https://docs.astral.sh/uv/) for Python and dependency management
- An Euri API key

## Setup

1. Clone or download this project and open its directory in a terminal.
2. Install the project dependencies:

   ```bash
   uv sync
   ```

3. Create a `.env` file in the project root and add your Euri API key:

   ```dotenv
   EURI_API_KEY=your_api_key_here
   ```

   Keep this key private and do not commit the `.env` file.

## Run the app

Start the Streamlit interface from the project root:

```bash
uv run streamlit run main.py
```

Streamlit prints a local URL in the terminal. Open that URL in your browser, paste a review into the **Customer Review** field, and select **Analyze Review**.

## How it works

- Positive reviews are classified and receive an appreciative suggested response.
- Negative reviews are classified, diagnosed by issue type, tone, and urgency, and receive an empathetic suggested response.
- The analysis and response are generated through the configured Euri chat API.

Review suggested responses before sending them; the app does not post replies to Amazon.

## Project files

- `main.py` — Streamlit user interface.
- `script.py` — sentiment analysis, diagnosis, and response-generation workflow.
- `pyproject.toml` — project metadata and dependency declarations.
- `uv.lock` — locked dependency versions used by `uv sync`.