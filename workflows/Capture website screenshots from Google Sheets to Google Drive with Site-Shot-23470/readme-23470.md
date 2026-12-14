Capture website screenshots from Google Sheets to Google Drive with Site-Shot

https://n8nworkflows.xyz/workflows/capture-website-screenshots-from-google-sheets-to-google-drive-with-site-shot-23470


# Capture website screenshots from Google Sheets to Google Drive with Site-Shot

### 1. Workflow Overview

This workflow automates the process of capturing website screenshots using the Site-Shot service, storing them in Google Drive, and updating a tracking log in Google Sheets. It supports both manual execution and automated daily runs, making it suitable for periodic website auditing, visual regression tracking, or archiving landing pages.

The logical execution is segmented into five functional blocks:
- **1.1 Trigger and Configuration:** Handles workflow initialization via manual click or daily cron schedule, followed by centralizing configuration variables (sheet URL, folder ID, image preferences, and batch limits).
- **1.2 Data Ingestion and Filtering:** Reads rows from a Google Sheets document, normalizes URLs (adding HTTPS protocols if missing), generates unique file slugs, and filters target records based on status parameters.
- **1.3 Batch Processing and Capture:** Iterates through records sequentially, capturing screenshots via Site-Shot while automatically blocking ads and removing cookie banners.
- **1.4 Conditional Evaluation and Storage:** Evaluates capture success; successful captures are uploaded to Google Drive as timestamped image files, while failures are captured as error states.
- **1.5 Status Reporting and Loopback:** Updates individual rows in Google Sheets with results (Drive links, timestamps, "Done", or "Error" messages) before looping back to process the next batch item.

---

### 2. Block-by-Block Analysis

#### 2.1 Trigger and Configuration
- **Overview:** Initializes the execution pipeline either on demand or according to a recurring time-based rule, merging execution paths into a single settings configuration node.
- **Nodes Involved:** `Capture now`, `Every morning`, `Settings`
- **Node Details:**
  - `Capture now`
    - **Type & Role:** `n8n-nodes-base.manualTrigger` (Manual Trigger) — Allows execution on demand from the n8n UI.
    - **Configuration:** Default parameters (none required).
    - **Input/Output:** No input connections; outputs to `Settings`.
    - **Edge Cases:** None.
  - `Every morning`
    - **Type & Role:** `n8n-nodes-base.scheduleTrigger` (Schedule Trigger) — Automatically triggers the workflow daily.
    - **Configuration:** Rule configured to trigger at hour 7 (`07:00`).
    - **Input/Output:** No input connections; outputs to `Settings`.
    - **Edge Cases:** Timezone discrepancies depending on the n8n instance configuration.
  - `Settings`
    - **Type & Role:** `n8n-nodes-base.set` (Edit Fields / Set) — Centralizes global variables and options for subsequent nodes.
    - **Configuration:** Defines string, boolean, and numeric assignments (`sheet_url`, `drive_folder_id`, `full_page` [true], `image_format` [png], `max_pages_per_run` [25]).
    - **Key Expressions:** References raw parameter keys.
    - **Input/Output:** Inputs from `Capture now` or `Every morning`; outputs to `Read pages`.
    - **Edge Cases:** Missing or invalid placeholders for `YOUR_SHEET_ID` and `YOUR_DRIVE_FOLDER_ID`.

---

