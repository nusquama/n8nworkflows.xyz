Match Japanese bank transfers to invoices with Gemini, Google Sheets and Slack

https://n8nworkflows.xyz/workflows/match-japanese-bank-transfers-to-invoices-with-gemini--google-sheets-and-slack-23652


# Match Japanese bank transfers to invoices with Gemini, Google Sheets and Slack

### 1. Workflow Overview

This workflow automates the reconciliation of Japanese bank transfer (Furikomi) CSV files against open invoices stored in Google Sheets. Japanese bank statements typically contain truncated half-width katakana, legal-entity markers, and edge cases such as fee deductions or consolidated payments for multiple invoices. The workflow addresses these complexities using a hybrid approach: deterministic matching rules handle standard scenarios, while Google Gemini processes remaining unmatched deposits. Results are then recorded in Google Sheets and summarized in Slack.

The logic is organized into the following functional blocks:
- **1.1 Input Reception & Configuration:** Receives the CSV deposit file via an n8n Form and loads global workflow configurations.
- **1.2 Parsing & Validation:** Extracts and parses CSV rows, filters out credit transactions, and validates that deposit rows exist.
- **1.3 Idempotency Check:** Reads existing deposit logs from Google Sheets to skip already processed transactions.
- **1.4 Normalization & Matching:** Normalizes kana text, strips legal entities, and applies deterministic rules (reference numbers, exact amounts, fee deductions, and invoice combinations).
- **1.5 Automated Processing & AI Routing:** Routes matched invoices to be marked as paid, while sending leftover transactions to Google Gemini for intelligent matching suggestions.
- **1.6 Logging & Reporting:** Aggregates all transaction results, appends them to the Google Sheets deposit log, and posts a reconciliation summary to Slack.

---

### 2. Block-by-Block Analysis

#### 1.1 Input Reception & Configuration
- **Overview:** Captures the bank deposit CSV upload through a web form and initializes user-defined operational parameters.
- **Nodes Involved:** `Upload bank deposit CSV`, `Set configuration`, `Extract deposit CSV rows`.
- **Node Details:**
  - **Upload bank deposit CSV**
    - Type and technical role: `n8n-nodes-base.formTrigger` (Form trigger). Exposes a web endpoint to upload `.csv` or `.txt` bank statements.
    - Configuration choices: Configured to accept a single file (`Bank deposit CSV`) and an optional uploader name.
    - Key expressions/variables: Uses form submission payload.
    - Connections: Output connects to `Set configuration`.
    - Edge cases/Failure types: File format mismatch or missing upload will halt execution.
  - **Set configuration**
    - Type and technical role: `n8n-nodes-base.set` (Set node). Establishes environment variables, sheet URLs, thresholds, and operational limits.
    - Configuration choices: Defines `invoicesSheetUrl`, `depositLogSheetUrl`, `slackChannelId`, `csvEncoding` (`shift_jis`), `maxTransferFeeYen` (`880`), `maxInvoicesPerDeposit` (`4`), `minAiConfidence` (`0.75`), `openStatuses` (`open,unpaid`), and `outputLanguage` (`English`).
    - Key expressions/variables: Stores string and numeric constants.
    - Connections: Input from `Upload bank deposit CSV`; output to `Extract deposit CSV rows`.
    - Edge cases/Failure types: Invalid Google Sheet URLs or malformed configuration parameters will cause downstream API failures.
  - **Extract deposit CSV rows**
    - Type and technical role: `n8n-nodes-base.extractFromFile` (Extract from File node). Parses binary CSV data into structured items.
    - Configuration choices: Operates on CSV format using the binary property dynamically resolved from the upload, with encoding pulled from `Set configuration`.
    - Key expressions/variables: `={{ $('Set configuration').first().json.csvEncoding }}`
    - Connections: Input from `Set configuration`; output to `Parse deposit rows`.
    - Edge cases/Failure types: Incorrect file encoding (e.g., UTF-8 vs Shift_JIS) results in garbled text and parsing errors.

---

