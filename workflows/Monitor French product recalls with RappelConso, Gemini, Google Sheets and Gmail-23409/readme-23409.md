Monitor French product recalls with RappelConso, Gemini, Google Sheets and Gmail

https://n8nworkflows.xyz/workflows/monitor-french-product-recalls-with-rappelconso--gemini--google-sheets-and-gmail-23409


# Monitor French product recalls with RappelConso, Gemini, Google Sheets and Gmail

### 1. Workflow Overview

This workflow automates the monitoring of official French product recalls from the **RappelConso** public API, comparing them against a business's product catalog or custom search terms. It evaluates risk levels using both rule-based keywords and **Google Gemini (AI)**, sends immediate urgent alerts, logs matched items to Google Sheets, and delivers comprehensive summary reports via Gmail.

The workflow supports two primary execution entry points: a daily automated schedule (7:00 AM) checking an entire product catalog, and an on-demand check triggered by a user-submitted form.

#### Logical Blocks:
- **1.1 Input Reception & Options Setup:** Handles trigger execution (Schedule or Form), centralizes workflow configurations, validates email inputs, and branches execution based on the run mode.
- **1.2 Watch Terms Preparation:** Loads product catalogs from Google Sheets or parses comma-separated form inputs into a standardized format consisting of brands, keywords, and GTIN barcodes.
- **1.3 Recall Data Ingestion & Filtering:** Fetches recent product recall data from the RappelConso API using pagination, checks historical logs to skip previously alerted items, and filters recalls against the active watch list.
- **1.4 Severity Assessment & AI Processing:** Evaluates product risk using deterministic keyword rules combined with structured generative AI output from Google Gemini to determine final severity, business impact, actions, and consumer notices.
- **1.5 Output, Logging & Error Handling:** Routes alerts based on severity thresholds, records matched items to Google Sheets for scheduled runs, sends summary emails, and manages failure notifications via an error trigger branch.

---

### 2. Block-by-Block Analysis

---

#### Block 1.1: Input Reception & Options Setup
- **Overview:** Initializes the workflow via a morning schedule or web form, defines global runtime parameters and fallback variables, and validates recipient email addresses before processing.
- **Nodes Involved:** 
  - `Every morning at 7`
  - `On-demand check form`
  - `Set your options`
  - `Email set?`
  - `Stop: email missing`
  - `Form request?`

- **Node Details:**
  - **Every morning at 7**
    - *Type & Technical Role:* `n8n-nodes-base.scheduleTrigger` (Trigger)
    - *Configuration:* Executes daily at 7:00 AM.
    - *Connections:* Output connects to `Set your options`.
    - *Edge Cases:* Timezone discrepancies can be mitigated by configuring instance-level timezones.
  - **On-demand check form**
    - *Type & Technical Role:* `n8n-nodes-base.formTrigger` (Webhook / Form Trigger)
    - *Configuration:* Collects text input ("Brands or products"), email address, days back, and language dropdown options.
    - *Connections:* Output connects to `Set your options`.
    - *Edge Cases:* Missing required fields block form submission natively.
  - **Set your options**
    - *Type & Technical Role:* `n8n-nodes-base.set` (Data Transformation)
    - *Configuration:* Establishes global parameters including `isOnDemand`, `formTerms`, `reportEmail`, `reportLanguage`, `daysBack`, `businessDescription`, `urgentRiskWords`, and `minBrandLength`.
    - *Key Expressions:* Evaluates dynamic form presence (`={{ !!$json['Brands or products'] }}`) and parses numerical inputs (`={{ Number($json['Days back']) || 7 }}`).
    - *Connections:* Input from triggers; output connects to `Email set?`.
  - **Email set?**
    - *Type & Technical Role:* `n8n-nodes-base.if` (Condition Router)
    - *Configuration:* Validates if the `reportEmail` variable contains a valid '@' character.
    - *Key Expressions:* `={{ String($('Set your options').first().json.reportEmail).includes('@') }}`
    - *Connections:* True branch goes to `Form request?`; False branch goes to `Stop: email missing`.
  - **Stop: email missing**
    - *Type & Technical Role:* `n8n-nodes-base.stopAndError` (Error Terminator)
    - *Configuration:* Halts execution and returns a descriptive error message if the report email is missing.
    - *Connections:* Input from `Email set?` (false).
  - **Form request?**
    - *Type & Technical Role:* `n8n-nodes-base.if` (Condition Router)
    - *Configuration:* Checks whether the execution originated from an on-demand form submission.
    - *Key Expressions:* `={{ $('Set your options').first().json.isOnDemand }}`
    - *Connections:* True branch goes to `Split the form terms`; False branch goes to `Read your catalog`.

