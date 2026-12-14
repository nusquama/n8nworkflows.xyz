Track German public tenders and send deadline alerts with Gemini and email

https://n8nworkflows.xyz/workflows/track-german-public-tenders-and-send-deadline-alerts-with-gemini-and-email-23634


# Track German public tenders and send deadline alerts with Gemini and email

### 1. Workflow Overview

This workflow automates the tracking, evaluation, and management of German public tenders by fetching official open data from the federal *Bekanntmachungsservice* (`oeffentlichevergabe.de`, CC0 license, no API key or scraping required). It runs daily to ingest yesterday’s tender notices, filter them against user-defined regional (NUTS codes) and trade (CPV codes) profiles, evaluate tender fit using Google Gemini AI, dispatch daily digest emails, manage upcoming deadline reminders, and capture user decisions via an interactive n8n form.

The logic is structured into the following functional blocks:
- **1.1 Initialization & Configuration:** Triggers daily at 06:30 (Europe/Berlin) and validates mandatory settings.
- **1.2 Data Ingestion & Extraction:** Downloads yesterday's notice export archive, unzips it, validates schema file integrity, and extracts CSV data streams.
- **1.3 Filtering & Deduplication:** Filters notices for open competitions (`formType: competition`), removes lot-level duplicates, and matches entries against configured NUTS and CPV prefixes.
- **1.4 State Comparison & Change Detection:** Loads historical records from the n8n Data Table (`german_tenders`) and determines whether each incoming tender is brand new, a corrected notice, or already seen.
- **1.5 Tender Processing & AI Evaluation:** Iterates through new/corrected tenders, fetches detailed XML notices via HTTP, parses deadlines/document links, and evaluates fit scores using Google Gemini up to a predefined cost limit (`maxToRate`).
- **1.6 Daily Digest & Notification:** Compiles unsent, high-scoring tenders into an email summary, dispatches it, and updates the database records to mark them as sent or skipped.
- **1.7 Deadline Reminders:** Queries active tenders marked as "bid" and sends reminder emails when deadlines approach within the configured `reminderDays` threshold.
- **1.8 Bid Decision Form & Webhook Handling:** Receives user selections ("bid" or "no-bid" with optional notes) via an n8n form and updates the corresponding database rows.
- **1.9 Error Handling & Maintenance:** Captures unexpected execution failures to send alert emails, and provides a manual trigger route to create the underlying n8n Data Table.

---

### 2. Block-by-Block Analysis

---

#### Block 1.1: Initialization & Configuration
**Overview:**  
Establishes the daily schedule, defines environmental settings and operational variables, and verifies that critical configurations are fully populated before downstream execution.

**Nodes Involved:**
- `Every day 06:30` (`n8n-nodes-base.scheduleTrigger`)
- `Settings` (`n8n-nodes-base.set`)
- `Settings complete?` (`n8n-nodes-base.if`)
- `Stop: fill in Settings` (`n8n-nodes-base.stopAndError`)

**Node Details:**
- **Every day 06:30**
  - **Type & Role:** Schedule Trigger. Initiates the workflow every day at 06:30 AM in the `Europe/Berlin` timezone.
  - **Connections:** Output connects to `Settings`.
  - **Edge Cases:** Timezone shifts or server downtime can delay execution; n8n handles missed executions based on instance settings.
- **Settings**
  - **Type & Role:** Set (Code/Parameters). Injects operational parameters including target date calculations (yesterday), NUTS region codes, CPV trade codes, email addresses, and AI rating limits.
  - **Key Expressions:** 
    - `day`: `={{ $now.setZone('Europe/Berlin').minus({ days: 1 }).toFormat('yyyy-MM-dd') }}`
  - **Connections:** Input from `Every day 06:30`; output connects to `Settings complete?`.
- **Settings complete?**
  - **Type & Role:** If Node. Validates whether required fields (`companyProfile`, `regions`, `trades`, `toEmail`, `fromEmail`) contain values.
  - **Connections:** Input from `Settings`; true output branches to `Download yesterday's notices` and `Tenders you bid on`, false output branches to `Stop: fill in Settings`.
- **Stop: fill in Settings**
  - **Type & Role:** Stop and Error Node. Terminates execution with an explicit error message if configuration variables are missing.
  - **Connections:** Input from `Settings complete?` (false branch).

---

#### Block 1.2: Data Ingestion & Extraction
**Overview:**  
Downloads the daily bulk CSV export archive from `oeffentlichevergabe.de`, converts the binary response, extracts the compressed archive, and validates that expected file structures are intact.

