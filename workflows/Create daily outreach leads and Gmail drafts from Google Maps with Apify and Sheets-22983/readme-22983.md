Create daily outreach leads and Gmail drafts from Google Maps with Apify and Sheets

https://n8nworkflows.xyz/workflows/create-daily-outreach-leads-and-gmail-drafts-from-google-maps-with-apify-and-sheets-22983


# Create daily outreach leads and Gmail drafts from Google Maps with Apify and Sheets

### 1. Workflow Overview

This workflow automates the generation of daily B2B outreach leads and corresponding Gmail draft messages by scraping Google Maps via Apify. It runs on a scheduled basis (every weekday at 6:00 AM) or can be triggered manually. The system ensures incremental data management by automatically creating or locating a centralized Google Sheet, filtering out previously contacted domains, harvesting role-based email addresses from company websites, logging new entries, and generating un-sent draft emails for human review.

The workflow logic is categorized into the following functional blocks:

- **1.1 Trigger & Configuration**: Initiates the workflow via schedule or manual input, sets environment parameters (searches, cities, daily lead limits, templates), and dynamically provisions or retrieves the target Google Sheet.
- **1.2 Lead Discovery & Filtering**: Reads existing records from Google Sheets to compile a deduplication blocklist, calculates a rotating search/city pair based on the current date, queries Apify's Google Maps Scraper, and filters out closed businesses, listings without websites, and duplicate domains.
- **1.3 Role Inbox Extraction**: Aggregates verified website domains, runs Apify’s Website Contact Extractor, and parses results to identify valid role-based email addresses (e.g., `info@`, `hello@`, `sales@`), intentionally discarding personal-looking addresses.
- **1.4 Gap Filling**: Isolates companies that failed to yield an inbox during the initial extraction phase, routes them through Apify’s Website Email Scraper, and applies identical role-inbox filtering rules.
- **1.5 Data Logging & Draft Generation**: Merges discovered lead sets, appends new company records to Google Sheets, filters for leads possessing confirmed inboxes, hydrates localized email templates, and provisions Gmail drafts without triggering automated sending.

---

### 2. Block-by-Block Analysis

#### 2.1 Trigger & Configuration
- **Overview:** Establishes execution schedules, handles manual operational overrides, configures core pipeline variables, and dynamically manages target spreadsheet resources.
- **Nodes Involved:** 
  - `Weekdays at 6 AM`
  - `Run manually`
  - `Settings`
  - `Find the Sheet by name`
  - `Sheet exists?`
  - `Use the existing Sheet`
  - `Create the Sheet (first run)`
  - `Write the header rows`
  - `Use the new Sheet`
  - `Sheet ready`