---

#### Block 1.2: Watch Terms Preparation
- **Overview:** Normalizes search criteria by reading catalog rows from Google Sheets or splitting custom user inputs into structured brand, keyword, and barcode entities.
- **Nodes Involved:**
  - `Read your catalog`
  - `Split the form terms`
  - `One item per form term`
  - `Prepare watch terms`
  - `Combine watch terms`

- **Node Details:**
  - **Read your catalog**
    - *Type & Technical Role:* `n8n-nodes-base.googleSheets` (Integration)
    - *Configuration:* Reads rows from the sheet named "Catalog". Document ID must be specified via URL/ID.
    - *Connections:* Input from `Form request?` (false); output connects to `Prepare watch terms`.
    - *Edge Cases:* Sheet name mismatches or missing OAuth credentials will throw API errors.
  - **Split the form terms**
    - *Type & Technical Role:* `n8n-nodes-base.set` (Data Transformation)
    - *Configuration:* Splits raw comma, semicolon, or newline-separated form strings into an array.
    - *Key Expressions:* `={{ $('Set your options').first().json.formTerms.split(/[,;\n]/).map(t => t.trim()).filter(Boolean) }}`
    - *Connections:* Input from `Form request?` (true); output connects to `One item per form term`.
  - **One item per form term**
    - *Type & Technical Role:* `n8n-nodes-base.splitOut` (Data Transformation)
    - *Configuration:* Iterates over individual items in the `term` array.
    - *Connections:* Input from `Split the form terms`; output connects to `Prepare watch terms`.
  - **Prepare watch terms**
    - *Type & Technical Role:* `n8n-nodes-base.set` (Data Transformation)
    - *Configuration:* Cleans, lowercases, and strips diacritics from brand names, keywords, and GTIN barcodes.
    - *Key Expressions:* Applies normalization functions (`normalize('NFD')`) to extract clean `brand`, `keyword`, `gtin`, and generated `label` properties.
    - *Connections:* Inputs from `Read your catalog` and `One item per form term`; output connects to `Combine watch terms`.
  - **Combine watch terms**
    - *Type & Technical Role:* `n8n-nodes-base.aggregate` (Data Transformation)
    - *Configuration:* Aggregates all processed item rows into a single array assigned to the destination field `terms`.
    - *Connections:* Input from `Prepare watch terms`; output connects to `Read the recall log`.

---

#### Block 1.3: Recall Data Ingestion & Filtering
- **Overview:** Fetches historical recall logs from Google Sheets, queries the RappelConso API with pagination based on a dynamic lookback window, and filters items against active watch parameters.
- **Nodes Involved:**
  - `Read the recall log`
  - `Get recent recalls`
  - `One item per recall`
  - `Keep the recall details`
  - `Match against your catalog`
  - `Concerns your catalog?`
  - `Not alerted yet?`
  - `Collect matching recalls`
  - `Anything to report?`