#### 1.2 Parsing & Validation
- **Overview:** Iterates through raw CSV lines, cleans headers using Japanese alias matching, filters for credit deposits, and ensures valid data exists before proceeding.
- **Nodes Involved:** `Parse deposit rows`, `Has deposit rows?`, `Stop: no deposit rows`.
- **Node Details:**
  - **Parse deposit rows**
    - Type and technical role: `n8n-nodes-base.code` (Code node). Executes custom JavaScript to locate header indices, normalize full-width/half-width characters, and extract date, amount, and payer fields.
    - Configuration choices: JavaScript data transformation logic.
    - Key expressions/variables: Validates bank header aliases (`date`, `amount`, `payer`).
    - Connections: Input from `Extract deposit CSV rows`; output to `Has deposit rows?`.
    - Edge cases/Failure types: Unrecognized CSV headers throw a runtime error prompting encoding verification or header alias updates.
  - **Has deposit rows?**
    - Type and technical role: `n8n-nodes-base.if` (If node). Checks whether valid deposit rows were extracted.
    - Configuration choices: Evaluates boolean property `hasRows`.
    - Key expressions/variables: `={{ $json.hasRows }}`
    - Connections: Input from `Parse deposit rows`; true output to `Read deposit log`, false output to `Stop: no deposit rows`.
  - **Stop: no deposit rows**
    - Type and technical role: `n8n-nodes-base.stopAndError` (Stop and Error node). Terminates execution when no credit entries are found.
    - Configuration choices: Custom error message configuration.
    - Connections: Input from `Has deposit rows?` (false branch).

---

#### 1.3 Idempotency Check
- **Overview:** Queries the deposit log sheet to check for previously processed transactions, ensuring duplicate processing is avoided during re-uploads.
- **Nodes Involved:** `Read deposit log`, `Drop already processed deposits`, `Any new deposits?`, `Notify nothing new`.
- **Node Details:**
  - **Read deposit log**
    - Type and technical role: `n8n-nodes-base.googleSheets` (Google Sheets node). Retrieves existing rows from the deposit tracking sheet.
    - Configuration choices: Read operation using URL configuration mode.
    - Connections: Input from `Has deposit rows?` (true branch); output to `Drop already processed deposits`.
  - **Drop already processed deposits**
    - Type and technical role: `n8n-nodes-base.code` (Code node). Filters out incoming deposits whose `depositId` already exists in the retrieved log.
    - Configuration choices: JavaScript filtering logic.
    - Connections: Input from `Read deposit log`; output to `Any new deposits?`.
  - **Any new deposits?**
    - Type and technical role: `n8n-nodes-base.if` (If node). Determines if there are fresh transactions to process.
    - Configuration choices: Evaluates boolean property `hasNew`.
    - Key expressions/variables: `={{ $json.hasNew }}`
    - Connections: Input from `Drop already processed deposits`; true branch to `Read open invoices`, false branch to `Notify nothing new`.
  - **Notify nothing new**
    - Type and technical role: `n8n-nodes-base.slack` (Slack node). Sends an informational notification to Slack when no new deposits are detected.
    - Configuration choices: Channel notification with skipped deposit count.
    - Key expressions/variables: `={{ $('Set configuration').first().json.slackChannelId }}`
    - Connections: Input from `Any new deposits?` (false branch).

---

