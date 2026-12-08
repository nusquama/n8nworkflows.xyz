Summarize TDnet watchlist disclosures with Google Gemini, Sheets and Slack

https://n8nworkflows.xyz/workflows/summarize-tdnet-watchlist-disclosures-with-google-gemini--sheets-and-slack-23651


# Summarize TDnet watchlist disclosures with Google Gemini, Sheets and Slack

### 1. Workflow Overview

This workflow is an automated equity research pipeline designed to monitor, process, and summarize timely corporate disclosures (適時開示) from the Japanese TDnet web API for a customized stock watchlist. It executes every weekday morning at 08:30 JST, accounts for weekends and market holidays by expanding its lookback window, analyzes newly published PDFs using Google Gemini, logs results and errors to Google Sheets, and publishes formatted digests and high-impact alerts to Slack.

The logical flow is organized into the following functional blocks:
- **1.1 Input Reception & Schedule Management:** Triggers the execution on a weekday schedule, injects operational configuration parameters, computes an intelligent JST date-range window, and verifies whether the current day is a registered market holiday.
- **1.2 Watchlist Loading & Validation:** Reads security codes from a Google Sheets watchlist, normalizes formats, de-duplicates items, and halts execution safely if no valid active codes exist.
- **1.3 TDnet Data Retrieval & Filtering:** Queries the TDnet disclosure endpoint for each active security code, flattens payload structures, filters entries by the computed JST time window, and cross-references an historical log sheet to ignore already processed disclosures.
- **1.4 Document Processing & AI Summarization:** Downloads new disclosure PDFs, extracts raw text content (with a fallback to title-only extraction if parsing fails), passes the text to Google Gemini via a structured LangChain chain, and parses the output into strict JSON categories, impact scores, pricing directions, and bilingual summaries.
- **1.5 Distribution, Logging & Error Handling:** Appends enriched disclosure data to a Google Sheets log, compiles a consolidated digest for Slack, triggers immediate alerts for high-impact disclosures, and catches, logs, and alerts on pipeline errors.

---

### 2. Block-by-Block Analysis

#### 1.1 Input Reception & Schedule Management
- **Overview:** Initializes the process on a weekday morning cron schedule, sets up workflow-wide operational parameters, calculates lookback spans relative to weekends or market holidays, and terminates early if today is a configured holiday.
- **Nodes Involved:** 
  - `Run every weekday morning (JST)`
  - `Set configuration`
  - `Compute JST date window`
  - `Is today a market holiday?`
  - `Skip run on market holiday`
- **Node Details:**
  - **Run every weekday morning (JST)**
    - *Type and role:* `n8n-nodes-base.scheduleTrigger` (Trigger) — Fires execution according to a defined cron expression.
    - *Configuration choices:* Cron expression set to `0 30 8 * * 1-5` (08:30 JST, Monday through Friday).
    - *Input/Output:* Output connects to `Set configuration`.
  - **Set configuration**
    - *Type and role:* `n8n-nodes-base.set` (Data transformation) — Stores global constants and configuration flags.
    - *Configuration choices:* Defines Google Sheets document URLs (`watchlistSheetUrl`, `logSheetUrl`, `errorSheetUrl`), the TDnet endpoint template (`tdnetEndpoint`), Slack notification channels (`slackChannel`), lookback limits (`lookbackHours`, `maxDisclosuresPerRun`, `pdfMaxChars`), notification toggles (`notifyWhenEmpty`), and comma-separated market holidays (`holidays`).
    - *Input/Output:* Input from `Run every weekday morning (JST)`, output to `Compute JST date window`.
  - **Compute JST date window**
    - *Type and role:* `n8n-nodes-base.code` (Custom code) — Executes JavaScript to compute dynamic JST timestamps, evaluate lookback periods, and flag market closures.
    - *Configuration choices:* Adds 9 hours for JST offset calculation, parses holiday lists, checks for weekend days, and accumulates 24-hour blocks for consecutive closed days.
    - *Input/Output:* Input from `Set configuration`, output to `Is today a market holiday?`.
  - **Is today a market holiday?**
    - *Type and role:* `n8n-nodes-base.if` (Branching) — Evaluates whether the run date matches a configured market holiday.
    - *Configuration choices:* Checks condition `{{ $json.is_holiday }}` equals `true`.
    - *Input/Output:* Input from `Compute JST date window`; true branch connects to `Skip run on market holiday`, false branch connects to `Read stock watchlist`.
  - **Skip run on market holiday**
    - *Type and role:* `n8n-nodes-base.noOp` (Flow control) — Terminal stub node that gracefully ends execution on holidays.
    - *Configuration choices:* Default parameters.
    - *Input/Output:* Input from `Is today a market holiday?`.
  - **Edge cases / Potential failures:** Incorrect date string formats in the `holidays` configuration variable will cause regex parsing to fail, resulting in missed holiday detections.