- **Node Details:**
  - **Read the recall log**
    - *Type & Technical Role:* `n8n-nodes-base.googleSheets` (Integration)
    - *Configuration:* Reads the "Recall log" sheet to identify previously processed alerts. Configured with error handling (`continueRegularOutput`) and `alwaysOutputData: true`.
    - *Connections:* Input from `Combine watch terms`; output connects to `Get recent recalls`.
  - **Get recent recalls**
    - *Type & Technical Role:* `n8n-nodes-base.httpRequest` (API Request)
    - *Configuration:* Queries the French government's RappelConso API (`data.economie.gouv.fr`) using dynamic date filtering (`date_publication >= ...`) and pagination handling up to 20 requests (100 results per page).
    - *Connections:* Input from `Read the recall log`; output connects to `One item per recall`.
    - *Edge Cases:* API timeouts or downtime handled via retry configurations (`maxTries: 3`).
  - **One item per recall**
    - *Type & Technical Role:* `n8n-nodes-base.splitOut` (Data Transformation)
    - *Configuration:* Splits the API response array (`results`) into individual items.
    - *Connections:* Input from `Get recent recalls`; output connects to `Keep the recall details`.
  - **Keep the recall details**
    - *Type & Technical Role:* `n8n-nodes-base.set` (Data Transformation)
    - *Configuration:* Standardizes raw RappelConso fields into clean keys (`recall_id`, `published`, `category`, `brand`, `product`, `references`, `identifiers`, `reason`, `risks`, `consumer_actions`, etc.).
    - *Connections:* Input from `One item per recall`; output connects to `Match against your catalog`.
  - **Match against your catalog**
    - *Type & Technical Role:* `n8n-nodes-base.set` (Data Transformation)
    - *Configuration:* Compares normalized recall attributes (brand, product text, GTIN identifiers) against the aggregated watch terms.
    - *Key Expressions:* Filters matching watch configurations based on minimum length and substring inclusion rules.
    - *Connections:* Input from `Keep the recall details`; output connects to `Concerns your catalog?`.
  - **Concerns your catalog?**
    - *Type & Technical Role:* `n8n-nodes-base.filter` (Flow Control)
    - *Configuration:* Filters items to keep only those where `matched_terms.length > 0`.
    - *Connections:* Input from `Match against your catalog`; output connects to `Not alerted yet?`.
  - **Not alerted yet?**
    - *Type & Technical Role:* `n8n-nodes-base.filter` (Flow Control)
    - *Configuration:* Ensures scheduled runs skip recalls that already exist in the Google Sheets recall log (bypassed during on-demand runs).
    - *Key Expressions:* `={{ $('Set your options').first().json.isOnDemand || !$('Read the recall log').all().some(r => r.json['Recall ID'] === $json.recall_id) }}`
    - *Connections:* Input from `Concerns your catalog?`; output connects to `Collect matching recalls`.
  - **Collect matching recalls**
    - *Type & Technical Role:* `n8n-nodes-base.aggregate` (Data Transformation)
    - *Configuration:* Aggregates filtered matching recalls into a single array (`recalls`).
    - *Connections:* Input from `Not alerted yet?`; output connects to `Anything to report?`.
  - **Anything to report?**
    - *Type & Technical Role:* `n8n-nodes-base.if` (Condition Router)
    - *Configuration:* Evaluates whether any qualifying recalls were found (`recalls.filter(r => r.recall_id).length > 0`).
    - *Connections:* True branch goes to `One item per matching recall`; False branch goes to `On-demand request?`.

---

#### Block 1.4: Severity Assessment & AI Processing
- **Overview:** Evaluates recall severity using deterministic rule-based keyword matching and queries Google Gemini with a structured output parser to generate contextual business impact assessments, action lists, and consumer notices.
- **Nodes Involved:**
  - `One item per matching recall`
  - `Rule-based severity`
  - `Assess the recall with Gemini`
  - `Gemini chat model`
  - `Fixed answer format`
  - `Final recall record`

- **Node Details:**
  - **One item per matching recall**
    - *Type & Technical Role:* `n8n-nodes-base.splitOut` (Data Transformation)
    - *Configuration:* Splits the aggregated recalls array back into individual items for batch processing.
    - *Connections:* Input from `Anything to report?` (true); output connects to `Rule-based severity`.
  - **Rule-based severity**
    - *Type & Technical Role:* `n8n-nodes-base.set` (Data Transformation)
    - *Configuration:* Assigns a baseline severity (`urgent`, `high`, or `medium`) by scanning risk and reason text for predefined dangerous keywords (e.g., *listeria*, *salmonella*, *electrocuting*).
    - *Connections:* Input from `One item per matching recall`; output connects to `Assess the recall with Gemini`.
  - **Assess the recall with Gemini**
    - *Type & Technical Role:* `@n8n/n8n-nodes-langchain.chainLlm` (Advanced AI / LangChain Chain)
    - *Configuration:* Prompts the LLM using contextual business details and recall JSON data, restricted to the user's selected report language. Configured with batching (`batchSize: 2`) and error fallback (`continueRegularOutput`).
    - *Connections:* Connected to `Gemini chat model` (AI language model), `Fixed answer format` (Output Parser), and `Rule-based severity` (Input). Output connects to `Final recall record`.
  - **Gemini chat model**
    - *Type & Technical Role:* `@n8n/n8n-nodes-langchain.lmChatGoogleGemini` (AI Model Provider)
    - *Configuration:* Uses model `models/gemini-flash-lite-latest` with a low temperature (`0.2`) for factual consistency.
    - *Connections:* Connects to `Assess the recall with Gemini`.
  - **Fixed answer format**
    - *Type & Technical Role:* `@n8n/n8n-nodes-langchain.outputParserStructured` (AI Output Parser)
    - *Configuration:* Enforces a strict JSON schema requiring `severity`, `why_it_matters`, `actions` (array), and `customer_notice`.
    - *Connections:* Connects to `Assess the recall with Gemini`.
  - **Final recall record**
    - *Type & Technical Role:* `n8n-nodes-base.set` (Data Transformation)
    - *Configuration:* Consolidates rule-based ratings and AI evaluations, resolving the highest severity level and compiling final text payloads.
    - *Connections:* Input from `Assess the recall with Gemini`; outputs connect to `Route by severity`, `Scheduled run?`, and `Collect the assessed recalls`.

