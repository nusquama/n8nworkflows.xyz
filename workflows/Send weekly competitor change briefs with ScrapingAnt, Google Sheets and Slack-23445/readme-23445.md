Send weekly competitor change briefs with ScrapingAnt, Google Sheets and Slack

https://n8nworkflows.xyz/workflows/send-weekly-competitor-change-briefs-with-scrapingant--google-sheets-and-slack-23445


# Send weekly competitor change briefs with ScrapingAnt, Google Sheets and Slack

### 1. Workflow Overview

This workflow automates weekly competitor intelligence gathering. Every Monday, it reads a list of competitor websites from Google Sheets, scans their homepages using ScrapingAnt AI Extract to discover key tracking pages (pricing, changelog, blog, careers) and navigation menus, extracts structured data from those pages, compares results against historical snapshots to detect changes (such as new features, repricing, or removed plans), saves updated snapshots, and formats/posts a consolidated intelligence brief to a Slack channel.

The logical flow is structured into six functional blocks:
- **1.1 Initialization & Configuration:** Triggers the workflow weekly and establishes global runtime parameters (Google Sheets URL, product context, and target Slack channel).
- **1.2 Competitor Discovery & Homepage Scanning:** Reads the competitor database from Google Sheets and performs an initial AI-driven scan of each competitor’s homepage to extract navigation structures and locate tracking URLs.
- **1.3 Page List Construction & Filtering:** Processes homepage scan results into discrete target tracking items, prioritizing manual sheet overrides and routing pages that require deep extraction.
- **1.4 Deep Page Data Extraction:** Executes targeted AI extractions on discovered pages using headless scraping parameters while handling extraction failures gracefully.
- **1.5 Snapshot Comparison & Persistence:** Merges extracted page data, retrieves historical state from Google Sheets, performs deterministic diff analysis on stable facts (ignoring variable AI wording), and persists updated snapshots.
- **1.6 Brief Generation & Delivery:** Compiles change metrics, warnings, and structured notes into a single formatted Slack message and broadcasts it to the team channel.

---

### 2. Block-by-Block Analysis

#### 2.1 Initialization & Configuration
- **Overview:** Initializes the schedule for execution every Monday morning and loads centralized configuration variables required across downstream nodes.
- **Nodes Involved:** `Run every Monday`, `Settings`
- **Node Details:**
  - **Run every Monday**
    - Type: `n8n-nodes-base.scheduleTrigger`
    - Role: Triggers the execution pipeline on a cron schedule (every Monday at 08:00).
    - Configuration: Interval configured for weekly execution on day 1 at hour 8.
    - Input/Output: Inputs none; outputs execution payload to `Settings`.
  - **Settings**
    - Type: `n8n-nodes-base.set`
    - Role: Establishes global parameters (`googleSheetUrl`, `myProduct`, and `slackChannel`).
    - Configuration: Static string variable assignments.
    - Input/Output: Connected from `Run every Monday`; outputs to `Read competitors`.
    - Edge Cases: Incorrect Google Sheet URL or unformatted Slack channel string will cause downstream integration failures.

#### 2.2 Competitor Discovery & Homepage Scanning
- **Overview:** Loads competitor profiles from the Google Sheets database and scans each homepage using ScrapingAnt AI extraction to identify tracking pages and navigation links.
- **Nodes Involved:** `Read competitors`, `Scan homepage with ScrapingAnt AI`
- **Node Details:**
  - **Read competitors**
    - Type: `n8n-nodes-base.googleSheets`
    - Role: Reads records from the “Competitors” tab of the configured Google Sheet.
    - Configuration: Uses dynamic document ID resolved from `{{ $('Settings').first().json.googleSheetUrl }}` and selects sheet name `Competitors`.
    - Input/Output: Input from `Settings`; outputs competitor object records to `Scan homepage with ScrapingAnt AI`.
  - **Scan homepage with ScrapingAnt AI**
    - Type: `n8n-nodes-scrapingant.scrapingAnt`
    - Role: Performs an AI extraction operation on the competitor's website homepage.
    - Configuration: Operation set to `aiExtract`. Extract URL mapped to `={{ $json.website }}`. Extract properties targets pricing, changelog, blog, careers URLs, and main navigation (list of link text and URL). Retry on fail enabled (max 2 tries, 5000ms wait). Error handling set to continue regular output (`onError: continueRegularOutput`).
    - Input/Output: Input from `Read competitors`; outputs scan results to `Build page list`.
    - Edge Cases: Timeout or network failure on target websites. Handled by `continueRegularOutput` to prevent workflow crashes.

