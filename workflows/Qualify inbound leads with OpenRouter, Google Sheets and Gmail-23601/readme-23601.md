Qualify inbound leads with OpenRouter, Google Sheets and Gmail

https://n8nworkflows.xyz/workflows/qualify-inbound-leads-with-openrouter--google-sheets-and-gmail-23601


# Qualify inbound leads with OpenRouter, Google Sheets and Gmail

### 1. Workflow Overview

This workflow is engineered to receive inbound lead submissions via webhook, standardize the contact information, use an LLM via OpenRouter to evaluate buyer intent, log the enriched lead data into a Google Sheets spreadsheet, optionally alert the sales team via Gmail for high-priority inquiries, and return a structured JSON response back to the original caller.

The execution logic is divided into three functional blocks:
- **1.1 Intake and Normalization:** Accepts the incoming POST request via webhook and normalizes diverse payload schemas into clean, standardized lead properties with robust fallback values.
- **1.2 AI Intent Scoring:** Sends the standardized lead payload to an LLM via OpenRouter to evaluate buyer urgency, assigning a numeric score (1–10), category tier, summary, and a suggested email reply, then safely parses the response.
- **1.3 Logging, Routing, and Response:** Appends the record to Google Sheets, evaluates if the lead requires immediate notification based on its score, alerts the sales team via Gmail if necessary, and returns the final qualification status to the caller.

---

### 2. Block-by-Block Analysis

#### Block 1.1: Intake and Normalization

- **Overview:** Accepts raw webhook submissions and ensures consistent downstream data structures by mapping optional or nested property keys to uniform lead attributes.
- **Nodes Involved:** 
  - `Inbound Lead Webhook`
  - `Normalize Lead Payload`

##### Node Details: `Inbound Lead Webhook`
- **Type and Technical Role:** `n8n-nodes-base.webhook` — Acts as the primary entry point for inbound HTTP POST requests containing lead details.
- **Configuration Choices:** Configured to listen for `POST` requests on the relative path `qualify-lead` using response mode set to wait for the response node.
- **Key Expressions or Variables:** Webhook ID: `autafy-qualify-lead-webhook`.
- **Input and Output Connections:** 
  - Input: None (Trigger node).
  - Output: Connected to `Normalize Lead Payload`.
- **Version-specific Requirements:** Version 2.
- **Edge Cases or Potential Failure Types:** Malformed JSON payloads or network-level timeouts before request delivery.

##### Node Details: `Normalize Lead Payload`
- **Type and Technical Role:** `n8n-nodes-base.set` (Edit Fields) — Standardizes incoming keys from various sources (handling both direct and nested `.body` structures).
- **Configuration Choices:** Sets multiple string assignments with fallback logic.
- **Key Expressions or Variables:** 
  - `lead_name`: `={{ $json.body?.name || $json.name || 'Unknown Lead' }}`
  - `lead_email`: `={{ $json.body?.email || $json.email || '' }}`
  - `lead_company`: `={{ $json.body?.company || $json.company || 'Not provided' }}`
  - `lead_message`: `={{ $json.body?.message || $json.message || '' }}`
  - `lead_source`: `={{ $json.body?.source || $json.source || 'webhook' }}`
- **Input and Output Connections:** 
  - Input: `Inbound Lead Webhook`
  - Output: Connected to `Qualify Inbound Lead (LLM)`.
- **Version-specific Requirements:** Version 3.4.
- **Edge Cases or Potential Failure Types:** Empty or missing fields default to safe placeholder strings.

---

#### Block 2.1: AI Intent Scoring

- **Overview:** Evaluates buyer intent and urgency using an LLM via OpenRouter, then executes a custom JavaScript parsing step to guarantee valid JSON output and append processing timestamps.
- **Nodes Involved:**
  - `Qualify Inbound Lead (LLM)`
  - `OpenRouter Chat Model`
  - `Parse AI JSON Response`

##### Node Details: `Qualify Inbound Lead (LLM)`
- **Type and Technical Role:** `@n8n/n8n-nodes-langchain.chainLlm` (Advanced AI Basic LLM Chain) — Formats lead data into a strict B2B sales qualification prompt and invokes the connected language model.
- **Configuration Choices:** Prompt type defined explicitly with strict instruction-following constraints to return raw JSON only.
- **Key Expressions or Variables:** Dynamically injects `{{ $json.lead_name }}`, `{{ $json.lead_email }}`, `{{ $json.lead_company }}`, `{{ $json.lead_source }}`, and `{{ $json.lead_message }}` into the prompt template.
- **Input and Output Connections:** 
  - Input: `Normalize Lead Payload` (Main data), `OpenRouter Chat Model` (AI Model link).
  - Output: Connected to `Parse AI JSON Response`.