#### 1.2 Watchlist Loading & Validation
- **Overview:** Retrieves security codes from Google Sheets, sanitizes and normalizes the format (such as converting full-width characters and stripping trailing identifiers), filters out inactive rows or duplicates, and triggers a safety stop if no valid targets remain.
- **Nodes Involved:**
  - `Read stock watchlist`
  - `Validate watchlist codes`
  - `Is watchlist empty?`
  - `Stop: watchlist has no valid codes`
- **Node Details:**
  - **Read stock watchlist**
    - *Type and role:* `n8n-nodes-base.googleSheets` (Integration) — Reads tabular data from the designated Google Sheet tab.
    - *Configuration choices:* Uses dynamic URL binding via `{{ $('Set configuration').first().json.watchlistSheetUrl }}` for both document ID and sheet name.
    - *Input/Output:* Input from `Is today a market holiday?`, output to `Validate watchlist codes`.
  - **Validate watchlist codes**
    - *Type and role:* `n8n-nodes-base.code` (Custom code) — Normalizes securities codes, drops inactive or duplicate rows, and separates invalid inputs.
    - *Configuration choices:* Uses regular expressions to convert full-width numbers/letters to half-width, validates 4-character and alphanumeric ticker structures, and assesses activity flags.
    - *Input/Output:* Input from `Read stock watchlist`, output to `Is watchlist empty?`.
  - **Is watchlist empty?**
    - *Type and role:* `n8n-nodes-base.if` (Branching) — Checks if the validation step found zero active, valid codes.
    - *Configuration choices:* Evaluates condition `{{ $json._empty }}`.
    - *Input/Output:* Input from `Validate watchlist codes`; true branch connects to `Stop: watchlist has no valid codes`, false branch connects to `Fetch TDnet disclosures`.
  - **Stop: watchlist has no valid codes**
    - *Type and role:* `n8n-nodes-base.stopAndError` (Error management) — Halts workflow execution and raises a descriptive configuration error.
    - *Configuration choices:* Configured with an explicit error message prompting users to check columns (`code`, `name`, `active`).
    - *Input/Output:* Input from `Is watchlist empty?`.
  - **Edge cases / Potential failures:** Google Sheets authorization failures or missing column headers (`code`, `name`, `active`) will trigger execution errors.

#### 1.3 TDnet Data Retrieval & Filtering
- **Overview:** Queries the TDnet API sequentially for each valid security code, flattens and deduplicates the response payloads, filters disclosures by the calculated JST time window, and compares entries against historical logs to filter out previously processed items.
- **Nodes Involved:**
  - `Fetch TDnet disclosures`
  - `Flatten and filter disclosures`
  - `Read disclosure log`
  - `Remove already logged disclosures`
  - `Any new disclosures?`
  - `Notify when empty?`
  - `Post no-news notice to Slack`