---

#### Block 1.5: Output, Logging & Error Handling
- **Overview:** Routes urgent items for immediate email dispatch, records scheduled recalls to Google Sheets, compiles run summaries into formatted HTML emails, and handles workflow execution failures.
- **Nodes Involved:**
  - `Route by severity`
  - `Email the urgent alert`
  - `No immediate alert`
  - `Scheduled run?`
  - `Keep log columns`
  - `Save to the recall log`
  - `On-demand: not logged`
  - `Collect the assessed recalls`
  - `Build the summary`
  - `Email the summary`
  - `On-demand request?`
  - `Reply: no recall found`
  - `Nothing new today`
  - `When the workflow fails`
  - `Error alert options`
  - `Email the error`

- **Node Details:**
  - **Route by severity**
    - *Type & Technical Role:* `n8n-nodes-base.switch` (Flow Control)
    - *Configuration:* Routes items where severity equals `urgent` to immediate notification channels.
    - *Connections:* Input from `Final recall record`; "Urgent" branch connects to `Email the urgent alert`; Fallback connects to `No immediate alert`.
  - **Email the urgent alert**
    - *Type & Technical Role:* `n8n-nodes-base.gmail` (Integration)
    - *Configuration:* Sends an immediate, high-priority HTML notification email via Gmail for urgent recalls.
    - *Connections:* Input from `Route by severity` (Urgent).
  - **No immediate alert**
    - *Type & Technical Role:* `n8n-nodes-base.noOp` (Flow Control)
    - *Configuration:* Pass-through node for non-urgent recalls.
    - *Connections:* Input from `Route by severity` (Fallback).
  - **Scheduled run?**
    - *Type & Technical Role:* `n8n-nodes-base.if` (Condition Router)
    - *Configuration:* Verifies if the current run is automated (scheduled) rather than on-demand.
    - *Key Expressions:* `={{ !$('Set your options').first().json.isOnDemand }}`
    - *Connections:* True branch goes to `Keep log columns`; False branch goes to `On-demand: not logged`.
  - **Keep log columns**
    - *Type & Technical Role:* `n8n-nodes-base.set` (Data Transformation)
    - *Configuration:* Maps recall object properties to Google Sheets column headings (`Recall ID`, `Published`, `Severity`, `Brand`, `Product`, `Matches`, `Reason`, `Actions`, `Recall page`, `Logged at`).
    - *Connections:* Input from `Scheduled run?` (true); output connects to `Save to the recall log`.
  - **Save to the recall log**
    - *Type & Technical Role:* `n8n-nodes-base.googleSheets` (Integration)
    - *Configuration:* Appends rows to the "Recall log" spreadsheet tab using automatic mapping.
    - *Connections:* Input from `Keep log columns`.
  - **On-demand: not logged**
    - *Type & Technical Role:* `n8n-nodes-base.noOp` (Flow Control)
    - *Configuration:* Pass-through node preventing sheet logging for manual form runs.
    - *Connections:* Input from `Scheduled run?` (false).
  - **Collect the assessed recalls**
    - *Type & Technical Role:* `n8n-nodes-base.aggregate` (Data Transformation)
    - *Configuration:* Aggregates all assessed individual recall records into a unified array (`recalls`).
    - *Connections:* Input from `Final recall record`; output connects to `Build the summary`.
  - **Build the summary**
    - *Type & Technical Role:* `n8n-nodes-base.set` (Data Transformation)
    - *Configuration:* Generates an HTML summary table listing all matched recalls and counts urgent occurrences.
    - *Connections:* Input from `Collect the assessed recalls`; output connects to `Email the summary`.
  - **Email the summary**
    - *Type & Technical Role:* `n8n-nodes-base.gmail` (Integration)
    - *Configuration:* Sends the aggregated HTML run report via Gmail to the report recipient.
    - *Connections:* Input from `Build the summary`.
  - **On-demand request?**
    - *Type & Technical Role:* `n8n-nodes-base.if` (Condition Router)
    - *Configuration:* Checks if zero matches occurred during an on-demand form submission.
    - *Key Expressions:* `={{ $('Set your options').first().json.isOnDemand }}`
    - *Connections:* Input from `Anything to report?` (false); True branch goes to `Reply: no recall found`; False branch goes to `Nothing new today`.
  - **Reply: no recall found**
    - *Type & Technical Role:* `n8n-nodes-base.gmail` (Integration)
    - *Configuration:* Sends a notification email stating no matching recalls were found during the on-demand check.
    - *Connections:* Input from `On-demand request?` (true).
  - **Nothing new today**
    - *Type & Technical Role:* `n8n-nodes-base.noOp` (Flow Control)
    - *Configuration:* Pass-through node for scheduled runs with zero matching recalls.
    - *Connections:* Input from `On-demand request?` (false).
  - **When the workflow fails**
    - *Type & Technical Role:* `n8n-nodes-base.errorTrigger` (Trigger)
    - *Configuration:* Captures unhandled workflow execution errors globally.
    - *Connections:* Output connects to `Error alert options`.
  - **Error alert options**
    - *Type & Technical Role:* `n8n-nodes-base.set` (Data Transformation)
    - *Configuration:* Extracts error details, failed node names, and execution URLs into email parameters.
    - *Connections:* Input from `When the workflow fails`; output connects to `Email the error`.
  - **Email the error**
    - *Type & Technical Role:* `n8n-nodes-base.gmail` (Integration)
    - *Configuration:* Sends an error notification email to the configured administrator address.
    - *Connections:* Input from `Error alert options`.