#### 1.4 Normalization & Matching
- **Overview:** Normalizes Zengin-style kana names, strips legal entity markers, loads open invoices, and applies deterministic rules to reconcile deposits.
- **Nodes Involved:** `Read open invoices`, `Normalize kana payer names`, `Match deposits to invoices`, `Route by match result`.
- **Node Details:**
  - **Read open invoices**
    - Type and technical role: `n8n-nodes-base.googleSheets` (Google Sheets node). Fetches all rows from the Invoices sheet.
    - Configuration choices: Read operation using URL configuration mode.
    - Connections: Input from `Any new deposits?` (true branch); output to `Normalize kana payer names`.
  - **Normalize kana payer names**
    - Type and technical role: `n8n-nodes-base.code` (Code node). Converts half-width katakana to full-width, removes legal entity designations, and constructs comparison keys.
    - Configuration choices: Custom string manipulation functions.
    - Connections: Input from `Read open invoices`; output to `Match deposits to invoices`.
  - **Match deposits to invoices**
    - Type and technical role: `n8n-nodes-base.code` (Code node). Executes deterministic matching algorithms (reference numbers, exact amounts, fee-deducted amounts, and multi-invoice combinations).
    - Configuration choices: Custom combinatorial matching logic.
    - Connections: Input from `Normalize kana payer names`; output to `Route by match result`.
  - **Route by match result**
    - Type and technical role: `n8n-nodes-base.switch` (Switch node). Directs transactions based on their reconciliation outcome (`matched`, `ai`, or `unmatched`).
    - Configuration choices: Three-way rule routing on `{{ $json.route }}`.
    - Connections: Input from `Match deposits to invoices`; outputs route to `Split matched invoices` (matched), `Suggest invoices with Gemini` (ai), and `Combine all results` (unmatched).

---

#### 1.5 Automated Processing & AI Routing
- **Overview:** Updates successfully matched invoices in Google Sheets as paid and sends ambiguous transactions to Google Gemini for intelligent suggestions.
- **Nodes Involved:** `Split matched invoices`, `Mark invoices as paid`, `Alert sheet update failure`, `Suggest invoices with Gemini`, `Gemini 2.5 Flash`, `Parse suggestion JSON`, `Apply confidence threshold`, `Flag deposits after Gemini error`.
- **Node Details:**
  - **Split matched invoices**
    - Type and technical role: `n8n-nodes-base.splitOut` (Split Out node). Expands multi-invoice match arrays into individual items.
    - Configuration choices: Splits on field `matchedInvoices`.
    - Connections: Input from `Route by match result` (matched branch); output to `Mark invoices as paid`.
  - **Mark invoices as paid**
    - Type and technical role: `n8n-nodes-base.googleSheets` (Google Sheets node). Updates invoice rows in Google Sheets with payment details.
    - Configuration choices: Update operation matching on `invoice_id`. Sets status to `paid`, records `paid_date`, `deposit_id`, `fee_yen`, and `match_method`. Error output configured to continue on error.
    - Key expressions/variables: `={{ $json.invoiceId }}`, `={{ $json.valueDate }}`, `={{ $json.depositId }}`, `={{ $json.allocatedFeeYen }}`, `={{ $json.method }}`
    - Connections: Input from `Split matched invoices`; primary output empty, error output to `Alert sheet update failure`.
  - **Alert sheet update failure**
    - Type and technical role: `n8n-nodes-base.slack` (Slack node). Posts a warning message to Slack if updating a sheet row fails.
    - Configuration choices: Channel notification with error details.
    - Connections: Input from `Mark invoices as paid` (error branch).
  - **Suggest invoices with Gemini**
    - Type and technical role: `@n8n/n8n-nodes-langchain.chainLlm` (Advanced AI / Basic LLM Chain node). Prompts Gemini to analyze leftovers and suggest matching invoice IDs.
    - Configuration choices: Uses structured prompt engineering and output parsing. Error output configured to continue on error.
    - Connections: Input from `Route by match result` (ai branch); model input from `Gemini 2.5 Flash`; output parser from `Parse suggestion JSON`; main output to `Apply confidence threshold`; error output to `Flag deposits after Gemini error`.
  - **Gemini 2.5 Flash**
    - Type and technical role: `@n8n/n8n-nodes-langchain.lmChatGoogleGemini` (Google Gemini Chat Model node). Provides the underlying language model (`models/gemini-2.5-flash`) with zero temperature.
    - Connections: Connected to `Suggest invoices with Gemini`.
  - **Parse suggestion JSON**
    - Type and technical role: `@n8n/n8n-nodes-langchain.outputParserStructured` (Structured Output Parser node). Enforces a strict JSON schema for Gemini's response containing `invoiceIds`, `confidence`, `payerRelation`, and `reason`.
    - Connections: Connected to `Suggest invoices with Gemini`.
  - **Apply confidence threshold**
    - Type and technical role: `n8n-nodes-base.code` (Code node). Filters AI suggestions against the configured minimum confidence threshold.
    - Connections: Input from `Suggest invoices with Gemini`; output to `Combine all results`.
  - **Flag deposits after Gemini error**
    - Type and technical role: `n8n-nodes-base.code` (Code node). Catches AI execution errors and formats them as unmatched deposits.
    - Connections: Input from `Suggest invoices with Gemini` (error branch); output to `Combine all results`.

