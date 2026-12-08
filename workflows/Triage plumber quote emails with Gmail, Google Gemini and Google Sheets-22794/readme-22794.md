Triage plumber quote emails with Gmail, Google Gemini and Google Sheets

https://n8nworkflows.xyz/workflows/triage-plumber-quote-emails-with-gmail--google-gemini-and-google-sheets-22794


# Triage plumber quote emails with Gmail, Google Gemini and Google Sheets

### 1. Workflow Overview

This workflow automates the triage, logging, and initial response process for plumbing business quote and emergency request emails. Its primary purpose is to ensure urgent client issues are addressed rapidly and routine inquiries are logged while the business owner or staff are out in the field. 

The execution logic is divided into three functional blocks:
- **1.1 Input Reception & Configuration:** Periodically polls the Gmail inbox for new incoming messages (excluding outgoing mail) and injects global configuration variables (such as business name, alert email recipient, and Google Sheet destination).
- **1.2 AI Processing & Filtering:** Uses Google Gemini via an Information Extractor node to analyze the email content against strict prompt rules, parsing out structured data (customer details, job type, priority level, and summary) and routing genuine customer requests away from spam or irrelevant messages.
- **1.3 Logging, Replying & Escalation:** Records verified requests in a Google Sheets tracking tab, dispatches an automated personalized response back to the customer (including emergency safety guidance if applicable), and sends an immediate alert notification to the business owner if the request is classified as an emergency.

---

### 2. Block-by-Block Analysis

---

#### Block 1.1: Input Reception & Configuration

##### Overview
This block initializes the workflow execution every 5 minutes by capturing new messages from the Gmail inbox and setting up global parameters required across downstream nodes.

##### Nodes Involved
- `New email received`
- `Configuration (edit me)`

##### Node Details

- **New email received**
  - **Type & Technical Role:** `n8n-nodes-base.gmailTrigger` (Trigger Node). Periodically polls the connected Gmail inbox for new messages matching specific search criteria.
  - **Configuration Choices:** Configured to run every 5 minutes using simple polling (`everyX` mode). Applies a Gmail search filter query (`q`) set to `-from:me` to exclude emails sent by the user, targeting messages within the `INBOX` label.
  - **Key Expressions/Variables:** None (initiates the data payload).
  - **Input/Output Connections:** Input: None (Trigger). Output: Connects to `Configuration (edit me)`.
  - **Version-Specific Requirements:** Requires version 1.2 or higher.
  - **Edge Cases & Potential Failure Types:** API rate limits, OAuth2 token expiration, or network timeouts during polling intervals.
  - **Sub-workflow Reference:** None.

- **Configuration (edit me)**
  - **Type & Technical Role:** `n8n-nodes-base.set` (Data Transformation Node). Acts as a centralized configuration store for environment and business parameters.
  - **Configuration Choices:** Assigns hardcoded string values to three custom variables: `business_name`, `alert_email`, and `sheet_url`. Preserves other incoming fields.
  - **Key Expressions/Variables:** Assigns literal values (`YOUR BUSINESS NAME`, `you@example.com`, `PASTE_YOUR_GOOGLE_SHEET_URL_HERE`) which must be modified by the user prior to activation.
  - **Input/Output Connections:** Input: `New email received`. Output: Connects to `Extract request details (AI)`.
  - **Version-Specific Requirements:** Requires version 3.4 or higher.
  - **Edge Cases & Potential Failure Types:** Failure downstream if placeholder values are left unconfigured (e.g., invalid sheet URL format).
  - **Sub-workflow Reference:** None.

---

#### Block 1.2: AI Processing & Filtering

##### Overview
This block leverages a Large Language Model to parse unstructured email bodies into structured JSON data, applying business rules to determine if the message is a genuine customer request and assessing its operational priority.

##### Nodes Involved
- `Extract request details (AI)`
- `Google Gemini model`
- `Is it a customer request?`

##### Node Details