**Nodes Involved:**
- `Download yesterday's notices` (`n8n-nodes-base.httpRequest`)
- `Stop: download failed` (`n8n-nodes-base.stopAndError`)
- `Zip to base64` (`n8n-nodes-base.extractFromFile`)
- `Name the zip file` (`n8n-nodes-base.convertToFile`)
- `Unzip` (`n8n-nodes-base.compression`)
- `What is in the export?` (`n8n-nodes-base.switch`)
- `Stop: export format changed` (`n8n-nodes-base.stopAndError`)

**Node Details:**
- **Download yesterday's notices**
  - **Type & Role:** HTTP Request Node. Fetches the daily notice export file (`csv.zip`) using query parameters for publication day.
  - **Configuration:** Timeout set to 60,000ms; response format set to file; includes automatic retries (`maxTries: 3`, wait 5,000ms).
  - **Key Expressions:** Query parameter `pubDay`: `={{ $json.testDay || $json.day }}`
  - **Connections:** Input from `Settings complete?`; main output connects to `Zip to base64`, error output connects to `Stop: download failed`.
  - **Edge Cases:** Network timeouts, HTTP 5xx errors from the public source, or empty data files on official holidays/weekends.
- **Stop: download failed**
  - **Type & Role:** Stop and Error Node. Halts execution and formats an error message detailing download failures.
- **Zip to base64**
  - **Type & Role:** Extract From File Node. Converts the raw binary payload into a designated property key (`zip`).
- **Name the zip file**
  - **Type & Role:** Convert To File Node. Re-packs the binary data into a properly named `notices.zip` file with `application/zip` MIME type.
- **Unzip**
  - **Type & Role:** Compression Node. Decompresses the ZIP archive and outputs individual files prefixed with `file_`.
- **What is in the export?**
  - **Type & Role:** Switch Node. Evaluates the extracted file structure to ensure expected files (`notice.csv`, `purpose.csv`, `classification.csv`, `placeOfPerformance.csv`) exist in correct order.
  - **Connections:** Output routes to CSV parsing nodes if valid, or `Stop: export format changed` if the schema is unexpected.
- **Stop: export format changed**
  - **Type & Role:** Stop and Error Node. Triggers an error when upstream export schemas deviate from expectations.

---

#### Block 1.3: Filtering & Deduplication
**Overview:**  
Parses raw CSV extracts into operational items, isolates open competition notices, filters results against user-defined trade (CPV) and geographic (NUTS) criteria, and merges data streams.

**Nodes Involved:**
- `Read notices` (`n8n-nodes-base.extractFromFile`)
- `Read titles` (`n8n-nodes-base.extractFromFile`)
- `Read CPV codes` (`n8n-nodes-base.extractFromFile`)
- `Read places` (`n8n-nodes-base.extractFromFile`)
- `Only open tenders` (`n8n-nodes-base.filter`)
- `Notice-level titles` (`n8n-nodes-base.filter`)
- `Match your trades` (`n8n-nodes-base.filter`)
- `Match your regions` (`n8n-nodes-base.filter`)
- `Region and trade match` (`n8n-nodes-base.merge`)
- `One row per notice` (`n8n-nodes-base.removeDuplicates`)
- `Add notice type` (`n8n-nodes-base.merge`)
- `Add title` (`n8n-nodes-base.merge`)
- `Shape for comparison` (`n8n-nodes-base.set`)

**Node Details:**
- **Read notices / Read titles / Read CPV codes / Read places**
  - **Type & Role:** Extract From File Nodes. Parse respective CSV binary files (`file_0`, `file_3`, `file_4`, `file_5`) into JSON object streams.
- **Only open tenders**
  - **Type & Role:** Filter Node. Retains items where `formType` equals `competition`.
- **Notice-level titles**
  - **Type & Role:** Filter Node. Filters out lot-specific entries by ensuring `lotIdentifier` is empty.
- **Match your trades & Match your regions**
  - **Type & Role:** Filter Nodes. Evaluates classification codes and NUTS subdivision strings against comma-separated configuration prefixes (`trades` and `regions`).
- **Region and trade match, Add notice type, Add title**
  - **Type & Role:** Merge Nodes (Combine mode). Joins disparate streams based on `noticeIdentifier` fields to assemble unified tender objects.
- **One row per notice**
  - **Type & Role:** Remove Duplicates Node. Deduplicates items based on `noticeIdentifier`.
- **Shape for comparison**
  - **Type & Role:** Set Node. Transforms flat properties into structured nested objects (`tender` map) and assigns unique keys (`procedureId`, `noticeKey`).