- **Node Details:**
  - **Weekdays at 6 AM**
    - *Type/Role:* Schedule Trigger (`n8n-nodes-base.scheduleTrigger`)
    - *Configuration:* Evaluates a standard cron expression (`0 6 * * 1-5`).
    - *Input/Output:* None -> Triggers `Settings`.
    - *Failure/Edge Cases:* Timezone misconfigurations on the n8n host will shift execution hours.
  - **Run manually**
    - *Type/Role:* Manual Trigger (`n8n-nodes-base.manualTrigger`)
    - *Configuration:* Default manual execution button.
    - *Input/Output:* None -> Triggers `Settings`.
  - **Settings**
    - *Type/Role:* Set Node (`n8n-nodes-base.set`)
    - *Configuration:* Assigns static variables: `searches`, `cities`, `newPerDay` (numeric), `senderName`, `subject`, `body`, and `sheetName`.
    - *Input/Output:* Receives trigger payload -> Outputs parameters to `Find the Sheet by name`.
  - **Find the Sheet by name**
    - *Type/Role:* HTTP Request (`n8n-nodes-base.httpRequest`)
    - *Configuration:* Queries Google Drive API (`https://www.googleapis.com/drive/v3/files`) using a query filter matching `sheetName` and `mimeType = 'application/vnd.google-apps.spreadsheet'`. Authenticated via Google Sheets OAuth2 API.
    - *Input/Output:* Receives `Settings` -> Outputs file array to `Sheet exists?`.
    - *Failure/Edge Cases:* Authentication expiration or missing Google Drive read permissions.
  - **Sheet exists?**
    - *Type/Role:* If Node (`n8n-nodes-base.if`)
    - *Configuration:* Condition checks if `{{ ($json.files || []).length > 0 }}`.
    - *Input/Output:* Receives Drive API response -> True branch to `Use the existing Sheet`, False branch to `Create the Sheet (first run)`.
  - **Use the existing Sheet**
    - *Type/Role:* Set Node (`n8n-nodes-base.set`)
    - *Configuration:* Extracts `sheetId` and `sheetUrl` from the first returned Google Drive file object.
    - *Input/Output:* Receives file payload -> Outputs spreadsheet identifiers to `Sheet ready`.
  - **Create the Sheet (first run)**
    - *Type/Role:* Google Sheets Node (`n8n-nodes-base.googleSheets`)
    - *Configuration:* Creates a new Google Spreadsheet using `sheetName` from the `Settings` node, establishing a worksheet titled `Leads`.
    - *Input/Output:* Receives empty match -> Outputs new spreadsheet metadata to `Write the header rows`.
  - **Write the header rows**
    - *Type/Role:* HTTP Request (`n8n-nodes-base.httpRequest`)
    - *Configuration:* Executes a POST request to Google Sheets API (`values:batchUpdate`) inserting column headers (`date`, `company`, `website`, `domain`, `inbox`, `inbox_source`, `category`, `city`, `rating`, `google_maps_url`, `status`) at `'Leads'!A1`.
    - *Input/Output:* Receives new sheet ID -> Outputs API response to `Use the new Sheet`.
  - **Use the new Sheet**
    - *Type/Role:* Set Node (`n8n-nodes-base.set`)
    - *Configuration:* Maps newly generated spreadsheet identifiers (`spreadsheetId` and `spreadsheetUrl`) into standard `sheetId` and `sheetUrl` variables.
    - *Input/Output:* Receives API response -> Outputs to `Sheet ready`.
  - **Sheet ready**
    - *Type/Role:* No-Op Node (`n8n-nodes-base.noOp`)
    - *Configuration:* Acts as a convergence point for existing and newly created sheets.
    - *Input/Output:* Receives sheet identifiers -> Outputs to `Read Leads tab`.

---

#### 1.2 Lead Discovery & Filtering
- **Overview:** Reads existing CRM rows to prevent duplicates, determines the active daily search/city pairing via index rotation, scrapes local business listings from Google Maps, and filters out invalid or redundant targets.
- **Nodes Involved:**
  - `Read Leads tab`
  - `Known domains`
  - `Google Maps search`
  - `New companies with a website`
- **Node Details:**
  - **Read Leads tab**
    - *Type/Role:* Google Sheets Node (`n8n-nodes-base.googleSheets`)
    - *Configuration:* Reads all rows from the `Leads` tab using `documentId` sourced from `Sheet ready`. Has `alwaysOutputData` enabled.
    - *Input/Output:* Receives execution signal -> Outputs existing sheet rows to `Known domains`.
    - *Failure/Edge Cases:* Fails if the `Leads` tab is accidentally renamed or deleted.
  - **Known domains**
    - *Type/Role:* Code Node (`n8n-nodes-base.code`, JavaScript)
    - *Configuration:* Parses existing sheet rows to isolate existing domains. Calculates a rotating search/city index based on weekdays elapsed since epoch (`1970-01-05`), ensuring weekends reuse Friday's pair. Outputs target search strings and execution limits.
    - *Input/Output:* Receives sheet rows -> Outputs search payload (`known`, `search`, `city`, `searchStrings`, `max`) to `Google Maps search`.
  - **Google Maps search**
    - *Type/Role:* Apify Actor Node (`@apify/n8n-nodes-apify.apify`)
    - *Configuration:* Executes actor `santamaria-automations/google-maps-scraper` with a 900-second timeout, memory limit of 1024MB, and a cost cap (`maxTotalChargeUsd: 0.2`). Uses custom JSON body mapping `searchStrings`, `maxResultsPerQuery` (`max`), and language (`en`).
    - *Input/Output:* Receives search configuration -> Outputs raw place datasets to `New companies with a website`.
    - *Failure/Edge Cases:* Apify API rate limits, insufficient actor compute units, or exceeding the cost limit trigger retries.
  - **New companies with a website**
    - *Type/Role:* Code Node (`n8n-nodes-base.code`, JavaScript)
    - *Configuration:* Iterates through scraped places, filtering out non-operational entries, items lacking a website, and domains already present in the `known` set. Enforces the `newPerDay` limit specified in settings.
    - *Input/Output:* Receives raw Apify dataset -> Outputs cleaned company objects to `Website list`.