- **Extract request details (AI)**
  - **Type & Technical Role:** `@n8n/n8n-nodes-langchain.informationExtractor` (AI / LangChain Node). Extracts structured data from text based on a defined JSON schema and custom system prompt.
  - **Configuration Choices:** Uses a strict system prompt instructing the model to classify requests, set priority levels (`emergency` vs `routine`), and extract fields like job type, customer name, phone number, address, and summary. Sets missing details to `"Not provided"` without invention. Uses `fromJson` schema type.
  - **Key Expressions/Variables:** 
    - Text payload: `={{ $('New email received').item.json.from.value[0].name }} <{{ $('New email received').item.json.from.value[0].address }}>`
    - Subject: `={{ $('New email received').item.json.subject }}`
    - Body: `={{ $('New email received').item.json.text }}`
  - **Input/Output Connections:** Input: `Configuration (edit me)` (data stream) and `Google Gemini model` (AI model link). Output: Connects to `Is it a customer request?`.
  - **Version-Specific Requirements:** Requires version 1 or higher, paired with a LangChain-compatible LLM.
  - **Edge Cases & Potential Failure Types:** AI hallucinations, schema mismatch errors, token limit exceedance, or misclassification of edge-case emails (e.g., complex spam).
  - **Sub-workflow Reference:** None.

- **Google Gemini model**
  - **Type & Technical Role:** `@n8n/n8n-nodes-langchain.lmChatGoogleGemini` (AI Model Sub-Node). Provides the underlying Large Language Model engine for the information extractor.
  - **Configuration Choices:** Uses model `models/gemini-flash-lite-latest` with a low temperature setting (`0.2`) to ensure deterministic and consistent structured output extraction.
  - **Key Expressions/Variables:** None.
  - **Input/Output Connections:** Input: None (Model definition). Output: Connects via `ai_languageModel` to `Extract request details (AI)`.
  - **Version-Specific Requirements:** Requires valid Google Gemini API credentials.
  - **Edge Cases & Potential Failure Types:** API quota exhaustion (especially on free tiers), invalid API key, or Google AI Studio service outages.
  - **Sub-workflow Reference:** None.

- **Is it a customer request?**
  - **Type & Technical Role:** `n8n-nodes-base.if` (Flow Control Node). Evaluates whether the incoming email represents a real plumbing customer inquiry.
  - **Configuration Choices:** Uses a loose boolean evaluation condition checking if the extracted parameter `is_customer_request` equals `true`.
  - **Key Expressions/Variables:** `={{ $json.output.is_customer_request }}`
  - **Input/Output Connections:** Input: `Extract request details (AI)`. Output (True branch): Connects to `Log request in Google Sheets`. Output (False branch): Terminates execution.
  - **Version-Specific Requirements:** Requires version 2 or higher.
  - **Edge Cases & Potential Failure Types:** Type coercion mismatches if the AI returns a string instead of a boolean.
  - **Sub-workflow Reference:** None.

---

#### Block 1.3: Logging, Replying & Escalation

##### Overview
This block records valid leads into a tracking spreadsheet, sends an automated customer acknowledgement with emergency safety instructions if applicable, and escalates urgent matters directly to the business owner via email.

##### Nodes Involved
- `Log request in Google Sheets`
- `Reply to customer`
- `Is it an emergency?`
- `Send emergency alert`

##### Node Details

- **Log request in Google Sheets**
  - **Type & Technical Role:** `n8n-nodes-base.googleSheets` (Integration Node). Appends a new row of data to a specified Google Sheets document.
  - **Configuration Choices:** Operation set to `append`. Document ID mapped via URL. Sheet name hardcoded to `Requests`. Columns mapped explicitly: `Job`, `Date`, `Email`, `Phone`, `Status`, `Address`, `Summary`, `Customer`, and `Priority`.
  - **Key Expressions/Variables:** 
    - Date: `={{ $now.format('MM/dd/yyyy HH:mm') }}`
    - Customer Name: `={{ $('Extract request details (AI)').item.json.output.customer_name }}`
    - Email: `={{ $('New email received').item.json.from.value[0].address }}`
    - Phone: `={{ $('Extract request details (AI)').item.json.output.phone }}`
    - Address: `={{ $('Extract request details (AI)').item.json.output.address }}`
    - Job: `={{ $('Extract request details (AI)').item.json.output.job_type }}`
    - Priority: `={{ $('Extract request details (AI)').item.json.output.priority }}`
    - Summary: `={{ $('Extract request details (AI)').item.json.output.summary }}`
    - Status: Hardcoded string `"To call back"`.
  - **Input/Output Connections:** Input: `Is it a customer request?` (True branch). Output: Connects to `Reply to customer`.
  - **Version-Specific Requirements:** Requires version 4.5 or higher.
  - **Edge Cases & Potential Failure Types:** Google Sheets API rate limits, missing sheet headers matching the defined columns, or permission errors on the spreadsheet URL.
  - **Sub-workflow Reference:** None.

