# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

**stockpy** is a Python application that fetches SEC Form ADV data for crypto VC firms using the SEC API. It queries firm information by CRD number and exports Assets Under Management (AUM) and account data to CSV or displays it in a Streamlit dashboard.

### Key Purpose
- Query SEC Form ADV filings via the sec_api library
- Extract AUM and account metrics for specified firms
- Export results to CSV or visualize in a Streamlit dashboard

## Setup and Development

### Initial Setup
```bash
# Activate the virtual environment
source venv/bin/activate

# Install dependencies
pip install -r requirements.txt
```

### Environment Configuration
- Create a `.env` file in the project root
- Add your SEC API key: `SEC_API_KEY=<your_api_key>`
- The `.env` file is in `.gitignore` to prevent committing secrets

### Running the Application
```bash
# Run the CLI script (outputs CSV)
python stock-trading-python-app/main.py

# Run the Streamlit dashboard
python -m streamlit run stock-trading-python-app/dashboard.py

# Interactive firm lookup tool
python stock-trading-python-app/lookup.py
```

Output: Generates `crypto_vc_aum_report.csv` in the directory where the script is run.

## Project Structure

```
stockpy/
├── stock-trading-python-app/
│   ├── main.py              # CLI script - bulk fetch AUM for crypto VC firms
│   ├── dashboard.py         # Streamlit dashboard for interactive exploration
│   └── lookup.py            # Interactive tool to search a firm by name
├── list.md                  # Crypto VC firms with CRD numbers
├── requirements.txt          # Python dependencies
├── .env                      # Environment variables (git-ignored)
├── .gitignore               # Git ignore rules
└── venv/                    # Virtual environment
```

## Architecture

### Data Flow
All scripts share the same SEC API data extraction pattern:
- Firm name: `filing['Info']['BusNm']` (fallback to `LegalNm`)
- AUM: `filing['FormInfo']['Part1A']['Item5F']['Q5F2A']`
- Client count: `filing['FormInfo']['Part1A']['Item5F']['Q5F2D']`
- Filing date: `filing['Filing'][0]['Dt']`

### main.py — Three Query Modes
- **Option A** (`get_aum_bulk`): Query by CRD numbers from `list.md`. Uses 1.5s delay + exponential backoff on 429 errors.
- **Option B** (`search_crypto_vcs`): Search by keywords (crypto, blockchain, etc.)
- **Option C** (`search_firms_by_names`): Search by firm name without knowing the CRD

### dashboard.py
Streamlit app wrapping the same API calls with a progress bar, metrics cards, bar charts, and a download button. Uses `@st.cache_data` to avoid re-fetching on re-renders.

### lookup.py
Interactive CLI loop — user pastes a firm name, script searches the API and prints AUM.

## Dependencies

- **pandas**: Data manipulation and CSV export
- **sec_api**: SEC Form ADV API client
- **python-dotenv**: Load environment variables from `.env`
- **streamlit**: Interactive dashboard
- **requests**: HTTP client (indirect dependency)

## Development Notes

- **Rate limiting:** 1.5s delay between CRD queries in `get_aum_bulk`; exponential backoff (doubles delay) on 429 errors
- **Free API limit:** The free sec-api.io plan allows ~100 requests total; fetching all 28 firms uses ~28 requests
- **Latest filing:** Always uses `filings[0]` — the most recent filing
- **CRD list:** Maintained in `list.md` and hardcoded in `main.py` and `dashboard.py`
