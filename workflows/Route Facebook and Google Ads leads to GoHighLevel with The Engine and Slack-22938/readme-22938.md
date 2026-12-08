Route Facebook and Google Ads leads to GoHighLevel with The Engine and Slack

https://n8nworkflows.xyz/workflows/route-facebook-and-google-ads-leads-to-gohighlevel-with-the-engine-and-slack-22938


# Route Facebook and Google Ads leads to GoHighLevel with The Engine and Slack

### 1. Workflow Overview

This workflow is designed to capture, normalize, qualify, and route inbound leads originating from Facebook Lead Ads, Google Ads lead forms, or custom website forms. Its core purpose is to maximize speed-to-lead by instantly validating contact data, using an AI sales agent to classify lead intent, enforcing business communication rules, and dispatching multi-channel actions (such as automated SMS, CRM synchronization, automated AI-driven phone calls, and team notifications).

The workflow's logic is structured into the following operational blocks:
- **1.1 Input Reception & Configuration:** Ingests incoming lead payloads from multiple advertising platforms and injects central operational settings (business profile, time zones, operating hours, and API integration endpoints).
- **1.2 Normalization & Validation:** Standardizes disparate payload schemas into a uniform data model, parses and validates phone numbers (E.164 format) and email addresses, and filters out spam or disposable communication channels.
- **1.3 AI Qualification & History Contextualization:** Leverages an OpenAI language model integrated with external tools (Google Sheets ledger lookup and SMS thread checking) to analyze intent, urgency, and lead fit, outputting a structured scoring verdict and initial drafted messages.
- **1.4 Guardrails, Time-Window Enforcement & Routing:** Validates AI outputs against strict safety constraints (removing links, prohibited pricing language, or broken placeholders), enforces business hours, and categorizes leads into specific routing paths (`hot`, `nurture`, `existing`, or `disqualified`).
- **1.5 Hot Lead Execution Engine:** Handles high-intent leads by optionally pausing for operating hours, upserting contacts into GoHighLevel to trigger automated AI phone calls, dispatching instant SMS follow-ups through The Engine API, and alerting the sales team via Slack.
- **1.6 Nurture & Alternate Routing:** Processes lower-intent leads by storing them in The Engine, sending tailored email follow-ups, or alerting staff regarding repeat/existing contacts without duplicating outbound texts.
- **1.7 Ledger Recording & Error Handling:** Appends every operational outcome, response duration, and workflow action to a persistent Google Sheets audit ledger, with automated fallback routing and Slack error notifications for failed execution steps.

---

### 2. Block-by-Block Analysis

#### 1.1 Input Reception & Configuration
- **Overview:** This block acts as the entry gateway for incoming leads from distinct marketing channels and sets global configuration parameters required across downstream tasks.
- **Nodes Involved:** 
  - `New Facebook Lead Ads lead`
  - `Website or Google Ads lead webhook`
  - `Lead settings`
- **Node Details:**
  - **New Facebook Lead Ads lead**
    - *Type & Role:* `n8n-nodes-base.facebookLeadAdsTrigger` (Trigger Node). Listens for newly submitted leads from designated Facebook Lead forms.
    - *Configuration:* Form selection and Page selection are set via dynamic lists.
    - *Key Expressions:* Uses internal webhook integration (`webhookId`).
    - *Connections:* Input: None (Entrypoint). Output: `Lead settings`.
    - *Edge Cases:* Meta API authentication failures or expired page access tokens.
  - **Website or Google Ads lead webhook**
    - *Type & Role:* `n8n-nodes-base.webhook` (Webhook Trigger Node). Accepts HTTP POST requests from Google Ads lead form webhooks or custom website forms.
    - *Configuration:* Path configured to `REPLACE-speed-to-lead-intake` using HTTP method `POST`.
    - *Connections:* Input: None (Entrypoint). Output: `Lead settings`.
    - *Edge Cases:* Malformed incoming JSON payloads or missing shared security keys.
  - **Lead settings**
    - *Type & Role:* `n8n-nodes-base.set` (Data Transformation / Parameter Assignment). Injects global configuration variables into the execution context.
    - *Configuration:* Assigns variables such as `business_name`, `business_context`, `timezone`, `contact_start_hour` (8), `contact_end_hour` (20), `hot_fit_threshold` (70), `use_ghl_for_ai_calls` (true), `ghl_location_id`, `engine_base_url`, `engine_user_id`, `fallback_sms`, `ledger_sheet_url`, `google_ads_webhook_key`, `sales_slack_channel`, and `alerts_slack_channel`.
    - *Connections:* Input: `New Facebook Lead Ads lead`, `Website or Google Ads lead webhook`. Output: `Normalize and validate lead`.
    - *Edge Cases:* Missing mandatory configuration keys or invalid data types in assignment fields.

---

#### 1.2 Normalization & Validation
- **Overview:** Standardizes varying data structures from multiple lead sources into a single uniform format, validates communication channels (phones and emails), and drops unauthorized webhooks or invalid entries.
- **Nodes Involved:**
  - `Normalize and validate lead`
  - `Has a usable phone or email?`
  - `Log rejected lead to ledger`
