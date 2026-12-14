Score and route inbound B2B leads with Groq AI

https://n8nworkflows.xyz/workflows/score-and-route-inbound-b2b-leads-with-groq-ai-23326


# Score and route inbound B2B leads with Groq AI

### 1. Workflow Overview

This workflow automates the intake, validation, deduplication, AI-powered qualification, logging, and routing of inbound B2B leads. It eliminates manual triage by leveraging an integrated form trigger, checking for existing records in Google Sheets, processing lead details through Groq's LLM to extract structured scoring and draft responses, and distributing leads via conditional branching to Slack and Gmail.

The workflow logic is grouped into the following functional blocks:
- **1.1 Intake and Validation:** Receives lead submissions via an internal form, initializes global workflow variables, normalizes input fields, and validates lead data quality.
- **1.2 Duplicate Check:** Queries Google Sheets to determine whether a lead is new or returning, handling duplicate records accordingly.
- **1.3 AI Scoring:** Evaluates valid new leads using Groq AI with error-handling fallbacks and structures the extracted qualification data.
- **1.4 Save and Route:** Persists the fully qualified lead data to Google Sheets and routes the workflow execution based on the assigned lead category (hot, warm, cold, or fallback manual review).

---

### 2. Block-by-Block Analysis

---

### 1.1 Intake and Validation

#### Overview
This block captures inbound form submissions, establishes core environment variables, sanitizes incoming strings, and filters out invalid or incomplete submissions before they reach downstream processing.

#### Nodes Involved
- `Lead Form`
- `Set Workflow Variables`
- `Normalize Lead`
- `Is Valid Lead?`
- `Log Invalid Submission`

---

#### Node Details

##### Lead Form
- **Type and Technical Role:** `n8n-nodes-base.formTrigger` — Acts as the primary entry point, generating an hosted web form to collect lead details.
- **Configuration Choices:** Configured to respond on receipt with a custom submission confirmation message (`"Thanks! We received your request..."`). Collects fields: Name (required), Company, Email (required, validated), Budget (dropdown options), and Message (required textarea).
- **Key Expressions or Variables:** None (trigger node).
- **Input and Output Connections:** Input: None (Trigger). Output: Connects to `Set Workflow Variables`.
- **Version-Specific Requirements:** Type version 2.2.
- **Edge Cases or Potential Failure Types:** Form submissions may fail if required fields are omitted by the user on the client side, or if the n8n instance experiences network connectivity loss.

##### Set Workflow Variables
- **Type and Technical Role:** `n8n-nodes-base.set` — Initializes static metadata and environment variables for downstream usage.
- **Configuration Choices:** Manual assignment mode creating custom variables: `googleSheetId`, `slackSalesChannel`, `companyName`, and `offer`.
- **Key Expressions or Variables:** Hardcoded placeholder strings (e.g., `YOUR_GOOGLE_SHEET_ID`, `YOUR_SLACK_CHANNEL_ID`) intended for user replacement.
- **Input and Output Connections:** Input: `Lead Form`. Output: Connects to `Normalize Lead`.
- **Version-Specific Requirements:** Type version 3.4.
- **Edge Cases or Potential Failure Types:** Failure to update placeholder variable values will result in broken API calls to Google Sheets and Slack.

##### Normalize Lead
- **Type and Technical Role:** `n8n-nodes-base.set` — Sanitizes and standardizes incoming lead property strings.
- **Configuration Choices:** Manual assignment mode mapping specific transformations to JSON keys.
- **Key Expressions or Variables:** 
  - Name: `={{ ($json.Name || '').trim() }}`
  - Company: `={{ ($json.Company || '').trim() }}`
  - Email: `={{ ($json.Email || '').trim().toLowerCase() }}`
  - Budget: `={{ $json.Budget || 'Not sure yet' }}`
  - Message: `={{ ($json.Message || '').trim() }}`
  - Received Timestamp: `={{ $now.toISO() }}`
- **Input and Output Connections:** Input: `Set Workflow Variables`. Output: Connects to `Is Valid Lead?`.
- **Version-Specific Requirements:** Type version 3.4.
- **Edge Cases or Potential Failure Types:** Expression evaluation errors if incoming payload keys are missing or null.