- **Node Details:**
  - **Fetch TDnet disclosures**
    - *Type and role:* `n8n-nodes-base.httpRequest` (Integration) — Performs HTTP GET requests to retrieve disclosure lists per security code.
    - *Configuration choices:* Dynamically injects security codes into the URL endpoint template, configures a 20-second timeout, applies request batching (batch size 1, 700ms interval), enables `continueErrorOutput` on error, and sets up automatic retries (max 3 tries, 3-second wait).
    - *Input/Output:* Input from `Is watchlist empty?`; main output connects to `Flatten and filter disclosures`, error output connects to `Format error rows`.
  - **Flatten and filter disclosures**
    - *Type and role:* `n8n-nodes-base.code` (Custom code) — Flattens nested JSON disclosure arrays, parses JST timestamps, applies the lookback time boundary, and deduplicates items by ID.
    - *Configuration choices:* Iterates through incoming items, handles schema variants, extracts timestamps via regex, and sorts results chronologically.
    - *Input/Output:* Input from `Fetch TDnet disclosures`, output to `Read disclosure log`.
  - **Read disclosure log**
    - *Type and role:* `n8n-nodes-base.googleSheets` (Integration) — Reads existing records from the historical disclosure log sheet to ensure idempotency.
    - *Configuration choices:* Configured to execute once (`executeOnce: true`), with `alwaysOutputData` enabled. Sheet URL dynamically bound to configuration settings.
    - *Input/Output:* Input from `Flatten and filter disclosures`, output to `Remove already logged disclosures`.
  - **Remove already logged disclosures**
    - *Type and role:* `n8n-nodes-base.code` (Custom code) — Cross-references fetched disclosures against logged items and caps batch sizes.
    - *Configuration choices:* Filters out disclosures whose IDs already exist in the log sheet and restricts batch processing size based on `maxDisclosuresPerRun`.
    - *Input/Output:* Input from `Read disclosure log`, output to `Any new disclosures?`.
  - **Any new disclosures?**
    - *Type and role:* `n8n-nodes-base.if` (Branching) — Determines if there are fresh disclosures to process.
    - *Configuration choices:* Checks whether `{{ $json.disclosure_id }}` is non-empty.
    - *Input/Output:* Input from `Remove already logged disclosures`; true branch connects to `Download disclosure PDF`, false branch connects to `Notify when empty?`.
  - **Notify when empty?**
    - *Type and role:* `n8n-nodes-base.filter` (Filtering) — Evaluates whether zero-news notices should be sent to Slack based on global configuration.
    - *Configuration choices:* Validates condition `{{ $('Set configuration').first().json.notifyWhenEmpty }}` equals `true`.
    - *Input/Output:* Input from `Any new disclosures?` (false branch), output to `Post no-news notice to Slack`.
  - **Post no-news notice to Slack**
    - *Type and role:* `n8n-nodes-base.slack` (Integration) — Posts an informational zero-disclosure notification to the specified Slack channel.
    - *Configuration choices:* Selects channel by name (`slackChannel`), formats text string with run dates, lookup counts, and already-logged metrics.
    - *Input/Output:* Input from `Notify when empty?`.
  - **Edge cases / Potential failures:** Third-party TDnet API downtime or rate-limiting will trigger error outputs routed to error logging. Empty disclosure lists or network timeouts are handled gracefully.

#### 1.4 Document Processing & AI Summarization
- **Overview:** Downloads the PDF document for each new disclosure, extracts its text content (falling back to title-only processing if parsing fails), structures an LLM prompt, and interacts with Google Gemini to return categorical classifications, impact ratings, price direction assessments, and structured bilingual summaries.
- **Nodes Involved:**
  - `Download disclosure PDF`
  - `Extract PDF text`
  - `Prepare AI input`
  - `Classify and summarize disclosure`
  - `Gemini 2.5 Flash`
  - `Parse disclosure JSON`
  - `Merge AI result with disclosure`