- **Reply to customer**
  - **Type & Technical Role:** `n8n-nodes-base.gmail` (Integration Node). Sends an email reply back to the original sender threaded to their message ID.
  - **Configuration Choices:** Operation set to `reply` using text format. Disables attribution appending. Constructs dynamic message text based on customer name availability, job type, priority status, and missing phone numbers.
  - **Key Expressions/Variables:** 
    - Message ID: `={{ $('New email received').item.json.id }}`
    - Dynamic Message Body incorporating conditional checks for customer name, emergency safety advice (shutting off main water valve, electrical breakers, gas leak warnings), routine follow-up windows, missing phone prompts, and the business signature from `Configuration (edit me)`.
  - **Input/Output Connections:** Input: `Log request in Google Sheets`. Output: Connects to `Is it an emergency?`.
  - **Version-Specific Requirements:** Requires version 2.1 or higher.
  - **Edge Cases & Potential Failure Types:** Gmail OAuth2 token revocation, reply threading failures if the message ID changes, or invalid recipient address formatting.
  - **Sub-workflow Reference:** None.

- **Is it an emergency?**
  - **Type & Technical Role:** `n8n-nodes-base.if` (Flow Control Node). Checks whether the priority level extracted by the AI is marked as an emergency.
  - **Configuration Choices:** Condition evaluates if the extracted priority string equals `emergency` (case-insensitive evaluation).
  - **Key Expressions/Variables:** `={{ $('Extract request details (AI)').item.json.output.priority }}`
  - **Input/Output Connections:** Input: `Reply to customer`. Output (True branch): Connects to `Send emergency alert`. Output (False branch): Terminates execution.
  - **Version-Specific Requirements:** Requires version 2 or higher.
  - **Edge Cases & Potential Failure Types:** Unexpected string casing variations if AI output formatting fluctuates.
  - **Sub-workflow Reference:** None.

- **Send emergency alert**
  - **Type & Technical Role:** `n8n-nodes-base.gmail` (Integration Node). Sends an internal alert notification email to the business owner regarding an urgent service request.
  - **Configuration Choices:** Operation set to `send` using text format. Recipient mapped to the alert email configuration variable.
  - **Key Expressions/Variables:** 
    - Recipient: `={{ $('Configuration (edit me)').item.json.alert_email }}`
    - Subject: `=🚨 EMERGENCY: {{ $('Extract request details (AI)').item.json.output.job_type }}`
    - Body: Includes extracted customer name, phone, address, sender email, summary, and confirmation that the customer has already received an automated priority response.
  - **Input/Output Connections:** Input: `Is it an emergency?` (True branch). Output: None (Terminal node).
  - **Version-Specific Requirements:** Requires version 2.1 or higher.
  - **Edge Cases & Potential Failure Types:** Invalid owner email address in configuration or Gmail sending quota limits.
  - **Sub-workflow Reference:** None.

---

### 3. Summary Table