##### Is Valid Lead?
- **Type and Technical Role:** `n8n-nodes-base.if` — Evaluates data validity against strict conditional checks.
- **Configuration Choices:** Loose type validation, case-insensitive, using an AND combinator with two rules: email matches a standard regex pattern (`^[^\s@]+@[^\s@]+\.[a-z]{2,}$`), and message length is greater than or equal to 15 characters.
- **Key Expressions or Variables:** 
  - Left value (Email): `={{ $json.email }}`
  - Left value (Message length): `={{ $json.message.length }}`
- **Input and Output Connections:** Input: `Normalize Lead`. Output (True): Connects to `Find Existing Lead`. Output (False): Connects to `Log Invalid Submission`.
- **Version-Specific Requirements:** Type version 2.2.
- **Edge Cases or Potential Failure Types:** Strict regex might reject valid internationalized domain name (IDN) email addresses.

##### Log Invalid Submission
- **Type and Technical Role:** `n8n-nodes-base.googleSheets` — Appends invalid or spam form submissions to an audit log spreadsheet tab.
- **Configuration Choices:** Operation set to `append`, mapping data to the `Invalid` sheet name using the `googleSheetId` retrieved from workflow variables.
- **Key Expressions or Variables:** 
  - Sheet ID: `={{ $('Set Workflow Variables').first().json.googleSheetId }}`
  - Mapped columns: `name`, `email`, `message`, `received_at` mapped to corresponding `$json` fields.
- **Input and Output Connections:** Input: `Is Valid Lead?` (False branch). Output: None (Terminal node for invalid paths).
- **Version-Specific Requirements:** Type version 4.7.
- **Edge Cases or Potential Failure Types:** Google Sheets API authentication failure or missing target sheet named "Invalid".

---

### 1.2 Duplicate Check

#### Overview
This block checks whether an inbound lead already exists in the primary database by performing a lookup against the target Google Sheets document using the lead's email address.

#### Nodes Involved
- `Find Existing Lead`
- `Is New Lead?`
- `Update Returning Lead`

---

#### Node Details

##### Find Existing Lead
- **Type and Technical Role:** `n8n-nodes-base.googleSheets` — Queries a Google Sheet to find rows matching specific criteria.
- **Configuration Choices:** Operation set to `read`, filtering records where the `email` column matches the inbound lead's email. Configured with `alwaysOutputData: true` to ensure the workflow proceeds even if no matching row is found.
- **Key Expressions or Variables:** 
  - Lookup Value: `={{ $json.email }}`
  - Document ID: `={{ $('Set Workflow Variables').first().json.googleSheetId }}`
- **Input and Output Connections:** Input: `Is Valid Lead?` (True branch). Output: Connects to `Is New Lead?`.
- **Version-Specific Requirements:** Type version 4.7.
- **Edge Cases or Potential Failure Types:** Google Sheets API rate limits or quota exhaustion.

##### Is New Lead?
- **Type and Technical Role:** `n8n-nodes-base.if` — Determines whether the record returned from the sheet lookup is brand new or existing.
- **Configuration Choices:** Evaluates if the `email` property in the returned data is empty.
- **Key Expressions or Variables:** 
  - Left Value: `={{ $json.email }}` (configured with an `empty` operator).
- **Input and Output Connections:** Input: `Find Existing Lead`. Output (True/New Lead): Connects to `AI Lead Qualification`. Output (False/Returning Lead): Connects to `Update Returning Lead`.
- **Version-Specific Requirements:** Type version 2.2.
- **Edge Cases or Potential Failure Types:** False positives if spreadsheet schema ordering shifts.

##### Update Returning Lead
- **Type and Technical Role:** `n8n-nodes-base.googleSheets` — Appends or updates existing records in the database.
- **Configuration Choices:** Operation set to `appendOrUpdate`, matching rows based on the `email` column.
- **Key Expressions or Variables:** 
  - Email: `={{ $('Normalize Lead').item.json.email }}`
  - Status: `"returning - follow up manually"`
  - Last Contact: `={{ $('Normalize Lead').item.json.received_at }}`
  - Last Message: `={{ $('Normalize Lead').item.json.message }}`
- **Input and Output Connections:** Input: `Is New Lead?` (False branch). Output: None (Terminal node for returning leads).
- **Version-Specific Requirements:** Type version 4.7.
- **Edge Cases or Potential Failure Types:** Failure to match columns correctly if sheet headers are modified.

---

### 1.3 AI Scoring

#### Overview
This block coordinates with an AI language model to evaluate the lead's qualitative value, extract structured parameters, draft a personalized email reply, and handle potential AI execution failures via an error branch.