- **Node Details:**
  - **Download disclosure PDF**
    - *Type and role:* `n8n-nodes-base.httpRequest` (Integration) — Downloads binary PDF payloads from disclosure document URLs.
    - *Configuration choices:* Sets timeout to 30 seconds, configures response format as a file, and enables `continueRegularOutput` to prevent node failures from halting the workflow on broken links.
    - *Input/Output:* Input from `Any new disclosures?` (true branch), output to `Extract PDF text`.
  - **Extract PDF text**
    - *Type and role:* `n8n-nodes-base.extractFromFile` (Data transformation) — Extracts raw text strings from binary PDF attachments.
    - *Configuration choices:* Operation set to `pdf`, targets the `data` binary property, enables `continueRegularOutput`.
    - *Input/Output:* Input from `Download disclosure PDF`, output to `Prepare AI input`.
  - **Prepare AI input**
    - *Type and role:* `n8n-nodes-base.code` (Custom code) — Cleans, sanitizes, and truncates extracted PDF text to fit token limits.
    - *Configuration choices:* Sanitizes whitespace, truncates strings to `pdfMaxChars`, and sets a boolean flag (`has_pdf_text`) based on length thresholds.
    - *Input/Output:* Input from `Extract PDF text`, output to `Classify and summarize disclosure`.
  - **Classify and summarize disclosure**
    - *Type and role:* `@n8n/n8n-nodes-langchain.chainLlm` (AI / LangChain) — Coordinates prompt execution and structured model generation.
    - *Configuration choices:* Uses a prompt defining an equity research persona with strict classification rules for categories, shareholder impacts (`high`, `medium`, `low`), price directions, and 3-line Japanese/English summary constraints. Enables automatic retries (max 2 tries, 5-second wait) and `continueErrorOutput`.
    - *Input/Output:* Inputs from `Prepare AI input` (main) and `Gemini 2.5 Flash` / `Parse disclosure JSON` (AI sub-nodes); main output connects to `Merge AI result with disclosure`, error output connects to `Format error rows`.
  - **Gemini 2.5 Flash**
    - *Type and role:* `@n8n/n8n-nodes-langchain.lmChatGoogleGemini` (AI / LangChain Model) — Provides the underlying LLM engine.
    - *Configuration choices:* Model name set to `models/gemini-2.5-flash`, temperature configured to `0` for deterministic outputs.
    - *Input/Output:* Connects via `ai_languageModel` to `Classify and summarize disclosure`.
  - **Parse disclosure JSON**
    - *Type and role:* `@n8n/n8n-nodes-langchain.outputParserStructured` (AI / LangChain Parser) — Enforces a strict JSON output schema on the LLM response.
    - *Configuration choices:* Manual schema definition requiring `category` (enum), `impact` (enum), `direction` (enum), `impact_reason` (string), `summary_ja` (array of 3 strings), and `summary_en` (array of 3 strings).
    - *Input/Output:* Connects via `ai_outputParser` to `Classify and summarize disclosure`.
  - **Merge AI result with disclosure**
    - *Type and role:* `n8n-nodes-base.code` (Custom code) — Merges raw disclosure metadata with Gemini's structured output and normalizes enum values.
    - *Configuration choices:* Validates category and impact fields against allowed lists, normalizes summary array line breaks into single strings, and attaches operational timestamps.
    - *Input/Output:* Input from `Classify and summarize disclosure`, outputs to `Append to disclosure log`, `Build Slack digest`, and `Keep high-impact disclosures`.
  - **Edge cases / Potential failures:** Malformed or password-protected PDFs can cause text extraction failures, which are handled via fallback mechanisms (title-only processing). LLM schema validation errors or API timeouts will trigger error outputs routed to error handling.

#### 1.5 Distribution, Logging & Error Handling
- **Overview:** Appends processed disclosures to a Google Sheets history log, compiles and posts a categorized digest to Slack, triggers dedicated alert messages for high-impact filings, and aggregates operational errors for error log persistence and alerting.
- **Nodes Involved:**
  - `Append to disclosure log`
  - `Build Slack digest`
  - `Post digest to Slack`
  - `Keep high-impact disclosures`
  - `Alert high-impact disclosure`
  - `Format error rows`
  - `Append to error log`
  - `Summarize errors for Slack`
  - `Post error alert to Slack`
