Follow up on open quotes with OpenRouter, Gmail and Google Sheets

https://n8nworkflows.xyz/workflows/follow-up-on-open-quotes-with-openrouter--gmail-and-google-sheets-22775


# Follow up on open quotes with OpenRouter, Gmail and Google Sheets

### 1. Workflow Overview

This workflow automates the tracking, follow-up management, and lifecycle expiration of business quotes. Its primary purpose is to reduce manual tracking overhead by logging new quotes via an internal form, periodically evaluating open quotes against defined business rules, drafting personalized follow-up emails using AI, and notifying business owners of key events or errors.

The workflow logic is divided into two primary execution branches:
- **1.1 Quote Logging & Initial Notification:** Receives submitted quotes via an n8n form, retrieves company configurations from Google Sheets, sanitizes and appends the record as an "open" quote, and notifies the business owner via Gmail without contacting the customer directly.
- **1.2 Daily Follow-Up & Expiration Engine:** Runs daily at 09:00, evaluates existing open quotes based on elapsed time and follow-up counts, triggers AI-driven email drafting for pending follow-ups, sends customer emails, updates quote statuses, or flags expired quotes and notifies the owner.
- **1.3 Error Handling Subsystem:** Captures execution failures across database and messaging steps, logging errors to a dedicated "Errors" sheet and alerting the business owner via Gmail.

---

### 2. Block-by-Block Analysis

---

### Block 1: Quote Ingestion and Logging

#### Overview
This block captures newly generated quotes submitted by internal staff via an n8n form, reads enterprise configuration parameters from Google Sheets, normalizes the payload data, appends the entry to the main tracker sheet, and confirms the operation to the business owner via email.

#### Nodes Involved
- `Log a Sent Quote` (Form Trigger)
- `Read Settings For New Quote` (Google Sheets)
- `Clean Quote` (Set)
- `Save Quote` (Google Sheets)
- `Email Owner Quote Logged` (Gmail)

#### Node Details

##### `Log a Sent Quote`
- **Type and Technical Role:** `n8n-nodes-base.formTrigger` — Acts as the webhook-driven entry point, rendering an interactive form for staff to submit quote details.
- **Configuration Choices:** Configured to trigger on path `log-sent-quote` with custom form title and fields (`customer_name`, `email`, `service`, `quote_amount`, `summary`). Disables attribution and displays a custom submission message.
- **Key Expressions / Variables:** None (form inputs serve as output data properties).
- **Input / Output Connections:** Input: Webhook request; Output: Passes raw form data to `Read Settings For New Quote`.
- **Version-Specific Requirements:** Version 2.6.
- **Edge Cases / Potential Failure Types:** Invalid email format entered by staff; form submission timeout or network interruption.

##### `Read Settings For New Quote`
- **Type and Technical Role:** `n8n-nodes-base.googleSheets` — Retrieves global settings (business name, owner email, booking URL) from the `Settings` tab.
- **Configuration Choices:** Operation set to read rows from the document named "Quote tracker", sheet `Settings`. Configured to execute once (`executeOnce: true`).
- **Key Expressions / Variables:** None.
- **Input / Output Connections:** Input: `Log a Sent Quote`; Output: Passes settings data alongside form data to `Clean Quote`.
- **Version-Specific Requirements:** Version 4.7.
- **Edge Cases / Potential Failure Types:** Missing `Settings` sheet or empty rows causing downstream mapping failures; API authentication expiration.

##### `Clean Quote`
- **Type and Technical Role:** `n8n-nodes-base.set` — Transforms and normalizes incoming form data and configuration values into a structured schema.
- **Configuration Choices:** Assigns explicit data types and identifiers to incoming parameters.
- **Key expressions / variables used:**
  - `quote_id`: `={{ $now.toFormat("yyyyLLddHHmmss") }}`
  - `customer_name`: `={{ $("Log a Sent Quote").item.json.customer_name }}`
  - `email`: `={{ $("Log a Sent Quote").item.json.email }}`
  - `service`: `={{ $("Log a Sent Quote").item.json.service }}`
  - `quote_amount`: `={{ $("Log a Sent Quote").item.json.quote_amount }}`
  - `summary`: `={{ $("Log a Sent Quote").item.json.summary }}`
  - `status`: `open`
  - `followups`: `0` (Number)
  - `sent_at`: `={{ $now.toISO() }}`
  - `last_contact`: `={{ $now.toISO() }}`
  - `business_name`, `owner_email`, `booking_url`: Mapped from settings.