---

#### 2.3 Role Inbox Extraction
- **Overview:** Formulates website target lists, crawls institutional contact paths via Apify, and filters discovered emails to isolate authorized functional role addresses.
- **Nodes Involved:**
  - `Website list`
  - `Contact extractor (no API key)`
  - `Pick role inbox`
  - `Has inbox?`
- **Node Details:**
  - **Website list**
    - *Type/Role:* Code Node (`n8n-nodes-base.code`, JavaScript)
    - *Configuration:* Consolidates valid filtered company domains into a unified array of target URLs (`https://{domain}/`).
    - *Input/Output:* Receives filtered companies -> Outputs URL array to `Contact extractor (no API key)`.
  - **Contact extractor (no API key)**
    - *Type/Role:* Apify Actor Node (`@apify/n8n-nodes-apify.apify`)
    - *Configuration:* Executes actor `santamaria-automations/website-contact-extractor` with a max limit of 5 pages per URL, 900-second timeout, 1024MB memory, and a cost cap (`maxTotalChargeUsd: 0.3`).
    - *Input/Output:* Receives URL list -> Outputs scraped contact details to `Pick role inbox`.
  - **Pick role inbox**
    - *Type/Role:* Code Node (`n8n-nodes-base.code`, JavaScript)
    - *Configuration:* Evaluates extracted email addresses against a predefined whitelist of operational roles (`events`, `hello`, `info`, `sales`, `support`, etc.), explicitly ignoring personal naming structures. Appends an `inbox` string and source tag.
    - *Input/Output:* Receives contact extraction results -> Outputs enriched company objects to `Has inbox?`.
  - **Has inbox?**
    - *Type/Role:* If Node (`n8n-nodes-base.if`)
    - *Configuration:* Evaluates whether the `inbox` property is not empty.
    - *Input/Output:* Receives processed company objects -> True branch routes to `All new companies` (Index 0); False branch routes to `Gap list`.

---

#### 2.4 Gap Filling
- **Overview:** Deep-scrapes websites that failed to yield a role-based inbox during the initial contact extraction phase, re-evaluating scraped emails against the role whitelist.
- **Nodes Involved:**
  - `Gap list`
  - `Email scraper for gaps`
  - `Fill gaps`
- **Node Details:**
  - **Gap list**
    - *Type/Role:* Code Node (`n8n-nodes-base.code`, JavaScript)
    - *Configuration:* Collects companies lacking an inbox and packages their domains into a target URL list.
    - *Input/Output:* Receives incomplete companies from `Has inbox?` (False) -> Outputs target list to `Email scraper for gaps`.
  - **Email scraper for gaps**
    - *Type/Role:* Apify Actor Node (`@apify/n8n-nodes-apify.apify`)
    - *Configuration:* Executes actor `santamaria-automations/website-email-scraper` with a 5-page depth limit, 900-second timeout, 1024MB memory, and a cost cap (`maxTotalChargeUsd: 0.1`).
    - *Input/Output:* Receives gap URL payload -> Outputs deeper site scrap results to `Fill gaps`.
  - **Fill gaps**
    - *Type/Role:* Code Node (`n8n-nodes-base.code`, JavaScript)
    - *Configuration:* Re-applies the role-inbox validation whitelist to the deep-scraped email list. Sets `inbox_source` to `email scraper` if found, or `none found` if unresolved.
    - *Input/Output:* Receives scraper outputs -> Outputs fully evaluated dataset to `All new companies` (Index 1).