- **Node Details:**
  - **Normalize and validate lead**
    - *Type & Role:* `n8n-nodes-base.code` (JavaScript Execution Node). Parses incoming items, normalizes Facebook, Google Ads, or custom website structures, sanitizes phone numbers into E.164 format, validates emails against throwaway domain blacklists, and generates a unique `lead_key`.
    - *Configuration:* Executes custom JavaScript processing input arrays.
    - *Key Expressions:* References settings via `$('Lead settings').first().json`.
    - *Connections:* Input: `Lead settings`. Output: `Has a usable phone or email?`.
    - *Edge Cases:* Unrecognized webhook schemas or unexpected null values in name fields throwing execution errors.
  - **Has a usable phone or email?**
    - *Type & Role:* `n8n-nodes-base.if` (Conditional Router Node). Evaluates whether the lead possesses a valid phone number or a valid email address.
    - *Configuration:* Uses an `OR` combinator checking `{{ $json.phone_valid }}` and `{{ $json.email_valid }}`.
    - *Connections:* Input: `Normalize and validate lead`. Outputs: True branch goes to `Qualify lead and draft first message`; False branch goes to `Log rejected lead to ledger`.
    - *Edge Cases:* Loose type validation evaluating falsy string flags improperly.
  - **Log rejected lead to ledger**
    - *Type & Role:* `n8n-nodes-base.googleSheets` (Data Logging Node). Appends rejected leads lacking valid contact details to an audit sheet.
    - *Configuration:* Operation set to `append`. Document ID mapped to `ledger_sheet_url`. Error handling set to continue on error output with 3 maximum retries.
    - *Key Expressions:* Mapping values for email, phone, route (`rejected`), source, and campaign.
    - *Connections:* Input: `Has a usable phone or email?` (False output). Output: `Slack: alert on failed step` (on error).
    - *Edge Cases:* Google Sheets API rate limits or invalid Sheet ID references.

---

#### 1.3 AI Qualification & History Contextualization
- **Overview:** Utilizes an AI agent powered by OpenAI, equipped with tools to check historical spreadsheets and existing SMS threads, to evaluate lead intent, urgency, and product fit.
- **Nodes Involved:**
  - `Qualify lead and draft first message`
  - `OpenAI chat model`
  - `Look up lead history`
  - `Read SMS thread (The Engine)`
  - `Qualification schema`
- **Node Details:**
  - **Qualify lead and draft first message**
    - *Type & Role:* `@n8n/n8n-nodes-langchain.agent` (LangChain AI Agent Node). Orchestrates AI tool calls and system prompts to analyze lead data.
    - *Configuration:* Prompt type set to define, max iterations set to 5. System message injects business context and step instructions. Error handling set to continue on error output.
    - *Key Expressions:* Dynamic prompt string incorporating lead details, name, phone, email, source, and form answers.
    - *Connections:* Inputs: `Has a usable phone or email?`, `OpenAI chat model`, `Look up lead history`, `Read SMS thread (The Engine)`, `Qualification schema`. Outputs: Main output links to `Apply guardrails and pick route`; Error output links to `Fallback rule-based qualification`.
    - *Edge Cases:* LLM API timeouts, rate limits, or failure to match the expected JSON output schema.
  - **OpenAI chat model**
    - *Type & Role:* `@n8n/n8n-nodes-langchain.lmChatOpenAi` (Language Model Sub-Node). Provides the underlying LLM engine for the AI agent.
    - *Configuration:* Model set to `gpt-4.1-mini`, temperature set to `0.2`.
    - *Connections:* Output: Connected to `Qualify lead and draft first message` via AI language model connection.
    - *Edge Cases:* OpenAI API credential invalidation or model deprecation.
  - **Look up lead history**
    - *Type & Role:* `n8n-nodes-base.googleSheetsTool` (AI Tool Sub-Node). Allows the AI agent to query historical spreadsheet entries for repeat inquiries.
    - *Configuration:* Uses filter UI matching `lead_key` against the value returned by the AI (`$fromAI`). Document ID references `ledger_sheet_url`.
    - *Connections:* Output: Connected to `Qualify lead and draft first message` via AI tool connection.
    - *Edge Cases:* Empty search results or spreadsheet connection drops.
  - **Read SMS thread (The Engine)**
    - *Type & Role:* `n8n-nodes-base.httpRequestTool` (AI Tool Sub-Node). Exposes an HTTP tool for the AI agent to retrieve existing SMS conversation histories from The Engine.
    - *Configuration:* URL targets `{{ $('Lead settings').first().json.engine_base_url }}/api/public/sms`. Uses generic HTTP Header Auth (`X-API-Key`). Response configured with `neverError: true`.
    - *Key Expressions:* Query parameter `phone` populated via `$fromAI`.
    - *Connections:* Output: Connected to `Qualify lead and draft first message` via AI tool connection.
    - *Edge Cases:* Engine API downtime returning HTTP 404/500 errors.
  - **Qualification schema**
    - *Type & Role:* `@n8n/n8n-nodes-langchain.outputParserStructured` (Output Parser Sub-Node). Enforces a rigid JSON schema on the AI agent's response.
    - *Configuration:* Manual schema type defining properties for `intent`, `urgency`, `fit_score`, `is_repeat_contact`, `summary`, `reasons`, `first_sms`, `email_subject`, and `email_body`.
    - *Connections:* Output: Connected to `Qualify lead and draft first message` via AI output parser connection.
    - *Edge Cases:* Agent response generating malformed JSON failing schema validation.

---

#### 1.4 Guardrails, Time-Window Enforcement & Routing
- **Overview:** Sanitizes AI-generated outputs against safety guardrails, applies fallback scoring if the AI step failed, calculates operating time windows, and routes leads according to their classification.
- **Nodes Involved:**
  - `Fallback rule-based qualification`
  - `Apply guardrails and pick route`
  - `Route by AI verdict`
