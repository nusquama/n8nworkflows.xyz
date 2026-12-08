Extract and validate invoice PDFs from email with OpenAI, Sheets and Xero

https://n8nworkflows.xyz/workflows/extract-and-validate-invoice-pdfs-from-email-with-openai--sheets-and-xero-23392


# Extract and validate invoice PDFs from email with OpenAI, Sheets and Xero

### 1. Workflow Overview

This workflow automates the ingestion, extraction, validation, and accounting integration of supplier invoices received via email. It handles incoming PDFs, extracts structured financial and line-item data using OpenAI, performs rigorous math and rule validations, checks for duplicates via Google Sheets, records approved invoices, optionally generates draft bills in Xero, and routes exceptions or failures to Slack.

The workflow logic is grouped into the following functional blocks:
- **1.1 Input Reception & Configuration:** Receives emails via IMAP or triggers manually with predefined samples, setting up global parameters for execution.
- **1.2 Attachment Processing & OCR Assessment:** Splits multi-attachment emails into individual items, extracts PDF text, and flags scanned documents lacking a text layer.
- **1.3 AI Extraction & Validation:** Uses an OpenAI language model with a structured JSON schema to extract fields, then validates line items, taxes, totals, and dates.
- **1.4 Routing & Duplicate Checking:** Searches Google Sheets for existing invoice records to detect duplicates, branching items into valid logs, review queues, or duplicate alerts.
- **1.5 Persistence & External Integration:** Appends validated records to Google Sheets, creates draft accounts-payable bills in Xero (if configured), and handles error notifications.

---

### 2. Block-by-Block Analysis

#### 1.1 Input Reception & Configuration
- **Overview:** Initializes workflow parameters and accepts input from either an IMAP mail inbox or a manual developer trigger for testing.
- **Nodes Involved:** `New email (IMAP)`, `Test with a sample invoice`, `Config`, `One item per PDF`, `Sample run?`.
- **Node Details:**
  - **New email (IMAP)** (`n8n-nodes-base.emailReadImap`)
    - *Role:* Triggers execution upon receiving new emails and downloads attachments.
    - *Configuration:* Resolved format, options set to download attachments.
    - *Connections:* Outputs to `Config`.
    - *Errors:* Connection drops, authentication failure.
  - **Test with a sample invoice** (`n8n-nodes-base.manualTrigger`)
    - *Role:* Allows manual execution with built-in mock invoice payloads.
    - *Connections:* Outputs to `Config`.
  - **Config** (`n8n-nodes-base.set`)
    - *Role:* Establishes execution variables (model name, tolerances, character thresholds, Xero/Slack properties).
    - *Configuration:* Sets parameters `model`, `total_tolerance`, `min_text_chars`, `slack_webhook_url`, `xero_tenant_id`, and `xero_account_code`.
    - *Connections:* Input from triggers; output to `One item per PDF`.
  - **One item per PDF** (`n8n-nodes-base.code`)
    - *Role:* Flattens emails into individual items per PDF attachment, or generates sample items if manual trigger executed.
    - *Configuration:* JavaScript filtering logic checking for `.pdf` extension or MIME type.
    - *Connections:* Input from `Config`; output to `Sample run?`.
  - **Sample run?** (`n8n-nodes-base.if`)
    - *Role:* Determines whether the data originated from sample text or real binary attachments.
    - *Connections:* Input from `One item per PDF`; outputs to `Has a text layer?` (true) or `Extract PDF text` (false).

#### 1.2 Attachment Processing & OCR Assessment
- **Overview:** Extracts text content from binary PDF attachments and evaluates whether the document contains a readable text layer or requires manual review due to being scanned.
- **Nodes Involved:** `Extract PDF text`, `Has a text layer?`, `Scanned?`, `Scan to review`.
- **Node Details:**
  - **Extract PDF text** (`n8n-nodes-base.extractFromFile`)
    - *Role:* Parses text out of binary PDF attachments.
    - *Configuration:* Operation set to `pdf`, target binary property `data`. Error output configured to continue on failure.
    - *Connections:* Input from `Sample run?`; output to `Has a text layer?`.
    - *Errors:* Corrupted PDF, password protection.
  - **Has a text layer?** (`n8n-nodes-base.code`)
    - *Role:* Normalizes text whitespace and flags documents that fall below the minimum character length threshold.
    - *Configuration:* Compares extracted text length against `min_text_chars` from `Config`.
    - *Connections:* Input from `Extract PDF text` or `Sample run?`; output to `Scanned?`.
  - **Scanned?** (`n8n-nodes-base.if`)
    - *Role:* Branches workflow based on whether the document is a scanned image.
    - *Configuration:* Checks `{{ $json.scanned }}`.
    - *Connections:* Input from `Has a text layer?`; outputs to `Scan to review` (true) or `Extract fields (AI)` (false).
  - **Scan to review** (`n8n-nodes-base.code`)
    - *Role:* Assigns a review reason to scanned documents without text layers.
    - *Connections:* Input from `Scanned?`; output to `Review row`.