- **Input / Output Connections:** Input: `Read Settings For New Quote`; Output: `Save Quote`.
- **Version-Specific Requirements:** Version 3.4.
- **Edge Cases / Potential Failure Types:** Expression evaluation errors if upstream fields are undefined.

##### `Save Quote`
- **Type and Technical Role:** `n8n-nodes-base.googleSheets` — Appends the cleaned quote object to the `Quotes` sheet.
- **Configuration Choices:** Operation: `append`, Document: "Quote tracker", Sheet: `Quotes`. Error handling configured to route failures to error output (`onError: continueErrorOutput`).
- **Key expressions / variables used:** Dynamic column mapping referencing `$json` attributes (`quote_id`, `customer_name`, `email`, `service`, `quote_amount`, `summary`, `status`, `followups`, `sent_at`, `last_contact`).
- **Input / Output Connections:** Input: `Clean Quote`; Output (Success): `Email Owner Quote Logged`; Output (Error): `Log Error`.
- **Version-Specific Requirements:** Version 4.7.
- **Edge Cases / Potential FailureTypes:** Spreadsheet schema mismatch, quota limits, or API write timeouts.

##### `Email Owner Quote Logged`
- **Type and Technical Role:** `n8n-nodes-base.gmail` — Sends an informational notification to the business owner confirming that a quote has been logged.
- **Configuration Choices:** Email type set to text, custom sender name configuration enabled, attribution suffix disabled. Error output enabled.
- **Key expressions / variables used:**
  - Send To: `={{ $("Clean Quote").item.json.owner_email }}`
  - Subject: `=Quote logged: {{ $("Clean Quote").item.json.customer_name }}`
  - Message body containing interpolated customer, service, amount, and quote ID values.
- **Input / Output Connections:** Input: `Save Quote`; Output (Success): None (Terminal node); Output (Error): `Log Error`.
- **Version-Specific Requirements:** Version 2.2.
- **Edge Cases / Potential Failure Types:** Invalid owner email address; Gmail API rate limits or authentication revocation.

---

### Block 2: Daily Evaluation and Decision Logic

#### Overview
This block triggers daily at 09:00, ingests configuration settings and all quote records from Google Sheets, and uses a custom JavaScript code node to evaluate whether each open quote requires a follow-up action or expiration.

#### Nodes Involved
- `Daily 09:00 Follow-up Check` (Schedule Trigger)
- `Read Settings For Follow-ups` (Google Sheets)
- `Read Quotes` (Google Sheets)
- `Decide Follow-up` (Code)
- `Needs Follow-up?` (If)

#### Node Details

##### `Daily 09:00 Follow-up Check`
- **Type and Technical Role:** `n8n-nodes-base.scheduleTrigger` — Initiates execution every day at 09:00 local instance time.
- **Configuration Choices:** Interval rule configured for hour 9.
- **Key Expressions / Variables:** None.
- **Input / Output Connections:** Input: None (Trigger); Output: `Read Settings For Follow-ups`.
- **Version-Specific Requirements:** Version 1.3.
- **Edge Cases / Potential Failure Types:** Instance timezone misalignment leading to unexpected execution times.

##### `Read Settings For Follow-ups`
- **Type and Technical Role:** `n8n-nodes-base.googleSheets` — Fetches global settings from the `Settings` tab for use during daily batch processing.
- **Configuration Choices:** Read operation on document "Quote tracker", sheet `Settings`. Configured as execute-once.
- **Key Expressions / Variables:** None.
- **Input / Output Connections:** Input: `Daily 09:00 Follow-up Check`; Output: `Read Quotes`.
- **Version-Specific Requirements:** Version 4.7.
- **Edge Cases / Potential Failure Types:** Sheet read failure or missing configuration row.

##### `Read Quotes`
- **Type and Technical Role:** `n8n-nodes-base.googleSheets` — Retrieves all quote rows from the `Quotes` sheet for evaluation.
- **Configuration Choices:** Read operation on document "Quote tracker", sheet `Quotes`. Configured as execute-once.
- **Key Expressions / Variables:** None.
- **Input / Output Connections:** Input: `Read Settings For Follow-ups`; Output: `Decide Follow-up`.
- **Version-Specific Requirements:** Version 4.7.
- **Edge Cases / Potential Failure Types:** Large datasets exceeding row limits or payload size constraints.