- **Node Details:**
  - **Fallback rule-based qualification**
    - *Type & Role:* `n8n-nodes-base.code` (JavaScript Execution Node). Computes a deterministic fallback qualification score when the primary AI agent fails.
    - *Configuration:* Executes custom fallback mapping script.
    - *Connections:* Input: `Qualify lead and draft first message` (Error output). Output: `Apply guardrails and pick route`.
    - *Edge Cases:* Missing reference properties from upstream nodes.
  - **Apply guardrails and pick route**
    - *Type & Role:* `n8n-nodes-base.code` (JavaScript Execution Node). Merges AI verdicts, checks message safety (stripping unauthorized links, prices, or placeholders), appends opt-out language, evaluates timezone-adjusted business hours, and determines the target lead route.
    - *Configuration:* Mode set to run once for each item.
    - *Key Expressions:* References configuration parameters, current timestamps via `DateTime.now()`, and evaluation thresholds.
    - *Connections:* Input: `Qualify lead and draft first message` (Main output) or `Fallback rule-based qualification`. Output: `Route by AI verdict`.
    - *Edge Cases:* Invalid timezone strings causing `DateTime` parsing errors.
  - **Route by AI verdict**
    - *Type & Role:* `n8n-nodes-base.switch` (Switch Router Node). Directs workflow execution based on the calculated lead route string.
    - *Configuration:* Rules define four output keys: `Hot`, `Nurture`, `Existing or repeat`, and `Disqualified`.
    - *Key Expressions:* Evaluates `{{ $json.route }}`.
    - *Connections:* Input: `Apply guardrails and pick route`. Outputs: 
      - Output 0 (`Hot`) -> `Inside contact hours?`
      - Output 1 (`Nurture`) -> `Nurture lead has a valid phone?`
      - Output 2 (`Existing or repeat`) -> `Slack: existing or repeat contact`
      - Output 3 (`Disqualified`) -> `Build ledger row`

---

#### 1.5 Hot Lead Execution Engine
- **Overview:** Processes high-intent leads by checking operating hours (waiting until opening if necessary), syncing contacts to GoHighLevel to initiate AI calls, dispatching instant SMS messages through The Engine, and notifying the sales team on Slack.
- **Nodes Involved:**
  - `Inside contact hours?`
  - `Wait until contact hours open`
  - `Start AI call through GoHighLevel?`
  - `Upsert hot contact in GoHighLevel`
  - `Create hot lead in The Engine`
  - `Send AI-drafted SMS (The Engine)`
  - `Slack: hot lead with AI summary`
- **Node Details:**
  - **Inside contact hours?**
    - *Type & Role:* `n8n-nodes-base.if` (Conditional Router Node). Checks if the current time falls within active business contact hours.
    - *Configuration:* Evaluates `{{ $json.in_contact_hours }}`.
    - *Connections:* Input: `Route by AI verdict` (Hot output). Outputs: True branch goes to `Start AI call through GoHighLevel?`; False branch goes to `Wait until contact hours open`.
    - *Edge Cases:* Boolean evaluation type mismatches.
  - **Wait until contact hours open**
    - *Type & Role:* `n8n-nodes-base.wait` (Wait Node). Pauses workflow execution until the next scheduled business start hour.
    - *Configuration:* Resume set to specific time using expression `{{ $json.next_contact_at }}`.
    - *Connections:* Input: `Inside contact hours?` (False output). Output: `Start AI call through GoHighLevel?`.
    - *Edge Cases:* Expired ISO date strings causing immediate resumption or infinite delays.
  - **Start AI call through GoHighLevel?**
    - *Type & Role:* `n8n-nodes-base.if` (Conditional Router Node). Determines whether to route the lead through GoHighLevel or directly into The Engine.
    - *Configuration:* Evaluates `{{ $('Lead settings').first().json.use_ghl_for_ai_calls }}`.
    - *Connections:* Input: `Inside contact hours?` (True output) or `Wait until contact hours open`. Outputs: True branch goes to `Upsert hot contact in GoHighLevel`; False branch goes to `Create hot lead in The Engine`.
    - *Edge Cases:* Unconfigured settings yielding undefined evaluation.
  - **Upsert hot contact in GoHighLevel**
    - *Type & Role:* `n8n-nodes-base.httpRequest` (HTTP Request Node). Synchronizes contact data with GoHighLevel to trigger automated AI phone calls.
    - *Configuration:* POST request to `https://services.leadconnectorhq.com/contacts/upsert`. Headers include version `2021-07-28` and generic HTTP Header Auth (`Bearer <token>`). Retries on fail set to 3 times. Error handling set to continue on error output.
    - *Key Expressions:* JSON body maps location ID, names, email, phone, source, and generated tags (`the-engine`, `ai-hot-lead`, intent).
    - *Connections:* Input: `Start AI call through GoHighLevel?` (True output). Outputs: Main output goes to `Send AI-drafted SMS (The Engine)`; Error output goes to `Slack: alert on failed step`.
    - *Edge Cases:* GoHighLevel API rate limiting, token expiration, or invalid location IDs.
  - **Create hot lead in The Engine**
    - *Type & Role:* `n8n-nodes-base.httpRequest` (HTTP Request Node). Creates a lead directly in The Engine if GoHighLevel integration is disabled.
    - *Configuration:* POST request to `{{ $('Lead settings').first().json.engine_base_url }}/api/webhooks/.../create-lead`. Uses generic HTTP Header Auth. Retries on fail set to 3. Error handling set to continue on error output.
    - *Key Expressions:* JSON body populates lead metadata and AI summary notes.
    - *Connections:* Input: `Start AI call through GoHighLevel?` (False output). Outputs: Main output goes to `Send AI-drafted SMS (The Engine)`; Error output goes to `Slack: alert on failed step`.
    - *Edge Cases:* Engine webhook authentication errors or payload schema mismatches.
  - **Send AI-drafted SMS (The Engine)**
    - *Type & Role:* `n8n-nodes-base.httpRequest` (HTTP Request Node). Dispatches the AI-drafted SMS message to the lead via The Engine messaging API.
    - *Configuration:* POST request to `{{ $('Lead settings').first().json.engine_base_url }}/api/public/messages/send`. Uses generic HTTP Header Auth. Retries on fail set to 3. Error handling set to continue on error output.
    - *Key Expressions:* JSON body contains type (`sms`), recipient phone, content (`first_sms`), and company name.
    - *Connections:* Input: `Upsert hot contact in GoHighLevel` or `Create hot lead in The Engine`. Outputs: Main output goes to `Slack: hot lead with AI summary`; Error output goes to `Slack: alert on failed step`.
    - *Edge Cases:* Invalid phone number formats rejected by carrier gateways or API key permission limits.
  - **Slack: hot lead with AI summary**
    - *Type & Role:* `n8n-nodes-base.slack` (Notification Node). Posts a rich-formatted alert to the sales channel detailing the hot lead.
    - *Configuration:* Select channel by name (`{{ $('Lead settings').first().json.sales_slack_channel }}`). Error handling set to continue regular output.
    - *Key Expressions:* Formatted text block displaying lead name, phone, fit score, urgency, AI summary, reasons, and initial SMS content.
    - *Connections:* Input: `Send AI-drafted SMS (The Engine)`. Output: `Build ledger row`.
    - *Edge Cases:* Slack API rate limits or missing bot channel permissions.