#### 1.3 AI Extraction & Validation
- **Overview:** Passes PDF text through an OpenAI chat model configured with a strict JSON schema, then performs mathematical and temporal validation on extracted fields.
- **Nodes Involved:** `Extract fields (AI)`, `OpenAI model`, `Invoice schema`, `Check the numbers`.
- **Node Details:**
  - **Extract fields (AI)** (`@n8n/n8n-nodes-langchain.chainLlm`)
    - *Role:* LangChain model execution node extracting structured invoice fields.
    - *Configuration:* Uses defined prompt enforcing extraction strictly from text without assumptions. Error output enabled.
    - *Connections:* Inputs from `Scanned?`, `OpenAI model`, `Invoice schema`; outputs to `Check the numbers`.
    - *Errors:* API rate limit, invalid JSON response.
  - **OpenAI model** (`@n8n/n8n-nodes-langchain.lmChatOpenAi`)
    - *Role:* Language model provider configuration.
    - *Configuration:* Model ID dynamically read from `{{ $('Config').first().json.model }}` with temperature set to `0`.
    - *Connections:* Connected to `Extract fields (AI)`.
  - **Invoice schema** (`@n8n/n8n-nodes-langchain.outputParserStructured`)
    - *Role:* Enforces a JSON schema for vendor, invoice number, dates, currency, subtotal, tax, total, and line items.
    - *Connections:* Connected to `Extract fields (AI)`.
  - **Check the numbers** (`n8n-nodes-base.code`)
    - *Role:* Validates presence of mandatory fields, checks line-item arithmetic against totals within tolerance limits, and verifies dates.
    - *Configuration:* JavaScript validation logic calculating vendor keys and compiling failure reasons.
    - *Connections:* Input from `Extract fields (AI)`; output to `Already logged?`.

#### 1.4 Routing & Duplicate Checking
- **Overview:** Queries Google Sheets to detect whether an invoice from the same vendor with the same number has already been logged, routing the item accordingly.
- **Nodes Involved:** `Already logged?`, `Route`, `Review row`, `Log for review`, `Tell Slack: needs review`, `Tell Slack: duplicate`.
- **Node Details:**
  - **Already logged?** (`n8n-nodes-base.googleSheets`)
    - *Role:* Searches the `Invoices` sheet for an existing `vendor_key`.
    - *Configuration:* Operation `read`, lookup column `vendor_key`, max 3 retries. Error output enabled.
    - *Connections:* Input from `Check the numbers`; output to `Route`.
    - *Errors:* Google API quota limits, sheet connectivity failures.
  - **Route** (`n8n-nodes-base.switch`)
    - *Role:* Directs items to duplicate handling, review routing, or successful processing based on validation and lookup results.
    - *Configuration:* Fallback output set to `ok`, rules check for duplicates and non-empty review reasons.
    - *Connections:* Input from `Already logged?`; outputs to `Tell Slack: duplicate`, `Review row`, and `Use checked fields`.
  - **Review row** (`n8n-nodes-base.code`)
    - *Role:* Formats review-ready payload items.
    - *Connections:* Input from `Route`; output to `Log for review`.
  - **Log for review** (`n8n-nodes-base.googleSheets`)
    - *Role:* Appends invalid or unreadable invoices to the `Needs review` sheet.
    - *Configuration:* Operation `append`, sheet name `Needs review`. Error output enabled.
    - *Connections:* Input from `Review row`; output to `Tell Slack: needs review`.
  - **Tell Slack: needs review** (`n8n-nodes-base.httpRequest`)
    - *Role:* Sends a notification to Slack regarding invoices requiring manual review.
    - *Configuration:* HTTP POST to Slack webhook URL with formatted JSON body. Error output enabled.
    - *Connections:* Input from `Log for review`.
  - **Tell Slack: duplicate** (`n8n-nodes-base.httpRequest`)
    - *Role:* Alerts Slack when a duplicate invoice is encountered.
    - *Configuration:* HTTP POST to Slack webhook URL. Error output enabled.
    - *Connections:* Input from `Route`.