##### `Decide Follow-up`
- **Type and Technical Role:** `n8n-nodes-base.code` — Evaluates quote statuses, dates, and follow-up counts using Luxon (`DateTime`) to determine required lifecycle actions.
- **Configuration Choices:** Executes custom JavaScript iterating over all input items. Filters out non-open or email-less rows.
- **Key expressions / variables used:**
  - Evaluates `followups` count and time differences (`sinceSent`, `sinceContact`).
  - Assigns actions:
    - `followup` if `followups <= 0` and `sinceSent >= 2` days.
    - `followup` if `followups === 1` and `sinceContact >= 3` days.
    - `expire` if `followups >= 2` and `sinceContact >= 7` days.
  - Appends business context variables (`business_name`, `owner_email`, `booking_url`, `next_followups`, `next_status`).
- **Input / Output Connections:** Input: `Read Quotes`; Output: `Needs Follow-up?`.
- **Version-Specific Requirements:** Version 2.
- **Edge Cases / Potential Failure Types:** Malformed ISO date strings causing `DateTime.fromISO` to invalidate; missing properties throwing runtime TypeError.

##### `Needs Follow-up?`
- **Type and Technical Role:** `n8n-nodes-base.if` — Routes items based on the determined action type.
- **Configuration Choices:** Condition checks if `{{ $json.action }}` equals `followup`.
- **Key Expressions / Variables:** Left value: `={{ $json.action }}`, Operator: `equals`, Right value: `followup`.
- **Input / Output Connections:** Input: `Decide Follow-up`; Output (True Branch): `Draft Follow-up`; Output (False Branch): `Email Owner Quote Expired`.
- **Version-Specific Requirements:** Version 2.2.
- **Edge Cases / Potential Failure Types:** Unhandled action strings causing unexpected routing.

---

### Block 3: AI-Driven Follow-Up Generation and Delivery

#### Overview
This block utilizes an AI LangChain agent powered by OpenRouter to draft concise, context-aware follow-up emails, validates and normalizes the generated output, dispatches the email to the customer via Gmail, and updates the quote record in Google Sheets.

#### Nodes Involved
- `Draft Follow-up` (Advanced AI Agent)
- `OpenRouter Chat Model` (LangChain Model)
- `Draft Parser` (Structured Output Parser)
- `Check Draft` (Code)
- `Send Follow-up` (Gmail)
- `Mark Follow-up Sent` (Google Sheets)

#### Node Details

##### `Draft Follow-up`
- **Type and Technical Role:** `@n8n/n8n-nodes-langchain.agent` — Coordinates the language model and output parser to generate structured email content.
- **Configuration Choices:** Uses defined prompt type, system message restricting output length and tone, and requires structured JSON output. Error output enabled.
- **Key expressions / variables used:**
  - Prompt: Dynamically injects business name, customer name, service, quoted amount, summary, follow-up count, and booking link.
- **Input / Output Connections:** Input: `Needs Follow-up?` (True); Output (Success): `Check Draft`; Output (Error): `Log Error`. Connected to `OpenRouter Chat Model` and `Draft Parser`.
- **Version-Specific Requirements:** Version 3.1.
- **Edge Cases / Potential Failure Types:** LLM API rate limits, timeouts, or failure to conform to the required JSON schema.

##### `OpenRouter Chat Model`
- **Type and Technical Role:** `@n8n/n8n-nodes-langchain.lmChatOpenRouter` — Provides the underlying LLM via OpenRouter.
- **Configuration Choices:** Temperature set to `0.4`, response format forced to `json_object`.
- **Key Expressions / Variables:** API credentials configured via n8n credentials store.
- **Input / Output Connections:** Connected as Language Model to `Draft Follow-up`.
- **Version-Specific Requirements:** Version 1.
- **Edge Cases / Potential Failure Types:** Insufficient OpenRouter credits or upstream model unavailability.

##### `Draft Parser`
- **Type and Technical Role:** `@n8n/n8n-nodes-langchain.outputParserStructured` — Enforces a strict JSON schema on the LLM output.
- **Configuration Choices:** JSON schema example defined with `subject` and `body` string properties.
- **Input / Output Connections:** Connected as Output Parser to `Draft Follow-up`.
- **Version-Specific Requirements:** Version 1.3.
- **Edge Cases / Potential Failure Types:** LLM output failing schema validation.