---

#### 1.6 Nurture & Alternate Routing
- **Overview:** Handles nurturing workflows for lower-intent leads, storing them in paused states within The Engine and sending personalized email follow-ups, or alerting staff regarding existing/repeat contacts.
- **Nodes Involved:**
  - `Nurture lead has a valid phone?`
  - `Save nurture lead in The Engine`
  - `Nurture lead has an email?`
  - `Email AI-drafted follow-up (The Engine)`
  - `Slack: existing or repeat contact`
- **Node Details:**
  - **Nurture lead has a valid phone?**
    - *Type & Role:* `n8n-nodes-base.if` (Conditional Router Node). Checks if a nurture lead possesses a valid phone number.
    - *Configuration:* Evaluates `{{ $json.phone_valid }}`.
    - *Connections:* Input: `Route by AI verdict` (Nurture output). Outputs: True branch goes to `Save nurture lead in The Engine`; False branch goes to `Nurture lead has an email?`.
    - *Edge Cases:* Loose type evaluation.
  - **Save nurture lead in The Engine**
    - *Type & Role:* `n8n-nodes-base.httpRequest` (HTTP Request Node). Stores the nurture lead in The Engine in a paused state.
    - *Configuration:* POST request to create-lead endpoint using generic HTTP Header Auth. Retries on fail set to 3. Error handling set to continue on error output.
    - *Key Expressions:* JSON payload includes name, phone, email, source, and AI nurture notes.
    - *Connections:* Input: `Nurture lead has a valid phone?` (True output). Outputs: Main output goes to `Nurture lead has an email?`; Error output goes to `Slack: alert on failed step`.
    - *Edge Cases:* API connectivity drops or authentication failure.
  - **Nurture lead has an email?**
    - *Type & Role:* `n8n-nodes-base.if` (Conditional Router Node). Verifies if a valid email address is present for email follow-up.
    - *Configuration:* Evaluates `{{ $('Apply guardrails and pick route').item.json.email_valid }}`.
    - *Connections:* Input: `Nurture lead has a valid phone?` (False output) or `Save nurture lead in The Engine`. Outputs: True branch goes to `Email AI-drafted follow-up (The Engine)`; False branch goes to `Build ledger row`.
    - *Edge Cases:* Undefined property evaluation.
  - **Email AI-drafted follow-up (The Engine)**
    - *Type & Role:* `n8n-nodes-base.httpRequest` (HTTP Request Node). Sends the AI-drafted email follow-up through The Engine API.
    - *Configuration:* POST request to messages/send endpoint using generic HTTP Header Auth. Retries on fail set to 3. Error handling set to continue on error output.
    - *Key Expressions:* JSON body specifies type (`email`), email address, subject, content, and company name.
    - *Connections:* Input: `Nurture lead has an email?` (True output). Outputs: Main output goes to `Build ledger row`; Error output goes to `Slack: alert on failed step`.
    - *Edge Cases:* Invalid email formatting or SMTP routing errors handled by The Engine.
  - **Slack: existing or repeat contact**
    - *Type & Role:* `n8n-nodes-base.slack` (Notification Node). Notifies the sales channel when an existing customer or repeat contact submits a form, preventing duplicate text messaging.
    - *Configuration:* Channel selected by name (`sales_slack_channel`). Error handling set to continue regular output.
    - *Key Expressions:* Message template includes lead details, summary, and suggested reply text.
    - *Connections:* Input: `Route by AI verdict` (Existing or repeat output). Output: `Build ledger row`.
    - *Edge Cases:* Slack API communication errors.

