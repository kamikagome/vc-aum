# 💰 stockpy — Crypto VC AUM Explorer

Query Assets Under Management (AUM) for crypto VC firms using SEC Form ADV data.

## Features

- **📊 Bulk Query**: Fetch AUM for 28+ crypto VCs
- **🎯 Smart Search**: Search by name, keywords, or CRD
- **📈 Dashboard**: Interactive Streamlit explorer
- **🔍 Lookup Tool**: Instant firm search
- **📥 CSV Export**: Download results
- **⚡ Rate Limiting**: Automatic backoff on API limits

## Quick Start

### Prerequisites
- Python 3.8+
- SEC API key ([free](https://sec-api.io))

### Installation
```bash
git clone <repo-url> && cd stockpy
python3 -m venv venv && source venv/bin/activate
pip install -r requirements.txt
echo "SEC_API_KEY=your_key" > .env
```

## Usage

### CLI — Bulk Export
```bash
python stock-trading-python-app/main.py
# → crypto_vc_aum_report.csv
```

### Dashboard — Interactive
```bash
python -m streamlit run stock-trading-python-app/dashboard.py
# → Metrics, charts, sortable table, download button
```

### Lookup — Search by Name
```bash
python stock-trading-python-app/lookup.py
# → Type firm name, get AUM + client count + filing date
```

## Query Modes

| Mode | Usage | Example |
|------|-------|---------|
| CRD | Central Registration # | `160489` (a16z) |
| Name | Business name wildcard | `PARADIGM` |
| Keywords | Firm description search | `crypto`, `blockchain` |

## Data

From SEC Form ADV via [sec-api.io](https://sec-api.io)
- Firm name: `Info.BusNm` / `Info.LegalNm`
- AUM: `FormInfo.Part1A.Item5F.Q5F2A`
- Clients: `FormInfo.Part1A.Item5F.Q5F2D`
- Filing date: `Filing[0].Dt`

## Project Structure

```
stockpy/
├── stock-trading-python-app/
│   ├── main.py       # CLI + 3 query modes
│   ├── dashboard.py  # Streamlit explorer
│   └── lookup.py     # Name-based lookup
├── list.md           # 28 crypto VCs + CRDs
├── CLAUDE.md         # Dev guide
└── requirements.txt
```

## Configuration

- **Rate limiting**: 1.5s delay + exponential backoff on 429
- **Free API**: ~100 requests/session
- **Backoff**: 1.5s → 3s → 6s on errors

## Tracked Firms (28)

Andreessen Horowitz, Paradigm, Pantera, Polychain, Multicoin, Blockchain Capital, Dragonfly, Framework Ventures, Robot Ventures, Hack VC, Variant Equity, Coinfund, Tribe Capital, Arrington Capital, Castle Island, 1kx, Standard Crypto, Parafi, South Park Commons, Galaxy Digital, 10T Holdings, Distributed Global, Shima Capital, Electric Capital, Hashkey, Archetype, Ribbit, Union Square Ventures

## Notes

- Corporate venture arms (Coinbase, Binance) may not have Form ADV filings
- Data = latest filing per firm
- AUM = "Regulatory Assets Under Management"

## License

MIT

---

**Data** SEC EDGAR | **API** [sec-api.io](https://sec-api.io)