##### `Check Draft`
- **Type and Technical Role:** `n8n-nodes-base.code` — Validates the generated email subject and body, applying a robust fallback message if the AI-generated draft is empty, too short, or malformed.
- **Configuration Choices:** Runs once for each input item (`runOnceForEachItem: true`).
- **Key expressions / variables used:** Checks string length of `body` (< 20 characters triggers fallback). Truncates subject to 140 characters and body to 1200 characters.
- **Input / Output Connections:** Input: `Draft Follow-up`; Output: `Send Follow-up`.
- **Version-Specific Requirements:** Version 2.
- **Edge Cases / Potential Failure Types:** Missing upstream data attributes causing undefined string concatenations.

##### `Send Follow-up`
- **Type and Technical Role:** `n8n-nodes-base.gmail` — Sends the finalized follow-up email to the customer.
- **Configuration Choices:** Text email type, reply-to header set to owner email, sender name set to business name, attribution disabled. Error output enabled.
- **Key expressions / variables used:**
  - Send To: `={{ $json.email }}`
  - Subject: `={{ $json.email_subject }}`
  - Message: `={{ $json.email_body }}`
- **Input / Output Connections:** Input: `Check Draft`; Output (Success): `Mark Follow-up Sent`; Output (Error): `Log Error`.
- **Version-Specific Requirements:** Version 2.2.
- **Edge Cases / Potential Failure Types:** Invalid customer email address; Gmail API rejection.

##### `Mark Follow-up Sent`
- **Type and Technical Role:** `n8n-nodes-base.googleSheets` — Updates the quote row in Google Sheets to increment follow-up count, update last contact timestamp, and maintain status.
- **Configuration Choices:** Operation: `update`, Document: "Quote tracker", Sheet: `Quotes`, Matching Column: `quote_id`. Error output enabled.
- **Key expressions / variables used:**
  - `quote_id`: `={{ $("Check Draft").item.json.quote_id }}`
  - `followups`: `={{ $("Check Draft").item.json.next_followups }}`
  - `last_contact`: `={{ $now.toISO() }}`
  - `status`: `open`
- **Input / Output Connections:** Input: `Send Follow-up`; Output (Success): None (Terminal); Output (Error): `Log Error`.
- **Version-Specific Requirements:** Version 4.7.
- **Edge Cases / Potential Failure Types:** Row matching failure if `quote_id` is missing in sheet.

---

### Block 4: Quote Expiration and Lifecycle Management

#### Overview
This block handles quotes that have reached the maximum follow-up threshold without customer response, notifying the business owner and updating the quote status to expired.

#### Nodes Involved
- `Email Owner Quote Expired` (Gmail)
- `Mark Quote Expired` (Google Sheets)

#### Node Details

##### `Email Owner Quote Expired`
- **Type and Technical Role:** `n8n-nodes-base.gmail` — Sends a single notification to the business owner stating that a specific quote has expired after maximum follow-ups.
- **Configuration Choices:** Text email type, attribution disabled. Error output enabled.
- **Key expressions / variables used:**
  - Send To: `={{ $json.owner_email }}`
  - Subject: `=Quote expired: {{ $json.customer_name }}`
  - Message body containing customer details, service, amount, and ID.
- **Input / Output Connections:** Input: `Needs Follow-up?` (False); Output (Success): `Mark Quote Expired`; Output (Error): `Log Error`.
- **Version-Specific Requirements:** Version 2.2.
- **Edge Cases / Potential Failure Types:** Invalid owner email configuration.

##### `Mark Quote Expired`
- **Type and Technical Role:** `n8n-nodes-base.googleSheets` — Updates the target quote row status to expired in Google Sheets.
- **Configuration Choices:** Operation: `update`, Document: "Quote tracker", Sheet: `Quotes`, Matching Column: `quote_id`. Error output enabled.
- **Key expressions / variables used:**
  - `quote_id`: `={{ $("Decide Follow-up").item.json.quote_id }}`
  - `status`: `expired`
  - `last_contact`: `={{ $now.toISO() }}`
- **Input / Output Connections:** Input: `Email Owner Quote Expired`; Output (Success): None (Terminal); Output (Error): `Log Error`.
- **Version-Specific Requirements:** Version 4.7.
- **Edge Cases / Potential Failure Types:** Sheet update mismatch or API connectivity failure.