#### 2.2 Data Ingestion and Filtering
- **Overview:** Pulls data from the target Google Sheet, filters out already processed rows, normalizes web addresses, and builds systematic filenames.
- **Nodes Involved:** `Read pages`, `Pick pages to capture`, `One page at a time`
- **Node Details:**
  - `Read pages`
    - **Type & Role:** `n8n-nodes-base.googleSheets` (Google Sheets) — Reads data rows from the specified spreadsheet tab.
    - **Configuration:** Uses document ID parsed from `={{ $('Settings').first().json.sheet_url }}` and sheet name set to `Pages`.
    - **Input/Output:** Input from `Settings`; output to `Pick pages to capture`.
    - **Edge Cases:** API rate limits, missing sheet tabs, or invalid Google credentials.
  - `Pick pages to capture`
    - **Type & Role:** `n8n-nodes-base.code` (Code - JavaScript) — Filters rows where `status` is empty or set to "Retry", sanitizes URLs, creates file slugs, and enforces batch size limits.
    - **Configuration:** Custom JavaScript routine parsing input rows, appending `https://` if protocol is missing, creating timestamps (`yyyyLLdd-HHmm`), and slicing arrays up to `max_pages_per_run`.
    - **Key Expressions:** Uses `$now.toFormat('yyyyLLdd-HHmm')` and reads limits from `$('Settings').first().json`.
    - **Input/Output:** Input from `Read pages`; output to `One page at a time`.
    - **Edge Cases:** JavaScript runtime errors on malformed row objects.
  - `One page at a time`
    - **Type & Role:** `n8n-nodes-base.splitInBatches` (Split In Batches) — Loops through items sequentially (batch size: 1) to prevent API overloading.
    - **Configuration:** Default batch iteration.
    - **Input/Output:** Input from `Pick pages to capture`; outputs to `Capture page` (loop item) and terminates loop when complete.
    - **Edge Cases:** Infinite loop risks if loop completion isn't cleanly handled by downstream nodes.

---

#### 2.3 Batch Processing and Capture
- **Overview:** Communicates with the Site-Shot API to render and capture high-fidelity page images in real Chromium instances.
- **Nodes Involved:** `Capture page`
- **Node Details:**
  - `Capture page`
    - **Type & Role:** `n8n-nodes-siteshot.siteShot` (Site-Shot) — Captures website screenshots via community node integration.
    - **Configuration:** URL configured as `={{ $json.url }}`, options include format (`={{ $('Settings').first().json.image_format }}`), `blockAds: true`, full page (`={{ $('Settings').first().json.full_page }}`), and `removeCookieBanners: true`. Binary property assigned to `data`. Error handling set to continue regular output (`onError: continueRegularOutput`).
    - **Version Requirements:** Verified Site-Shot community node installed.
    - **Input/Output:** Input from `One page at a time`; output to `Captured?`.
    - **Edge Cases:** API key expiration, quota limits (100 free captures/month), invalid URL formatting resulting in request rejection or timeout.

---

#### 2.4 Conditional Evaluation and Storage
- **Overview:** Checks whether the screenshot was captured successfully or generated an error, routing it to either Google Drive storage or error logging.
- **Nodes Involved:** `Captured?`, `Upload to Drive`, `Mark failed`
- **Node Details:**
  - `Captured?`
    - **Type & Role:** `n8n-nodes-base.if` (If) — Evaluates API output validity.
    - **Configuration:** Condition checks if `$json.error` is `undefined`.
    - **Input/Output:** Input from `Capture page`; outputs True branch to `Upload to Drive` and False branch to `Mark failed`.
    - **Edge Cases:** Unexpected API payload alterations omitting expected error properties.
  - `Upload to Drive`
    - **Type & Role:** `n8n-nodes-base.googleDrive` (Google Drive) — Uploads the captured binary image file to the designated Drive directory.
    - **Configuration:** File name dynamically defined as `={{ $('One page at a time').item.json.file_name }}`, Google Drive instance (`My Drive`), target folder ID (`={{ $('Settings').first().json.drive_folder_id }}`), and binary field `data`.
    - **Input/Output:** Input from `Captured?` (True branch); output to `Mark done`.
    - **Edge Cases:** Storage quota limits on Google Drive, invalid folder ID permissions.
  - `Mark failed`
    - **Type & Role:** `n8n-nodes-base.googleSheets` (Google Sheets) — Updates spreadsheet row records with error status codes and diagnostic strings.
    - **Configuration:** Update operation on sheet `Pages` using `row_number` matching. Maps `status` to `Error`, records error text via `={{ $json.error }}`, and stamps update time.
    - **Input/Output:** Input from `Captured?` (False branch); output loops back to `One page at a time`.
    - **Edge Cases:** Sheet write locks or network timeouts during API calls.