---

#### 1.7 Ledger Recording & Error Handling
- **Overview:** Appends the complete execution audit trail, timing metrics, and action history into a Google Sheets ledger, and captures runtime errors to notify administrators via Slack.
- **Nodes Involved:**
  - `Build ledger row`
  - `Append to lead history ledger`
  - `Slack: alert on failed step`
- **Node Details:**
  - **Build ledger row**
    - *Type & Role:* `n8n-nodes-base.set` (Data Transformation Node). Constructs a comprehensive audit object summarizing the lead processing results.
    - *Configuration:* Assigns fields for `logged_at`, `received_at`, `lead_key`, `source`, `campaign`, `full_name`, `phone`, `email`, `intent`, `urgency`, `fit_score`, `route`, `summary`, `first_message`, `ai_fallback`, `last_action`, and `seconds_to_action`.
    - *Key Expressions:* Calculates elapsed seconds using `Math.round(($now.toMillis() - DateTime.fromISO(...).toMillis()) / 1000)`.
    - *Connections:* Input: `Slack: hot lead with AI summary`, `Nurture lead has an email?` (False output), `Email AI-drafted follow-up (The Engine)`, `Slack: existing or repeat contact`, or `Route by AI verdict` (Disqualified output). Output: `Append to lead history ledger`.
    - *Edge Cases:* Missing reference context from skipped branching paths.
  - **Append to lead history ledger**
    - *Type & Role:* `n8n-nodes-base.googleSheets` (Data Logging Node). Appends the constructed ledger row to the Google Sheets tracking audit log.
    - *Configuration:* Operation set to `append`, mapping mode set to auto-map input data. Document ID references `ledger_sheet_url`. Retries set to 3. Error handling set to continue on error output.
    - *Connections:* Input: `Build ledger row`. Outputs: Main output leads nowhere (terminal node); Error output leads to `Slack: alert on failed step`.
    - *Edge Cases:* Google Sheets API rate limits, schema column mismatches, or permission revocations.
  - **Slack: alert on failed step**
    - *Type & Role:* `n8n-nodes-base.slack` (Notification Node). Broadcasts operational failure details to an internal automation monitoring channel.
    - *Configuration:* Channel selected by name (`alerts_slack_channel`). Error handling set to continue regular output.
    - *Key Expressions:* Formats error messages, failing node names, and lead identifiers.
    - *Connections:* Inputs: Error outputs from `Log rejected lead to ledger`, `Upsert hot contact in GoHighLevel`, `Create hot lead in The Engine`, `Send AI-drafted SMS (The Engine)`, `Save nurture lead in The Engine`, `Email AI-drafted follow-up (The Engine)`, and `Append to lead history ledger`. Output: None (Terminal error handler).
    - *Edge Cases:* Slack API unavailability during critical failure events.

---

### 3. Summary Table