---

#### 1.6 Logging & Reporting
- **Overview:** Consolidates all processing results, appends them to the deposit log sheet, builds a summary message, and posts it to Slack.
- **Nodes Involved:** `Combine all results`, `Shape deposit log rows`, `Append to deposit log`, `Build Slack summary`, `Post reconciliation summary`.
- **Node Details:**
  - **Combine all results**
    - Type and technical role: `n8n-nodes-base.merge` (Merge node). Combines data streams from matched, AI-suggested, and unmatched pathways.
    - Configuration choices: Four-input merge configuration.
    - Connections: Inputs from `Route by match result`, `Apply confidence threshold`, and `Flag deposits after Gemini error`; output to `Shape deposit log rows`.
  - **Shape deposit log rows**
    - Type and technical role: `n8n-nodes-base.code` (Code node). Formats deposit results into the exact schema required for the Deposit log sheet.
    - Connections: Input from `Combine all results`; output to `Append to deposit log`.
  - **Append to deposit log**
    - Type and technical role: `n8n-nodes-base.googleSheets` (Google Sheets node). Appends finalized deposit log rows to Google Sheets.
    - Configuration choices: Append operation using automatic input data mapping.
    - Connections: Input from `Shape deposit log rows`; output to `Build Slack summary`.
  - **Build Slack summary**
    - Type and technical role: `n8n-nodes-base.code` (Code node). Generates a formatted text summary compiling auto-matches, AI suggestions, and unmatched items.
    - Connections: Input from `Append to deposit log`; output to `Post reconciliation summary`.
  - **Post reconciliation summary**
    - Type and technical role: `n8n-nodes-base.slack` (Slack node). Posts the final reconciliation report to the designated Slack channel.
    - Configuration choices: Channel message delivery.
    - Connections: Input from `Build Slack summary`.

---

### 3. Summary Table