---

#### 2.5 Status Reporting and Loopback
- **Overview:** Updates successfully processed spreadsheet rows with public Google Drive web links, completion status codes, and execution timestamps.
- **Nodes Involved:** `Mark done`
- **Node Details:**
  - `Mark done`
    - **Type & Role:** `n8n-nodes-base.googleSheets` (Google Sheets) — Updates the specific spreadsheet row upon successful capture and upload.
    - **Configuration:** Update operation targeting the `Pages` tab matching by `row_number`. Sets `status` to `Done`, sets `captured_at` to formatted current date/time, clears `error`, and assigns `screenshot_link` using the Drive file ID (`=https://drive.google.com/file/d/{{ $json.id }}/view`).
    - **Input/Output:** Input from `Upload to Drive`; output loops back to `One page at a time` to continue batch processing.
    - **Edge Cases:** Failure to write back row statuses due to schema mismatches or missing columns.

---

### 3. Summary Table

| Node Name | Node Type | Functional Role | Input Node(s) | Output Node(s) | Sticky Note |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `Capture now` | `manualTrigger` | Manual execution entry point | None | `Settings` | Start and settings<br>Manual run or a daily schedule. Fill in **Settings** first. |
| `Every morning` | `scheduleTrigger` | Automated daily trigger (07:00) | None | `Settings` | Start and settings<br>Manual run or a daily schedule. Fill in **Settings** first. |
| `Settings` | `set` | Centralizes variables and config options | `Capture now`, `Every morning` | `Read pages` | Start and settings<br>Manual run or a daily schedule. Fill in **Settings** first. |
| `Read pages` | `googleSheets` | Reads target rows from Google Sheets | `Settings` | `Pick pages to capture` | Pick rows<br>New rows and rows marked `Retry`, at most `max_pages_per_run` per run. |
| `Pick pages to capture` | `code` | Filters rows, normalizes URLs, manages batch limits | `Read pages` | `One page at a time` | Pick rows<br>New rows and rows marked `Retry`, at most `max_pages_per_run` per run. |
| `One page at a time` | `splitInBatches` | Iterates through filtered rows sequentially | `Pick pages to capture` | `Capture page` (loop), Loop end | Pick rows<br>New rows and rows marked `Retry`, at most `max_pages_per_run` per run. |
| `Capture page` | `siteShot` | Captures website screenshots via Site-Shot | `One page at a time` | `Captured?` | Capture with Site-Shot<br>One page at a time. A failed capture continues with the reason instead of stopping the run. |
| `Captured?` | `if` | Validates if screenshot capture succeeded | `Capture page` | `Upload to Drive`, `Mark failed` | Capture with Site-Shot<br>One page at a time. A failed capture continues with the reason instead of stopping the run. |
| `Upload to Drive` | `googleDrive` | Uploads screenshot image to Google Drive | `Captured?` | `Mark done` | Save and write back<br>Image to Drive, then `Done` and the link to the row. Failures write `Error` and the reason. |
| `Mark done` | `googleSheets` | Updates row status to Done and logs Drive URL | `Upload to Drive` | `One page at a time` | Save and write back<br>Image to Drive, then `Done` and the link to the row. Failures write `Error` and the reason. |
| `Mark failed` | `googleSheets` | Updates row status to Error and logs reason | `Captured?` | `One page at a time` | Save and write back<br>Image to Drive, then `Done` and the link to the row. Failures write `Error` and the reason. |

---

### 4. Reproducing the Workflow from Scratch