| Node Name | Node Type | Functional Role | Input Node(s) | Output Node(s) | Sticky Note |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Overview | n8n-nodes-base.stickyNote | Documentation | None | None | ## 🔧 Plumber quote-request assistant (Gmail + Gemini + Google Sheets)<br><br>**Who it's for:** small plumbing businesses that get quote requests and emergencies by email and can't check the inbox while on a job.<br><br>**How it works**<br>1. Checks your Gmail inbox every 5 minutes (your own emails are ignored with `-from:me`).<br>2. Google Gemini reads each new email: real customer or spam/ad? Emergency or routine? It extracts name, phone, address, job type and a one-line summary.<br>3. Customer requests are logged as a new row in Google Sheets (tab **Requests**).<br>4. The customer gets an instant, polite reply. Emergencies get basic safety advice while they wait.<br>5. If it's an emergency (active leak, flooding, overflowing toilet or drain, no water, leaking water heater, gas smell), you get an alert email.<br><br>**Setup (about 10 minutes)**<br>1. Create Gmail, Google Sheets and Google Gemini (PaLM) API credentials. A free Gemini key from Google AI Studio is enough for a small business.<br>2. Create a Google Sheet with a tab named **Requests** and these headers in row 1: Date, Customer, Email, Phone, Address, Job, Priority, Summary, Status.<br>3. Fill in **Configuration (edit me)**: business name, alert email, sheet URL.<br>4. Send yourself a test email from another address, check the sheet and the reply, then activate the workflow.<br><br>**Limitations:** the AI can misclassify unusual emails, so keep an eye on the sheet during the first days. The free Gemini tier has daily request limits. |
| Section 1 | n8n-nodes-base.stickyNote | Documentation | None | None | ### 1. Read and understand the email<br>The trigger polls Gmail every 5 minutes. The AI node returns structured fields. Missing details are set to `Not provided`, never invented. |
| Section 2 | n8n-nodes-base.stickyNote | Documentation | None | None | ### 2. Log the request and reply<br>Non-customer emails (ads, newsletters, invoices, auto-replies) stop here. Customer requests are added to the sheet and answered right away from your Gmail account. |
| Section 3 | n8n-nodes-base.stickyNote | Documentation | None | None | ### 3. Emergency alert<br>Only emergencies trigger an alert email to the address set in **Configuration (edit me)**. |
| New email received | n8n-nodes-base.gmailTrigger | Trigger new Gmail messages | None | Configuration (edit me) | ### 1. Read and understand the email<br>The trigger polls Gmail every 5 minutes. The AI node returns structured fields. Missing details are set to `Not provided`, never invented. |
| Configuration (edit me) | n8n-nodes-base.set | Store global configuration variables | New email received | Extract request details (AI) | ### 1. Read and understand the email<br>The trigger polls Gmail every 5 minutes. The AI node returns structured fields. Missing details are set to `Not provided`, never invented. |
| Extract request details (AI) | @n8n/n8n-nodes-langchain.informationExtractor | Extract structured data via AI | Configuration (edit me), Google Gemini model | Is it a customer request? | ### 1. Read and understand the email<br>The trigger polls Gmail every 5 minutes. The AI node returns structured fields. Missing details are set to `Not provided`, never invented. |
| Google Gemini model | @n8n/n8n-nodes-langchain.lmChatGoogleGemini | Provide LLM backend for extraction | None | Extract request details (AI) | ### 1. Read and understand the email<br>The trigger polls Gmail every 5 minutes. The AI node returns structured fields. Missing details are set to `Not provided`, never invented. |
| Is it a customer request? | n8n-nodes-base.if | Filter customer requests from spam | Extract request details (AI) | Log request in Google Sheets | ### 2. Log the request and reply<br>Non-customer emails (ads, newsletters, invoices, auto-replies) stop here. Customer requests are added to the sheet and answered right away from your Gmail account. |
| Log request in Google Sheets | n8n-nodes-base.googleSheets | Log lead details in Google Sheets | Is it a customer request? | Reply to customer | ### 2. Log the request and reply<br>Non-customer emails (ads, newsletters, invoices, auto-replies) stop here. Customer requests are added to the sheet and answered right away from your Gmail account. |
| Reply to customer | n8n-nodes-base.gmail | Send automated response to customer | Log request in Google Sheets | Is it an emergency? | ### 2. Log the request and reply<br>Non-customer emails (ads, newsletters, invoices, auto-replies) stop here. Customer requests are added to the sheet and answered right away from your Gmail account. |
| Is it an emergency? | n8n-nodes-base.if | Check if request requires escalation | Reply to customer | Send emergency alert | ### 3. Emergency alert<br>Only emergencies trigger an alert email to the address set in **Configuration (edit me)**. |
| Send emergency alert | n8n-nodes-base.gmail | Send escalation email to owner | Is it an emergency? | None | ### 3. Emergency alert<br>Only emergencies trigger an alert email to the address set in **Configuration (edit me)**. |

---

### 4. Reproducing the Workflow from Scratch

Follow these sequential steps to rebuild the entire workflow manually in n8n:

1. **Create Trigger Node (`New email received`):**
   - Add a **Gmail Trigger** node.
   - Set polling interval to every `5` minutes (`everyX` mode).
   - Set filters: Search query (`q`) = `-from:me`, Include Labels = `INBOX`.
   - Configure and authenticate with your **Gmail OAuth2 Credentials**.

2. **Create Configuration Node (`Configuration (edit me)`):**
   - Add a **Set** node and connect it to the output of `New email received`.
   - Add three string assignments:
     - Name: `business_name` | Value: `YOUR BUSINESS NAME`
     - Name: `alert_email` | Value: `you@example.com`
     - Name: `sheet_url` | Value: `PASTE_YOUR_GOOGLE_SHEET_URL_HERE`
   - Ensure "Include Other Fields" is enabled.