| Node Name | Node Type | Functional Role | Input Node(s) | Output Node(s) | Sticky Note |
| :--- | :--- | :--- | :--- | :--- | :--- |
| New Facebook Lead Ads lead | `facebookLeadAdsTrigger` | Triggers workflow on new Facebook Lead Ads submission | None (Trigger) | Lead settings | ## 1. Capture leads<br>Three sources share one webhook or trigger. Edit your business facts, contact hours and routing threshold in **Lead settings**. |
| Website or Google Ads lead webhook | `webhook` | Ingests website and Google Ads lead webhooks | None (Trigger) | Lead settings | ## 1. Capture leads<br>Three sources share one webhook or trigger. Edit your business facts, contact hours and routing threshold in **Lead settings**. |
| Lead settings | `set` | Assigns global configuration variables | New Facebook Lead Ads lead, Website or Google Ads lead webhook | Normalize and validate lead | ## 1. Capture leads<br>Three sources share one webhook or trigger. Edit your business facts, contact hours and routing threshold in **Lead settings**. |
| Normalize and validate lead | `code` | Normalizes payloads and sanitizes phones/emails | Lead settings | Has a usable phone or email? | ## 2. Clean and gate<br>One lead shape for every source. Unknown Google Ads senders are dropped; leads with no usable phone or email are logged as rejected. |
| Has a usable phone or email? | `if` | Gates leads based on contact validity | Normalize and validate lead | Qualify lead and draft first message, Log rejected lead to ledger | ## 2. Clean and gate<br>One lead shape for every source. Unknown Google Ads senders are dropped; leads with no usable phone or email are logged as rejected. |
| Log rejected lead to ledger | `googleSheets` | Logs invalid leads to audit sheet | Has a usable phone or email? | Slack: alert on failed step (Error) | ## 2. Clean and gate<br>One lead shape for every source. Unknown Google Ads senders are dropped; leads with no usable phone or email are logged as rejected. |
| Qualify lead and draft first message | `agent` | AI agent analyzing lead intent and drafting messages | Has a usable phone or email?, OpenAI chat model, Look up lead history, Read SMS thread (The Engine), Qualification schema | Apply guardrails and pick route, Fallback rule-based qualification (Error) | ## 3. AI qualification agent<br>The agent reads the lead ledger and The Engine SMS thread, then returns a structured verdict and drafted messages. If it fails, fallback rules take over. |
| OpenAI chat model | `lmChatOpenAi` | LLM engine for qualification agent | None (Sub-node) | Qualify lead and draft first message | ## 3. AI qualification agent<br>The agent reads the lead ledger and The Engine SMS thread, then returns a structured verdict and drafted messages. If it fails, fallback rules take over. |
| Look up lead history | `googleSheetsTool` | AI tool querying spreadsheet history | None (Sub-node) | Qualify lead and draft first message | ## 3. AI qualification agent<br>The agent reads the lead ledger and The Engine SMS thread, then returns a structured verdict and drafted messages. If it fails, fallback rules take over. |
| Read SMS thread (The Engine) | `httpRequestTool` | AI tool fetching SMS thread from The Engine | None (Sub-node) | Qualify lead and draft first message | ## 3. AI qualification agent<br>The agent reads the lead ledger and The Engine SMS thread, then returns a structured verdict and drafted messages. If it fails, fallback rules take over. |
| Qualification schema | `outputParserStructured` | Enforces JSON output schema for AI agent | None (Sub-node) | Qualify lead and draft first message | ## 3. AI qualification agent<br>The agent reads the lead ledger and The Engine SMS thread, then returns a structured verdict and drafted messages. If it fails, fallback rules take over. |
| Fallback rule-based qualification | `code` | Provides deterministic fallback scoring on AI failure | Qualify lead and draft first message (Error) | Apply guardrails and pick route | ## 3. AI qualification agent<br>The agent reads the lead ledger and The Engine SMS thread, then returns a structured verdict and drafted messages. If it fails, fallback rules take over. |
| Apply guardrails and pick route | `code` | Applies message guardrails and determines routing | Qualify lead and draft first message, Fallback rule-based qualification | Route by AI verdict | ## 4. Guardrails and routing<br>Unsafe AI drafts are replaced, opt-out text added and contact hours checked before the lead is routed. |
| Route by AI verdict | `switch` | Routes leads based on classification | Apply guardrails and pick route | Inside contact hours?, Nurture lead has a valid phone?, Slack: existing or repeat contact, Build ledger row | ## 4. Guardrails and routing<br>Unsafe AI drafts are replaced, opt-out text added and contact hours checked before the lead is routed. |
| Inside contact hours? | `if` | Checks active operating hours | Route by AI verdict (Hot) | Start AI call through GoHighLevel?, Wait until contact hours open | ## 5. Hot leads: AI call and instant text<br>Outside contact hours the lead waits for the next window. GoHighLevel sync starts The Engine's AI call. |
| Wait until contact hours open | `wait` | Pauses execution until operating hours resume | Inside contact hours? (False) | Start AI call through GoHighLevel? | ## 5. Hot leads: AI call and instant text<br>Outside contact hours the lead waits for the next window. GoHighLevel sync starts The Engine's AI call. |
| Start AI call through GoHighLevel? | `if` | Selects between GoHighLevel and Engine integration | Inside contact hours? (True), Wait until contact hours open | Upsert hot contact in GoHighLevel, Create hot lead in The Engine | ## 5. Hot leads: AI call and instant text<br>Outside contact hours the lead waits for the next window. GoHighLevel sync starts The Engine's AI call. |
| Upsert hot contact in GoHighLevel | `httpRequest` | Syncs contact to GoHighLevel to trigger AI call | Start AI call through GoHighLevel? (True) | Send AI-drafted SMS (The Engine), Slack: alert on failed step (Error) | ## 5. Hot leads: AI call and instant text<br>Outside contact hours the lead waits for the next window. GoHighLevel sync starts The Engine's AI call. |
| Create hot lead in The Engine | `httpRequest` | Creates hot lead directly in The Engine | Start AI call through GoHighLevel? (False) | Send AI-drafted SMS (The Engine), Slack: alert on failed step (Error) | ## 5. Hot leads: AI call and instant text<br>Outside contact hours the lead waits for the next window. GoHighLevel sync starts The Engine's AI call. |
| Send AI-drafted SMS (The Engine) | `httpRequest` | Sends instant SMS via The Engine API | Upsert hot contact in GoHighLevel, Create hot lead in The Engine | Slack: hot lead with AI summary, Slack: alert on failed step (Error) | ## 5. Hot leads: AI call and instant text<br>Outside contact hours the lead waits for the next window. GoHighLevel sync starts The Engine's AI call. |
| Slack: hot lead with AI summary | `slack` | Alerts sales team on Slack regarding hot lead | Send AI-drafted SMS (The Engine) | Build ledger row | ## 5. Hot leads: AI call and instant text<br>Outside contact hours the lead waits for the next window. GoHighLevel sync starts The Engine's AI call. |
| Nurture lead has a valid phone? | `if` | Checks if nurture lead has phone number | Route by AI verdict (Nurture) | Save nurture lead in The Engine, Nurture lead has an email? | ## 6. Nurture leads<br>Saved paused in The Engine (needs a phone) and emailed the AI-drafted follow-up. |
| Save nurture lead in The Engine | `httpRequest` | Saves nurture lead paused in The Engine | Nurture lead has a valid phone? (True) | Nurture lead has an email?, Slack: alert on failed step (Error) | ## 6. Nurture leads<br>Saved paused in The Engine (needs a phone) and emailed the AI-drafted follow-up. |
| Nurture lead has an email? | `if` | Checks if nurture lead has valid email | Nurture lead has a valid phone? (False), Save nurture lead in The Engine | Email AI-drafted follow-up (The Engine), Build ledger row | ## 6. Nurture leads<br>Saved paused in The Engine (needs a phone) and emailed the AI-drafted follow-up. |
| Email AI-drafted follow-up (The Engine) | `httpRequest` | Sends AI-drafted email via The Engine | Nurture lead has an email? (True) | Build ledger row, Slack: alert on failed step (Error) | ## 6. Nurture leads<br>Saved paused in The Engine (needs a phone) and emailed the AI-drafted follow-up. |
| Slack: existing or repeat contact | `slack` | Alerts team regarding existing/repeat contact | Route by AI verdict (Existing or repeat) | Build ledger row | ## 7. Existing, repeat and disqualified<br>Known contacts go to Slack with a suggested reply instead of an automatic text. Disqualified leads are only logged. |
| Build ledger row | `set` | Constructs audit ledger payload object | Slack: hot lead with AI summary, Nurture lead has an email? (False), Email AI-drafted follow-up (The Engine), Slack: existing or repeat contact, Route by AI verdict (Disqualified) | Append to lead history ledger | ## 8. Lead history ledger<br>Every outcome is appended with the last action and seconds to action. The agent reads this sheet on the next inquiry. |
| Append to lead history ledger | `googleSheets` | Appends audit row to Google Sheets | Build ledger row | Slack: alert on failed step (Error) | ## 8. Lead history ledger<br>Every outcome is appended with the last action and seconds to action. The agent reads this sheet on the next inquiry. |
| Slack: alert on failed step | `slack` | Broadcasts workflow execution errors to Slack | Log rejected lead to ledger, Upsert hot contact in GoHighLevel, Create hot lead in The Engine, Send AI-drafted SMS (The Engine), Save nurture lead in The Engine, Email AI-drafted follow-up (The Engine), Append to lead history ledger (Errors) | None (Terminal) | ## 9. Failure alerts<br>API and Sheets steps retry 3 times, then post the step and error here. |