#### 2.3 Page List Construction & Filtering
- **Overview:** Transforms raw homepage scan output into a structured list of pages to track, combining manual sheet overrides with AI-discovered links, and determines whether deep extraction is necessary.
- **Nodes Involved:** `Build page list`, `Needs extraction?`
- **Node Details:**
  - **Build page list**
    - Type: `n8n-nodes-base.code`
    - Role: Executes JavaScript logic to normalize URLs, parse navigation trees, map page types (pricing, changelog, blog, careers), and evaluate prioritization rules.
    - Configuration: Custom JavaScript processing items and referencing global product context via `$('Settings').first().json.myProduct`.
    - Input/Output: Input from `Scan homepage with ScrapingAnt AI`; outputs normalized page objects to `Needs extraction?`.
  - **Needs extraction?**
    - Type: `n8n-nodes-base.if`
    - Role: Conditional branch router that separates static site structure entries from pages requiring deep AI extraction.
    - Configuration: Condition checks if `{{ $json.needs_extract === true }}`.
    - Input/Output: Input from `Build page list`; true output goes to `Extract page data with ScrapingAnt AI`, false output goes to `Merge pages` (index 1).

#### 2.4 Deep Page Data Extraction
- **Overview:** Executes AI-driven data extraction on specific tracking pages (pricing structures, release updates, job boards) and attaches results back to the tracking data stream.
- **Nodes Involved:** `Extract page data with ScrapingAnt AI`, `Attach extracted data`, `Merge pages`
- **Node Details:**
  - **Extract page data with ScrapingAnt AI**
    - Type: `n8n-nodes-scrapingant.scrapingAnt`
    - Role: Extracts structured JSON properties from specific target URLs.
    - Configuration: Operation set to `aiExtract`. Target URL mapped to `={{ $json.url }}`. Extract properties mapped dynamically to `={{ $json.extract_properties }}`. Error handling set to continue regular output.
    - Input/Output: Input from `Needs extraction?` (true branch); outputs extracted payloads to `Attach extracted data`.
  - **Attach extracted data**
    - Type: `n8n-nodes-base.code`
    - Role: Merges extracted page fields back with their corresponding parent page metadata objects.
    - Configuration: JavaScript mapping matching parent page items from `Needs extraction?`.
    - Input/Output: Input from `Extract page data with ScrapingAnt AI`; outputs combined records to `Merge pages` (index 0).
  - **Merge pages**
    - Type: `n8n-nodes-base.merge`
    - Role: Reconciles extracted pages and non-extracted pages into a unified execution stream.
    - Configuration: Default merge mode combining inputs from `Attach extracted data` and `Needs extraction?`.
    - Input/Output: Inputs from `Attach extracted data` and `Needs extraction?`; outputs unified data stream to `Read saved snapshots`.

#### 2.5 Snapshot Comparison & Persistence
- **Overview:** Pulls historical baseline data from Google Sheets, performs deterministic diff comparisons on stable entities, compiles change logs, and updates saved snapshots.
- **Nodes Involved:** `Read saved snapshots`, `Compare with last snapshot`, `Save snapshots`
- **Node Details:**
  - **Read saved snapshots**
    - Type: `n8n-nodes-base.googleSheets`
    - Role: Loads existing historical snapshots from the “Snapshots” tab of the Google Sheet.
    - Configuration: Document ID set dynamically via `Settings`. `executeOnce` enabled to load the full snapshot table once. `alwaysOutputData` enabled.
    - Input/Output: Input from `Merge pages`; outputs saved snapshot rows to `Compare with last snapshot`.
  - **Compare with last snapshot**
    - Type: `n8n-nodes-base.code`
    - Role: Evaluates current page state against stored snapshots, identifying new, removed, or repriced items while filtering out volatile AI summary variations.
    - Configuration: JavaScript logic implementing text normalization, list extraction, and change formatting.
    - Input/Output: Input from `Read saved snapshots`; outputs evaluated change objects to `Save snapshots` and `Build weekly brief`.
  - **Save snapshots**
    - Type: `n8n-nodes-base.googleSheets`
    - Role: Persists updated page snapshots, status indicators, and change timestamps back to the Google Sheets database.
    - Configuration: Operation set to `appendOrUpdate`. Matching column set to `key`. Mapped fields include `key`, `url`, `status`, `snapshot`, `page_type`, `competitor`, `last_change`, and `last_checked`.
    - Input/Output: Input from `Compare with last snapshot`; outputs persistence confirmation.