3. **Create AI Model Node (`Google Gemini model`):**
   - Add a **Google Gemini Chat Model** node.
   - Configure model name to `models/gemini-flash-lite-latest`.
   - Set Temperature to `0.2`.
   - Authenticate with your **Google Gemini API Credentials** (from Google AI Studio).

4. **Create Information Extractor Node (`Extract request details (AI)`):**
   - Add an **Information Extractor** node.
   - Connect the `ai_languageModel` input from `Google Gemini model`.
   - Connect the main data input from `Configuration (edit me)`.
   - Set Text input expression: 
     `=From: {{ $('New email received').item.json.from.value[0].name }} <{{ $('New email received').item.json.from.value[0].address }}>`
     `Subject: {{ $('New email received').item.json.subject }}`
     `Message:`
     `{{ $('New email received').item.json.text }}`
   - Configure the System Prompt to enforce classification rules (`is_customer_request`, `priority` rules for emergencies, `job_type`, `customer_name`, `phone`, `address`, "Not provided" fallback rule, and `summary`).
   - Set schema type to `fromJson` and provide the JSON schema example matching customer requests, priorities, and contact fields.

5. **Create Customer Filter Node (`Is it a customer request?`):**
   - Add an **If** node and connect it to `Extract request details (AI)`.
   - Set condition: Left Value = `={{ $json.output.is_customer_request }}`, Operator = `Boolean -> True`.

6. **Create Google Sheets Node (`Log request in Google Sheets`):**
   - Add a **Google Sheets** node connected to the True branch of `Is it a customer request?`.
   - Authenticate with your **Google Sheets API Credentials**.
   - Set Operation to `append`.
   - Map Document ID to `={{ $('Configuration (edit me)').item.json.sheet_url }}` and Sheet Name to `Requests`.
   - Map columns explicitly:
     - `Date` = `={{ $now.format('MM/dd/yyyy HH:mm') }}`
     - `Customer` = `={{ $('Extract request details (AI)').item.json.output.customer_name }}`
     - `Email` = `={{ $('New email received').item.json.from.value[0].address }}`
     - `Phone` = `={{ $('Extract request details (AI)').item.json.output.phone }}`
     - `Address` = `={{ $('Extract request details (AI)').item.json.output.address }}`
     - `Job` = `={{ $('Extract request details (AI)').item.json.output.job_type }}`
     - `Priority` = `={{ $('Extract request details (AI)').item.json.output.priority }}`
     - `Summary` = `={{ $('Extract request details (AI)').item.json.output.summary }}`
     - `Status` = `To call back`

7. **Create Customer Reply Node (`Reply to customer`):**
   - Add a **Gmail** node connected to `Log request in Google Sheets`.
   - Use the same **Gmail OAuth2 Credentials**.
   - Set Operation to `reply`, Email Type to `text`, and Message ID to `={{ $('New email received').item.json.id }}`.
   - Disable attribution appending.
   - Populate the message parameter with the dynamic conditional text expression handling customer name greetings, job details, emergency safety instructions, follow-up timelines, missing phone requests, and business signature.

8. **Create Emergency Check Node (`Is it an emergency?`):**
   - Add an **If** node connected to `Reply to customer`.
   - Set condition: Left Value = `={{ $('Extract request details (AI)').item.json.output.priority }}`, Operator = `String -> Equals`, Right Value = `emergency` (case-insensitive).

9. **Create Emergency Alert Node (`Send emergency alert`):**
   - Add a **Gmail** node connected to the True branch of `Is it an emergency?`.
   - Use the same **Gmail OAuth2 Credentials**.
   - Set Operation to `send`, Email Type to `text`.
   - Set Send To recipient to `={{ $('Configuration (edit me)').item.json.alert_email }}`.
   - Set Subject to `=🚨 EMERGENCY: {{ $('Extract request details (AI)').item.json.output.job_type }}`.
   - Set Message body to include extracted customer details, summary, and notification status.

---

### 5. General Notes & Resources

| Note Content | Context or Link |
| :--- | :--- |
| Google AI Studio (Free Gemini API Key) | Required to generate free-tier API credentials for the Google Gemini model node. |
| Google Sheets Template Requirements | The target Google Sheet must contain a tab named `Requests` with exact row 1 headers: `Date`, `Customer`, `Email`, `Phone`, `Address`, `Job`, `Priority`, `Summary`, `Status`. |