1. **Create Triggers and Setup Node:**
   - Add a **Manual Trigger** node (`Capture now`).
   - Add a **Schedule Trigger** node (`Every morning`) and configure it with a daily interval set to trigger at hour `7`.
   - Add an **Edit Fields (Set)** node named `Settings`. Connect both triggers to this node. Inside `Settings`, create the following string/boolean/number assignments:
     - `sheet_url` (String): `https://docs.google.com/spreadsheets/d/YOUR_SHEET_ID/edit`
     - `drive_folder_id` (String): `YOUR_DRIVE_FOLDER_ID`
     - `full_page` (Boolean): `true`
     - `image_format` (String): `png`
     - `max_pages_per_run` (Number): `25`

2. **Ingest and Filter Data:**
   - Add a **Google Sheets** node named `Read pages`. Connect `Settings` to it. Set operation to *Get Many* or configure document parameters using the expression `={{ $('Settings').first().json.sheet_url }}` and sheet name `Pages`.
   - Add a **Code** node named `Pick pages to capture` and connect `Read pages` to it. Paste the JavaScript filtering routine that normalizes URLs, handles blank statuses or "Retry" flags, formats slugs, and checks the run limits.
   - Add a **Split In Batches** node named `One page at a time` and connect `Pick pages to capture` to it.

3. **Configure Capture Integration:**
   - Add the verified community **Site-Shot** node named `Capture page`. Connect the loop output of `One page at a time` to it.
     - Set URL parameter to `={{ $json.url }}`.
     - Configure Options: `format` = `={{ $('Settings').first().json.image_format }}`, `blockAds` = `true`, `fullPage` = `={{ $('Settings').first().json.full_page }}`, `removeCookieBanners` = `true`.
     - Set binary property name to `data`.
     - In node settings, set error handling behavior to **Continue Regular Output** (`onError: continueRegularOutput`).
   - Configure a Site-Shot API credential and connect it.

4. **Add Conditional Logic and Storage Actions:**
   - Add an **If** node named `Captured?` and connect `Capture page` to it. Set condition to check if `={{ $json.error === undefined }}` evaluates to true.
   - Add a **Google Drive** node named `Upload to Drive`. Connect the True output branch of `Captured?` to it.
     - Set operation to *Upload*.
     - Set Name parameter to `={{ $('One page at a time').item.json.file_name }}`.
     - Set Folder ID to `={{ $('Settings').first().json.drive_folder_id }}`.
     - Set Input Data Field Name to `data`.
     - Connect Google Drive OAuth2 credentials.
   - Add a **Google Sheets** node named `Mark done`. Connect `Upload to Drive` to it.
     - Set operation to *Update*.
     - Configure document ID via settings expression and sheet name to `Pages`.
     - Enable matching by `row_number`.
     - Map fields: `row_number` (`={{ $('One page at a time').item.json.row_number }}`), `status` (`Done`), `screenshot_link` (`=https://drive.google.com/file/d/{{ $json.id }}/view`), `captured_at` (`={{ $now.toFormat('yyyy-LL-dd HH:mm') }}`), and clear `error`.
     - Connect this node's output back to the loop input of `One page at a time`.
   - Add a **Google Sheets** node named `Mark failed`. Connect the False output branch of `Captured?` to it.
     - Set operation to *Update*.
     - Configure document ID via settings expression and sheet name to `Pages`.
     - Enable matching by `row_number`.
     - Map fields: `row_number` (`={{ $('One page at a time').item.json.row_number }}`), `status` (`Error`), `error` (`={{ $json.error }}`), and `captured_at` (`={{ $now.toFormat('yyyy-LL-dd HH:mm') }}`).
     - Connect this node's output back to the loop input of `One page at a time`.

---

### 5. General Notes & Resources

| Note Content | Context or Link |
| :--- | :--- |
| Site-Shot API Key Registration | Get an API key at [Site-Shot Start](https://www.site-shot.com/start/) (Free plan includes 100 captures per month without a credit card). |
| Google Sheets Column Schema | Ensure your spreadsheet tab named `Pages` contains the exact columns: `url`, `status`, `screenshot_link`, `captured_at`, and `error`. |