---

#### 2.5 Data Logging & Draft Generation
- **Overview:** Consolidates all processed records, persists data to Google Sheets, filters for actionable leads with confirmed inboxes, hydrates outreach templates, and generates localized Gmail drafts.
- **Nodes Involved:**
  - `All new companies`
  - `Add rows to Leads`
  - `Only rows with an inbox`
  - `Fill in the template`
  - `Create Gmail draft (never sends)`
- **Node Details:**
  - **All new companies**
    - *Type/Role:* Merge Node (`n8n-nodes-base.merge`)
    - *Configuration:* Combines inputs from `Has inbox?` (Direct matches) and `Fill gaps` (Resolved gaps).
    - *Input/Output:* Receives two incoming branches -> Outputs unified company dataset to `Add rows to Leads`.
  - **Add rows to Leads**
    - *Type/Role:* Google Sheets Node (`n8n-nodes-base.googleSheets`)
    - *Configuration:* Appends row data matching schema parameters (`date`, `company`, `website`, `domain`, `inbox`, `inbox_source`, `category`, `city`, `rating`, `google_maps_url`, `status` set to `to review`) using `USER_ENTERED` cell formatting.
    - *Input/Output:* Receives company dataset -> Outputs appended row data to `Only rows with an inbox`.
  - **Only rows with an inbox**
    - *Type/Role:* Filter Node (`n8n-nodes-base.filter`)
    - *Configuration:* Filters items to ensure the `inbox` field is not empty.
    - *Input/Output:* Receives appended rows -> Outputs qualified leads to `Fill in the template`.
  - **Fill in the template**
    - *Type/Role:* Code Node (`n8n-nodes-base.code`, JavaScript)
    - *Configuration:* Iterates per item, replacing placeholder tokens (`{company}`, `{category}`, `{city}`, `{sender}`) within subject and body templates defined in `Settings`.
    - *Input/Output:* Receives qualified items -> Outputs structured email payloads (`to`, `subject`, `body`) to `Create Gmail draft (never sends)`.
  - **Create Gmail draft (never sends)**
    - *Type/Role:* Gmail Node (`n8n-nodes-base.gmail`)
    - *Configuration:* Creates draft email messages (`resource: draft`) using plain text email formats (`emailType: text`), mapping target recipient, hydrated subject, and message body expressions.
    - *Input/Output:* Receives email payloads -> Terminates execution branch.
    - *Failure/Edge Cases:* OAuth permission scopes missing `gmail.compose` or `gmail.readonly`, or token revocation.

---

### 3. Summary Table