---

#### Block 1.4: State Comparison & Change Detection
**Overview:**  
Queries the historical n8n Data Table to compare incoming notices against previously recorded tenders, distinguishing between new items, corrected notices, and already processed records.

**Nodes Involved:**
- `Load known tenders` (`n8n-nodes-base.dataTable`)
- `Keys only` (`n8n-nodes-base.set`)
- `New, corrected or seen?` (`n8n-nodes-base.compareDatasets`)
- `Mark as new` (`n8n-nodes-base.set`)
- `Mark as corrected` (`n8n-nodes-base.set`)
- `New and corrected` (`n8n-nodes-base.merge`)

**Node Details:**
- **Load known tenders**
  - **Type & Role:** n8n Data Table Node. Retrieves all existing rows from the `german_tenders` table. Executes once per workflow run.
- **Keys only**
  - **Type & Role:** Set Node. Extracts clean primary key mappings (`procedureId`, `noticeKey`) from existing records.
- **New, corrected or seen?**
  - **Type & Role:** Compare Datasets Node. Compares incoming normalized tenders with known table records using `procedureId`.
  - **Connections:** Routes items to `Mark as new` (unseen), `Mark as corrected` (version changes), or bypasses if already seen.
- **Mark as new & Mark as corrected**
  - **Type & Role:** Set Nodes. Assigns operational statuses (`new` or `corrected`), timestamps (`firstSeen`), and resets tracking flags.
- **New and corrected**
  - **Type & Role:** Merge Node. Combines new and corrected items into a single downstream stream.

---

#### Block 1.5: Tender Processing & AI Evaluation
**Overview:**  
Iterates through processed tenders one by one, downloads detailed eForms XML specifications, parses deadlines and document URLs, evaluates business fit via Google Gemini AI within budgetary constraints, and upserts results.

**Nodes Involved:**
- `Rating budget` (`n8n-nodes-base.set`)
- `Each tender` (`n8n-nodes-base.splitInBatches`)
- `Pause one second` (`n8n-nodes-base.wait`)
- `Fetch notice details` (`n8n-nodes-base.httpRequest`)
- `Read deadline and links` (`n8n-nodes-base.set`)
- `Within rating budget?` (`n8n-nodes-base.if`)
- `Rate fit for your company` (`@n8n/n8n-nodes-langchain.informationExtractor`)
- `Gemini` (`@n8n/n8n-nodes-langchain.lmChatGoogleGemini`)
- `Add rating` (`n8n-nodes-base.set`)
- `Keep without rating` (`n8n-nodes-base.set`)
- `Save tender` (`n8n-nodes-base.dataTable`)

**Node Details:**
- **Rating budget**
  - **Type & Role:** Set Node. Determines whether an individual item falls within the AI processing budget (`maxToRate`).
- **Each tender & Pause one second**
  - **Type & Role:** Split In Batches (`batchSize: 1`) and Wait Nodes (`1s`). Throttles execution to prevent rate-limit overloads on downstream APIs.
- **Fetch notice details**
  - **Type & Role:** HTTP Request Node. Requests detailed eForms XML data using notice identifiers (`/api/notices/{noticeId}?format=eforms`).
  - **Edge Cases:** XML parsing errors or malformed response structures when source data changes.
- **Read deadline and links**
  - **Type & Role:** Set Node. Uses regex operations to extract submission deadlines, end times, document URIs, and PDF notice links from raw XML strings.
- **Within rating budget?**
  - **Type & Role:** If Node. Evaluates whether the `rateIt` boolean is true.
- **Rate fit for your company**
  - **Type & Role:** Information Extractor (LangChain) Node. Interfaces with Google Gemini to analyze tender descriptions against company profiles.
  - **Attributes Extracted:** `fitScore` (number, 0–10), `fitReason` (string), `mustCheck` (string).
- **Gemini**
  - **Type & Role:** Google Gemini Chat Model Sub-node (`models/gemini-flash-latest`, temperature: 0). Provides LLM backend capabilities.
  - **Credentials Required:** Google AI API Key.
- **Add rating & Keep without rating**
  - **Type & Role:** Set Nodes. Formulates final structured JSON payloads containing scores, reasons, and requirement checks.
- **Save tender**
  - **Type & Role:** n8n Data Table Node (Upsert operation). Updates or inserts tender records into `german_tenders` based on matching `procedureId`.

---

#### Block 1.6: Daily Digest & Notification
**Overview:**  
Queries unsent tenders from the database, filters out low scores, passed deadlines, or explicit "no-bid" decisions, compiles an ordered summary, sends an email digest, and marks processed rows as sent or skipped.