---

### 4. Reproducing the Workflow from Scratch

Follow these step-by-step instructions to rebuild the workflow manually in n8n:

1. **Create Trigger Nodes:**
   - Create a **Facebook Lead Ads Trigger** node named `New Facebook Lead Ads lead`. Configure form and page lists as needed. Set credentials for Facebook Lead Ads.
   - Create a **Webhook** node named `Website or Google Ads lead webhook`. Set method to `POST` and path to `REPLACE-speed-to-lead-intake`.

2. **Create Configuration Node:**
   - Create a **Set (Edit Fields)** node named `Lead settings`.
   - Add assignments for business identity, timezone, operating hours (`contact_start_hour` = 8, `contact_end_hour` = 20), thresholds (`hot_fit_threshold` = 70), integration toggles (`use_ghl_for_ai_calls` = true), GoHighLevel location ID, Engine base URL (`https://sales.theengine.dev`), Engine user ID, fallback SMS template, ledger spreadsheet URL, Google Ads webhook key, and Slack channel names (`#new-leads`, `#automation-alerts`).
   - Connect both `New Facebook Lead Ads lead` and `Website or Google Ads lead webhook` into `Lead settings`.

3. **Create Normalization & Validation Nodes:**
   - Create a **Code** node named `Normalize and validate lead`. Insert JavaScript code to normalize payloads, parse US/Canada phone numbers into E.164 format, validate emails against throwaway domains, and assign a unique `lead_key`. Connect `Lead settings` to this node.
   - Create an **If** node named `Has a usable phone or email?`. Set condition combinator to `OR` checking `{{ $json.phone_valid }}` and `{{ $json.email_valid }}`. Connect `Normalize and validate lead` to it.
   - Create a Google Sheets node named `Log rejected lead to ledger`. Set operation to `append`, document ID to ledger sheet URL, and error handling to continue on error output with 3 retries. Connect the False output of `Has a usable phone or email?` to this node.

4. **Create AI Qualification Agent & Sub-Nodes:**
   - Create an **AI Agent** node named `Qualify lead and draft first message`. Set prompt type to define, max iterations to 5, and supply the system message defining qualification rules, intent classification, urgency, fit score, and message drafting. Connect the True output of `Has a usable phone or email?` to this node.
   - Create an **OpenAI Chat Model** sub-node (`gpt-4.1-mini`, temperature `0.2`) and connect its output to the AI Agent's language model input.
   - Create a **Google Sheets Tool** sub-node named `Look up lead history`. Configure lookup filter on `lead_key` using `$fromAI`. Connect to the AI Agent's tool input.
   - Create an **HTTP Request Tool** sub-node named `Read SMS thread (The Engine)`. Set URL to `{{ $('Lead settings').first().json.engine_base_url }}/api/public/sms` with generic HTTP Header Auth (`X-API-Key`) and query parameter `phone`. Connect to the AI Agent's tool input.
   - Create a **Structured Output Parser** sub-node named `Qualification schema`. Provide the manual JSON schema defining properties for `intent`, `urgency`, `fit_score`, `is_repeat_contact`, `summary`, `reasons`, `first_sms`, `email_subject`, and `email_body`. Connect to the AI Agent's output parser input.

5. **Create Fallback & Guardrail Nodes:**
   - Create a **Code** node named `Fallback rule-based qualification`. Insert JavaScript returning default fallback scoring and empty messages if the AI agent fails. Connect the error output of `Qualify lead and draft first message` to this node.
   - Create a **Code** node named `Apply guardrails and pick route`. Insert JavaScript to enforce message safety constraints, replace unauthorized tokens or pricing language, evaluate business hours in the configured timezone, and determine the route (`hot`, `nurture`, `existing`, `disqualified`). Connect the main output of `Qualify lead and draft first message` and the output of `Fallback rule-based qualification` to this node.
   - Create a **Switch** node named `Route by AI verdict`. Configure four routing rules matching `{{ $json.route }}` against `hot`, `nurture`, `existing`, and `disqualified`. Connect `Apply guardrails and pick route` to this node.