- **Node Details:**
  - **Append to disclosure log**
    - *Type and role:* `n8n-nodes-base.googleSheets` (Integration) — Appends processed disclosure records to the historical Google Sheets log.
    - *Configuration choices:* Operation set to `append`, mapping fields explicitly to JSON properties (`disclosure_id`, `published_at`, `code`, `company`, `title`, `category`, `impact`, `direction`, `impact_reason`, `summary_ja`, `summary_en`, `source`, `document_url`, `logged_at`).
    - *Input/Output:* Input from `Merge AI result with disclosure`.
  - **Build Slack digest**
    - *Type and role:* `n8n-nodes-base.code` (Custom code) — Formats a structured Slack message grouping disclosures by impact level.
    - *Configuration choices:* Applies bullet points, impact icons (`:red_circle:`, `:large_orange_circle:`, `:white_circle:`), direction arrows, bilingual summaries, and truncation logic if message length exceeds 3,800 characters.
    - *Input/Output:* Input from `Merge AI result with disclosure`, output to `Post digest to Slack`.
  - **Post digest to Slack**
    - *Type and role:* `n8n-nodes-base.slack` (Integration) — Publishes the compiled digest message to the designated Slack channel.
    - *Configuration choices:* Selects channel by name (`slackChannel`), uses text payload from input.
    - *Input/Output:* Input from `Build Slack digest`.
  - **Keep high-impact disclosures**
    - *Type and role:* `n8n-nodes-base.filter` (Filtering) — Filters out non-high-impact disclosures to isolate critical corporate events.
    - *Configuration choices:* Validates condition `{{ $json.impact }}` equals `high`.
    - *Input/Output:* Input from `Merge AI result with disclosure`, output to `Alert high-impact disclosure`.
  - **Alert high-impact disclosure**
    - *Type and role:* `n8n-nodes-base.slack` (Integration) — Sends an immediate, high-priority alert to Slack for high-impact disclosures.
    - *Configuration choices:* Formats text using a rotating light emoji (`:rotating_light:`), ticker codes, titles, document links, and impact reasons.
    - *Input/Output:* Input from `Keep high-impact disclosures`.
  - **Format error rows**
    - *Type and role:* `n8n-nodes-base.code` (Custom code) — Normalizes error objects caught during TDnet fetching or Gemini summarization stages.
    - *Configuration choices:* Extracts error messages, assigns stage identifiers (`tdnet_fetch` or `gemini_summary`), and structures log payloads.
    - *Input/Output:* Error inputs from `Fetch TDnet disclosures` and `Classify and summarize disclosure`, outputs to `Append to error log` and `Summarize errors for Slack`.
  - **Append to error log**
    - *Type and role:* `n8n-nodes-base.googleSheets` (Integration) — Appends error records to the Google Sheets error log tab.
    - *Configuration choices:* Operation set to `append`, mapping `logged_at`, `stage`, `code`, `disclosure_id`, and `message`.
    - *Input/Output:* Input from `Format error rows`.
  - **Summarize errors for Slack**
    - *Type and role:* `n8n-nodes-base.code` (Custom code) — Aggregates error rows into a single batch notification string.
    - *Configuration choices:* Slices error lists to a maximum of 15 items and formats summary strings with warning icons.
    - *Input/Output:* Input from `Format error rows`, output to `Post error alert to Slack`.
  - **Post error alert to Slack**
    - *Type and role:* `n8n-nodes-base.slack` (Integration) — Publishes the aggregated error report to the Slack channel.
    - *Configuration choices:* Selects channel by name (`slackChannel`), uses formatted text payload.
    - *Input/Output:* Input from `Summarize errors for Slack`.
  - **Edge cases / Potential failures:** Slack webhook or API token authorization issues will prevent notifications from posting. Exceeding Slack message length limits is mitigated by truncation logic in the formatting code nodes.

---

### 3. Summary Table