---

### 3. Summary Table

| Node Name | Node Type | Functional Role | Input Node(s) | Output Node(s) | Sticky Note |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Overview | n8n-nodes-base.stickyNote | Workflow documentation & setup guide | — | — | ## Product recall monitor for your catalog (France)... |
| Section terms | n8n-nodes-base.stickyNote | Visual block grouping | — | — | ### 1. What to watch... |
| Section recalls | n8n-nodes-base.stickyNote | Visual block grouping | — | — | ### 2. Recent official recalls... |
| Section assess | n8n-nodes-base.stickyNote | Visual block grouping | — | — | ### 3. Severity and AI advice... |
| Section output | n8n-nodes-base.stickyNote | Visual block grouping | — | — | ### 4. Alerts, log and summary... |
| Section errors | n8n-nodes-base.stickyNote | Visual block grouping | — | — | ### Error alerts... |
| Every morning at 7 | n8n-nodes-base.scheduleTrigger | Daily execution trigger | — | Set your options | |
| On-demand check form | n8n-nodes-base.formTrigger | Form submission trigger | — | Set your options | |
| Set your options | n8n-nodes-base.set | Sets global configuration variables | Every morning at 7, On-demand check form | Email set? | |
| Email set? | n8n-nodes-base.if | Validates presence of report email | Set your options | Form request?, Stop: email missing | |
| Stop: email missing | n8n-nodes-base.stopAndError | Halts workflow if email is missing | Email set? | — | |
| Form request? | n8n-nodes-base.if | Routes between form and schedule flows | Email set? | Split the form terms, Read your catalog | |
| Read your catalog | n8n-nodes-base.googleSheets | Reads product catalog from Google Sheets | Form request? | Prepare watch terms | |
| Split the form terms | n8n-nodes-base.set | Splits form string into term array | Form request? | One item per form term | |
| One item per form term | n8n-nodes-base.splitOut | Iterates over form term array | Split the form terms | Prepare watch terms | |
| Prepare watch terms | n8n-nodes-base.set | Normalizes watch brands/keywords/GTINs | Read your catalog, One item per form term | Combine watch terms | |
| Combine watch terms | n8n-nodes-base.aggregate | Combines watch terms into single array | Prepare watch terms | Read the recall log | |
| Read the recall log | n8n-nodes-base.googleSheets | Reads historical recall log from Google Sheets | Combine watch terms | Get recent recalls | |
| Get recent recalls | n8n-nodes-base.httpRequest | Fetches recall records from RappelConso API | Read the recall log | One item per recall | |
| One item per recall | n8n-nodes-base.splitOut | Iterates over API recall results | Get recent recalls | Keep the recall details | |
| Keep the recall details | n8n-nodes-base.set | Standardizes recall properties | One item per recall | Match against your catalog | |
| Match against your catalog | n8n-nodes-base.set | Compares recalls against watch terms | Keep the recall details | Concerns your catalog? | |
| Concerns your catalog? | n8n-nodes-base.filter | Filters matches found in catalog | Match against your catalog | Not alerted yet? | |
| Not alerted yet? | n8n-nodes-base.filter | Filters out previously logged recalls | Concerns your catalog? | Collect matching recalls | |
| Collect matching recalls | n8n-nodes-base.aggregate | Aggregates matching recalls into array | Not alerted yet? | Anything to report? | |
| Anything to report? | n8n-nodes-base.if | Checks if any matching recalls exist | Collect matching recalls | One item per matching recall, On-demand request? | |
| On-demand request? | n8n-nodes-base.if | Checks if run was on-demand | Anything to report? | Reply: no recall found, Nothing new today | |
| Reply: no recall found | n8n-nodes-base.gmail | Emails user when no recalls found | On-demand request? | — | |
| Nothing new today | n8n-nodes-base.noOp | Pass-through for empty scheduled runs | On-demand request? | — | |
| One item per matching recall | n8n-nodes-base.splitOut | Iterates over matching recalls array | Anything to report? | Rule-based severity | |
| Rule-based severity | n8n-nodes-base.set | Assigns initial rule-based severity | One item per matching recall | Assess the recall with Gemini | |
| Assess the recall with Gemini | @n8n/n8n-nodes-langchain.chainLlm | Evaluates recall via Gemini AI | Rule-based severity, Gemini chat model, Fixed answer format | Final recall record | |
| Gemini chat model | @n8n/n8n-nodes-langchain.lmChatGoogleGemini | Provides Gemini LLM engine | — | Assess the recall with Gemini | |
| Fixed answer format | @n8n/n8n-nodes-langchain.outputParserStructured | Enforces structured JSON output schema | — | Assess the recall with Gemini | |
| Final recall record | n8n-nodes-base.set | Consolidates AI assessment and rule severity | Assess the recall with Gemini | Route by severity, Scheduled run?, Collect the assessed recalls | |
| Route by severity | n8n-nodes-base.switch | Routes urgent recalls for immediate alert | Final recall record | Email the urgent alert, No immediate alert | |
| Email the urgent alert | n8n-nodes-base.gmail | Sends immediate alert for urgent recalls | Route by severity | — | |
| No immediate alert | n8n-nodes-base.noOp | Pass-through for non-urgent recalls | Route by severity | — | |
| Scheduled run? | n8n-nodes-base.if | Checks if run is scheduled (non-form) | Final recall record | Keep log columns, On-demand: not logged | |
| Keep log columns | n8n-nodes-base.set | Formats data for Google Sheets logging | Scheduled run? | Save to the recall log | |
| Save to the recall log | n8n-nodes-base.googleSheets | Appends processed recalls to spreadsheet log | Keep log columns | — | |
| On-demand: not logged | n8n-nodes-base.noOp | Pass-through for on-demand runs | Scheduled run? | — | |
| Collect the assessed recalls | n8n-nodes-base.aggregate | Aggregates all assessed recalls into array | Final recall record | Build the summary | |
| Build the summary | n8n-nodes-base.set | Builds HTML summary table and counts | Collect the assessed recalls | Email the summary | |
| Email the summary | n8n-nodes-base.gmail | Sends run summary report via Gmail | Build the summary | — | |
| When the workflow fails | n8n-nodes-base.errorTrigger | Triggers on workflow execution error | — | Error alert options | |
| Error alert options | n8n-nodes-base.set | Formats error details for notification | When the workflow fails | Email the error | |
| Email the error | n8n-nodes-base.gmail | Emails workflow failure alert | Error alert options | — | |

