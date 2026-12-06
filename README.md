# Hotel Rates Control Center

Cloud-ready first version for reviewing hotel rate offers from Outlook email and updating an uploaded Excel master after manual approval.

## What is included

- Mixed Arabic / English responsive dashboard with a language switch.
- Excel master upload (`.xlsx` / `.xlsm`) and Outlook email upload (`.eml`, `.txt`, or saved email HTML).
- Server-side AI extraction endpoint. The API key stays on the cloud server.
- Hotel and market matching against the first worksheet's header row.
- Manual approve / reject queue and an in-session audit log.
- Export of approved rates to the matching master rate cell when it is a value cell. Formula cells and unmatched rows are written to an `AI Rate Updates` worksheet.
- The original master file on disk is never edited; export downloads a separate `_updated.xlsx` copy.

## Run locally

This project uses Vercel Functions. Install the Vercel CLI, then from this folder run `vercel dev`. Set `OPENAI_API_KEY` in a local `.env` file (never commit it). Optionally set `OPENAI_MODEL`.

ExcelJS is loaded from jsDelivr in the browser. Use a network-connected browser when opening the app.

## Deploy to cloud

Import `08_WebApp` as the project root in Vercel, deploy, then add `OPENAI_API_KEY` as a server-side environment variable and redeploy. The API endpoint is `/api/extract`.

Before sharing a live URL, turn on deployment access protection for the project. The first version does not include user accounts or database persistence.

## Data handling

The workbook is opened and edited in the browser. The uploaded email text is sent to this app's `/api/extract` endpoint, then forwarded to the configured OpenAI API for extraction. The API key remains server-side; the extraction request disables response storage. Neither uploads nor approval state are saved to a database in this version.

## Workbook expectations and limits

The app supports a simple table with a header row when hotel and rate columns can be detected. It also detects the multi-sheet hotel template currently in `01_Master` by using hotel worksheet names as matching candidates. For this custom template, the offer queue flags the market for manual review and approved offers are added to `AI Rate Updates`; the app does not guess which date/market/room cells to overwrite. For simple tabular workbooks, a manually approved rate is written to a matching non-formula rate cell. Formula cells and unmatched rates are recorded on the audit sheet. Existing sheets, cell values, formulas, and supplements are loaded into the export workbook. ExcelJS cannot guarantee preservation of every advanced Excel feature (for example some external connections, slicers, or vendor-specific extensions); validate a copy of the actual master before operational use.

The first version accepts email text formats. Export Outlook messages as `.eml` or `.txt`; binary `.msg` parsing and direct Microsoft Graph / Outlook sign-in are not included yet. AI suggestions are not persisted between browser sessions. The demo queue is sample data and is removed when a real email extraction succeeds.

## Existing data folders

Keep `01_Master`, `02_Backup`, incoming offers, processed offers, and reports as your data workflow. This application is separate in `08_WebApp`; do not put source master workbooks in the app folder.