| Node Name | Node Type | Functional Role | Input Node(s) | Output Node(s) | Sticky Note |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Overview** | n8n-nodes-base.stickyNote | Documentation note | None | None | ## Summarize TDnet disclosures for a stock watchlist with Gemini, Google Sheets and Slack... |
| **1. Schedule and settings** | n8n-nodes-base.stickyNote | Documentation note | None | None | ## 1. Schedule and settings<br>Runs 08:30 JST on weekdays. Listed holidays are skipped; the next window covers weekends and holidays. |
| **2. Load watchlist** | n8n-nodes-base.stickyNote | Documentation note | None | None | ## 2. Load watchlist<br>Reads codes from Sheets, normalizes them and stops with a clear error if none are valid. |
| **3. Fetch TDnet** | n8n-nodes-base.stickyNote | Documentation note | None | None | ## 3. Fetch TDnet<br>One call per code with retries. Failures go to the error log. |
| **4. Skip known disclosures** | n8n-nodes-base.stickyNote | Documentation note | None | None | ## 4. Skip known disclosures<br>Compares with the log sheet so reruns never repeat. Empty days post a short notice. |
| **5. Read the PDF** | n8n-nodes-base.stickyNote | Documentation note | None | None | ## 5. Read the PDF<br>Downloads each disclosure PDF and extracts text; falls back to the title. |
| **6. Classify with Gemini** | n8n-nodes-base.stickyNote | Documentation note | None | None | ## 6. Classify with Gemini<br>Category, impact, direction and a 3-line JA + EN summary as strict JSON. |
| **7. Log and notify** | n8n-nodes-base.stickyNote | Documentation note | None | None | ## 7. Log and notify<br>Appends to the log, posts one digest and alerts high-impact items immediately. |
| **8. Error handling** | n8n-nodes-base.stickyNote | Documentation note | None | None | ## 8. Error handling<br>Fetch and Gemini failures are logged to Sheets and summarized in one Slack alert. |
| **Run every weekday morning (JST)** | n8n-nodes-base.scheduleTrigger | Triggers workflow execution | None | Set configuration | |
| **Set configuration** | n8n-nodes-base.set | Stores global workflow configuration parameters | Run every weekday morning (JST) | Compute JST date window | |
| **Compute JST date window** | n8n-nodes-base.code | Calculates JST timestamps and lookback periods | Set configuration | Is today a market holiday? | |
| **Is today a market holiday?** | n8n-nodes-base.if | Branches execution based on holiday status | Compute JST date window | Skip run on market holiday, Read stock watchlist | |
| **Skip run on market holiday** | n8n-nodes-base.noOp | Terminates execution on market holidays | Is today a market holiday? | None | |
| **Read stock watchlist** | n8n-nodes-base.googleSheets | Retrieves stock watchlist from Google Sheets | Is today a market holiday? | Validate watchlist codes | |
| **Validate watchlist codes** | n8n-nodes-base.code | Sanitizes and validates securities codes | Read stock watchlist | Is watchlist empty? | |
| **Is watchlist empty?** | n8n-nodes-base.if | Checks for valid active watchlist codes | Validate watchlist codes | Stop: watchlist has no valid codes, Fetch TDnet disclosures | |
| **Stop: watchlist has no valid codes** | n8n-nodes-base.stopAndError | Halts execution due to invalid watchlist | Is watchlist empty? | None | |
| **Fetch TDnet disclosures** | n8n-nodes-base.httpRequest | Fetches disclosure feeds from TDnet API | Is watchlist empty? | Flatten and filter disclosures, Format error rows | |
| **Flatten and filter disclosures** | n8n-nodes-base.code | Flattens and filters disclosures by date window | Fetch TDnet disclosures | Read disclosure log | |
| **Read disclosure log** | n8n-nodes-base.googleSheets | Reads historical log for idempotency | Flatten and filter disclosures | Remove already logged disclosures | |
| **Remove already logged disclosures** | n8n-nodes-base.code | Filters out already processed disclosures | Read disclosure log | Any new disclosures? | |
| **Any new disclosures?** | n8n-nodes-base.if | Branches based on presence of new disclosures | Remove already logged disclosures | Download disclosure PDF, Notify when empty? | |
| **Notify when empty?** | n8n-nodes-base.filter | Checks if zero-news notifications are enabled | Any new disclosures? | Post no-news notice to Slack | |
| **Post no-news notice to Slack** | n8n-nodes-base.slack | Posts zero-disclosure notice to Slack | Notify when empty? | None | |
| **Download disclosure PDF** | n8n-nodes-base.httpRequest | Downloads disclosure PDF files | Any new disclosures? | Extract PDF text | |
| **Extract PDF text** | n8n-nodes-base.extractFromFile | Extracts text content from binary PDF files | Download disclosure PDF | Prepare AI input | |
| **Prepare AI input** | n8n-nodes-base.code | Prepares and truncates extracted PDF text | Extract PDF text | Classify and summarize disclosure | |
| **Classify and summarize disclosure** | @n8n/n8n-nodes-langchain.chainLlm | Manages LLM prompting and classification | Prepare AI input, Gemini 2.5 Flash, Parse disclosure JSON | Merge AI result with disclosure, Format error rows | |
| **Gemini 2.5 Flash** | @n8n/n8n-nodes-langchain.lmChatGoogleGemini | Provides Gemini model configuration | None | Classify and summarize disclosure | |
| **Parse disclosure JSON** | @n8n/n8n-nodes-langchain.outputParserStructured | Enforces strict JSON output schema | None | Classify and summarize disclosure | |
| **Merge AI result with disclosure** | n8n-nodes-base.code | Merges AI results with disclosure metadata | Classify and summarize disclosure | Append to disclosure log, Build Slack digest, Keep high-impact disclosures | |
| **Append to disclosure log** | n8n-nodes-base.googleSheets | Logs processed disclosures to Google Sheets | Merge AI result with disclosure | None | |
| **Build Slack digest** | n8n-nodes-base.code | Formats categorized Slack digest message | Merge AI result with disclosure | Post digest to Slack | |
| **Post digest to Slack** | n8n-nodes-base.slack | Publishes digest message to Slack | Build Slack digest | None | |
| **Keep high-impact disclosures** | n8n-nodes-base.filter | Filters for high-impact disclosures | Merge AI result with disclosure | Alert high-impact disclosure | |
| **Alert high-impact disclosure** | n8n-nodes-base.slack | Sends immediate alert for high-impact items | Keep high-impact disclosures | None | |
| **Format error rows** | n8n-nodes-base.code | Normalizes execution errors | Fetch TDnet disclosures, Classify and summarize disclosure | Append to error log, Summarize errors for Slack | |
| **Append to error log** | n8n-nodes-base.googleSheets | Logs execution errors to Google Sheets | Format error rows | None | |
| **Summarize errors for Slack** | n8n-nodes-base.code | Aggregates error rows for Slack alerting | Format error rows | Post error alert to Slack | |
| **Post error alert to Slack** | n8n-nodes-base.slack | Publishes error alert message to Slack | Summarize errors for Slack | None | |

