# Automated Competitor Catalogue Monitor

A weekly n8n workflow that turns the public [Books to Scrape](https://books.toscrape.com/) catalogue into a verified Google Sheet. It tracks new books, removals, and price changes and suggests categories for books filed under **Default** or **Add a comment**.

**Verified on the original deployment:** The first regular scheduled cycle took about 34 minutes. It read back and matched **1,000 books across 50 listing pages**, with **zero duplicate records and zero failed URLs**. Two descriptions were blank on the source and were preserved as blank. Because the practice site is static, a separate edited-copy test demonstrated one addition, one removal, and one price change.

## Live dashboard

[Open the Catalogue Monitor dashboard](https://zxy-catalogue-dashboard.vercel.app/). No sign-in is needed to browse the latest run or try the demo.

- **Workflow runs:** See the latest scan status, verified book count, and weekly schedule.
- **Catalogue:** Search, filter, sort, save books to a local watchlist, or export the filtered results as CSV.
- **AI review and evidence:** See saved category suggestions, confidence, reasons, and validation results.
- **Change lab:** Use **Run demo** for a quick preview, or choose your own test changes in **Change lab**. It shows how a new title, a removal, or a price change would be flagged without changing the saved catalogue.

The dashboard is an optional companion. It connects to a separate workflow and workbook, not the original assessment setup. Only the operator can start a real scan; the public demo runs in the browser. This repository contains the sanitized assessment export, not the hosted dashboard's configuration.

## How it works

1. **Discover**: Follow the site's pagination and validate the number of unique product URLs against the advertised count.
2. **Collect**: Fetch title, price, rating, source category, stock, description, URL, and UPC. Detail requests run sequentially, with pauses and bounded retries. Checkpoints let the next pass resume without starting over.
3. **Validate**: Check numeric fields, detect duplicates, and read back the staged records. Partial crawls do not replace the catalogue.
4. **Compare and classify**: Compare by UPC against the prior complete snapshot. The AI step selects 30 books, 15 from each vague category, and returns a suggested category, confidence, and a brief reason. Saved labels are reused only when the relevant inputs still match.
5. **Publish and verify**: Write to the workbook, preserve the previous snapshot, then read back the results. The sheet separates real changes from the simulation and model confidence from human review.

## Files

- [`workflow/catalogue-monitor.json`](workflow/catalogue-monitor.json): inactive n8n export, with no saved credentials or production workbook ID.
- [`setup/workbook-bootstrap.json`](setup/workbook-bootstrap.json): Google Sheets API request body for setting up a fresh test workbook.

## Run it in a test workspace

1. Create a **new, blank** Google spreadsheet with one tab whose URL ends in `gid=0`. Apply the bootstrap JSON as the body of `POST /v4/spreadsheets/{spreadsheetId}:batchUpdate` at `https://sheets.googleapis.com`, using Google Sheets OAuth with write access to that test file. The bootstrap creates the required tabs with fixed numeric IDs; manually matching the tab names without matching the IDs is not enough. Apply it once. Do not use it on an existing workbook.
2. In a local copy of the JSON, replace every `REPLACE_WITH_TEST_SHEET_ID` with the new spreadsheet's ID. Import that copy into n8n and leave it inactive. Then select your own Google Sheets OAuth credential in each of the Google Sheets HTTP Request nodes. Do not paste tokens into the JSON.
3. Use your own OpenAI-compatible n8n credential for **Classify with Gateway**. Select a model available to that credential that supports the Responses operation and test with fresh classifications. The export preserves the historical `gpt-4o-mini` setting; OpenAI lists its standard API retirement for **January 14, 2027**. See the [official deprecation notice](https://developers.openai.com/api/docs/deprecations). A run that reuses saved labels does not test the model.
4. Manually run the workflow and wait for the execution to finish before resuming. A **Partial** result is expected on a cold start. Run again until the terminal output says **Catalogue complete**. Check **Validation**, **Predictions**, and **Simulation**, and enter independent labels for the 10 books in **Review**.
5. Enable scheduled runs only after validating the setup. The default schedule starts on **Mondays at 09:00 Asia/Dhaka**. Follow-up ticks every three minutes during that hour resume the same crawl; they do not start a new full crawl.

The figures above are from the original deployment. This public export and bootstrap were checked structurally; they were not run against the live workbook. Prices and ratings come from a practice site and should not be used as market data. This repo does not contain private assessment materials, a live Sheet link, or execution logs.