#### Nodes Involved
- `AI Lead Qualification`
- `Groq Chat Model`
- `Alert Team: AI Failed`

---

#### Node Details

##### AI Lead Qualification
- **Type and Technical Role:** `@n8n/n8n-nodes-langchain.informationExtractor` — Uses an LLM to extract structured JSON data matching a predefined schema from unstructured text.
- **Configuration Choices:** Configured with max 3 retries, a 2000ms delay between retries, and error routing enabled (`onError: continueErrorOutput`). System prompt establishes qualification rules for hot, warm, and cold leads based on budget and intent.
- **Key Expressions or Variables:** 
  - Text input payload containing Name, Company, Email domain, Budget, and Message sourced from `Normalize Lead`.
  - System prompt dynamically injects `companyName` and `offer` from `Set Workflow Variables`.
  - JSON schema requires: `score` (number), `category` (enum: hot, warm, cold), `intent` (string), `reasoning` (string), `reply_subject` (string), and `reply_draft` (string).
- **Input and Output Connections:** Input: `Is New Lead?` (True branch) and `Groq Chat Model` (AI model connection). Output 1 (Success): Connects to `Build Lead Record`. Output 2 (Error): Connects to `Alert Team: AI Failed`.
- **Version-Specific Requirements:** Type version 1.2. Requires an active LangChain language model sub-node.
- **Edge Cases or Potential Failure Types:** LLM hallucinates fields outside the schema, times out, or returns malformed JSON exceeding the maximum retry limit, triggering the error output.

##### Groq Chat Model
- **Type and Technical Role:** `@n8n/n8n-nodes-langchain.lmChatGroq` — Provides the underlying chat model integration via the Groq API.
- **Configuration Choices:** Model set to `openai/gpt-oss-20b`, temperature configured to `0.1`, and `maxTokensToSample` set to `1024`.
- **Key Expressions or Variables:** None (Credential-bound configuration).
- **Input and Output Connections:** Input: None. Output: Connects via `ai_languageModel` to `AI Lead Qualification`.
- **Version-Specific Requirements:** Type version 1. Requires valid Groq API credentials.
- **Edge Cases or Potential Failure Types:** API rate limits, invalid API keys, or service outages on the Groq platform.

##### Alert Team: AI Failed
- **Type and Technical Role:** `n8n-nodes-base.slack` — Sends an emergency notification message to a Slack channel when automated processing fails.
- **Configuration Choices:** Message target set to channel via ID lookup. Content includes warning emojis and lead details for manual triage.
- **Key Expressions or Variables:** 
  - Channel ID: `={{ $('Set Workflow Variables').first().json.slackSalesChannel }}`
  - Message formatting references `Normalize Lead` item data for Name, Email, and Message.
- **Input and Output Connections:** Input: `AI Lead Qualification` (Error branch). Output: None (Terminal node).
- **Version-Specific Requirements:** Type version 2.3. Requires Slack OAuth2 or Bot token credentials.
- **Edge Cases or Potential Failure Types:** Invalid Slack channel ID or missing bot permissions to post messages in the designated channel.

---

### 1.4 Save and Route

#### Overview
This block aggregates the AI output with original lead data, persists the enriched record to Google Sheets, and uses a conditional switch node to branch the execution path into category-specific actions (hot, warm, cold, or manual review).

#### Nodes Involved
- `Build Lead Record`
- `Save Lead to Sheet`
- `Route by Category`
- `Alert Sales on Slack`
- `Draft Reply in Gmail (Hot)`
- `Draft Reply in Gmail (Warm)`
- `Cold Lead: Logged Only`
- `Flag for Manual Review`

---

#### Node Details

##### Build Lead Record
- **Type and Technical Role:** `n8n-nodes-base.set` — Merges raw lead details with parsed AI extraction outputs into a unified payload object.
- **Configuration Choices:** Manual assignment mode mapping input properties from `Normalize Lead` and the structured AI JSON response.
- **Key Expressions or Variables:** 
  - Score: `={{ $json.output.score }}`
  - Category: `={{ ($json.output.category || '').toLowerCase() }}`
  - Intent, Reasoning, Reply Subject, and Reply Draft mapped from `$json.output`.
- **Input and Output Connections:** Input: `AI Lead Qualification` (Success branch). Output: Connects to `Save Lead to Sheet`.
- **Version-Specific Requirements:** Type version 3.4.
- **Edge Cases or Potential Failure Types:** Expressions will fail if the AI output schema contains unexpected structural changes.