| Node Name | Node Type | Functional Role | Input Node(s) | Output Node(s) | Sticky Note |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Sticky Note - Overview | `n8n-nodes-base.stickyNote` | Workflow overview documentation | None | None | Daily outreach drafts: Google Maps → role inbox → Sheet → Gmail drafts (never sent)... |
| Sticky Note - Find | `n8n-nodes-base.stickyNote` | Section documentation for discovery | None | None | ### 1. Find new companies Known domains from the Leads tab are skipped, so each day only adds new ones. |
| Sticky Note - Inbox | `n8n-nodes-base.stickyNote` | Section documentation for email discovery | None | None | ### 2. Find a role inbox Contact extractor first; the email scraper only for the companies it found nothing for. |
| Sticky Note - Output | `n8n-nodes-base.stickyNote` | Section documentation for logging and drafts | None | None | ### 3. Log + drafts (never sent) One Sheet row per new company. One Gmail draft per company with an inbox. |
| Weekdays at 6 AM | `n8n-nodes-base.scheduleTrigger` | Triggers workflow weekdays at 6 AM | None | Settings | |
| Run manually | `n8n-nodes-base.manualTrigger` | Manual execution hook | None | Settings | |
| Settings | `n8n-nodes-base.set` | Declares operational parameters | Weekdays at 6 AM, Run manually | Find the Sheet by name | |
| Read Leads tab | `n8n-nodes-base.googleSheets` | Fetches existing CRM data | Sheet ready | Known domains | |
| Known domains | `n8n-nodes-base.code` | Rotates search pairs & filters known domains | Read Leads tab | Google Maps search | |
| Google Maps search | `@apify/n8n-nodes-apify.apify` | Scrapes places via Apify | Known domains | New companies with a website | |
| New companies with a website | `n8n-nodes-base.code` | Filters operational entities and limits volume | Google Maps search | Website list | |
| Website list | `n8n-nodes-base.code` | Formats URLs for extraction | New companies with a website | Contact extractor (no API key) | |
| Contact extractor (no API key) | `@apify/n8n-nodes-apify.apify` | Extracts initial contact emails via Apify | Website list | Pick role inbox | |
| Pick role inbox | `n8n-nodes-base.code` | Parses and validates role-based emails | Contact extractor (no API key) | Has inbox? | |
| Has inbox? | `n8n-nodes-base.if` | Splits leads by inbox availability | Pick role inbox | All new companies, Gap list | |
| Gap list | `n8n-nodes-base.code` | Prepares target lists for email scraping | Has inbox? | Email scraper for gaps | |
| Email scraper for gaps | `@apify/n8n-nodes-apify.apify` | Deep scrapes missing contact pages | Gap list | Fill gaps | |
| Fill gaps | `n8n-nodes-base.code` | Re-evaluates gap scraper results | Email scraper for gaps | All new companies | |
| All new companies | `n8n-nodes-base.merge` | Unifies direct and gap-filled leads | Has inbox?, Fill gaps | Add rows to Leads | |
| Add rows to Leads | `n8n-nodes-base.googleSheets` | Appends new records to Google Sheets | All new companies | Only rows with an inbox | |
| Only rows with an inbox | `n8n-nodes-base.filter` | Filters records containing valid inboxes | Add rows to Leads | Fill in the template | |
| Fill in the template | `n8n-nodes-base.code` | Hydrates subject and body parameters | Only rows with an inbox | Create Gmail draft (never sends) | |
| Create Gmail draft (never sends) | `n8n-nodes-base.gmail` | Creates un-sent Gmail drafts | Fill in the template | None | |
| Find the Sheet by name | `n8n-nodes-base.httpRequest` | Queries Google Drive for spreadsheet | Settings | Sheet exists? | ### 0. Your Sheet (sets itself up) Looks for a Google Sheet called `sheetName` in your Drive... |
| Sheet exists? | `n8n-nodes-base.if` | Verifies spreadsheet existence | Find the Sheet by name | Use the existing Sheet, Create the Sheet (first run) | ### 0. Your Sheet (sets itself up) Looks for a Google Sheet called `sheetName` in your Drive... |
| Use the existing Sheet | `n8n-nodes-base.set` | Extracts existing spreadsheet metadata | Sheet exists? | Sheet ready | ### 0. Your Sheet (sets itself up) Looks for a Google Sheet called `sheetName` in your Drive... |
| Create the Sheet (first run) | `n8n-nodes-base.googleSheets` | Provisions spreadsheet on first run | Sheet exists? | Write the header rows | ### 0. Your Sheet (sets itself up) Looks for a Google Sheet called `sheetName` in your Drive... |
| Write the header rows | `n8n-nodes-base.httpRequest` | Inserts header rows via API | Create the Sheet (first run) | Use the new Sheet | ### 0. Your Sheet (sets itself up) Looks for a Google Sheet called `sheetName` in your Drive... |
| Use the new Sheet | `n8n-nodes-base.set` | Formats newly created spreadsheet metadata | Write the header rows | Sheet ready | ### 0. Your Sheet (sets itself up) Looks for a Google Sheet called `sheetName` in your Drive... |
| Sheet ready | `n8n-nodes-base.noOp` | Convergence point for sheet readiness | Use the existing Sheet, Use the new Sheet | Read Leads tab | ### 0. Your Sheet (sets itself up) Looks for a Google Sheet called `sheetName` in your Drive... |
| Sticky Note - Sheet setup | `n8n-nodes-base.stickyNote` | Documentation note for setup | None | None | ### 0. Your Sheet (sets itself up) Looks for a Google Sheet called `sheetName` in your Drive... |
| Sticky Note - Errors | `n8n-nodes-base.stickyNote` | Error handling and recovery documentation | None | None | If something goes wrong - An Apify run fails... |