6. **Create Hot Lead Execution Nodes:**
   - Create an **If** node named `Inside contact hours?` checking `{{ $json.in_contact_hours }}`. Connect the `Hot` output of `Route by AI verdict` here.
   - Create a **Wait** node named `Wait until contact hours open` set to resume at `{{ $json.next_contact_at }}`. Connect the False output of `Inside contact hours?` here.
   - Create an **If** node named `Start AI call through GoHighLevel?` checking `{{ $('Lead settings').first().json.use_ghl_for_ai_calls }}`. Connect the True output of `Inside contact hours?` and the output of `Wait until contact hours open` here.
   - Create an **HTTP Request** node named `Upsert hot contact in GoHighLevel`. Set URL to `https://services.leadconnectorhq.com/contacts/upsert`, method `POST`, headers (`Version: 2021-07-28`, Header Auth Bearer token), and JSON body mapping contact fields and tags. Set 3 retries and continue on error. Connect the True output of `Start AI call through GoHighLevel?` here.
   - Create an **HTTP Request** node named `Create hot lead in The Engine`. Set URL to Engine create-lead endpoint, method `POST`, generic HTTP Header Auth (`X-API-Key`), and JSON body. Set 3 retries and continue on error. Connect the False output of `Start AI call through GoHighLevel?` here.
   - Create an **HTTP Request** node named `Send AI-drafted SMS (The Engine)`. Set URL to Engine messages/send endpoint, method `POST`, generic HTTP Header Auth, and JSON body sending `first_sms`. Set 3 retries and continue on error. Connect both `Upsert hot contact in GoHighLevel` and `Create hot lead in The Engine` to this node.
   - Create a **Slack** node named `Slack: hot lead with AI summary`. Select channel by name (`sales_slack_channel`) and provide formatted alert text. Connect the main output of `Send AI-drafted SMS (The Engine)` here.

7. **Create Nurture & Alternate Routing Nodes:**
   - Create an **If** node named `Nurture lead has a valid phone?` checking `{{ $json.phone_valid }}`. Connect the `Nurture` output of `Route by AI verdict` here.
   - Create an **HTTP Request** node named `Save nurture lead in The Engine`. Set URL to Engine create-lead endpoint, method `POST`, generic HTTP Header Auth, and JSON body. Set 3 retries and continue on error. Connect the True output of `Nurture lead has a valid phone?` here.
   - Create an **If** node named `Nurture lead has an email?` checking `{{ $('Apply guardrails and pick route').item.json.email_valid }}`. Connect the False output of `Nurture lead has a valid phone?` and the output of `Save nurture lead in The Engine` here.
   - Create an **HTTP Request** node named `Email AI-drafted follow-up (The Engine)`. Set URL to Engine messages/send endpoint, method `POST`, generic HTTP Header Auth, and JSON body sending email content. Set 3 retries and continue on error. Connect the True output of `Nurture lead has an email?` here.
   - Create a **Slack** node named `Slack: existing or repeat contact`. Select channel by name (`sales_slack_channel`) and set alert text. Connect the `Existing or repeat` output of `Route by AI verdict` here.

8. **Create Ledger & Error Handling Nodes:**
   - Create a **Set (Edit Fields)** node named `Build ledger row`. Assign fields for execution audit metadata, timestamps, lead keys, intents, routing results, and elapsed seconds calculation. Connect outputs from `Slack: hot lead with AI summary`, `Nurture lead has an email?` (False branch), `Email AI-drafted follow-up (The Engine)`, `Slack: existing or repeat contact`, and the `Disqualified` output of `Route by AI verdict` to this node.
   - Create a Google Sheets node named `Append to lead history ledger`. Set operation to `append`, mapping mode to auto-map input data, document ID to ledger sheet URL, 3 retries, and continue on error output. Connect `Build ledger row` to this node.
   - Create a **Slack** node named `Slack: alert on failed step`. Select channel by name (`alerts_slack_channel`) and format error reporting text. Connect error outputs from `Log rejected lead to ledger`, `Upsert hot contact in GoHighLevel`, `Create hot lead in The Engine`, `Send AI-drafted SMS (The Engine)`, `Save nurture lead in The Engine`, `Email AI-drafted follow-up (The Engine)`, and `Append to lead history ledger` to this node.

9. **Credentials Setup:**
   - Configure **Facebook Lead Ads** credentials.
   - Configure **OpenAI API** credentials.
   - Configure **Google Sheets OAuth2 / Service Account** credentials.
   - Configure **Slack OAuth2 / Bot** credentials.
   - Configure **HTTP Header Auth** credentials for GoHighLevel (`Authorization: Bearer <token>`) and The Engine (`X-API-Key: <key>`).

---

### 5. General Notes & Resources

| Note Content | Context or Link |
| :--- | :--- |
| AI lead qualification and speed-to-lead routing workflow | Designed for service businesses (med spas, home services, agencies) |
| The Engine API documentation & settings | Sales Engine > Settings > API keys (scopes: `messages`, `webhooks`) |
| GoHighLevel Private Integration API | Requires LeadConnector API token with version `2021-07-28` header |