##### Save Lead to Sheet
- **Type and Technical Role:** `n8n-nodes-base.googleSheets` — Appends the fully qualified lead record to the primary database spreadsheet.
- **Configuration Choices:** Operation set to `append`, mapping all core lead properties and AI evaluation metrics to columns in the `Leads` sheet.
- **Key Expressions or Variables:** 
  - Document ID: `={{ $('Set Workflow Variables').first().json.googleSheetId }}`
  - Mapped columns: `received_at`, `name`, `company`, `email`, `budget`, `score`, `category`, `intent`, `reasoning`, `message`, and `status` (set to `"new"`).
- **Input and Output Connections:** Input: `Build Lead Record`. Output: Connects to `Route by Category`.
- **Version-Specific Requirements:** Type version 4.7.
- **Edge Cases or Potential Failure Types:** Sheet header mismatch or API timeouts during write operations.

##### Route by Category
- **Type and Technical Role:** `n8n-nodes-base.switch` — Routes workflow execution down different paths based on lead categorization.
- **Configuration Choices:** Evaluates rules against `={{ $('Build Lead Record').item.json.category }}` with outputs named `hot`, `warm`, and `cold`. Configured with a fallback output (`extra`) renamed to `unclear`.
- **Key Expressions or Variables:** 
  - Target rule value comparisons: `"hot"`, `"warm"`, `"cold"`.
- **Input and Output Connections:** Input: `Save Lead to Sheet`. Output 1 (`hot`): Connects to `Alert Sales on Slack`. Output 2 (`warm`): Connects to `Draft Reply in Gmail (Warm)`. Output 3 (`cold`): Connects to `Cold Lead: Logged Only`. Output 4 (`unclear`): Connects to `Flag for Manual Review`.
- **Version-Specific Requirements:** Type version 3.2.
- **Edge Cases or Potential Failure Types:** Unhandled casing or variations in AI category output text if normalization fails.

##### Alert Sales on Slack
- **Type and Technical Role:** `n8n-nodes-base.slack` — Sends a high-priority notification to the sales team for hot leads.
- **Configuration Choices:** Formats a Slack message featuring lead score, contact info, budget, and AI reasoning.
- **Key Expressions or Variables:** 
  - Channel ID: `={{ $('Set Workflow Variables').first().json.slackSalesChannel }}`
  - References item properties from `Build Lead Record` for score, name, company, email, budget, intent, and reasoning.
- **Input and Output Connections:** Input: `Route by Category` (`hot` branch). Output: Connects to `Draft Reply in Gmail (Hot)`.
- **Version-Specific Requirements:** Type version 2.3.
- **Edge Cases or Potential Failure Types:** Formatting errors if specific lead properties contain unescaped markdown characters.

##### Draft Reply in Gmail (Hot)
- **Type and Technical Role:** `n8n-nodes-base.gmail` — Creates an email draft in the authenticated user's Gmail account for hot leads.
- **Configuration Choices:** Resource set to `draft`, operation set to `create`. Populates recipient, subject, and message body using AI-generated drafts.
- **Key Expressions or Variables:** 
  - Send To: `={{ $('Build Lead Record').item.json.email }}`
  - Subject: `={{ $('Build Lead Record').item.json.reply_subject }}`
  - Message Body: `={{ $('Build Lead Record').item.json.reply_draft }}`
- **Input and Output Connections:** Input: `Alert Sales on Slack`. Output: None (Terminal node).
- **Version-Specific Requirements:** Type version 2.1. Requires Gmail OAuth2 credentials with draft creation permissions.
- **Edge Cases or Potential Failure Types:** Gmail API quota limitations or invalid recipient email addresses.

##### Draft Reply in Gmail (Warm)
- **Type and Technical Role:** `n8n-nodes-base.gmail` — Creates an email draft for warm leads without sending an immediate Slack alert.
- **Configuration Choices:** Resource set to `draft`, operation set to `create`.
- **Key Expressions or Variables:** 
  - Send To: `={{ $('Build Lead Record').item.json.email }}`
  - Subject: `={{ $('Build Lead Record').item.json.reply_subject }}`
  - Message Body: `={{ $('Build Lead Record').item.json.reply_draft }}`
- **Input and Output Connections:** Input: `Route by Category` (`warm` branch). Output: None (Terminal node).
- **Version-Specific Requirements:** Type version 2.1. Requires Gmail OAuth2 credentials.
- **Edge Cases or Potential Failure Types:** Authentication token expiration.