---

### 4. Reproducing the Workflow from Scratch

Follow these step-by-step instructions to rebuild the workflow manually within an n8n instance:

1. **Create Triggers and Settings:**
   - Add a **Schedule Trigger** node named `Weekdays at 6 AM`. Set the trigger rule to Cron expression `0 6 * * 1-5`.
   - Add a **Manual Trigger** node named `Run manually`.
   - Add a **Set** node named `Settings`. Connect both triggers to this node. Configure assignments:
     - `searches` (String): `event agency\nevent planner\nconference organiser`
     - `cities` (String): `Manchester, UK\nLeeds, UK\nLiverpool, UK`
     - `newPerDay` (Number): `10`
     - `senderName` (String): `YOUR NAME, YOUR COMPANY`
     - `subject` (String): `Quick question about {company}`
     - `body` (String): Include multi-line template containing placeholders `{company}`, `{category}`, `{city}`, and `{sender}`.
     - `sheetName` (String): `Daily outreach drafts - NanoScrape`

2. **Build Dynamic Sheet Provisioning:**
   - Add an **HTTP Request** node named `Find the Sheet by name`. Configure authentication using a predefined Google Sheets OAuth2 API credential. Set URL to `https://www.googleapis.com/drive/v3/files`. Set query parameters: `q` = `=name = '{{ $('Settings').first().json.sheetName.replace(/'/g, "\\'") }}' and mimeType = 'application/vnd.google-apps.spreadsheet' and trashed = false`, `fields` = `files(id,name,webViewLink)`, `orderBy` = `createdTime`. Connect `Settings` to this node.
   - Add an **If** node named `Sheet exists?`. Set condition checking if `{{ ($json.files || []).length > 0 }}`. Connect `Find the Sheet by name` here.
   - Add a **Set** node named `Use the existing Sheet`. Assign `sheetId` = `={{ $json.files[0].id }}` and `sheetUrl` = `={{ $json.files[0].webViewLink }}`. Connect to the True branch of `Sheet exists?`.
   - Add a **Google Sheets** node named `Create the Sheet (first run)`. Set resource to `Spreadsheet`, title to `={{ $('Settings').first().json.sheetName }}`, and define a sheet inside UI titled `Leads`. Connect to the False branch of `Sheet exists?`.
   - Add an **HTTP Request** node named `Write the header rows`. Method: `POST`, URL: `=https://sheets.googleapis.com/v4/spreadsheets/{{ $json.spreadsheetId }}/values:batchUpdate`. Use JSON body structure containing value input option `RAW` and range values for headers (`date`, `company`, `website`, `domain`, `inbox`, `inbox_source`, `category`, `city`, `rating`, `google_maps_url`, `status`). Authenticate via Google Sheets OAuth2. Connect from `Create the Sheet (first run)`.
   - Add a **Set** node named `Use the new Sheet`. Assign `sheetId` = `={{ $('Create the Sheet (first run)').first().json.spreadsheetId }}` and `sheetUrl` = `={{ $('Create the Sheet (first run)').first().json.spreadsheetUrl }}`. Connect from `Write the header rows`.
   - Add a **No-Op** node named `Sheet ready`. Connect both `Use the existing Sheet` and `Use the new Sheet` nodes into this node.