- **Version-specific Requirements:** Version 1.5.
- **Edge Cases or Potential Failure Types:** Model rate limits, API authentication failures, or markdown code-block wrapping in LLM responses.

##### Node Details: `OpenRouter Chat Model`
- **Type and Technical Role:** `@n8n/n8n-nodes-langchain.lmChatOpenRouter` — Provides the OpenRouter LLM integration configuration for the chain.
- **Configuration Choices:** Uses model `openai/gpt-4o-mini` with temperature set to `0.2` for deterministic output.
- **Key Expressions or Variables:** None.
- **Input and Output Connections:** 
  - Input: None (Credentials provider).
  - Output: Connected to `Qualify Inbound Lead (LLM)` via AI language model connection.
- **Version-specific Requirements:** Version 1.
- **Edge Cases or Potential Failure Types:** Invalid OpenRouter API key or insufficient account credits.

##### Node Details: `Parse AI JSON Response`
- **Type and Technical Role:** `n8n-nodes-base.code` (JavaScript execution node) — Sanitizes the raw LLM string output, extracts JSON, handles parsing failures safely, and merges normalized lead data with scoring results.
- **Configuration Choices:** Custom JS snippet parsing string outputs with fallback values (`score: 5`, `tier: 'warm'`) if JSON parsing throws an error.
- **Key Expressions or Variables:** Uses `$('Normalize Lead Payload').first().json` to retrieve original contact attributes alongside processed score, tier, summary, suggested reply, and `processed_at` timestamp.
- **Input and Output Connections:** 
  - Input: `Qualify Inbound Lead (LLM)`
  - Output: Connected to `Log Lead to Google Sheets`.
- **Version-specific Requirements:** Version 2.
- **Edge Cases or Potential Failure Types:** Malformed text from the LLM is intercepted by the `try...catch` block to prevent workflow crashes.

---

#### Block 3.1: Logging, Routing, and Response

- **Overview:** Appends the structured lead record to a Google Sheets document, evaluates whether the lead score meets the priority threshold, notifies the sales team via Gmail if applicable, and responds to the webhook caller.
- **Nodes Involved:**
  - `Log Lead to Google Sheets`
  - `Is High-Priority Lead?`
  - `Notify Sales via Gmail`
  - `Return Webhook Result`

##### Node Details: `Log Lead to Google Sheets`
- **Type and Technical Role:** `n8n-nodes-base.googleSheets` — Appends rows of structured lead data into a specified spreadsheet.
- **Configuration Choices:** Operation set to `append`, mapping mode set to `autoMapInputData`, targeting sheet name `Leads` and document ID `YOUR_GOOGLE_SHEET_ID`.
- **Key Expressions or Variables:** None (auto-maps incoming item properties).
- **Input and Output Connections:** 
  - Input: `Parse AI JSON Response`
  - Output: Connected to `Is High-Priority Lead?`.
- **Version-specific Requirements:** Version 4.5.
- **Edge Cases or Potential Failure Types:** Missing sheet named "Leads", incorrect Document ID, or Google OAuth2 token expiration.

##### Node Details: `Is High-Priority Lead?`
- **Type and Technical Role:** `n8n-nodes-base.if` (Conditional branching node) — Splits the workflow path based on the lead's intent score.
- **Configuration Choices:** Condition checks if `$json.score` is greater than or equal (`gte`) to `7`.
- **Key Expressions or Variables:** `={{ $json.score }}`
- **Input and Output Connections:** 
  - Input: `Log Lead to Google Sheets`
  - Output: 
    - True branch (`Index 0`): Connected to `Notify Sales via Gmail`.
    - False branch (`Index 1`): Connected to `Return Webhook Result`.
- **Version-specific Requirements:** Version 2.2.
- **Edge Cases or Potential Failure Types:** Loose type validation handles string/number discrepancies gracefully.

##### Node Details: `Notify Sales via Gmail`
- **Type and Technical Role:** `n8n-nodes-base.gmail` — Sends an email notification to the sales team for hot leads.
- **Configuration Choices:** Plain text email format (`emailType: 'text'`) targeting recipient `YOUR_SALES_EMAIL`.
- **Key Expressions or Variables:** 
  - Subject: `=Hot Lead ({{ $json.score }}/10): {{ $json.lead_name }} — {{ $json.lead_company }}`
  - Message body references lead name, email, company, score, tier, summary, and suggested reply.
- **Input and Output Connections:** 
  - Input: `Is High-Priority Lead?` (True branch).
  - Output: Connected to `Return Webhook Result`.
- **Version-specific Requirements:** Version 2.1.
- **Edge Cases or Potential Failure Types:** Invalid recipient address or Gmail OAuth2 authorization failures.