---

### 4. Reproducing the Workflow from Scratch

Follow these step-by-step instructions to rebuild the workflow manually in n8n:

1. **Create the Schedule Trigger:**
   - Add a **Schedule Trigger** node (`n8n-nodes-base.scheduleTrigger`).
   - Set the interval to **Cron Expression**: `0 30 8 * * 1-5`.
   - Name it `Run every weekday morning (JST)`.

2. **Configure Global Variables:**
   - Add a **Set** node (`n8n-nodes-base.set`).
   - Create string assignments for `watchlistSheetUrl`, `logSheetUrl`, `errorSheetUrl`, `tdnetEndpoint` (default: `https://webapi.yanoshin.jp/webapi/tdnet/list/{code}.json?limit=30`), `slackChannel`, and `holidays`.
   - Create number assignments for `lookbackHours` (`24`), `maxDisclosuresPerRun` (`30`), and `pdfMaxChars` (`6000`).
   - Create a boolean assignment for `notifyWhenEmpty` (`true`).
   - Connect `Run every weekday morning (JST)` to this node.

3. **Set Up Date Window Calculation:**
   - Add a **Code** node (`n8n-nodes-base.code`), named `Compute JST date window`.
   - Paste JavaScript logic to calculate shift clocks (+9 hours UTC), evaluate weekend days and holidays, compute lookback hours, and format JST datestamps.
   - Connect `Set configuration` to this node.

4. **Add Holiday Branching:**
   - Add an **If** node (`n8n-nodes-base.if`), named `Is today a market holiday?`.
   - Set condition: `{{ $json.is_holiday }}` equals `true`.
   - Connect `Compute JST date window` to this node.
   - Add a **No-Op** node (`n8n-nodes-base.noOp`), named `Skip run on market holiday`, connected to the *True* branch.

5. **Read and Validate Watchlist:**
   - Add a **Google Sheets** node (`n8n-nodes-base.googleSheets`), named `Read stock watchlist`. Set document ID and sheet name to `{{ $('Set configuration').first().json.watchlistSheetUrl }}`. Connect to the *False* branch of `Is today a market holiday?`.
   - Add a **Code** node (`n8n-nodes-base.code`), named `Validate watchlist codes`. Implement normalization logic for 4-digit and alphanumeric tickers, inactive checks, and deduplication. Connect `Read stock watchlist` here.
   - Add an **If** node (`n8n-nodes-base.if`), named `Is watchlist empty?`. Condition: `{{ $json._empty }}` equals `true`. Connect `Validate watchlist codes` here.
   - Add a **Stop and Error** node (`n8n-nodes-base.stopAndError`), named `Stop: watchlist has no valid codes`, connected to the *True* branch.

6. **Fetch and Filter TDnet Disclosures:**
   - Add an **HTTP Request** node (`n8n-nodes-base.httpRequest`), named `Fetch TDnet disclosures`. Set URL to `{{ $('Set configuration').first().json.tdnetEndpoint.replace('{code}', encodeURIComponent($json.code)) }}`. Configure timeout to 20,000ms, batch size to 1, max tries to 3, and enable `continueErrorOutput`. Connect the *False* branch of `Is watchlist empty?` to this node.
   - Add a **Code** node (`n8n-nodes-base.code`), named `Flatten and filter disclosures`. Implement flattening and JST time-window filtering. Connect the main output of `Fetch TDnet disclosures` here.
   - Add a **Google Sheets** node (`n8n-nodes-base.googleSheets`), named `Read disclosure log` (`executeOnce: true`, URL bound to log sheet). Connect `Flatten and filter disclosures` here.
   - Add a **Code** node (`n8n-nodes-base.code`), named `Remove already logged disclosures` to filter out existing log IDs and cap batches. Connect `Read disclosure log` here.
   - Add an **If** node (`n8n-nodes-base.if`), named `Any new disclosures?`. Condition: `{{ $json.disclosure_id }}` is not empty. Connect `Remove already logged disclosures` here.
   - For zero-disclosure notifications, connect the *False* branch to a **Filter** node (`n8n-nodes-base.filter`), named `Notify when empty?` (checking `notifyWhenEmpty`), followed by a **Slack** node (`n8n-nodes-base.slack`), named `Post no-news notice to Slack`.