3. **Build Discovery and Filtering Logic:**
   - Add a **Google Sheets** node named `Read Leads tab`. Set operation to `Get Many` (or read operation), sheet name to `Leads`, and document ID to `={{ $('Sheet ready').first().json.sheetId }}`. Enable `alwaysOutputData`. Connect from `Sheet ready`.
   - Add a **Code** node named `Known domains` (JavaScript). Paste script logic collecting existing sheet domains and calculating date-rotated search and city pairs. Connect from `Read Leads tab`.
   - Add an **Apify** node named `Google Maps search` using community node `@apify/n8n-nodes-apify.apify`. Set Resource to `Actors`, Operation to `Run actor and get dataset`, Actor ID to `santamaria-automations~google-maps-scraper`. Set timeout to `900`, memory to `1024`, max cost to `0.2`. Set custom body JSON evaluating `$json.searchStrings`, `$json.max`, and language. Connect from `Known domains`.
   - Add a **Code** node named `New companies with a website` (JavaScript). Filters operational listings with valid websites and deduplicates against known domains based on `newPerDay` limitations. Connect from `Google Maps search`.

4. **Build Role Inbox Extraction & Gap Processing:**
   - Add a **Code** node named `Website list` to format filtered company domains into target URLs. Connect from `New companies with a website`.
   - Add an **Apify** node named `Contact extractor (no API key)`. Actor ID: `santamaria-automations~website-contact-extractor`, timeout: `900`, memory: `1024`, max cost: `0.3`. Custom body maps target URL array and page limit. Connect from `Website list`.
   - Add a **Code** node named `Pick role inbox` (JavaScript). Evaluates email strings against the role whitelist, omitting personal addresses. Connect from `Contact extractor (no API key)`.
   - Add an **If** node named `Has inbox?`. Configure condition evaluating if `{{ $json.inbox }}` is not empty. Connect from `Pick role inbox`.
   - Add a **Code** node named `Gap list` to group companies lacking inboxes. Connect from the False branch of `Has inbox?`.
   - Add an **Apify** node named `Email scraper for gaps`. Actor ID: `santamaria-automations~website-email-scraper`, timeout: `900`, memory: `1024`, max cost: `0.1`. Connect from `Gap list`.
   - Add a **Code** node named `Fill gaps` (JavaScript). Applies whitelist matching to email scraper outputs. Connect from `Email scraper for gaps`.

5. **Build Logging and Draft Generation Logic:**
   - Add a **Merge** node named `All new companies`. Connect Input 1 from the True branch of `Has inbox?` and Input 2 from `Fill gaps`.
   - Add a **Google Sheets** node named `Add rows to Leads`. Operation: `Append`, Sheet Name: `Leads`, Document ID: `={{ $('Sheet ready').first().json.sheetId }}`. Map data fields (`date`, `company`, `website`, `domain`, `inbox`, `inbox_source`, `category`, `city`, `rating`, `google_maps_url`, `status: to review`). Connect from `All new companies`.
   - Add a **Filter** node named `Only rows with an inbox`. Set condition checking that `{{ $('All new companies').item.json.inbox }}` is not empty. Connect from `Add rows to Leads`.
   - Add a **Code** node named `Fill in the template` (JavaScript). Processes token replacement for subject and body text strings. Connect from `Only rows with an inbox`.
   - Add a **Gmail** node named `Create Gmail draft (never sends)`. Resource: `Draft`, Email Type: `Text`. Map recipient (`sendTo`), subject, and message fields using node expressions. Connect from `Fill in the template`. Configure with authenticated Gmail credentials.

---

### 5. General Notes & Resources

| Note Content | Context or Link |
| :--- | :--- |
| Apify Community Node Installation Guide | [Apify Integration Docs](https://docs.apify.com/platform/integrations/n8n) |
| Apify Actor: Google Maps Scraper | `santamaria-automations~google-maps-scraper` |
| Apify Actor: Website Contact Extractor | `santamaria-automations~website-contact-extractor` |
| Apify Actor: Website Email Scraper | `santamaria-automations~website-email-scraper` |
| Operational Disclaimer | Workflow generates Gmail drafts only; manual user review and compliance verification (e.g., GDPR/PECR) are strictly required prior to sending. |