**Nodes Involved:**
- `Unsent tenders` (`n8n-nodes-base.dataTable`)
- `Worth sending?` (`n8n-nodes-base.if`)
- `Collect for digest` (`n8n-nodes-base.aggregate`)
- `Write digest` (`n8n-nodes-base.set`)
- `Email digest` (`n8n-nodes-base.emailSend`)
- `List sent tenders` (`n8n-nodes-base.set`)
- `One row per sent tender` (`n8n-nodes-base.splitOut`)
- `Mark as sent` (`n8n-nodes-base.dataTable`)
- `Mark as skipped` (`n8n-nodes-base.dataTable`)

**Node Details:**
- **Unsent tenders**
  - **Type & Role:** n8n Data Table Node. Retrieves rows where `sentAt` is empty.
- **Worth sending?**
  - **Type & Role:** Filter/If Node. Evaluates fit scores against `minScore`, checks that submission deadlines have not passed, and excludes `no-bid` decisions.
- **Collect for digest & Write digest**
  - **Type & Role:** Aggregate and Set Nodes. Aggregates valid items, sorts them by fit score in descending order, and constructs the email subject and body text containing decision form links.
- **Email digest**
  - **Type & Role:** Email Send Node. Delivers the digest via SMTP.
  - **Credentials Required:** SMTP server credentials.
- **List sent tenders / One row per sent tender / Mark as sent**
  - **Type & Role:** Utility and n8n Data Table Nodes. Iterates through included tenders and updates `sentAt` timestamps in the database.
- **Mark as skipped**
  - **Type & Role:** n8n Data Table Node. Updates filtered-out items with a skip reason in `sentAt`.

---

#### Block 1.7: Deadline Reminders
**Overview:**  
Monitors active tenders marked with a "bid" decision, calculates approaching deadlines against the configured `reminderDays` threshold, sends reminder emails, and updates reminder timestamps.

**Nodes Involved:**
- `Tenders you bid on` (`n8n-nodes-base.dataTable`)
- `Deadline coming up?` (`n8n-nodes-base.filter`)
- `Collect reminders` (`n8n-nodes-base.aggregate`)
- `Write reminder` (`n8n-nodes-base.set`)
- `Email reminder` (`n8n-nodes-base.emailSend`)
- `List reminded tenders` (`n8n-nodes-base.set`)
- `One row per reminder` (`n8n-nodes-base.splitOut`)
- `Mark reminded` (`n8n-nodes-base.dataTable`)

**Node Details:**
- **Tenders you bid on**
  - **Type & Role:** n8n Data Table Node. Fetches rows where `decision` equals `bid` and `remindedAt` is empty.
- **Deadline coming up?**
  - **Type & Role:** Filter Node. Calculates day differentials between current dates and tender deadlines to isolate items falling within `reminderDays`.
- **Collect reminders, Write reminder & Email reminder**
  - **Type & Role:** Aggregate, Set, and Email Send Nodes. Bundles upcoming deadlines into an email alert sent via SMTP.
- **List reminded tenders / One row per reminder / Mark reminded**
  - **Type & Role:** Utility and n8n Data Table Nodes. Updates `remindedAt` timestamps for successfully reminded tenders.

---

#### Block 1.8: Bid Decision Form & Webhook Handling
**Overview:**  
Accepts incoming submissions from the n8n form interface linked in email digests, validates procedure IDs against the database, records user decisions ("bid" or "no-bid") along with optional notes, and renders completion screens.

**Nodes Involved:**
- `Bid decision form` (`n8n-nodes-base.formTrigger`)
- `Find the tender` (`n8n-nodes-base.dataTable`)
- `Known tender?` (`n8n-nodes-base.if`)
- `Save decision` (`n8n-nodes-base.dataTable`)
- `Decision saved` (`n8n-nodes-base.form`)
- `Unknown tender` (`n8n-nodes-base.form`)

**Node Details:**
- **Bid decision form**
  - **Type & Role:** Form Trigger Node. Provides a web endpoint capturing hidden `procedureId` parameters, decision dropdown selections (`bid`/`no-bid`), and text notes.
- **Find the tender**
  - **Type & Role:** n8n Data Table Node. Searches the database for a matching `procedureId`.
- **Known tender?**
  - **Type & Role:** If Node. Checks whether a valid tender record was located.
- **Save decision**
  - **Type & Role:** n8n Data Table Node (Update operation). Persists decision values and decision notes into the matching row.
- **Decision saved & Unknown tender**
  - **Type & Role:** Form Response Nodes. Displays success or error completion screens to the user.