| Node Name | Node Type | Functional Role | Input Node(s) | Output Node(s) | Sticky Note |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Overview | n8n-nodes-base.stickyNote | Workflow documentation and setup instructions | None | None | ## Match Japanese bank transfers to open invoices with Gemini, Google Sheets and Slack... |
| Step 1 note | n8n-nodes-base.stickyNote | Explains form upload and configuration | None | None | ## 1. Collect the upload... |
| Step 2 note | n8n-nodes-base.stickyNote | Explains CSV parsing and credit validation | None | None | ## 2. Parse and validate... |
| Step 3 note | n8n-nodes-base.stickyNote | Explains idempotency and skipping processed deposits | None | None | ## 3. Skip processed deposits... |
| Step 4 note | n8n-nodes-base.stickyNote | Explains kana normalization and matching rules | None | None | ## 4. Normalize kana and match... |
| Step 5 note | n8n-nodes-base.stickyNote | Explains updating matched invoices as paid | None | None | ## 5. Mark matched invoices paid... |
| Step 6 note | n8n-nodes-base.stickyNote | Explains Gemini AI fallback for unmatched items | None | None | ## 6. Gemini suggestions for leftovers... |
| Step 7 note | n8n-nodes-base.stickyNote | Explains logging and Slack reporting | None | None | ## 7. Log and report... |
| Upload bank deposit CSV | n8n-nodes-base.formTrigger | Captures CSV file upload via web form | None | Set configuration | ## 1. Collect the upload... |
| Set configuration | n8n-nodes-base.set | Defines global configuration variables | Upload bank deposit CSV | Extract deposit CSV rows | ## 1. Collect the upload... |
| Extract deposit CSV rows | n8n-nodes-base.extractFromFile | Parses binary CSV data into items | Set configuration | Parse deposit rows | ## 1. Collect the upload... |
| Parse deposit rows | n8n-nodes-base.code | Normalizes headers, filters credit rows | Extract deposit CSV rows | Has deposit rows? | ## 2. Parse and validate... |
| Has deposit rows? | n8n-nodes-base.if | Validates presence of deposit rows | Parse deposit rows | Read deposit log, Stop: no deposit rows | ## 2. Parse and validate... |
| Stop: no deposit rows | n8n-nodes-base.stopAndError | Terminates workflow if no rows found | Has deposit rows? | None | ## 2. Parse and validate... |
| Read deposit log | n8n-nodes-base.googleSheets | Retrieves existing deposit logs | Has deposit rows? | Drop already processed deposits | ## 3. Skip processed deposits... |
| Drop already processed deposits | n8n-nodes-base.code | Removes already logged deposits | Read deposit log | Any new deposits? | ## 3. Skip processed deposits... |
| Any new deposits? | n8n-nodes-base.if | Checks if new deposits exist | Drop already processed deposits | Read open invoices, Notify nothing new | ## 3. Skip processed deposits... |
| Notify nothing new | n8n-nodes-base.slack | Sends Slack notification when no new deposits | Any new deposits? | None | ## 3. Skip processed deposits... |
| Read open invoices | n8n-nodes-base.googleSheets | Fetches open invoices from sheet | Any new deposits? | Normalize kana payer names | ## 4. Normalize kana and match... |
| Normalize kana payer names | n8n-nodes-base.code | Normalizes Zengin kana and extracts keys | Read open invoices | Match deposits to invoices | ## 4. Normalize kana and match... |
| Match deposits to invoices | n8n-nodes-base.code | Runs deterministic reconciliation rules | Normalize kana payer names | Route by match result | ## 4. Normalize kana and match... |
| Route by match result | n8n-nodes-base.switch | Routes based on reconciliation outcome | Match deposits to invoices | Split matched invoices, Suggest invoices with Gemini, Combine all results | ## 4. Normalize kana and match... |
| Split matched invoices | n8n-nodes-base.splitOut | Expands multi-invoice match arrays | Route by match result | Mark invoices as paid | ## 5. Mark matched invoices paid... |
| Mark invoices as paid | n8n-nodes-base.googleSheets | Updates matched invoice status to paid | Split matched invoices | None (Error: Alert sheet update failure) | ## 5. Mark matched invoices paid... |
| Alert sheet update failure | n8n-nodes-base.slack | Alerts Slack on sheet update failure | Mark invoices as paid | None | ## 5. Mark matched invoices paid... |
| Suggest invoices with Gemini | @n8n/n8n-nodes-langchain.chainLlm | Prompts Gemini for match suggestions | Route by match result | Apply confidence threshold, Flag deposits after Gemini error | ## 6. Gemini suggestions for leftovers... |
| Gemini 2.5 Flash | @n8n/n8n-nodes-langchain.lmChatGoogleGemini | Provides Gemini model configuration | None (AI Model) | Suggest invoices with Gemini | ## 6. Gemini suggestions for leftovers... |
| Parse suggestion JSON | @n8n/n8n-nodes-langchain.outputParserStructured | Parses structured JSON output from Gemini | None (AI Parser) | Suggest invoices with Gemini | ## 6. Gemini suggestions for leftovers... |
| Apply confidence threshold | n8n-nodes-base.code | Filters AI suggestions by confidence | Suggest invoices with Gemini | Combine all results | ## 6. Gemini suggestions for leftovers... |
| Flag deposits after Gemini error | n8n-nodes-base.code | Handles Gemini errors gracefully | Suggest invoices with Gemini | Combine all results | ## 6. Gemini suggestions for leftovers... |
| Combine all results | n8n-nodes-base.merge | Combines all processed deposit streams | Route by match result, Apply confidence threshold, Flag deposits after Gemini error | Shape deposit log rows | ## 7. Log and report... |
| Shape deposit log rows | n8n-nodes-base.code | Formats rows for the deposit log sheet | Combine all results | Append to deposit log | ## 7. Log and report... |
| Append to deposit log | n8n-nodes-base.googleSheets | Appends results to deposit log sheet | Shape deposit log rows | Build Slack summary | ## 7. Log and report... |
| Build Slack summary | n8n-nodes-base.code | Compiles Slack report message | Append to deposit log | Post reconciliation summary | ## 7. Log and report... |
| Post reconciliation summary | n8n-nodes-base.slack | Posts summary to Slack channel | Build Slack summary | None | ## 7. Log and report... |