##### Node Details: `Return Webhook Result`
- **Type and Technical Role:** `n8n-nodes-base.respondToWebhook` — Returns an HTTP response payload back to the webhook invoker.
- **Configuration Choices:** Responds with JSON containing qualification status, score, tier, and summary.
- **Key Expressions or Variables:** 
  - Response body expression pulls metrics directly from `$('Parse AI JSON Response').item.json`.
- **Input and Output Connections:** 
  - Input: `Is High-Priority Lead?` (False branch) and `Notify Sales via Gmail` (True branch).
  - Output: None (Terminal node).
- **Version-specific Requirements:** Version 1.1.
- **Edge Cases or Potential Failure Types:** Responding after the webhook connection has timed out.

---

### 3. Summary Table

| Node Name | Node Type | Functional Role | Input Node(s) | Output Node(s) | Sticky Note |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Workflow Overview | n8n-nodes-base.stickyNote | Documentation & Setup Instructions | None | None | ### How it works<br>This workflow receives inbound lead submissions via webhook, standardizes the contact fields, and uses OpenRouter to score buyer intent from 1 to 10. It logs every inquiry to Google Sheets, alerts your sales inbox via Gmail when a high-priority lead (`score >= 7`) arrives, and returns a structured JSON response to the caller.<br><br>### Setup<br>1. **Webhook:** Copy the Production URL from **Inbound Lead Webhook** and send a `POST` JSON payload containing `name`, `email`, `company`, and `message`.<br>2. **OpenRouter:** Connect your OpenRouter API key in **OpenRouter Chat Model** (or swap in an **Ollama Chat Model** node for local execution).<br>3. **Google Sheets & Gmail:** Connect your Google credentials, replace `YOUR_GOOGLE_SHEET_ID` in **Log Lead to Google Sheets**, and replace `YOUR_SALES_EMAIL` with your sales inbox in **Notify Sales via Gmail**.<br><br>### Customization<br>Adjust the scoring rubric inside **Qualify Inbound Lead (LLM)** or change the priority threshold (`score >= 7`) in **Is High-Priority Lead?** to match your sales process. You can also trigger this webhook directly from MCP-compatible AI agents using [autafy-n8n-mcp](https://github.com/autafyai-code/autafy-n8n-mcp) or [AIDA by Autafy](https://autafy.ca). |
| Stage 1 Note | n8n-nodes-base.stickyNote | Stage Documentation | None | None | ## Intake and normalize<br>Accepts incoming POST webhook payloads and maps lead fields with safe fallback values. |
| Inbound Lead Webhook | n8n-nodes-base.webhook | HTTP POST webhook trigger | None | Normalize Lead Payload | ## Intake and normalize<br>Accepts incoming POST webhook payloads and maps lead fields with safe fallback values. |
| Normalize Lead Payload | n8n-nodes-base.set | Standardizes and maps inbound payload fields | Inbound Lead Webhook | Qualify Inbound Lead (LLM) | ## Intake and normalize<br>Accepts incoming POST webhook payloads and maps lead fields with safe fallback values. |
| Stage 2 Note | n8n-nodes-base.stickyNote | Stage Documentation | None | None | ## Score lead intent with AI<br>Evaluates buyer urgency with OpenRouter and parses the response into structured JSON fields. |
| Qualify Inbound Lead (LLM) | @n8n/n8n-nodes-langchain.chainLlm | Evaluates lead intent via LLM chain | Normalize Lead Payload, OpenRouter Chat Model | Parse AI JSON Response | ## Score lead intent with AI<br>Evaluates buyer urgency with OpenRouter and parses the response into structured JSON fields. |
| OpenRouter Chat Model | @n8n/n8n-nodes-langchain.lmChatOpenRouter | Provides OpenRouter LLM configuration | None | Qualify Inbound Lead (LLM) | ## Score lead intent with AI<br>Evaluates buyer urgency with OpenRouter and parses the response into structured JSON fields. |
| Parse AI JSON Response | n8n-nodes-base.code | Sanitizes and parses LLM JSON response | Qualify Inbound Lead (LLM) | Log Lead to Google Sheets | ## Score lead intent with AI<br>Evaluates buyer urgency with OpenRouter and parses the response into structured JSON fields. |
| Stage 3 Note | n8n-nodes-base.stickyNote | Stage Documentation | None | None | ## Log, alert, and respond<br>Appends every lead to Google Sheets, emails sales for hot leads, and returns JSON to the caller. |
| Log Lead to Google Sheets | n8n-nodes-base.googleSheets | Appends lead record to Google Sheets | Parse AI JSON Response | Is High-Priority Lead? | ## Log, alert, and respond<br>Appends every lead to Google Sheets, emails sales for hot leads, and returns JSON to the caller. |
| Is High-Priority Lead? | n8n-nodes-base.if | Routes workflow based on lead score | Log Lead to Google Sheets | Notify Sales via Gmail, Return Webhook Result | ## Log, alert, and respond<br>Appends every lead to Google Sheets, emails sales for hot leads, and returns JSON to the caller. |
| Notify Sales via Gmail | n8n-nodes-base.gmail | Sends high-priority alert email to sales | Is High-Priority Lead? | Return Webhook Result | ## Log, alert, and respond<br>Appends every lead to Google Sheets, emails sales for hot leads, and returns JSON to the caller. |
| Return Webhook Result | n8n-nodes-base.respondToWebhook | Returns structured JSON to caller | Is High-Priority Lead?, Notify Sales via Gmail | None | ## Log, alert, and respond<br>Appends every lead to Google Sheets, emails sales for hot leads, and returns JSON to the caller. |