#### 1.5 Persistence & External Integration
- **Overview:** Logs valid invoices to Google Sheets, creates draft bills in Xero if configured, and processes errors globally.
- **Nodes Involved:** `Use checked fields`, `Log invoice`, `Xero connected?`, `Draft bill in Xero`, `Describe failure`, `Failure alert (Slack)`.
- **Node Details:**
  - **Use checked fields** (`n8n-nodes-base.code`)
    - *Role:* Resets the item context to verified invoice properties after sheet lookups.
    - *Connections:* Input from `Route`; output to `Log invoice`.
  - **Log invoice** (`n8n-nodes-base.googleSheets`)
    - *Role:* Appends valid invoices to the primary Google Sheets tab.
    - *Configuration:* Operation `append`, sheet name `Invoices`. Error output enabled.
    - *Connections:* Input from `Use checked fields`; outputs to `Xero connected?` and `Describe failure`.
  - **Xero connected?** (`n8n-nodes-base.if`)
    - *Role:* Checks whether a Xero tenant ID is configured before attempting accounting integration.
    - *Configuration:* Checks `{{ $('Config').first().json.xero_tenant_id }}`.
    - *Connections:* Input from `Log invoice`; outputs to `Draft bill in Xero` (true) and empty (false).
  - **Draft bill in Xero** (`n8n-nodes-base.httpRequest`)
    - *Role:* Creates a draft accounts-payable bill in Xero via REST API.
    - *Configuration:* HTTP PUT to Xero invoices endpoint using OAuth2 credentials and tenant ID header. Error output enabled.
    - *Connections:* Input from `Xero connected?`.
  - **Describe failure** (`n8n-nodes-base.code`)
    - *Role:* Normalizes error messages from failing API operations into structured log descriptions.
    - *Connections:* Inputs from error connections across nodes; output to `Failure alert (Slack)`.
  - **Failure alert (Slack)** (`n8n-nodes-base.httpRequest`)
    - *Role:* Posts operational failure warnings to the configured Slack channel.
    - *Configuration:* HTTP POST to Slack webhook URL.
    - *Connections:* Input from `Describe failure`.

---

### 3. Summary Table