---

### 4. Reproducing the Workflow from Scratch

1. **Create Google Sheets Document:** Set up a spreadsheet with two tabs:
   - Tab 1 named `Catalog` with columns: `Brand`, `Product keyword`, `GTIN`.
   - Tab 2 named `Recall log` with columns: `Recall ID`, `Published`, `Severity`, `Brand`, `Product`, `Matches`, `Reason`, `Actions`, `Recall page`, `Logged at`.
2. **Set up Triggers & Entry Points:**
   - Create a `Schedule Trigger` node (`Every morning at 7`) set to run daily at 7:00 AM.
   - Create a `Form Trigger` node (`On-demand check form`) with text, email, number, and dropdown fields.
3. **Configure Options & Validation:**
   - Add a `Set` node (`Set your options`) to define parameters: `isOnDemand`, `formTerms`, `reportEmail`, `urgentEmail`, `reportLanguage`, `daysBack`, `categories`, `businessDescription`, `urgentRiskWords`, and `minBrandLength`.
   - Add an `If` node (`Email set?`) checking if `reportEmail` contains an `@` sign. Connect the false output to a `Stop and Error` node (`Stop: email missing`).
   - Add an `If` node (`Form request?`) checking `isOnDemand`.
4. **Build Catalog & Term Processing:**
   - Connect the schedule branch to a `Google Sheets` node (`Read your catalog`) pointing to the `Catalog` tab.
   - Connect the form branch to a `Set` node (`Split the form terms`) using `.split(/[,;\n]/)`, followed by a `Split Out` node (`One item per form term`).
   - Merge both branches into a `Set` node (`Prepare watch terms`) to normalize strings, then aggregate them into an array using an `Aggregate` node (`Combine watch terms`).
