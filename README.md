# Excel-to-API Bulk Runner & Data Patcher (1–60 Concurrency CLI)

**Push, replay, and patch thousands of Excel rows (`.xls` / `.xlsx`) against any REST API (`GET`, `PUT`, `POST`, `PATCH`, `DELETE`) in seconds—100% locally on Windows.**

Built for **QA engineers, SDETs, production support teams, and data ops analysts** who need a fast, zero-dependency alternative to slow collection runners or throwaway scripts.

👉 **[Download Free 2-Row Trial / Get Pro License on Gumroad](https://frenzybold.gumroad.com/l/excel-api-runner)**  
*(Early Adopter Offer: Use code `LAUNCH50` at checkout for 50% off — limited to the first 5 buyers)*

---

## Why Use This Tool?

* **No Coding or Runtime Required:** Ships as a standalone Windows executable (`excel-api-runner.exe`). No Node.js, Python, or NPM setup needed.
* **Configurable Concurrency (1–60 Threads):** Tune request throughput from sequential (`1`) to high-speed parallel batches (`60`) without overwhelming downstream servers.
* **Works With Any HTTP Method:**
  * `POST` / `PUT` / `PATCH` / `DELETE`: Automatically serializes each Excel row into a structured JSON payload (`{ "data": { ... } }`) with an auto-generated `batchId`.
  * `GET` / `HEAD`: Automatically converts row columns into URL query parameters (`?col1=val1&col2=val2`).
* **100% Local & Private:** Runs strictly on your machine. Your spreadsheets, internal endpoints, and bearer tokens never leave your network.
* **Built-In Safety Prompt:** Displays exact file counts and total record counts before firing a single API call.

---

## Folder Structure

```text
excel-api-runner/
├── bearer_token.json          # Your API Authorization header value
├── ReadMe.txt                 # Quick-start instructions
├── config/
│   ├── settings.json          # Target domain, endpoint, HTTP method, concurrency & license key
│   └── logger.js              # Log4js configuration
└── ExcelImports/
    ├── excel-api-runner.exe   # Standalone Windows CLI runner
    ├── data/
    │   └── test.xls           # Drop your .xls / .xlsx files here
    └── logs/                  # Detailed execution & response logs
```

---

## Quick Start (3 Steps)

### 1. Add Your Spreadsheet
Drop any `.xls` or `.xlsx` file into the `ExcelImports/data/` folder.
* Row 1 must contain your column headers.
* Every column header is automatically mapped to your JSON payload or query parameters.

### 2. Configure `config/settings.json` & `bearer_token.json`
Open `config/settings.json`:
```json
{
  "domain": "https://example.com",
  "updateSegmentData": "/v1/records",
  "logLevel": "DEBUG",
  "concurrency": 10,
  "httpMethod": "PUT",
  "sheetName": "mappedData",
  "licenseKey": ""
}
```
Open `bearer_token.json` and set your token (if required by your API):
```json
{
  "value": "Bearer YOUR_API_TOKEN"
}
```

### 3. Run From Terminal / Command Prompt
Navigate to the `ExcelImports` folder and run:
```cmd
excel-api-runner.exe
```
Review the record count displayed on screen and type `yes` to start execution.

---

## Licensing & Free Trial

* **Free Trial (Included):** Leave `"licenseKey": ""` blank to run up to **2 rows** free and verify your API payload mapping.
* **Pro License (1 PC):** Unlocks unlimited rows and full `1–60` concurrency, locked automatically to your first activated computer.

👉 **[Get Started on Gumroad](https://frenzybold.gumroad.com/l/excel-api-runner)**