| Node Name | Node Type | Functional Role | Input Node(s) | Output Node(s) | Sticky Note |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Overview | n8n-nodes-base.stickyNote | Documentation overview note | None | None | Invoice PDFs from email to checked rows and Xero draft bills<br>Bills arrive as PDF attachments. This workflow reads each PDF, pulls out the fields with an OpenAI LLM chain and a strict output schema, **checks the numbers before anything is logged**, and puts each invoice in one of three places: your `Invoices` sheet, a `Needs review` sheet (with the reason), or a duplicate alert. Clean invoices can also become draft bills in Xero.<br><br>**What gets checked**<br>- Required fields present (vendor, invoice number, date, total).<br>- Line items plus tax add up to the total, within your tolerance.<br>- The date parses and is not in the future.<br>- The invoice number from that vendor is not already logged.<br>- Scanned PDFs with no text layer go to review instead of being guessed at.<br><br>**Setup (15 minutes)**<br>- Connect the **IMAP** mailbox that receives bills (a dedicated address like bills@ works best), **OpenAI** and **Google Sheets**, and optionally **Xero** (OAuth2).<br>- Make a sheet with tabs `Invoices` and `Needs review`. Columns are created from the data on the first run; or add: `vendor, invoice_number, invoice_date, due_date, currency, subtotal, tax, total, line_items, file_name, from, received_at, reason`.<br>- Fill in **Config**. Press **Test with a sample invoice** to see all three routes without a mailbox. |
| Config notes | n8n-nodes-base.stickyNote | Configuration reference note | None | None | ### Config<br>- `model`: OpenAI chat model id (default gpt-4.1-mini).<br>- `total_tolerance`: allowed rounding difference between lines + tax and the total.<br>- `min_text_chars`: below this a PDF is treated as scanned and sent to review.<br>- `xero_tenant_id`: your Xero organisation id, to create draft bills. Empty = sheet only.<br>- `xero_account_code`: expense account for bill lines.<br>- Need more fields (project, cost centre)? Add them to **Invoice schema**. |
| Step 1 | n8n-nodes-base.stickyNote | Step 1 grouping note | None | None | ### 1 · One item per PDF<br>Every PDF attachment becomes its own item, so an email with three bills logs three rows. Emails without a PDF stop here. |
| Step 2 | n8n-nodes-base.stickyNote | Step 2 grouping note | None | None | ### 2 · Read and extract<br>Text from the PDF goes to an LLM chain with a structured output parser, so every invoice comes back in the same shape. Swap the OpenAI model for any chat model. Scanned files go to review. |
| Step 3 | n8n-nodes-base.stickyNote | Step 3 grouping note | None | None | ### 3 · Check, then route<br>Totals, dates and required fields are checked in code, and the sheet is searched for the same vendor + invoice number. |
| Step 4 | n8n-nodes-base.stickyNote | Step 4 grouping note | None | None | ### 4 · Failures<br>API and Sheets errors are described in one line and posted to Slack. Other attachments keep going. |
| New email (IMAP) | n8n-nodes-base.emailReadImap | Triggers workflow on incoming email | None | Config | |
| Test with a sample invoice | n8n-nodes-base.manualTrigger | Manual execution trigger | None | Config | |
| Config | n8n-nodes-base.set | Defines global workflow variables | New email (IMAP), Test with a sample invoice | One item per PDF | |
| One item per PDF | n8n-nodes-base.code | Splits email attachments into individual items | Config | Sample run? | |
| Sample run? | n8n-nodes-base.if | Checks whether sample text or binary data is present | One item per PDF | Has a text layer?, Extract PDF text | |
| Extract PDF text | n8n-nodes-base.extractFromFile | Extracts text content from binary PDF files | Sample run? | Has a text layer? | |
| Has a text layer? | n8n-nodes-base.code | Evaluates text length against scanned thresholds | Sample run?, Extract PDF text | Scanned? | |
| Scanned? | n8n-nodes-base.if | Routes scanned PDFs to review | Has a text layer? | Scan to review, Extract fields (AI) | |
| Check the numbers | n8n-nodes-base.code | Validates mathematical totals, dates, and fields | Extract fields (AI) | Already logged? | |
| Already logged? | n8n-nodes-base.googleSheets | Checks Google Sheets for existing invoice keys | Check the numbers | Route, Describe failure | |
| Route | n8n-nodes-base.switch | Routes invoices based on duplicate or review status | Already logged? | Tell Slack: duplicate, Review row, Use checked fields | |
| Log invoice | n8n-nodes-base.googleSheets | Appends valid invoices to the Invoices sheet | Use checked fields | Xero connected?, Describe failure | |
| Use checked fields | n8n-nodes-base.code | Restores validated payload context | Route | Log invoice | |
| Scan to review | n8n-nodes-base.code | Assigns review reason to scanned documents | Scanned? | Log for review | |
| Review row | n8n-nodes-base.code | Prepares payloads for the review sheet | Route | Log for review | |
| Log for review | n8n-nodes-base.googleSheets | Appends review items to the Needs review sheet | Scan to review, Review row | Tell Slack: needs review, Describe failure | |
| Tell Slack: needs review | n8n-nodes-base.httpRequest | Sends Slack alert for review items | Log for review | Describe failure | |
| Tell Slack: duplicate | n8n-nodes-base.httpRequest | Sends Slack alert for duplicate items | Route | Describe failure | |
| Describe failure | n8n-nodes-base.code | Formats operational error messages | Already logged?, Log invoice, Log for review, Tell Slack: needs review, Tell Slack: duplicate, Extract PDF text, Extract fields (AI), Draft bill in Xero | Failure alert (Slack) | |
| Failure alert (Slack) | n8n-nodes-base.httpRequest | Posts failure alerts to Slack | Describe failure | None | |
| Extract fields (AI) | @n8n/n8n-nodes-langchain.chainLlm | Extracts invoice data using an LLM | Scanned? | Check the numbers, Describe failure | |
| OpenAI model | @n8n/n8n-nodes-langchain.lmChatOpenAi | Provides LLM chat model configuration | None | Extract fields (AI) | |
| Invoice schema | @n8n/n8n-nodes-langchain.outputParserStructured | Enforces strict JSON output schema | None | Extract fields (AI) | |
| Xero connected? | n8n-nodes-base.if | Checks if Xero tenant ID is configured | Log invoice | Draft bill in Xero | |
| Draft bill in Xero | n8n-nodes-base.httpRequest | Creates draft bills in Xero | Xero connected? | Describe failure | |
| Step 5 | n8n-nodes-base.stickyNote | Step 5 grouping note | None | None | ### 5 · Draft bill in Xero (optional)<br>Leave `xero_tenant_id` empty to stop at the sheet. With it set, each clean invoice becomes a **draft** bill (ACCPAY) under the vendor's contact, created by name if new, so nothing is approved without you. Lines are posted as printed, tax as its own line, so the bill total matches the PDF. |