7. **Process PDFs and Summarize with Gemini:**
   - Connect the *True* branch of `Any new disclosures?` to an **HTTP Request** node (`n8n-nodes-base.httpRequest`), named `Download disclosure PDF` (response format: file, timeout: 30,000ms, enable `continueRegularOutput`).
   - Add an **Extract From File** node (`n8n-nodes-base.extractFromFile`), named `Extract PDF text` (operation: `pdf`), connected from `Download disclosure PDF`.
   - Add a **Code** node (`n8n-nodes-base.code`), named `Prepare AI input` to clean and truncate extracted text. Connect `Extract PDF text` here.
   - Add an **Advanced AI LangChain Chain** node (`@n8n/n8n-nodes-langchain.chainLlm`), named `Classify and summarize disclosure`. Provide the prompt template defining the equity research persona and rules. Enable retries and `continueErrorOutput`. Connect `Prepare AI input` here.
   - Attach a **Google Gemini Chat Model** node (`@n8n/n8n-nodes-langchain.lmChatGoogleGemini`), named `Gemini 2.5 Flash`, set model to `models/gemini-2.5-flash` (temperature `0`), connected via `ai_languageModel`.
   - Attach a **Structured Output Parser** node (`@n8n/n8n-nodes-langchain.outputParserStructured`), named `Parse disclosure JSON`, with the required JSON schema (`category`, `impact`, `direction`, `impact_reason`, `summary_ja`, `summary_en`), connected via `ai_outputParser`.
   - Add a **Code** node (`n8n-nodes-base.code`), named `Merge AI result with disclosure` to validate and normalize Gemini outputs. Connect the main output of `Classify and summarize disclosure` here.

8. **Log Results, Build Slack Digests, and Handle Alerts:**
   - Add a **Google Sheets** node (`n8n-nodes-base.googleSheets`), named `Append to disclosure log` (operation: `append`, mapped columns). Connect `Merge AI result with disclosure` here.
   - Add a **Code** node (`n8n-nodes-base.code`), named `Build Slack digest` to format categorized messages. Connect `Merge AI result with disclosure` here.
   - Add a **Slack** node (`n8n-nodes-base.slack`), named `Post digest to Slack`, connected from `Build Slack digest`.
   - Add a **Filter** node (`n8n-nodes-base.filter`), named `Keep high-impact disclosures` (checking `impact === 'high'`), connected from `Merge AI result with disclosure`.
   - Add a **Slack** node (`n8n-nodes-base.slack`), named `Alert high-impact disclosure`, connected from `Keep high-impact disclosures`.

9. **Set Up Error Handling Pipeline:**
   - Add a **Code** node (`n8n-nodes-base.code`), named `Format error rows` to normalize errors from `Fetch TDnet disclosures` and `Classify and summarize disclosure` error outputs.
   - Add a **Google Sheets** node (`n8n-nodes-base.googleSheets`), named `Append to error log` (operation: `append`, mapped columns), connected from `Format error rows`.
   - Add a **Code** node (`n8n-nodes-base.code`), named `Summarize errors for Slack` to aggregate error batches. Connected from `Format error rows`.
   - Add a **Slack** node (`n8n-nodes-base.slack`), named `Post error alert to Slack`, connected from `Summarize errors for Slack`.

---

### 5. General Notes & Resources

| Note Content | Context or Link |
| :--- | :--- |
| **API Endpoint Notice** | Uses the free community TDnet API (`webapi.yanoshin.jp`) by default rather than an official JPX API. Ensure your endpoint configuration matches your data source requirements. |
| **Investment Disclaimer** | Summaries generated by this workflow are strictly for informational purposes and do not constitute formal financial or investment advice. |