---

### 4. Reproducing the Workflow from Scratch

1. **Create Webhook Trigger:**
   - Add a **Webhook** node (`Inbound Lead Webhook`).
   - Set HTTP Method to `POST`, Path to `qualify-lead`, and Response Mode to `Response Node`.

2. **Add Normalization Node:**
   - Add an **Edit Fields (Set)** node (`Normalize Lead Payload`).
   - Create string assignments with expressions:
     - `lead_name`: `={{ $json.body?.name || $json.name || 'Unknown Lead' }}`
     - `lead_email`: `={{ $json.body?.email || $json.email || '' }}`
     - `lead_company`: `={{ $json.body?.company || $json.company || 'Not provided' }}`
     - `lead_message`: `={{ $json.body?.message || $json.message || '' }}`
     - `lead_source`: `={{ $json.body?.source || $json.source || 'webhook' }}`
   - Connect `Inbound Lead Webhook` output to `Normalize Lead Payload`.

3. **Add AI Chain and Language Model:**
   - Add an **Advanced AI Basic LLM Chain** node (`Qualify Inbound Lead (LLM)`). Configure the prompt type to define a custom B2B sales qualification prompt requesting raw JSON keys (`score`, `tier`, `summary`, `suggested_reply`).
   - Add an **OpenRouter Chat Model** node (`OpenRouter Chat Model`). Set model to `openai/gpt-4o-mini`, temperature to `0.2`, and configure valid OpenRouter API credentials.
   - Connect the `OpenRouter Chat Model` output to the AI model input of `Qualify Inbound Lead (LLM)`.
   - Connect `Normalize Lead Payload` main output to `Qualify Inbound Lead (LLM)` main input.

4. **Add JSON Parser Code Node:**
   - Add a **Code** node (`Parse AI JSON Response`).
   - Insert JavaScript to strip markdown code blocks, parse JSON safely with fallback values, append timestamps, and merge with normalized lead data.
   - Connect `Qualify Inbound Lead (LLM)` output to `Parse AI JSON Response`.

5. **Configure Google Sheets Logging:**
   - Add a **Google Sheets** node (`Log Lead to Google Sheets`).
   - Set operation to `append`, mapping mode to `autoMapInputData`, Sheet Name to `Leads`, and Document ID to your spreadsheet ID (`YOUR_GOOGLE_SHEET_ID`). Configure valid Google Sheets OAuth2 credentials.
   - Connect `Parse AI JSON Response` output to `Log Lead to Google Sheets`.

6. **Add Conditional Router:**
   - Add an **If** node (`Is High-Priority Lead?`).
   - Configure condition: `{{ $json.score }}` greater than or equal to `7`.
   - Connect `Log Lead to Google Sheets` output to `Is High-Priority Lead?`.

7. **Configure Gmail Notification:**
   - Add a **Gmail** node (`Notify Sales via Gmail`).
   - Set recipient to your sales email (`YOUR_SALES_EMAIL`), email type to `text`, and configure subject and message expressions referencing lead properties. Configure valid Gmail OAuth2 credentials.
   - Connect `Is High-Priority Lead?` True branch (Index 0) to `Notify Sales via Gmail`.

8. **Add Webhook Response Node:**
   - Add a **Respond to Webhook** node (`Return Webhook Result`).
   - Set response body type to JSON and configure expression to return qualification status, score, tier, and summary.
   - Connect `Is High-Priority Lead?` False branch (Index 1) and `Notify Sales via Gmail` output to `Return Webhook Result`.

---

### 5. General Notes & Resources

| Note Content | Context or Link |
| :--- | :--- |
| Built by Autafy AI Automation | https://autafy.ca |
| Open-source MCP server integration for AI agents (AIDA, Claude Desktop, Cursor) | https://github.com/autafyai-code/autafy-n8n-mcp |