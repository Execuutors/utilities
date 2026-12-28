<meta name="google-site-verification" content="q8y53UyzjGnWBN3jqDhidknQTYjHT0AAQ65FpOR5jAU" />
Excel-to-API Bulk Runner & Data Patcher (1–50 Concurrency CLI)

Push, replay, and patch thousands of Excel rows (.xls / .xlsx) against any REST API (GET, PUT, POST, PATCH, DELETE) in seconds—100% locally on Windows.
Built for QA engineers, SDETs, production support teams, and data ops analysts who need a fast, zero-dependency alternative to slow collection runners or throwaway scripts.
👉 **[Download Free 2-Row Trial / Get Pro License on Gumroad](https://frenzybold.gumroad.com/l/excel-api-runner)**

Why Use This Tool?

• No Coding or Runtime Required: Ships as a standalone Windows executable (excel-api-runner.exe). No Node.js, Python, or NPM setup needed.
• High-Speed Parallel Execution (1–50 Threads): Blast 5,000+ test cases or production data fixes in seconds instead of waiting 20+ minutes for sequential Postman runs.
• Direct Excel Mapping: Reads .xls and .xlsx spreadsheets with any number of column headers and maps row values straight into your JSON request payload.
• 100% Local & Private: Runs strictly on your machine. Your Excel spreadsheets, internal endpoints, and API bearer tokens never touch a third-party cloud server.
• Built-In Safety Prompt: Displays exact file names and total record counts before firing requests so you never trigger an accidental bulk update.

Common Use Cases

• Bulk Production Data Corrections: Patch broken or outdated records through your application's official PUT/POST APIs—keeping business validation rules and audit logs intact without risky direct database edits.
• QA & Regression Testing: Fire thousands of parameterized API requests from Excel against staging environments at configurable concurrency.
• Zero-Code Data Migrations: Backfill customers, orders, or catalog records from legacy spreadsheets into new microservices.

Quick Start (60 Seconds)

1. Download & Extract: Download the .zip package from Gumroad and extract it to any folder on Windows.
2. Add Your Spreadsheet: Place your .xls or .xlsx file inside the /data folder (a ready-to-run 2-row sample.xlsx is included).
3. Configure Your API: Open config/settings.json and set your target endpoint URL, HTTP method, headers/auth token, sheet name, and concurrency (1–50).
4. Run the Executable: Double-click excel-api-runner.exe (or run it from Command Prompt/PowerShell), verify the record count shown on screen, and type yes to execute.

Licensing & Free Trial

• Free Trial (No Key Needed): Leave licenseKey blank ("") in config/settings.json to run up to 2 rows free and verify your API payload mapping.
• 6-Month Pro License ($7 / 180 Days): Unlocks unlimited rows and full 1–50 concurrency on 1 Windows computer for 180 days. 👉 **[Download Free 2-Row Trial / Get Pro License on Gumroad](https://frenzybold.gumroad.com/l/excel-api-runner)**