---

### Block 5: Error Handling Subsystem

#### Overview
This centralized error-handling subsystem captures failures from critical database write and email transmission nodes, logs error messages with timestamps to an "Errors" spreadsheet, and alerts the business owner.

#### Nodes Involved
- `Log Error` (Google Sheets)
- `Email Owner Error` (Gmail)

#### Node Details

##### `Log Error`
- **Type and Technical Role:** `n8n-nodes-base.googleSheets` — Appends error details to the `Errors` sheet.
- **Configuration Choices:** Operation: `append`, Document: "Quote tracker", Sheet: `Errors`.
- **Key expressions / variables used:**
  - `message`: `={{ $json.error.message }}`
  - `logged_at`: `={{ $now.toISO() }}`
- **Input / Output Connections:** Input: Error output terminals from `Save Quote`, `Email Owner Quote Logged`, `Draft Follow-up`, `Send Follow-up`, `Mark Follow-up Sent`, `Email Owner Quote Expired`, and `Mark Quote Expired`. Output: `Email Owner Error`.
- **Version-Specific Requirements:** Version 4.7.
- **Edge Cases / Potential Failure Types:** Errors sheet missing required columns.

##### `Email Owner Error`
- **Type and Technical Role:** `n8n-nodes-base.gmail` — Sends an urgent alert email to the business owner detailing the workflow failure.
- **Configuration Choices:** Text email type, attribution disabled.
- **Key expressions / variables used:**
  - Send To: Conditionally resolves owner email from either `Read Settings For Follow-ups` or `Read Settings For New Quote` depending on execution context.
  - Message: `={{ $json.error.message }}`
- **Input / Output Connections:** Input: `Log Error`; Output: None (Terminal node).
- **Version-Specific Requirements:** Version 2.2.
- **Edge Cases / Potential Failure Types:** Failure to resolve owner email if settings nodes were not successfully executed prior to the error.

---

### 3. Summary Table

| Node Name | Node Type | Functional Role | Input Node(s) | Output Node(s) | Sticky Note |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `Log a Sent Quote` | `n8n-nodes-base.formTrigger` | Ingests sent quote data via form submission | None (Trigger) | `Read Settings For New Quote` | Follow up on open quotes / 1. Log the quote |
| `Read Settings For New Quote` | `n8n-nodes-base.googleSheets` | Fetches configuration settings from Google Sheets | `Log a Sent Quote` | `Clean Quote` | 1. Log the quote |
| `Clean Quote` | `n8n-nodes-base.set` | Normalizes and structures quote data and metadata | `Read Settings For New Quote` | `Save Quote` | 1. Log the quote |
| `Save Quote` | `n8n-nodes-base.googleSheets` | Appends new quote record to Quotes sheet | `Clean Quote` | `Email Owner Quote Logged`, `Log Error` | 1. Log the quote |
| `Email Owner Quote Logged` | `n8n-nodes-base.gmail` | Emails business owner confirmation of logged quote | `Save Quote` | None, `Log Error` | 1. Log the quote |
| `Daily 09:00 Follow-up Check` | `n8n-nodes-base.scheduleTrigger` | Triggers daily follow-up check at 09:00 | None (Trigger) | `Read Settings For Follow-ups` | Follow up on open quotes / 2. Decide who is due |
| `Read Settings For Follow-ups` | `n8n-nodes-base.googleSheets` | Reads business settings for daily batch processing | `Daily 09:00 Follow-up Check` | `Read Quotes` | 2. Decide who is due |
| `Read Quotes` | `n8n-nodes-base.googleSheets` | Reads all quotes from the Quotes sheet | `Read Settings For Follow-ups` | `Decide Follow-up` | 2. Decide who is due |
| `Decide Follow-up` | `n8n-nodes-base.code` | Evaluates quote lifecycle and determines next action | `Read Quotes` | `Needs Follow-up?` | 2. Decide who is due |
| `Needs Follow-up?` | `n8n-nodes-base.if` | Routes quotes to follow-up workflow or expiration | `Decide Follow-up` | `Draft Follow-up`, `Email Owner Quote Expired` | 2. Decide who is due |
| `Draft Follow-up` | `@n8n/n8n-nodes-langchain.agent` | AI agent generates follow-up email draft | `Needs Follow-up?` | `Check Draft`, `Log Error` | 3. Draft and send |
| `OpenRouter Chat Model` | `@n8n/n8n-nodes-langchain.lmChatOpenRouter` | Provides OpenRouter LLM backend for AI agent | None (Model binding) | `Draft Follow-up` | 3. Draft and send |
| `Draft Parser` | `@n8n/n8n-nodes-langchain.outputParserStructured` | Parses and validates AI output structure | None (Parser binding) | `Draft Follow-up` | 3. Draft and send |
| `Check Draft` | `n8n-nodes-base.code` | Validates email draft and applies fallback if empty | `Draft Follow-up` | `Send Follow-up` | 3. Draft and send |
| `Send Follow-up` | `n8n-nodes-base.gmail` | Sends follow-up email to the customer | `Check Draft` | `Mark Follow-up Sent`, `Log Error` | 3. Draft and send |
| `Mark Follow-up Sent` | `n8n-nodes-base.googleSheets` | Updates quote row after successful follow-up | `Send Follow-up` | None, `Log Error` | 3. Draft and send |
| `Email Owner Quote Expired` | `n8n-nodes-base.gmail` | Notifies owner when a quote expires | `Needs Follow-up?` | `Mark Quote Expired`, `Log Error` | 4. Expire quietly |
| `Mark Quote Expired` | `n8n-nodes-base.googleSheets` | Marks quote status as expired in Google Sheets | `Email Owner Quote Expired` | None, `Log Error` | 4. Expire quietly |
| `Log Error` | `n8n-nodes-base.googleSheets` | Logs execution errors to Errors spreadsheet | Multiple error outputs | `Email Owner Error` | 5. Error handling |
| `Email Owner Error` | `n8n-nodes-base.gmail` | Sends workflow error alert to business owner | `Log Error` | None | 5. Error handling |