#### 2.6 Brief Generation & Delivery
- **Overview:** Aggregates all competitor changes, failure warnings, and baseline status notes into a single cohesive message and posts it directly to the target Slack channel.
- **Nodes Involved:** `Build weekly brief`, `Post brief to Slack`
- **Node Details:**
  - **Build weekly brief**
    - Type: `n8n-nodes-base.code`
    - Role: Formats markdown-compatible Slack messages grouping updates by competitor, highlighting changed metrics, and detailing failed extractions.
    - Configuration: JavaScript aggregation processing all incoming items into a single summary payload.
    - Input/Output: Input from `Compare with last snapshot`; outputs formatted text string to `Post brief to Slack`.
  - **Post brief to Slack**
    - Type: `n8n-nodes-base.slack`
    - Role: Sends the formatted competitor intelligence brief to the configured Slack channel.
    - Configuration: Operation set to send message. Text mapped to `={{ $json.message }}`. Channel ID resolved via `={{ $('Settings').first().json.slackChannel }}`. Authentication set to `oAuth2`. Link/media unfurling disabled.
    - Input/Output: Input from `Build weekly brief`; terminal node.
    - Edge Cases: Invalid Slack OAuth2 token or non-existent channel name will cause dispatch failure.

---

### 3. Summary Table

| Node Name | Node Type | Functional Role | Input Node(s) | Output Node(s) | Sticky Note |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Run every Monday** | `n8n-nodes-base.scheduleTrigger` | Triggers the workflow weekly | None | Settings | |
| **Settings** | `n8n-nodes-base.set` | Stores global configuration variables | Run every Monday | Read competitors | |
| **Read competitors** | `n8n-nodes-base.googleSheets` | Reads competitor list from sheet | Settings | Scan homepage with ScrapingAnt AI | |
| **Scan homepage with ScrapingAnt AI** | `n8n-nodes-scrapingant.scrapingAnt` | Scans competitor homepage for tracking links | Read competitors | Build page list | 1. Find the pages worth tracking<br>AI extraction reads each homepage and finds pricing, changelog, blog and careers pages and the main navigation. Your URLs in the sheet take priority. |
| **Build page list** | `n8n-nodes-base.code` | Normalizes and prioritizes tracking pages | Scan homepage with ScrapingAnt AI | Needs extraction? | 1. Find the pages worth tracking<br>AI extraction reads each homepage and finds pricing, changelog, blog and careers pages and the main navigation. Your URLs in the sheet take priority. |
| **Needs extraction?** | `n8n-nodes-base.if` | Routes pages requiring deep AI extraction | Build page list | Extract page data with ScrapingAnt AI, Merge pages | 2. Read each page with ScrapingAnt<br>Only the fields that matter per page type are extracted as JSON. Failed pages continue and are listed in the brief. |
| **Extract page data with ScrapingAnt AI** | `n8n-nodes-scrapingant.scrapingAnt` | Extracts structured data from target pages | Needs extraction? | Attach extracted data | 2. Read each page with ScrapingAnt<br>Only the fields that matter per page type are extracted as JSON. Failed pages continue and are listed in the brief. |
| **Attach extracted data** | `n8n-nodes-base.code` | Attaches extracted data to page metadata | Extract page data with ScrapingAnt AI | Merge pages | 2. Read each page with ScrapingAnt<br>Only the fields that matter per page type are extracted as JSON. Failed pages continue and are listed in the brief. |
| **Merge pages** | `n8n-nodes-base.merge` | Unifies extracted and non-extracted pages | Needs extraction?, Attach extracted data | Read saved snapshots | 3. What changed since last week<br>New items, removed plans or jobs, and price changes. Only names and prices are compared, so different AI wording never triggers an alert. Snapshots are saved for the next run. |
| **Read saved snapshots** | `n8n-nodes-base.googleSheets` | Loads historical snapshots | Merge pages | Compare with last snapshot | 3. What changed since last week<br>New items, removed plans or jobs, and price changes. Only names and prices are compared, so different AI wording never triggers an alert. Snapshots are saved for the next run. |
| **Compare with last snapshot** | `n8n-nodes-base.code` | Compares current data with saved snapshots | Read saved snapshots | Save snapshots, Build weekly brief | 3. What changed since last week<br>New items, removed plans or jobs, and price changes. Only names and prices are compared, so different AI wording never triggers an alert. Snapshots are saved for the next run. |
| **Save snapshots** | `n8n-nodes-base.googleSheets` | Saves updated snapshots to sheet | Compare with last snapshot | None | 3. What changed since last week<br>New items, removed plans or jobs, and price changes. Only names and prices are compared, so different AI wording never triggers an alert. Snapshots are saved for the next run. |
| **Build weekly brief** | `n8n-nodes-base.code` | Formats change brief into Slack message | Compare with last snapshot | Post brief to Slack | 4. Send the brief<br>One Slack message per run, grouped by competitor, with source links and "why it matters" notes written by ScrapingAnt AI. Pages that could not be read are listed at the end. |
| **Post brief to Slack** | `n8n-nodes-base.slack` | Posts brief message to Slack channel | Build weekly brief | None | 4. Send.the brief<br>One Slack message per run, grouped by competitor, with source links and "why it matters" notes written by ScrapingAnt AI. Pages that could not be read are listed at the end. |

---

### 4. Reproducing the Workflow from Scratch

Follow these sequential steps to recreate the workflow in n8n manually:

1. **Create the Trigger Node:**
   - Add a **Schedule Trigger** node named `Run every Monday`.
   - Set interval configuration to trigger weekly on Day 1 at 08:00.

2. **Configure Global Settings:**
   - Add a **Set** node named `Settings`.
   - Create three string assignments:
     - `googleSheetUrl`: `https://docs.google.com/spreadsheets/d/YOUR_SHEET_ID/edit`
     - `myProduct`: `Describe your product in one sentence, e.g. 'A web scraping API for developers, priced from $19/month'`
     - `slackChannel`: `#competitor-intel`
   - Connect `Run every Monday` to `Settings`.

3. **Read Competitor Data:**
   - Add a **Google Sheets** node named `Read competitors`.
   - Set authentication using Google Sheets OAuth2 credentials.
   - Configure Document ID to `={{ $('Settings').first().json.googleSheetUrl }}` and Sheet Name to `Competitors`.
   - Connect `Settings` to `Read competitors`.

4. **Scan Homepages:**
   - Add a **ScrapingAnt** community node named `Scan homepage with ScrapingAnt AI`.
   - Configure authentication using ScrapingAnt API credentials.
   - Set Operation to `aiExtract`.
   - Set Extract URL to `={{ $json.website }}`.
   - Set Extract Properties to `pricing page url, changelog or release notes page url, blog page url, careers or jobs page url, main navigation(list: link text, url)`.
   - Enable retry on fail (max 2 tries, 5000ms wait) and error handling to continue regular output.
   - Connect `Read competitors` to `Scan homepage with ScrapingAnt AI`.

5. **Build Page List:**
   - Add a **Code** node named `Build page list`.
   - Paste the JavaScript implementation responsible for mapping page types (`pricing`, `changelog`, `blog`, `careers`), handling absolute URL resolution, and creating tracking page objects.
   - Connect `Scan homepage with ScrapingAnt AI` to `Build page list`.

6. **Add Conditional Router:**
   - Add an **If** node named `Needs extraction?`.
   - Set condition rule to check if `{{ $json.needs_extract === true }}` (boolean operator `true`).
   - Connect `Build page list` to `Needs extraction?`.

7. **Extract Page Data:**
   - Add a **ScrapingAnt** community node named `Extract page data with ScrapingAnt AI`.
   - Set Operation to `aiExtract`.
   - Set Extract URL to `={{ $json.url }}`.
   - Set Extract Properties to `={{ $json.extract_properties }}`.
   - Enable retry on fail and error handling to continue regular output.
   - Connect the `true` output of `Needs extraction?` to this node.

8. **Attach Extracted Data & Merge:**
   - Add a **Code** node named `Attach extracted data` and connect `Extract page data with ScrapingAnt AI` to it.
   - Add a **Merge** node named `Merge pages`.
   - Connect `Attach extracted data` to index 0 and the `false` output of `Needs extraction?` to index 1 of `Merge pages`.

9. **Load Snapshots & Compare:**
   - Add a **Google Sheets** node named `Read saved snapshots`.
   - Set Document ID to `={{ $('Settings').first().json.googleSheetUrl }}`, Sheet Name to `Snapshots`. Enable `executeOnce` and `alwaysOutputData`. Connect `Merge pages` to it.
   - Add a **Code** node named `Compare with last snapshot`. Paste the comparison logic handling stable fact diffs, normalization, and change string generation. Connect `Read saved snapshots` to it.

10. **Save Snapshots & Build Brief:**
    - Add a **Google Sheets** node named `Save snapshots`. Set operation to `appendOrUpdate`, matching columns to `key`, and map database fields (`key`, `competitor`, `page_type`, `url`, `status`, `snapshot`, `last_checked`, `last_change`). Connect `Compare with last snapshot` output 0 to it.
    - Add a **Code** node named `Build weekly brief` to format the grouped Slack message payload. Connect `Compare with last snapshot` output 0 to it.

11. **Post to Slack:**
    - Add a **Slack** node named `Post brief to Slack`.
    - Set authentication to Slack OAuth2 credentials.
    - Set Message Text to `={{ $json.message }}` and channel ID to `={{ $('Settings').first().json.slackChannel }}`. Disable link/media unfurling.
    - Connect `Build weekly brief` to `Post brief to Slack`.

---

### 5. General Notes & Resources

| Note Content | Context or Link |
| :--- | :--- |
| ScrapingAnt API Signup | [https://app.scrapingant.com/signup](https://app.scrapingant.com/signup) (10,000 free API credits per month, no credit card required) |
| ScrapingAnt Credits Cost Documentation | [https://docs.scrapingant.com/credits-cost](https://docs.scrapingant.com/credits-cost) |
| System Version Compatibility | Tested on n8n 2.48 with `n8n-nodes-scrapingant` version 0.1.6 |