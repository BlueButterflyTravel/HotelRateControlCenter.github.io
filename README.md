# Hotel Rates Control Center

Browser-based hotel rate review and Excel export. The app now uses local text rules instead of a paid AI API.

## Current workflow

- Upload the Excel master, then either paste the supplier email text into the dashboard or upload an email saved as `.txt`, `.eml`, or `.html`.
- The browser looks for hotel names from the uploaded master, date ranges, currency and rate patterns, and common supplement terms.
- Each suggestion stays pending. Verify the hotel, market, date range, per-person rate and target DBL cell, then approve or reject it.
- For Charmillion offers covering Russian, CIS & East European markets, the rules create separate Moldova and Kazakhstan offers. They use the regular hotel tabs for Moldova and the `(K)` tabs for Kazakhstan, with the quoted price copied to both market entries.
- Export a separate `_updated.xlsx` file. For hotel-tab workbooks, approved rates update the exact matching date column's first DBL formula as `=perPersonRate*2`; other formulas remain unchanged. An `Approved Rate Updates` worksheet records every approved change and cell address. The original file on disk is never edited.
- No OpenAI API call, API key, or server-side email processing is used. The workbook and email text are processed in the browser; review state is not saved after the page is closed or refreshed.

## Rules-based limits

This is pattern matching, not AI. Supplier layouts vary, so extraction can miss rates or misread a line. It does not invent missing values: inspect and edit every offer before approving it. Binary Outlook `.msg` files are not supported as uploads; copy/paste the message text or export as Text Only (`.txt`) or `.eml`. Email attachments such as PDF rate sheets are not parsed in this version.

The app recognizes Charmillion hotel tabs in the multi-sheet master, selects the Moldova or Kazakhstan tab from the market, and matches an exact date header plus the first DBL row. Approval is blocked when the exact target cell cannot be confirmed. The export patches only approved DBL formula cells and adds an `Approved Rate Updates` report sheet while retaining the other workbook package parts, formulas, drawings, images and macro parts. Inspect the updated copy before operational use.

The visible `DEMO` rows are examples only and cannot be exported as approved updates.

## Deploy on Vercel

The repository root contains `index.html`, `app.js`, and `vercel.json`; use `./` as the Root Directory and the `Other` preset. No environment variables or build command are required. Commit and push changes to GitHub to trigger a new deployment.

After the no-API version is deployed, remove the old `OPENAI_API_KEY` environment variable from the Vercel project. The app does not need it anymore. Keep deployment access protection enabled if the dashboard contains internal rates.

ExcelJS and JSZip are loaded from jsDelivr in the browser. ExcelJS reads the workbook for matching; JSZip adds the approved-rate worksheet while retaining the original workbook parts. These are library downloads, not AI services; workbook/email contents are not sent to those CDNs.

## Existing data folders

Keep master files, backups, incoming offers, processed offers, and reports in their existing data folders. Do not upload those files to the source-code repository.

## Use this project on another computer

The source project is the GitHub repository [BlueButterflyTravel/HotelRateControlCenter.github.io](https://github.com/BlueButterflyTravel/HotelRateControlCenter.github.io). On each computer, clone it with `git clone https://github.com/BlueButterflyTravel/HotelRateControlCenter.github.io.git`, then open the cloned `HotelRateControlCenter.github.io` folder as a project in Codex. Pull before starting work on a device, then commit and push after changes so another device can pull the same version. Codex's local project list is stored on each device; GitHub keeps the project files and their version history in sync. Master workbooks and supplier emails stay on the user's device and should not be committed.