##### Cold Lead: Logged Only
- **Type and Technical Role:** `n8n-nodes-base.noOp` — Acts as a placeholder node indicating that cold leads require no active outbound communication.
- **Configuration Choices:** Default no-operation settings.
- **Key Expressions or Variables:** None.
- **Input and Output Connections:** Input: `Route by Category` (`cold` branch). Output: None (Terminal node).
- **Version-Specific Requirements:** Type version 1.
- **Edge Cases or Potential Failure Types:** None.

##### Flag for Manual Review
- **Type and Technical Role:** `n8n-nodes-base.slack` — Alerts the team when the AI returns an unexpected category that does not match standard routing rules.
- **Configuration Choices:** Posts a warning notification to the sales channel for human review.
- **Key Expressions or Variables:** 
  - Channel ID: `={{ $('Set Workflow Variables').first().json.slackSalesChannel }}`
  - References `Build Lead Record` item properties for name, email, and message.
- **Input and Output Connections:** Input: `Route by Category` (`unclear` fallback branch). Output: None (Terminal node).
- **Version-Specific Requirements:** Type version 2.3.
- **Edge Cases or Potential Failure Types:** Slack API rate limits or network failures.

---

### 3. Summary Table

| Node Name | Node Type | Functional Role | Input Node(s) | Output Node(s) | Sticky Note |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `Lead Form` | `n8n-nodes-base.formTrigger` | Collects inbound lead form submissions | None (Trigger) | `Set Workflow Variables` | ## AI lead qualifier: score form leads with Groq, log to Google Sheets, alert Slack and draft Gmail replies<br><br>### Who it's for<br>Agencies, consultants and B2B teams that get leads from a website form and want the serious ones answered first, without reading every message.<br><br>### How it works<br>1. **Lead Form** collects name, company, email, budget and message (n8n hosted form, no extra tool).<br>2. Input is cleaned and validated. Bad emails and empty messages go to an **Invalid** tab.<br>3. The **Leads** sheet is checked for the same email. Returning leads are updated, not scored twice.<br>4. **Groq** scores the lead 1-10, labels it hot, warm or cold, explains why and writes a first reply in the lead's language. It retries 3 times; if it still fails, your team gets a Slack alert.<br>5. Every scored lead is saved to the **Leads** tab.<br>6. Hot leads: Slack alert + Gmail draft. Warm leads: Gmail draft. Cold leads: logged only. Anything unexpected is flagged for manual review.<br><br>Replies are saved as **drafts**, never sent automatically, so a person always checks them.<br><br>### Setup (about 10 minutes)<br>1. Create a Google Sheet with two tabs: **Leads** (columns: received_at, name, company, email, budget, score, category, intent, reasoning, message, status, last_contact, last_message) and **Invalid** (received_at, name, email, message).<br>2. Open **Set Workflow Variables** and fill in the Sheet ID, Slack channel ID, your company name and what you offer.<br>3. Connect credentials: Groq (free key at console.groq.com), Google Sheets, Slack and Gmail.<br>4. Open **Lead Form**, click *Test step*, fill the form and check the sheet, Slack and Gmail drafts.<br>5. Activate the workflow and share the production form URL or embed it on your site.<br><br>### Customise<br>- Change the hot / warm / cold rules in the system prompt of **AI Lead Qualification**.<br>- Swap Groq for OpenAI, Anthropic or Gemini by replacing the chat model node.<br>- Replace the form with a Webhook, Typeform or HubSpot trigger; keep the field names the same. |
| `Set Workflow Variables` | `n8n-nodes-base.set` | Initializes environment and configuration variables | `Lead Form` | `Normalize Lead` | ## 1. Intake and validation<br>The form collects the lead. **Set Workflow Variables** holds your settings in one place. **Normalize Lead** trims text and lowercases the email. **Is Valid Lead?** rejects bad emails and messages under 15 characters; those are logged to the **Invalid** tab instead of reaching the AI. |
| `Normalize Lead` | `n8n-nodes-base.set` | Sanitizes and standardizes inbound field data | `Set Workflow Variables` | `Is Valid Lead?` | ## 1. Intake and validation<br>The form collects the lead. **Set Workflow Variables** holds your settings in one place. **Normalize Lead** trims text and lowercases the email. **Is Valid Lead?** rejects bad emails and messages under 15 characters; those are logged to the **Invalid** tab instead of reaching the AI. |
| `Is Valid Lead?` | `n8n-nodes-base.if` | Filters submissions for valid email and message length | `Normalize Lead` | `Find Existing Lead`, `Log Invalid Submission` | ## 1. Intake and validation<br>The form collects the lead. **Set Workflow Variables** holds your settings in one place. **Normalize Lead** trims text and lowercases the email. **Is Valid Lead?** rejects bad emails and messages under 15 characters; those are logged to the **Invalid** tab instead of reaching the AI. |
| `Log Invalid Submission` | `n8n-nodes-base.googleSheets` | Logs filtered invalid submissions to audit sheet | `Is Valid Lead?` | None | ## 1. Intake and validation<br>The form collects the lead. **Set Workflow Variables** holds your settings in one place. **Normalize Lead** trims text and lowercases the email. **Is Valid Lead?** rejects bad emails and messages under 15 characters; those are logged to the **Invalid** tab instead of reaching the AI. |
| `Find Existing Lead` | `n8n-nodes-base.googleSheets` | Queries sheet to check for existing email records | `Is Valid Lead?` | `Is New Lead?` | ## 2. Duplicate check<br>Looks up the email in the **Leads** tab. A returning lead is updated with the new message and marked for manual follow-up, so the same person is not scored or emailed twice. |
| `Is New Lead?` | `n8n-nodes-base.if` | Evaluates if the email lookup returned an existing record | `Find Existing Lead` | `AI Lead Qualification`, `Update Returning Lead` | ## 2. Duplicate check<br>Looks up the email in the **Leads** tab. A returning lead is updated with the new message and marked for manual follow-up, so the same person is not scored or emailed twice. |
| `Update Returning Lead` | `n8n-nodes-base.googleSheets` | Appends or updates returning lead records in sheet | `Is New Lead?` | None | ## 2. Duplicate check<br>Looks up the email in the **Leads** tab. A returning lead is updated with the new message and marked for manual follow-up, so the same person is not scored or emailed twice. |
| `AI Lead Qualification` | `@n8n/n8n-nodes-langchain.informationExtractor` | Extracts structured JSON lead score and draft using AI | `Is New Lead?` | `Build Lead Record`, `Alert Team: AI Failed` | ## 3. AI scoring with Groq<br>The Information Extractor returns structured JSON: score, category, intent, reasoning, reply subject and reply draft. It retries up to 3 times. If Groq still fails, the error output sends a Slack alert so no lead is lost. |
| `Groq Chat Model` | `@n8n/n8n-nodes-langchain.lmChatGroq` | Provides LLM backend for extraction node | None | `AI Lead Qualification` | ## 3. AI scoring with Groq<br>The Information Extractor returns structured JSON: score, category, intent, reasoning, reply subject and reply draft. It retries up to 3 times. If Groq still fails, the error output sends a Slack alert so no lead is lost. |
| `Alert Team: AI Failed` | `n8n-nodes-base.slack` | Sends Slack alert when AI qualification fails | `AI Lead Qualification` | None | ## 3. AI scoring with Groq<br>The Information Extractor returns structured JSON: score, category, intent, reasoning, reply subject and reply draft. It retries up to 3 times. If Groq still fails, the error output sends a Slack alert so no lead is lost. |
| `Build Lead Record` | `n8n-nodes-base.set` | Merges raw lead data with AI qualification output | `AI Lead Qualification` | `Save Lead to Sheet` | ## 4. Save and route<br>Every scored lead is appended to **Leads**. The switch then routes by category:<br>- **hot**: Slack alert to sales + Gmail draft<br>- **warm**: Gmail draft only<br>- **cold**: stays in the sheet<br>- **unclear**: Slack flag for a human<br>Gmail creates drafts only; nothing is sent without a person. |
| `Save Lead to Sheet` | `n8n-nodes-base.googleSheets` | Appends qualified lead record to main sheet | `Build Lead Record` | `Route by Category` | ## 4. Save and route<br>Every scored lead is appended to **Leads**. The switch then routes by category:<br>- **hot**: Slack alert to sales + Gmail draft<br>- **warm**: Gmail draft only<br>- **cold**: stays in the sheet<br>- **unclear**: Slack flag for a human<br>Gmail creates drafts only; nothing is sent without a person. |
| `Route by Category` | `n8n-nodes-base.switch` | Routes leads based on AI category determination | `Save Lead to Sheet` | `Alert Sales on Slack`, `Draft Reply in Gmail (Warm)`, `Cold Lead: Logged Only`, `Flag for Manual Review` | ## 4. Save and route<br>Every scored lead is appended to **Leads**. The switch then routes by category:<br>- **hot**: Slack alert to sales + Gmail draft<br>- **warm**: Gmail draft only<br>- **cold**: stays in the sheet<br>- **unclear**: Slack flag for a human<br>Gmail creates drafts only; nothing is sent without a person. |
| `Alert Sales on Slack` | `n8n-nodes-base.slack` | Sends hot lead alert notification to Slack | `Route by Category` | `Draft Reply in Gmail (Hot)` | ## 4. Save and route<br>Every scored lead is appended to **Leads**. The switch then routes by category:<br>- **hot**: Slack alert to sales + Gmail draft<br>- **warm**: Gmail draft only<br>- **cold**: stays in the sheet<br>- **unclear**: Slack flag for a human<br>Gmail creates drafts only; nothing is sent without a person. |
| `Draft Reply in Gmail (Hot)` | `n8n-nodes-base.gmail` | Creates email response draft for hot leads | `Alert Sales on Slack` | None | ## 4. Save and route<br>Every scored lead is appended to **Leads**. The switch then routes by category:<br>- **hot**: Slack alert to sales + Gmail draft<br>- **warm**: Gmail draft only<br>- **cold**: stays in the sheet<br>- **unclear**: Slack flag for a human<br>Gmail creates drafts only; nothing is sent without a person. |
| `Draft Reply in Gmail (Warm)` | `n8n-nodes-base.gmail` | Creates email response draft for warm leads | `Route by Category` | None | ## 4. Save and route<br>Every scored lead is appended to **Leads**. The switch then routes by category:<br>- **hot**: Slack alert to sales + Gmail draft<br>- **warm**: Gmail draft only<br>- **cold**: stays in the sheet<br>- **unclear**: Slack flag for a human<br>Gmail creates drafts only; nothing is sent without a person. |
| `Cold Lead: Logged Only` | `n8n-nodes-base.noOp` | No-operation placeholder for cold leads | `Route by Category` | None | ## 4. Save and route<br>Every scored lead is appended to **Leads**. The switch then routes by category:<br>- **hot**: Slack alert to sales + Gmail draft<br>- **warm**: Gmail draft only<br>- **cold**: stays in the sheet<br>- **unclear**: Slack flag for a human<br>Gmail creates drafts only; nothing is sent without a person. |
| `Flag for Manual Review` | `n8n-nodes-base.slack` | Alerts team of unclear or unexpected categories | `Route by Category` | None | ## 4. Save and route<br>Every scored lead is appended to **Leads**. The switch then routes by category:<br>- **hot**: Slack alert to sales + Gmail draft<br>- **warm**: Gmail draft only<br>- **cold**: stays in the sheet<br>- **unclear**: Slack flag for a human<br>Gmail creates drafts only; nothing is sent without a person. |

