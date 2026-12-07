# Hotel Rates Control Center

Browser-based hotel rate review and Excel export. The app now uses local text rules instead of a paid AI API.

## Current workflow

- Upload the Excel master and an Outlook email saved as `.txt`, `.eml`, or `.html`.
- The browser looks for hotel names from the uploaded master, date ranges, currency and rate patterns, and common supplement terms.
- Each suggestion stays pending. Edit its fields, verify the market, then approve or reject it.
- For Charmillion offers covering Russian, CIS & East European markets, the rules create separate Moldova and Kazakhstan offers. They use the regular hotel tabs for Moldova and the `(K)` tabs for Kazakhstan, with the quoted price copied to both market entries.
- Export a separate `_updated.xlsx` file. The original file on disk is never edited.
- No OpenAI API call, API key, or server-side email processing is used. The workbook and email text are processed in the browser; review state is not saved after the page is closed or refreshed.

## Rules-based limits

This is pattern matching, not AI. Supplier layouts vary, so extraction can miss rates or misread a line. It does not invent missing values: inspect and edit every offer before approving it. Binary Outlook `.msg` files are not supported; export as Text Only (`.txt`) or `.eml`. Email attachments such as PDF rate sheets are not parsed in this version.

The app recognizes hotel names that appear in the master workbook. For the current multi-sheet master, it matches a hotel tab by name and flags the market for manual confirmation. Approved results for this template are added to `AI Rate Updates`; the app does not guess which hotel/date/market cell to overwrite. In a simple tabular workbook, it updates only a matched non-formula rate cell. Formula cells and supplement columns are left unchanged. ExcelJS may not preserve every advanced Excel feature, so validate exported copies before operational use.

The visible `DEMO` rows are examples only and cannot be exported as approved updates.

## Deploy on Vercel

The repository root contains `index.html`, `app.js`, and `vercel.json`; use `./` as the Root Directory and the `Other` preset. No environment variables or build command are required. Commit and push changes to GitHub to trigger a new deployment.

After the no-API version is deployed, remove the old `OPENAI_API_KEY` environment variable from the Vercel project. The app does not need it anymore. Keep deployment access protection enabled if the dashboard contains internal rates.

ExcelJS is loaded from jsDelivr in the browser to read and export workbooks. It is a library download, not an AI service; workbook/email contents are not sent to that CDN.

## Existing data folders

Keep master files, backups, incoming offers, processed offers, and reports in their existing data folders. Do not upload those files to the source-code repository.