---

### 4. Reproducing the Workflow from Scratch

#### Step 1: Prepare Google Sheets
1. Create a Google Spreadsheet named `Quote tracker`.
2. Create three tabs with exact header row names:
   - **Quotes:** `quote_id`, `customer_name`, `email`, `service`, `quote_amount`, `summary`, `status`, `followups`, `sent_at`, `last_contact`
   - **Settings:** `business_name`, `owner_email`, `booking_url`
   - **Errors:** `logged_at`, `message`
3. Populate one valid configuration row in the `Settings` tab.

#### Step 2: Build Branch 1 (Quote Logging)
1. **Create Node:** `Log a Sent Quote` (`n8n-nodes-base.formTrigger`)
   - Configure options: Path `log-sent-quote`, button label `Log quote`, disable attribution.
   - Add form fields: `customer_name` (text, required), `email` (email, required), `service` (text, required), `quote_amount` (text, placeholder `480`, required), `summary` (textarea, required).
2. **Create Node:** `Read Settings For New Quote` (`n8n-nodes-base.googleSheets`)
   - Set operation to read rows, select document `Quote tracker`, sheet `Settings`. Enable `executeOnce`.
   - Connect `Log a Sent Quote` to `Read Settings For New Quote`.
3. **Create Node:** `Clean Quote` (`n8n-nodes-base.set`)
   - Add string/number assignments as specified in Section 2 (`quote_id` using `$now.toFormat("yyyyLLddHHmmss")`, status `open`, followups `0`, sent/last contact ISO timestamps, and mapped settings).
   - Connect `Read Settings For New Quote` to `Clean Quote`.
4. **Create Node:** `Save Quote` (`n8n-nodes-base.googleSheets`)
   - Operation: `append`, Document: `Quote tracker`, Sheet: `Quotes`. Map columns to corresponding JSON properties. Enable `onError: continueErrorOutput`.
   - Connect `Clean Quote` to `Save Quote`.
5. **Create Node:** `Email Owner Quote Logged` (`n8n-nodes-base.gmail`)
   - Configure recipient (`owner_email`), subject, and text body mapping. Enable `onError: continueErrorOutput`.
   - Connect success output of `Save Quote` to `Email Owner Quote Logged`.

#### Step 3: Build Branch 2 (Daily Follow-Up Check & Decision Logic)
1. **Create Node:** `Daily 09:00 Follow-up Check` (`n8n-nodes-base.scheduleTrigger`)
   - Set rule interval trigger at hour `9`.
2. **Create Node:** `Read Settings For Follow-ups` (`n8n-nodes-base.googleSheets`)
   - Read operation on `Quote tracker` / `Settings`, execute once.
   - Connect `Daily 09:00 Follow-up Check` to `Read Settings For Follow-ups`.
