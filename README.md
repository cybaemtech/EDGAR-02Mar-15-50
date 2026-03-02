git remote set-url origin https://SujayPalande:<YOUR_PAT>@github.com/cybaemtech/EDGAR-02Mar-15-50.git
git push -u origin main# SEC EDGAR Filing Text Extraction API

A FastAPI-based REST API that fetches and extracts clean text from SEC EDGAR filings for any public company.

## Supported Filing Types

| Form | Description |
|------|-------------|
| `10-K` | Annual Report – audited financials, business overview, risks |
| `10-Q` | Quarterly Report – unaudited Q1–Q3 financials |
| `8-K` | Current Report – major unscheduled corporate events |
| `DEF 14A` | Proxy Statement – shareholder votes, exec compensation |
| `4` | Form 4 – insider transactions |
| `S-1` | Registration Statement – pre-IPO |

---

## Setup

```bash
pip install -r requirements.txt
uvicorn main:app --reload
```

API will be available at: `http://localhost:8000`
Interactive docs: `http://localhost:8000/docs`

---

## Endpoints

### `GET /` — API Info
Returns API overview and available endpoints.

---

### `GET /forms` — Supported Forms
Lists all supported filing types.

---

### `GET /company/{ticker}` — Company Info
Returns company metadata and recent filings grouped by type.

**Example:**
```
GET /company/AAPL
GET /company/MSFT
GET /company/INFY
```

**Response includes:** CIK, company name, SIC code, fiscal year end, filings grouped by type.

---

### `GET /filings/{ticker}` — List Filings by Type
Lists filings for a company filtered by form type.

**Params:**
- `form_type` *(required)* — e.g. `10-K`, `10-Q`, `8-K`, `DEF 14A`, `4`, `S-1`
- `count` *(optional, default 10)* — number of results

**Example:**
```
GET /filings/AAPL?form_type=10-K&count=5
GET /filings/TSLA?form_type=8-K&count=10
```

---

### `GET /filing/text` — Extract Text by Accession Number
Fetches and returns clean text from a specific filing.

**Params:**
- `ticker` *(required)*
- `accession_number` *(required)* — e.g. `0000320193-23-000106`
- `max_chars` *(optional, default 50000)*

**Example:**
```
GET /filing/text?ticker=AAPL&accession_number=0000320193-23-000106
```

---

### `GET /filing/latest` — Get Latest Filing Text ⭐
Fetches the most recent filing of a given type and returns extracted text. **Most useful endpoint.**

**Params:**
- `ticker` *(required)*
- `form_type` *(required)*
- `max_chars` *(optional, default 50000, max 500000)*

**Examples:**
```
# Get Apple's latest 10-K
GET /filing/latest?ticker=AAPL&form_type=10-K

# Get Tesla's latest 8-K
GET /filing/latest?ticker=TSLA&form_type=8-K

# Get Microsoft's latest proxy statement
GET /filing/latest?ticker=MSFT&form_type=DEF 14A

# Get Infosys insider transactions
GET /filing/latest?ticker=INFY&form_type=4
```

---

## Notes

- **Rate Limiting:** SEC EDGAR enforces a limit of 10 requests/second. Add delays for bulk requests.
- **User-Agent:** The SEC requires a valid `User-Agent` header. Update the email in `main.py` to your contact email.
- **Text Size:** Large filings (10-K, S-1) can be 100k–500k+ characters. Use `max_chars` to control response size.
- **Data Source:** All data comes from [SEC EDGAR](https://www.sec.gov/edgar/), which is free and public.

---

## Architecture

```
Ticker → CIK Resolution (company_tickers.json)
           ↓
EDGAR Submissions API (data.sec.gov/submissions/CIK{cik}.json)
           ↓
Filing Index Page (sec.gov/Archives/edgar/data/...)
           ↓
Primary Document Download (HTML/TXT)
           ↓
BeautifulSoup HTML → Clean Text Extraction
```