---

### 4. Reproducing the Workflow from Scratch

1. **Create Form Trigger Node:**
   - Type: `n8n-nodes-base.formTrigger`
   - Name: `Upload bank deposit CSV`
   - Configuration: Set form title to "Upload bank deposit CSV", add a file field (`Bank deposit CSV`, accepting `.csv,.txt`, required) and an optional text field (`Uploaded by`).
2. **Create Set Configuration Node:**
   - Type: `n8n-nodes-base.set`
   - Name: `Set configuration`
   - Configuration: Add string assignments for `invoicesSheetUrl`, `depositLogSheetUrl`, `slackChannelId`, `csvEncoding` (`shift_jis`), `openStatuses` (`open,unpaid`), `outputLanguage` (`English`), and numeric assignments for `maxTransferFeeYen` (`880`), `maxInvoicesPerDeposit` (`4`), `minAiConfidence` (`0.75`).
   - Connect `Upload bank deposit CSV` to `Set configuration`.
3. **Create Extract from File Node:**
   - Type: `n8n-nodes-base.extractFromFile`
   - Name: `Extract deposit CSV rows`
   - Configuration: Set operation to `CSV`, disable header row, set encoding expression `={{ $('Set configuration').first().json.csvEncoding }}`.
   - Connect `Set configuration` to `Extract deposit CSV rows`.
4. **Create Parse Deposit Rows Code Node:**
   - Type: `n8n-nodes-base.code`
   - Name: `Parse deposit rows`
   - Configuration: Insert JavaScript to normalize full-width/half-width characters, parse Japanese headers, filter credit amounts, and generate unique deposit IDs.
   - Connect `Extract deposit CSV rows` to `Parse deposit rows`.
5. **Create Validation Nodes:**
   - Create an If node named `Has deposit rows?` (`n8n-nodes-base.if`) evaluating `={{ $json.hasRows }}`. Connect `Parse deposit rows` to it.
   - Create a Stop and Error node named `Stop: no deposit rows` (`n8n-nodes-base.stopAndError`) with an appropriate error message and connect the false branch of `Has deposit rows?` to it.
6. **Create Idempotency Check Nodes:**
   - Create a Google Sheets node named `Read deposit log` (`n8n-nodes-base.googleSheets`) reading from the deposit log sheet URL using URL mode. Connect the true branch of `Has deposit rows?` to it.
   - Create a Code node named `Drop already processed deposits` (`n8n-nodes-base.code`) to filter out existing deposit IDs. Connect `Read deposit log` to it.
   - Create an If node named `Any new deposits?` (`n8n-nodes-base.if`) checking `={{ $json.hasNew }}`. Connect `Drop already processed deposits` to it.
   - Create a Slack node named `Notify nothing new` (`n8n-nodes-base.slack`) to post when no new deposits are found. Connect the false branch of `Any new deposits?` to it.
7. **Create Invoice Reading & Normalization Nodes:**
   - Create a Google Sheets node named `Read open invoices` (`n8n-nodes-base.googleSheets`) reading from the invoices sheet URL. Connect the true branch of `Any new deposits?` to it.
   - Create a Code node named `Normalize kana payer names` (`n8n-nodes-base.code`) to convert Zengin kana and strip legal entities. Connect `Read open invoices` to it.
   - Create a Code node named `Match deposits to invoices` (`n8n-nodes-base.code`) to apply reference, exact, fee-deducted, and combined matching rules. Connect `Normalize kana payer names` to it.
8. **Create Switch Routing Node:**
   - Type: `n8n-nodes-base.switch`
   - Name: `Route by match result`
   - Configuration: Set up 3 rules matching `={{ $json.route }}` against `matched`, `ai`, and `unmatched`.
   - Connect `Match deposits to invoices` to `Route by match result`.