---

#### Block 1.9: Error Handling & Maintenance
**Overview:**  
Captures workflow execution exceptions to send failure notifications, and provides a manual setup trigger to initialize the required n8n Data Table structure.

**Nodes Involved:**
- `On workflow error` (`n8n-nodes-base.errorTrigger`)
- `Failure settings` (`n8n-nodes-base.set`)
- `Alert email set?` (`n8n-nodes-base.if`)
- `Email: run failed` (`n8n-nodes-base.emailSend`)
- `Create the table once` (`n8n-nodes-base.manualTrigger`)
- `Create german_tenders table` (`n8n-nodes-base.dataTable`)

**Node Details:**
- **On workflow error**
  - **Type & Role:** Error Trigger Node. Automatically captures unhandled exceptions across the entire workflow.
- **Failure settings & Alert email set?**
  - **Type & Role:** Set and If Nodes. Inspects failure alert configurations (`alertTo`, `alertFrom`).
- **Email: run failed**
  - **Type & Role:** Email Send Node. Sends diagnostic error reports containing last executed node names and execution URLs.
- **Create the table once & Create german_tenders table**
  - **Type & Role:** Manual Trigger and n8n Data Table Nodes. Creates the schema for the `german_tenders` table when manually executed during setup.

---

### 3. Summary Table