---

### 4. Reproducing the Workflow from Scratch

1. **Create the Entry Point:** Add a **Form Trigger** node (`n8n-nodes-base.formTrigger`). Set form title to `"Tell us about your project"`, description to `"We reply to every request within one business day."`, and add fields: `Name` (required), `Company`, `Email` (email type, required), `Budget` (dropdown with options: Under $1,000, $1,000 - $5,000, $5,000 - $20,000, Over $20,000, Not sure yet), and `Message` (textarea, required). Set response mode to on received with form submitted text.
2. **Configure Variables:** Add a **Set** node (`n8n-nodes-base.set`) named `Set Workflow Variables`. Connect `Lead Form` output to it. Assign manual string values for `googleSheetId`, `slackSalesChannel`, `companyName`, and `offer`.
3. **Normalize Data:** Add a second **Set** node named `Normalize Lead`. Connect `Set Workflow Variables` to it. Configure assignments to trim strings, lowercase the email (`={{ ($json.Email || '').trim().toLowerCase() }}`), and set `received_at` to `={{ $now.toISO() }}`.
4. **Validate Input:** Add an **If** node (`n8n-nodes-base.if`) named `Is Valid Lead?`. Connect `Normalize Lead` to it. Set conditions: email matches regex `^[^\s@]+@[^\s@]+\.[a-z]{2,}$` AND message length `>= 15`.
5. **Handle Invalid Submissions:** Add a **Google Sheets** node (`n8n-nodes-base.googleSheets`) named `Log Invalid Submission`. Connect the `false` branch of `Is Valid Lead?` to it. Set operation to `append`, target sheet name to `Invalid`, and map `name`, `email`, `message`, and `received_at`.
6. **Check for Existing Leads:** Add a **Google Sheets** node named `Find Existing Lead`. Connect the `true` branch of `Is Valid Lead?` to it. Set operation to `read`, lookup column to `email`, lookup value to `={{ $json.email }}` in the `Leads` sheet, and enable `alwaysOutputData`.
7. **Evaluate Duplicate Status:** Add an **If** node named `Is New Lead?`. Connect `Find Existing Lead` to it. Set condition to check if `={{ $json.email }}` is empty.
8. **Update Returning Lead:** Add a **Google Sheets** node named `Update Returning Lead`. Connect the `false` branch of `Is New Lead?` to it. Set operation to `appendOrUpdate`, matching on `email`, and update status, last contact, and last message.
9. **Configure AI Extraction Model:** Add a **Groq Chat Model** node (`@n8n/n8n-nodes-langchain.lmChatGroq`). Configure model to `openai/gpt-oss-20b` with temperature `0.1` and max tokens `1024`. Requires valid Groq API credentials.
10. **Setup AI Qualification:** Add an **Information Extractor** node (`@n8n/n8n-nodes-langchain.informationExtractor`) named `AI Lead Qualification`. Connect the `true` branch of `Is New Lead?` to it, and connect `Groq Chat Model` via the `ai_languageModel` input. Set max tries to 3, enable error output routing (`onError: continueErrorOutput`), and configure the manual schema for score, category, intent, reasoning, reply_subject, and reply_draft.
11. **Handle AI Failures:** Add a **Slack** node (`n8n-nodes-base.slack`) named `Alert Team: AI Failed`. Connect the error output of `AI Lead Qualification` to it. Configure channel ID lookup and warning text formatting. Requires Slack credentials.
12. **Build Final Record:** Add a **Set** node named `Build Lead Record`. Connect the success output of `AI Lead Qualification` to it. Assign mapped properties combining normalized lead data with `$json.output` AI fields.
13. **Save to Sheet:** Add a **Google Sheets** node named `Save Lead to Sheet`. Connect `Build Lead Record` to it. Set operation to `append`, sheet name `Leads`, and map all lead attributes and AI score/category data with status set to `"new"`.
14. **Configure Routing Switch:** Add a **Switch** node (`n8n-nodes-base.switch`) named `Route by Category`. Connect `Save Lead to Sheet` to it. Configure rules to evaluate `={{ $('Build Lead Record').item.json.category }}` against values `hot`, `warm`, and `cold`, with an unclear fallback output.
15. **Handle Hot Lead Actions:** Add a **Slack** node named `Alert Sales on Slack`. Connect the `hot` branch of `Route by Category` to it. Configure message text with lead details. Then, add a **Gmail** node (`n8n-nodes-base.gmail`) named `Draft Reply in Gmail (Hot)`. Connect `Alert Sales on Slack` to it. Set resource to `draft`, operation to `create`, and populate recipient, subject, and message body. Requires Slack and Gmail OAuth2 credentials.
16. **Handle Warm Lead Actions:** Add a **Gmail** node named `Draft Reply in Gmail (Warm)`. Connect the `warm` branch of `Route by Category` to it. Set resource to `draft`, operation to `create`, mapping recipient, subject, and message body.
17. **Handle Cold Lead Actions:** Add a **No-Op** node (`n8n-nodes-base.noOp`) named `Cold Lead: Logged Only`. Connect the `cold` branch of `Route by Category` to it.
18. **Handle Unclear Lead Actions:** Add a **Slack** node named `Flag for Manual Review`. Connect the fallback `unclear` branch of `Route by Category` to it. Configure warning message text and channel routing.

---

### 5. General Notes & Resources

| Note Content | Context or Link |
| :--- | :--- |
| Groq Console API Key Generation | [Groq Console](https://console.groq.com) |
| Required Google Sheets Schema (Leads tab) | Columns: `received_at`, `name`, `company`, `email`, `budget`, `score`, `category`, `intent`, `reasoning`, `message`, `status`, `last_contact`, `last_message` |
| Required Google Sheets Schema (Invalid tab) | Columns: `received_at`, `name`, `email`, `message` |