9. **Create Matched Processing Nodes:**
   - Create a Split Out node named `Split matched invoices` (`n8n-nodes-base.splitOut`) splitting on `matchedInvoices`. Connect output 0 of `Route by match result` to it.
   - Create a Google Sheets node named `Mark invoices as paid` (`n8n-nodes-base.googleSheets`) updating sheet rows where `invoice_id` matches, setting status to `paid`, and recording metadata. Enable "Continue on Fail". Connect `Split matched invoices` to it.
   - Create a Slack node named `Alert sheet update failure` (`n8n-nodes-base.slack`) to post sheet update errors. Connect the error output of `Mark invoices as paid` to it.
10. **Create AI Processing Nodes:**
    - Create a Basic LLM Chain node named `Suggest invoices with Gemini` (`@n8n/n8n-nodes-langchain.chainLlm`) with prompt instructions and structured output parsing enabled. Enable "Continue on Fail". Connect output 1 of `Route by match result` to it.
    - Create a Google Gemini Chat Model node named `Gemini 2.5 Flash` (`@n8n/n8n-nodes-langchain.lmChatGoogleGemini`) set to model `models/gemini-2.5-flash` with temperature `0`. Connect it as the AI model for `Suggest invoices with Gemini`.
    - Create a Structured Output Parser node named `Parse suggestion JSON` (`@n8n/n8n-nodes-langchain.outputParserStructured`) defining the JSON schema (`invoiceIds`, `confidence`, `payerRelation`, `reason`). Connect it as the output parser for `Suggest invoices with Gemini`.
    - Create a Code node named `Apply confidence threshold` (`n8n-nodes-base.code`) to filter AI results against `minAiConfidence`. Connect main output of `Suggest invoices with Gemini` to it.
    - Create a Code node named `Flag deposits after Gemini error` (`n8n-nodes-base.code`) to handle AI failures gracefully. Connect error output of `Suggest invoices with Gemini` to it.
11. **Create Reporting & Logging Nodes:**
    - Create a Merge node named `Combine all results` (`n8n-nodes-base.merge`) with 4 inputs. Connect output 2 of `Route by match result`, `Apply confidence threshold`, and `Flag deposits after Gemini error` into its inputs.
    - Create a Code node named `Shape deposit log rows` (`n8n-nodes-base.code`) to format consolidated logs. Connect `Combine all results` to it.
    - Create a Google Sheets node named `Append to deposit log` (`n8n-nodes-base.googleSheets`) appending rows to the deposit log sheet using auto-mapped input data. Connect `Shape deposit log rows` to it.
    - Create a Code node named `Build Slack summary` (`n8n-nodes-base.code`) to compile the final text summary. Connect `Append to deposit log` to it.
    - Create a Slack node named `Post reconciliation summary` (`n8n-nodes-base.slack`) to post the summary to Slack. Connect `Build Slack summary` to it.
12. **Configure Credentials:**
    - Set up valid Google Sheets OAuth2 / Service Account credentials for the Google Sheets nodes.
    - Set up a Google Gemini API credential for `Gemini 2.5 Flash`.
    - Set up a Slack API / Bot credential for all Slack nodes.

---

### 5. General Notes & Resources

| Note Content | Context or Link |
| :--- | :--- |
| Japanese bank statements display payers as truncated half-width katakana with legal-entity markers, and customers often deduct transfer fees or pay multiple invoices simultaneously. | Addressed in the workflow overview and custom parsing/normalization logic. |
| Required Google Sheets tabs: **Invoices** (with columns such as `invoice_id`, `customer_name`, `payer_kana`, `amount`, `due_date`, `status`, `paid_date`, `deposit_id`, `fee_yen`, `match_method`) and **Deposit log** (with columns `deposit_id`, `value_date`, `amount`, `payer_raw`, `payer_normalized`, `result`, `method`, `invoice_ids`, `fee_yen`, `ai_confidence`, `note`, `processed_at`). | Detailed setup instructions in node configuration notes. |