| Node Name | Node Type | Functional Role | Input Node(s) | Output Node(s) | Sticky Note |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Overview | `n8n-nodes-base.stickyNote` | Documentation note | None | None | ### How t works... |
| Download note | `n8n-nodes-base.stickyNote` | Documentation note | None | None | ## Download yesterday's notices... |
| Filter note | `n8n-nodes-base.stickyNote` | Documentation note | None | None | ## Keep your regions and trades... |
| Compare note | `n8n-nodes-base.stickyNote` | Documentation note | None | None | ## New or corrected?... |
| Loop note | `n8n-nodes-base.stickyNote` | Documentation note | None | None | ## One tender at a time... |
| Digest note | `n8n-nodes-base.stickyNote` | Documentation note | None | None | ## Daily digest... |
| Reminder note | `n8n-nodes-base.stickyNote` | Documentation note | None | None | ## Deadline reminders... |
| Form note | `n8n-nodes-base.stickyNote` | Documentation note | None | None | ## Bid or no bid... |
| Failure note | `n8n-nodes-base.stickyNote` | Documentation note | None | None | ## Alert on failure... |
| Table note | `n8n-nodes-base.stickyNote` | Documentation note | None | None | ## Run once... |
| Every day 06:30 | `n8n-nodes-base.scheduleTrigger` | Daily schedule trigger | None | Settings | |
| Settings | `n8n-nodes-base.set` | Define configuration parameters | Every day 06:30 | Settings complete? | |
| Settings complete? | `n8n-nodes-base.if` | Validate required settings | Settings | Download yesterday's notices, Tenders you bid on, Stop: fill in Settings | |
| Stop: fill in Settings | `n8n-nodes-base.stopAndError` | Halt on missing settings | Settings complete? | None | |
| Download yesterday's notices | `n8n-nodes-base.httpRequest` | Fetch daily CSV export | Settings complete? | Zip to base64, Stop: download failed | |
| Stop: download failed | `n8n-nodes-base.stopAndError` | Halt on download error | Download yesterday's notices | None | |
| Zip to base64 | `n8n-nodes-base.extractFromFile` | Convert binary payload | Download yesterday's notices | Name the zip file | |
| Name the zip file | `n8n-nodes-base.convertToFile` | Pack into ZIP file format | Zip to base64 | Unzip | |
| Unzip | `n8n-nodes-base.compression` | Decompress ZIP archive | Name the zip file | What is in the export? | |
| What is in the export? | `n8n-nodes-base.switch` | Validate export structure | Unzip | Read notices, Read titles, Read CPV codes, Read places, Stop: export format changed | |
| Stop: export format changed | `n8n-nodes-base.stopAndError` | Halt on schema mismatch | What is in the export? | None | |
| Read notices | `n8n-nodes-base.extractFromFile` | Parse notice CSV | What is in the export? | Only open tenders | |
| Read titles | `n8n-nodes-base.extractFromFile` | Parse title CSV | What is in the export? | Notice-level titles | |
| Read CPV codes | `n8n-nodes-base.extractFromFile` | Parse CPV classification CSV | What is in the export? | Match your trades | |
| Read places | `n8n-nodes-base.extractFromFile` | Parse performance places CSV | What is in the export? | Match your regions | |
| Only open tenders | `n8n-nodes-base.filter` | Filter open competitions | Read notices | Add notice type | |
| Notice-level titles | `n8n-nodes-base.filter` | Remove lot-specific titles | Read titles | Add title | |
| Match your trades | `n8n-nodes-base.filter` | Filter by CPV trade prefixes | Read CPV codes | Region and trade match | |
| Match your regions | `n8n-nodes-base.filter` | Filter by NUTS region prefixes | Read places | Region and trade match | |
| Region and trade match | `n8n-nodes-base.merge` | Combine trades and regions | Match your regions, Match your trades | One row per notice | |
| One row per notice | `n8n-nodes-base.removeDuplicates` | Deduplicate by notice identifier | Region and trade match | Add notice type | |
| Add notice type | `n8n-nodes-base.merge` | Attach notice type metadata | Only open tenders, One row per notice | Add title | |
| Add title | `n8n-nodes-base.merge` | Attach title metadata | Notice-level titles, Add notice type | Shape for comparison | |
| Shape for comparison | `n8n-nodes-base.set` | Structure tender comparison object | Add title | New, corrected or seen?, Load known tenders | |
| Load known tenders | `n8n-nodes-base.dataTable` | Load historical table rows | Shape for comparison | Keys only | |
| Keys only | `n8n-nodes-base.set` | Extract primary key pairs | Load known tenders | New, corrected or seen? | |
| New, corrected or seen? | `n8n-nodes-base.compareDatasets` | Detect new or corrected tenders | Keys only, Shape for comparison | Mark as new, Mark as corrected | |
| Mark as new | `n8n-nodes-base.set` | Assign new status metadata | New, corrected or seen? | New and corrected | |
| Mark as corrected | `n8n-nodes-base.set` | Assign corrected status metadata | New, corrected or seen? | New and corrected | |
| New and corrected | `n8n-nodes-base.merge` | Combine new and corrected streams | Mark as new, Mark as corrected | Rating budget | |
| Rating budget | `n8n-nodes-base.set` | Enforce rating rate limits | New and corrected | Each tender | |
| Each tender | `n8n-nodes-base.splitInBatches` | Iterate tenders sequentially | Rating budget | Unsent tenders, Pause one second | |
| Pause one second | `n8n-nodes-base.wait` | Throttle execution speed | Each tender | Fetch notice details | |
| Fetch notice details | `n8n-nodes-base.httpRequest` | Fetch eForms XML details | Pause one second | Read deadline and links | |
| Read deadline and links | `n8n-nodes-base.set` | Parse XML deadlines and URLs | Fetch notice details | Within rating budget? | |
| Within rating budget? | `n8n-nodes-base.if` | Check if item requires AI rating | Read deadline and links | Rate fit for your company, Keep without rating | |
| Rate fit for your company | `@n8n/n8n-nodes-langchain.informationExtractor` | Evaluate tender fit via Gemini | Within rating budget?, Gemini | Add rating | |
| Gemini | `@n8n/n8n-nodes-langchain.lmChatGoogleGemini` | LLM Chat model backend | None | Rate fit for your company | |
| Add rating | `n8n-nodes-base.set` | Format rated tender payload | Rate fit for your company | Save tender | |
| Keep without rating | `n8n-nodes-base.set` | Format unrated tender payload | Within rating budget?, Rate fit for your company | Save tender | |
| Save tender | `n8n-nodes-base.dataTable` | Upsert tender into database | Add rating, Keep without rating | Each tender | |
| Unsent tenders | `n8n-nodes-base.dataTable` | Retrieve unsent table rows | Each tender | Worth sending? | |
| Worth sending? | `n8n-nodes-base.if` | Filter valid digest candidates | Unsent tenders | Collect for digest, Mark as skipped | |
| Collect for digest | `n8n-nodes-base.aggregate` | Bundle valid tenders | Worth sending? | Write digest | |
| Write digest | `n8n-nodes-base.set` | Generate digest email content | Collect for digest | Email digest | |
| Email digest | `n8n-nodes-base.emailSend` | Send email digest via SMTP | Write digest | List sent tenders | |
| List sent tenders | `n8n-nodes-base.set` | Pass sent tenders array | Email digest | One row per sent tender | |
| One row per sent tender | `n8n-nodes-base.splitOut` | Split sent items individually | List sent tenders | Mark as sent | |
| Mark as sent | `n8n-nodes-base.dataTable` | Update sent timestamps | One row per sent tender | None | |
| Mark as skipped | `n8n-nodes-base.dataTable` | Update skipped records | Worth sending? | None | |
| Tenders you bid on | `n8n-nodes-base.dataTable` | Retrieve active bid rows | Settings complete? | Deadline coming up? | |
| Deadline coming up? | `n8n-nodes-base.filter` | Filter upcoming deadlines | Tenders you bid on | Collect reminders | |
| Collect reminders | `n8n-nodes-base.aggregate` | Bundle deadline reminders | Deadline coming up? | Write reminder | |
| Write reminder | `n8n-nodes-base.set` | Generate reminder email content | Collect reminders | Email reminder | |
| Email reminder | `n8n-nodes-base.emailSend` | Send reminder email via SMTP | Write reminder | List reminded tenders | |
| List reminded tenders | `n8n-nodes-base.set` | Pass reminded items array | Email reminder | One row per reminder | |
| One row per reminder | `n8n-nodes-base.splitOut` | Split reminded items individually | List reminded tenders | Mark reminded | |
| Mark reminded | `n8n-nodes-base.dataTable` | Update reminder timestamps | One row per reminder | None | |
| Bid decision form | `n8n-nodes-base.formTrigger` | Receive decision form submissions | None | Find the tender | |
| Find the tender | `n8n-nodes-base.dataTable` | Query tender by procedure ID | Bid decision form | Known tender? | |
| Known tender? | `n8n-nodes-base.if` | Verify tender existence | Find the tender | Save decision, Unknown tender | |
| Save decision | `n8n-nodes-base.dataTable` | Save user decision and note | Known tender? | Decision saved | |
| Decision saved | `n8n-nodes-base.form` | Render success completion form | Save decision | None | |
| Unknown tender | `n8n-nodes-base.form` | Render missing tender notice | Known tender? | None | |
| On workflow error | `n8n-nodes-base.errorTrigger` | Capture execution errors | None | Failure settings | |
| Failure settings | `n8n-nodes-base.set` | Define alert configurations | On workflow error | Alert email set? | |
| Alert email set? | `n8n-nodes-base.if` | Validate alert email parameters | Failure settings | Email: run failed | |
| Email: run failed | `n8n-nodes-base.emailSend` | Send error notification email | Alert email set? | None | |
| Create the table once | `n8n-nodes-base.manualTrigger` | Trigger table creation | None | Create german_tenders table | |
| Create german_tenders table | `n8n-nodes-base.dataTable` | Create `german_tenders` table schema | Create the table once | None | |