---

### 4. Reproducing the Workflow from Scratch

1. **Create Trigger Nodes:**
   - Add an **IMAP Email Read** (`New email (IMAP)`) node configured to resolve messages and download attachments.
   - Add a **Manual Trigger** (`Test with a sample invoice`) node for local testing.

2. **Add Configuration Node:**
   - Create a **Set** (`Config`) node. Add string fields `workflow_label` ("Invoice PDF extraction"), `model` ("gpt-4.1-mini"), `slack_webhook_url` (your Slack webhook), `xero_tenant_id` (optional), and `xero_account_code` ("400"). Add numeric fields `total_tolerance` (0.05) and `min_text_chars` (80). Connect both triggers to this node.

3. **Add Attachment Processing Nodes:**
   - Add a **Code** (`One item per PDF`) node to flatten email binary attachments or return sample arrays when testing.
   - Add an **If** (`Sample run?`) node evaluating `{{ !!$json.sample_text }}`.
   - Add an **Extract from File** (`Extract PDF text`) node operating on binary property `data` with operation `pdf`. Enable error output continuation.
   - Add a **Code** (`Has a text layer?`) node to normalize whitespace and evaluate text lengths against `min_text_chars`.
   - Add an **If** (`Scanned?`) node evaluating `{{ $json.scanned }}`.
   - Add a **Code** (`Scan to review`) node to handle unreadable scans.

4. **Add AI Extraction & Validation Nodes:**
   - Add a **Basic LLM Chain** (`Extract fields (AI)`) node.
   - Add an **OpenAI Chat Model** (`OpenAI model`) connected to the LLM chain, setting the model to expression `{{ $('Config').first().json.model }}` and temperature to `0`.
   - Add a **Structured Output Parser** (`Invoice schema`) connected to the LLM chain, pasting the JSON schema with properties for vendor, invoice number, dates, currency, subtotal, tax, total, and line items.
   - Add a **Code** (`Check the numbers`) node to validate line totals, taxes, date parsing, and generate vendor keys.

5. **Add Routing & Sheet Lookup Nodes:**
   - Add a **Google Sheets** (`Already logged?`) node configured to read the `Invoices` tab, looking up `vendor_key`. Enable error output continuation and 3 retries.
   - Add a **Switch** (`Route`) node with rules for duplicate matching and review criteria, with fallback output `ok`.

6. **Add Persistence & Integration Nodes:**
   - Add a **Code** (`Use checked fields`) node and a **Google Sheets** (`Log invoice`) node configured to append rows to the `Invoices` sheet. Enable error output.
   - Add an **If** (`Xero connected?`) node checking `{{ $('Config').first().json.xero_tenant_id }}`.
   - Add an **HTTP Request** (`Draft bill in Xero`) node targeting `https://api.xero.com/api.xro/2.0/Invoices` via PUT with Xero OAuth2 credentials and `xero-tenant-id` header. Enable error output.
   - Add a **Code** (`Review row`) node and a **Google Sheets** (`Log for review`) node configured to append items to the `Needs review` sheet. Enable error output.
   - Add **HTTP Request** nodes (`Tell Slack: needs review`, `Tell Slack: duplicate`) pointing to the Slack webhook URL. Enable error output.

7. **Add Error Handling Nodes:**
   - Add a **Code** (`Describe failure`) node to aggregate error payloads from failing error outputs.
   - Add an **HTTP Request** (`Failure alert (Slack)`) node to post error descriptions to Slack. Connect `Describe failure` to this node.

8. **Establish Connections:** Connect all nodes as documented in the block descriptions and summary table.

---

### 5. General Notes & Resources

| Note Content | Context or Link |
| :--- | :--- |
| Invoice PDFs from email to checked rows and Xero draft bills workflow reference | Core system architecture and execution flow documentation. |