3. **Create Node:** `Read Quotes` (`n8n-nodes-base.googleSheets`)
   - Read operation on `Quote tracker` / `Quotes`, execute once.
   - Connect `Read Settings For Follow-ups` to `Read Quotes`.
4. **Create Node:** `Decide Follow-up` (`n8n-nodes-base.code`)
   - Insert JavaScript code parsing rows with Luxon `DateTime`, applying 2-day, 3-day, and 7-day threshold rules.
   - Connect `Read Quotes` to `Decide Follow-up`.
5. **Create Node:** `Needs Follow-up?` (`n8n-nodes-base.if`)
   - Condition: Left value `={{ $json.action }}`, Operator `equals`, Right value `followup`.
   - Connect `Decide Follow-up` to `Needs Follow-up?`.

#### Step 4: Build Branch 3 (AI Drafting and Sending)
1. **Create Node:** `Draft Follow-up` (`@n8n/n8n-nodes-langchain.agent`)
   - Set prompt type to define, configure system message and prompt template. Enable `onError: continueErrorOutput`.
   - Connect True output of `Needs Follow-up?` to `Draft Follow-up`.
2. **Create Node:** `OpenRouter Chat Model` (`@n8n/n8n-nodes-langchain.lmChatOpenRouter`)
   - Set temperature `0.4`, response format `json_object`. Connect to `Draft Follow-up`.
3. **Create Node:** `Draft Parser` (`@n8n/n8n-nodes-langchain.outputParserStructured`)
   - Provide JSON schema example `{ "subject": "...", "body": "..." }`. Connect to `Draft Follow-up`.
4. **Create Node:** `Check Draft` (`n8n-nodes-base.code`)
   - Insert validation and fallback code for subject/body length.
   - Connect `Draft Follow-up` to `Check Draft`.
5. **Create Node:** `Send Follow-up` (`n8n-nodes-base.gmail`)
   - Configure recipient, subject, and message bindings. Enable `onError: continueErrorOutput`.
   - Connect `Check Draft` to `Send Follow-up`.
6. **Create Node:** `Mark Follow-up Sent` (`n8n-nodes-base.googleSheets`)
   - Operation `update`, Document `Quote tracker`, Sheet `Quotes`, Matching columns `quote_id`. Enable `onError: continueErrorOutput`.
   - Connect success output of `Send Follow-up` to `Mark Follow-up Sent`.

#### Step 5: Build Branch 4 (Expiration & Error Handling)
1. **Create Node:** `Email Owner Quote Expired` (`n8n-nodes-base.gmail`)
   - Configure notification email to owner. Enable `onError: continueErrorOutput`.
   - Connect False output of `Needs Follow-up?` to `Email Owner Quote Expired`.
2. **Create Node:** `Mark Quote Expired` (`n8n-nodes-base.googleSheets`)
   - Operation `update`, Document `Quote tracker`, Sheet `Quotes`, Matching columns `quote_id`. Enable `onError: continueErrorOutput`.
   - Connect `Email Owner Quote Expired` to `Mark Quote Expired`.
3. **Create Node:** `Log Error` (`n8n-nodes-base.googleSheets`)
   - Operation `append`, Document `Quote tracker`, Sheet `Errors`. Map `message` to `{{ $json.error.message }}` and `logged_at` to `{{ $now.toISO() }}`.
   - Connect error output terminals from `Save Quote`, `Email Owner Quote Logged`, `Draft Follow-up`, `Send Follow-up`, `Mark Follow-up Sent`, `Email Owner Quote Expired`, and `Mark Quote Expired` to `Log Error`.
4. **Create Node:** `Email Owner Error` (`n8n-nodes-base.gmail`)
   - Configure error notification email to owner.
   - Connect `Log Error` to `Email Owner Error`.

---

### 5. General Notes & Resources

| Note Content | Context or Link |
| :--- | :--- |
| A sent quote receives up to two automated follow-ups before expiring. | Core lifecycle rule managed by the `Decide Follow-up` code node. |
| The AI model is restricted to drafting content and does not make autonomous sending decisions. | Enforced by deterministic code checks and conditional routing. |
| Workflow activation should occur only after successful manual testing of both the form submission and daily evaluation branches. | Setup and testing guidelines documented in workflow sticky notes. |