---

### 4. Reproducing the Workflow from Scratch

Follow these step-by-step instructions to rebuild the workflow manually in n8n:

1. **Create the Data Table:**
   - Add a **Manual Trigger** node (`Create the table once`).
   - Connect it to a **Data Table** node (`Create german_tenders table`). Set resource to `table`, operation to `create`, and name the table `german_tenders`.
   - Define the table schema with the following columns: `procedureId` (string), `noticeKey` (string), `noticeId` (string), `title` (string), `description` (string), `cpv` (string), `nuts` (string), `city` (string), `published` (string), `deadline` (string), `deadlineTime` (string), `documentsUrl` (string), `noticeUrl` (string), `status` (string), `fitScore` (number), `fitReason` (string), `mustCheck` (string), `rated` (boolean), `decision` (string), `decisionNote` (string), `firstSeen` (string), `lastSeen` (string), `sentAt` (string), `remindedAt` (string).
   - Execute this branch once to provision the table in your n8n instance.

2. **Set Up Daily Trigger and Configuration:**
   - Create a **Schedule Trigger** (`Every day 06:30`) set to cron expression `30 6 * * *`.
   - Connect it to a **Set** node (`Settings`). Configure assignments for `day`, `testDay` (leave empty for production), `regions` (e.g., `DE13`), `trades` (e.g., `45, 71`), `companyProfile`, `minScore` (`6`), `maxToRate` (`30`), `reminderDays` (`7`), `aiLanguage` (`English`), `toEmail`, `fromEmail`, and `decisionFormUrl`.
   - Connect `Settings` to an **If** node (`Settings complete?`) checking that `companyProfile`, `regions`, `trades`, `toEmail`, and `fromEmail` are not empty.
   - Connect the false output to a **Stop and Error** node (`Stop: fill in Settings`).