5. **Connect Recall Ingestion:**
   - Add a `Google Sheets` node (`Read the recall log`) reading the `Recall log` tab (enable `Continue On Fail`).
   - Add an `HTTP Request` node (`Get recent recalls`) pointing to `https://data.economie.gouv.fr/api/explore/v2.1/catalog/datasets/rappelconso-v2-gtin-espaces/records` with pagination configured up to 20 requests using `offset`.
   - Add a `Split Out` node (`One item per recall`), a `Set` node (`Keep the recall details`), a `Set` node (`Match against your catalog`), and two `Filter` nodes (`Concerns your catalog?` and `Not alerted yet?`).
   - Aggregate matching items using an `Aggregate` node (`Collect matching recalls`), followed by an `If` node (`Anything to report?`).
6. **Configure AI Assessment Chain:**
   - Split matching items using a `Split Out` node (`One item per matching recall`).
   - Add a `Set` node (`Rule-based severity`) to evaluate risk keywords.
   - Attach an `Advanced AI` / `Basic LLM Chain` node (`Assess the recall with Gemini`). Connect a Google Gemini Chat Model node (`Gemini chat model`) and a Structured Output Parser node (`Fixed answer format`) specifying JSON schema properties (`severity`, `why_it_matters`, `actions`, `customer_notice`).
   - Add a `Set` node (`Final recall record`) to consolidate severity outcomes.
7. **Configure Output, Logging & Summaries:**
   - Add a `Switch` node (`Route by severity`) routing `urgent` severity items to a `Gmail` node (`Email the urgent alert`).
   - Add an `If` node (`Scheduled run?`) checking `!isOnDemand`. Route true cases through a `Set` node (`Keep log columns`) to a `Google Sheets` node (`Save to the recall log`) appending to the `Recall log` tab.
   - Aggregate all assessed items using an `Aggregate` node (`Collect the assessed recalls`), format an HTML table in a `Set` node (`Build the summary`), and send it via a `Gmail` node (`Email the summary`).
   - Configure the on-demand empty check using an `If` node (`On-demand request?`) and a `Gmail` node (`Reply: no recall found`).
8. **Configure Error Handling:**
   - Create an `Error Trigger` node (`When the workflow fails`), attach a `Set` node (`Error alert options`), and send notifications via a `Gmail` node (`Email the error`). Set this workflow as its own Error Workflow in workflow settings.
9. **Credentials Setup:** Configure valid OAuth2 credentials for Google Sheets and Gmail, and provide a Google Gemini API key.

---

### 5. General Notes & Resources

| Note Content | Context or Link |
| :--- | :--- |
| Official French Product Recalls Open Data API | [RappelConso API Documentation](https://data.economie.gouv.fr/explore/dataset/rappelconso-v2-gtin-espaces/information/) |
| Google AI Studio API Key Generation | [Google AI Studio](https://aistudio.google.com/) |
| Legal Disclaimer | AI-generated notices and action recommendations must be reviewed manually before distribution to customers and do not constitute formal legal advice. |