3. **Configure Data Download and Extraction:**
   - Connect the true output of `Settings complete?` to an **HTTP Request** node (`Download yesterday's notices`). Set method to GET, URL to `https://oeffentlichevergabe.de/api/notice-exports`, query parameters `pubDay` (`={{ $json.testDay || $json.day }}`) and `format` (`csv.zip`), response format to File, and enable retries. Connect error output to a **Stop and Error** node (`Stop: download failed`).
   - Chain an **Extract From File** node (`Zip to base64`), a **Convert To File** node (`Name the zip file`), and a **Compression** node (`Unzip` - operation: decompress) to process the downloaded archive.
   - Connect `Unzip` to a **Switch** node (`What is in the export?`) verifying expected filenames (`notice.csv`, `purpose.csv`, `classification.csv`, `placeOfPerformance.csv`). Route unexpected formats to a **Stop and Error** node (`Stop: export format changed`).

4. **Build Filtering and Merging Logic:**
   - Add four **Extract From File** nodes (`Read notices`, `Read titles`, `Read CPV codes`, `Read places`) parsing respective CSV binaries (`file_0`, `file_3`, `file_4`, `file_5`).
   - Apply **Filter** nodes:
     - `Only open tenders`: `formType` equals `competition`.
     - `Notice-level titles`: `lotIdentifier` is empty.
     - `Match your trades`: main classification code starts with any configured trade prefix.
     - `Match your regions`: performance subdivision starts with any configured region prefix.
   - Merge streams using **Merge** nodes (`Region and trade match`, `Add notice type`, `Add title`) matched on `noticeIdentifier`, followed by **Remove Duplicates** (`One row per notice`) and a **Set** node (`Shape for comparison`) to output `procedureId`, `noticeKey`, and nested `tender` objects.

5. **Implement State Comparison:**
   - Add a **Data Table** node (`Load known tenders`) to get all rows from `german_tenders` (execute once).
   - Add a **Set** node (`Keys only`) and a **Compare Datasets** node (`New, corrected or seen?`) comparing incoming items against known records by `procedureId`.
   - Route comparison outputs through **Set** nodes (`Mark as new`, `Mark as corrected`) and merge them (`New and corrected`).

6. **Add AI Evaluation Loop & Database Upsert:**
   - Connect merged items to a **Set** node (`Rating budget`) and a **Split In Batches** node (`Each tender`, batch size 1).
   - Add a **Wait** node (`Pause one second`), an **HTTP Request** node (`Fetch notice details`, URL `https://oeffentlichevergabe.de/api/notices/{{ $json.noticeId }}?format=eforms`), and a **Set** node (`Read deadline and links`) with regex extraction scripts.
   - Connect to an **If** node (`Within rating budget?`) routing to an **Information Extractor** node (`Rate fit for your company`) linked to a **Google Gemini Chat Model** node (`Gemini`, model `models/gemini-flash-latest`, temperature 0; requires Google AI credentials).
   - Route rated and unrated items through respective **Set** nodes (`Add rating`, `Keep without rating`) into a **Data Table** node (`Save tender`, upsert operation matching `procedureId`), looping back to `Each tender`.

7. **Construct Digest and Notification Flows:**
   - After the loop completes, query unsent items using a **Data Table** node (`Unsent tenders`, filter `sentAt` empty).
   - Add an **If** node (`Worth sending?`) validating fit scores, deadlines, and no-bid exclusions. Aggregate valid items (`Collect for digest`), format email text (`Write digest`), and send via **Email Send** (`Email digest`, requires SMTP credentials).
   - Update database records using **Split Out** and **Data Table** nodes (`Mark as sent`, `Mark as skipped`).

8. **Build Deadline Reminders & Decision Form Handler:**
   - Set up a reminder branch querying `german_tenders` (`Tenders you bid on`, filter `decision == bid` and `remindedAt` empty), filtering by date (`Deadline coming up?`), aggregating, formatting, and sending via **Email Send** (`Email reminder`), then marking records (`Mark reminded`).
   - Set up a **Form Trigger** node (`Bid decision form`) with hidden `procedureId`, dropdown decision (`bid`/`no-bid`), and text note. Query the table (`Find the tender`), validate existence (`Known tender?`), update records (`Save decision`), and render completion forms (`Decision saved`, `Unknown tender`).

9. **Configure Error Handling:**
   - Add an **Error Trigger** node (`On workflow error`), configuration **Set** node (`Failure settings`), validation **If** node (`Alert email set?`), and an **Email Send** node (`Email: run failed`) to dispatch failure alert emails.

---

### 5. General Notes & Resources

| Note Content | Context or Link |
| :--- | :--- |
| Official Open Data API & Documentation | [Bekanntmachungsservice Open Data Swagger UI](https://oeffentlichevergabe.de/documentation/swagger-ui/opendata/index.html) |
| License Information | CC0 1.0 Universal (Public Domain Dedication) |