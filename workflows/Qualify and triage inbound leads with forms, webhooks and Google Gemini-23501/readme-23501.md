Qualify and triage inbound leads with forms, webhooks and Google Gemini

https://n8nworkflows.xyz/workflows/qualify-and-triage-inbound-leads-with-forms--webhooks-and-google-gemini-23501


# Qualify and triage inbound leads with forms, webhooks and Google Gemini

### 1. Workflow Overview

This workflow is designed to automate the ingestion, qualification, triage, and record management of inbound sales leads. It supports dual entry points, ingesting leads either from a native n8n form or via an external webhook endpoint. The workflow leverages Google Gemini to analyze lead content, evaluate project urgency, categorize the lead (hot, warm, cold, or spam), and draft a personalized reply email adhering to strict styling guidelines. Processed records are persistently stored in an n8n Data Table, with high-priority leads automatically duplicated into a secondary dedicated table for urgent follow-up.

The workflow logic is grouped into the following functional blocks:
- **1.1 Input Reception:** Captures incoming form submissions or external webhook payloads.
- **1.2 Lead Normalization:** Unifies diverse incoming data formats into a standardized lead schema.
- **1.3 AI Processing & Qualification:** Uses Google Gemini along with structured information extraction to categorize leads and draft responses.
- **1.4 Record Assembly & Persistence:** Validates AI outputs, constructs the final structured lead record, saves it to the primary leads data table, and branches based on lead temperature.
- **1.5 Hot Lead Escalation:** Filters and duplicates hot leads into a specialized high-priority data table.

---

### 2. Block-by-Block Analysis

#### 1.1 Input Reception
- **Overview:** Acts as the dual entry point for the workflow, listening for submissions via an interactive n8n web form or incoming HTTP POST requests from external webhook sources.
- **Nodes Involved:** 
  - `Website form`
  - `Lead webhook (other sites, CRM, Zapier)`
- **Node Details:**
  - **Website form**
    - *Type and Technical Role:* `n8n-nodes-base.formTrigger` (Trigger Node)
    - *Configuration Choices:* Configured with path `contact`, custom form title, submission success text, and mandatory form fields including Name, Email, Company, Budget (dropdown options from Under $500 to More than $5,000), and Message.
    - *Key Expressions or Variables:* None (uses static form configurations).
    - *Input/Output Connections:* No input connections; outputs directly to `Clean up the lead`.
    - *Version-Specific Requirements:* Version 2.2.
    - *Edge Cases / Failure Types:* Form submission network timeouts or payload validation errors on the client side.
  - **Lead webhook (other sites, CRM, Zapier)**
    - *Type and Technical Role:* `n8n-nodes-base.webhook` (Trigger Node)
    - *Configuration Choices:* Listens for incoming HTTP `POST` requests on the path `lead`.
    - *Key Expressions or Variables:* None.
    - *Input/Output Connections:* No input connections; outputs directly to `Clean up the lead`.
    - *Version-Specific Requirements:* Version 2.
    - *Edge Cases / Failure Types:* Malformed JSON payloads, missing headers, or unauthorized POST requests.

#### 1.2 Lead Normalization
- **Overview:** Consolidates multi-source incoming payloads from the triggers into a single, predictable structure with defined business constants.
- **Nodes Involved:**
  - `Clean up the lead`
- **Node Details:**
  - **Clean up the lead**
    - *Type and Technical Role:* `n8n-nodes-base.code` (Data Transformation Node)
    - *Configuration Choices:* Executes custom JavaScript to inspect item properties, handle structural differences between form objects and webhook body wrappers, extract fields safely, enforce a 4,000-character limit on messages, and define agency constants (`BUSINESS` and `SIGN_OFF`).
    - *Key Expressions or Variables:* Uses `item.json.body` detection to normalize input fields (`Name`/`name`, `Email`/`email`, `Company`/`company`, `Budget`/`budget`, `Message`/`message`), assigns current UTC timestamp via `new Date().toISOString()`.
    - *Input/Output Connections:* Receives input from `Website form` and `Lead webhook (other sites, CRM, Zapier)`; outputs to `Qualify the lead (AI)`.
    - *Version-Specific Requirements:* Version 2.
    - *Edge Cases / Failure Types:* Missing or null email fields (webhooks without emails will still pass through); string truncation limits.

#### 1.3 AI Processing & Qualification
- **Overview:** Sends normalized lead data to a large language model to analyze intent, extract structured metadata, and draft customized email replies following strict brand guardrails.
- **Nodes Involved:**
  - `Qualify the lead (AI)`
  - `Gemini`
- **Node Details:**
  - **Qualify the lead (AI)**
    - *Type and Technical Role:* `@n8n/n8n-nodes-langchain.informationExtractor` (AI Processing Node)
    - *Configuration Choices:* Uses manual schema definitions to enforce JSON outputs containing `category` (hot/warm/cold/spam), `service` (2-4 lowercase words), `urgency` (high/normal/low), `summary`, `reason`, and `reply_draft`. Applies a system prompt template that restricts hallucination, mandates plain text drafting rules, and enforces formatting constraints.
    - *Key Expressions or Variables:* Uses expressions to inject lead properties into the prompt context: `{{ $json.name }}`, `{{ $json.company || 'not given' }}`, `{{ $json.budget }}`, `{{ $json.message }}`, and `{{ $json.business }}`.
    - *Input/Output Connections:* Receives input from `Clean up the lead` and connects to the language model via the `ai_languageModel` hook; outputs to `Build the lead record`.
    - *Version-Specific Requirements:* Version 1.2.
    - *Edge Cases / Failure Types:* AI model returning unparsable JSON or hallucinated details not present in the original message.
  - **Gemini**
    - *Type and Technical Role:* `@n8n/n8n-nodes-langchain.lmChatGoogleGemini` (Language Model Provider)
    - *Configuration Choices:* Configured with model `models/gemini-3.5-flash-lite` and a low temperature of `0.2` for deterministic extraction.
    - *Key Expressions or Variables:* None.
    - *Input/Output Connections:* Connects exclusively to `Qualify the lead (AI)` via the AI language model interface.
    - *Credentials Required:* Google Gemini API key.
    - *Edge Cases / Failure Types:* API rate limits, authentication failures, or service outages.

#### 1.4 Record Assembly & Persistence
- **Overview:** Reconciles the AI evaluation output with the original lead data, enforces fallback categorization rules, and records the complete dataset into the primary data table.
- **Nodes Involved:**
  - `Build the lead record`
  - `Save to Leads table`
  - `Hot lead?`
- **Node Details:**
  - **Build the lead record**
    - *Type and Technical Role:* `n8n-nodes-base.code` (Data Transformation Node)
    - *Configuration Choices:* JavaScript code block mapping incoming AI results back to original lead items using index matching, validating category enums against a predefined next-step lookup map, handling spam exceptions, and adding fallback indicators if AI response drafts are missing.
    - *Key expressions or variables:* Uses node index referencing via `$('Clean up the lead').itemMatching(index).json` and maps values to schema properties (`received_at`, `source`, `name`, `email`, `company`, `budget`, `message`, `category`, `service`, `urgency`, `summary`, `reason`, `reply_draft`, `next_step`).
    - *Input/Output Connections:* Receives input from `Qualify the lead (AI)`; outputs to `Save to Leads table`.
    - *Version-Specific Requirements:* Version 2.
    - *Edge Cases / Failure Types:* Index mismatch errors if upstream array lengths shift unexpectedly.
  - **Save to Leads table**
    - *Type and Technical Role:* `n8n-nodes-base.dataTable` (Database Integration Node)
    - *Configuration Choices:* Configured to automatically map input fields to columns using auto-mapping mode on the target data table named `leads`.
    - *Key Expressions or Variables:* None (relies on auto-mapping data).
    - *Input/Output Connections:* Receives input from `Build the lead record`; outputs to `Hot lead?`.
    - *Version-Specific Requirements:* Version 1. Requires an n8n environment supporting Data Tables.
    - *Edge Cases / Failure Types:* Schema mismatches where column names do not align with incoming record keys.
  - **Hot lead?**
    - *Type and Technical Role:* `n8n-nodes-base.if` (Conditional Branching Node)
    - *Configuration Choices:* Evaluates whether the lead category evaluates to the string `hot`.
    - *Key Expressions or Variables:* Uses condition expression `={{ $('Build the lead record').item.json.category }}` checking for equality with `hot`.
    - *Input/Output Connections:* Receives input from `Save to Leads table`; outputs positive branch to `Take the lead record` and leaves the negative branch empty.
    - *Version-Specific Requirements:* Version 2.2.
    - *Edge Cases / Failure Types:* Strict type validation failures if the variable reference is undefined.

#### 1.5 Hot Lead Escalation
- **Overview:** Extracts data for verified hot leads and saves a duplicate copy to a specialized high-priority data table for urgent team alerting.
- **Nodes Involved:**
  - `Take the lead record`
  - `Add to Hot leads table`
- **Node Details:**
  - **Take the lead record**
    - *Type and Technical Role:* `n8n-nodes-base.code` (Data Transformation Node)
    - *Configuration Choices:* Re-fetches the complete assembled lead record matching the current execution index to bypass data table return IDs.
    - *Key Expressions or Variables:* Uses `$('Build the lead record').itemMatching(index).json`.
    - *Input/Output Connections:* Receives input from `Hot lead?`; outputs to `Add to Hot leads table`.
    - *Version-Specific Requirements:* Version 2.
    - *Edge Cases / Failure Types:* Unmatched array indices if items are filtered upstream.
  - **Add to Hot leads table**
    - *Type and Technical Role:* `n8n-nodes-base.dataTable` (Database Integration Node)
    - *Configuration Choices:* Automatically maps incoming item data to columns in the target data table named `hot_leads`.
    - *Key Expressions or Variables:* None.
    - *Input/Output Connections:* Receives input from `Take the lead record`; has no downstream nodes.
    - *Version-Specific Requirements:* Version 1. Requires n8n Data Table features.
    - *Edge Cases / Failure Types:* Database write failures or table permission errors.

---

### 3. Summary Table

| Node Name | Node Type | Functional Role | Input Node(s) | Output Node(s) | Sticky Note |
| :--- | :--- | :--- | :--- | :--- | :--- |
| About this workflow | n8n-nodes-base.stickyNote | Documentation | None | None | ## AI Lead Inbox: sort new leads and draft the reply<br><br>Every new lead from the contact form or the webhook is read by an AI model, which fills in:<br>- **category**: hot, warm, cold or spam<br>- **service** it fits, **urgency**, a one-line **summary** and the **reason** for the rating<br>- a **reply draft** that mentions a detail from their message (empty for spam)<br><br>Everything goes to the `leads` data table. Hot leads are also copied to `hot_leads`, so nobody misses them.<br><br>Replies are drafts. Nothing is emailed to the lead automatically. |
| Setup | n8n-nodes-base.stickyNote | Documentation | None | None | ## Setup (about 5 minutes)<br><br>1. **Data tables**: create two tables, `leads` and `hot_leads`, each with these text columns: received_at, source, name, email, company, budget, message, category, service, urgency, summary, reason, reply_draft, next_step. Select them in the two table nodes.<br>2. **AI model**: add a Google Gemini credential (free key at aistudio.google.com) to the **Gemini** node, or swap it for an OpenAI or Anthropic chat model node.<br>3. **Your business**: edit the first two lines of **Clean up the lead** (what you sell, and the name replies are signed with).<br>4. Publish, then open the form URL from **Website form**, or POST JSON to the webhook: `{ \"name\", \"email\", \"company\", \"budget\", \"message\" }`. |
| Guardrails and limits | n8n-nodes-base.stickyNote | Documentation | None | None | ### Guardrails and limits<br>The AI may use only facts from the lead, must return JSON that matches the schema, and never claims a time slot is free. **Build the lead record** checks the output again and falls back to `warm` if the category is unexpected.<br><br>**Limits:** webhook leads without an email are still saved, so add a check if your sender can omit it. The rating is a suggestion: read the reason before acting on it. Tested on n8n 2.48 (self-hosted) with Gemini 3.5 Flash-Lite; data tables need an n8n version that has them. |
| Website form | n8n-nodes-base.formTrigger | Trigger | None | Clean up the lead | |
| Lead webhook (other sites, CRM, Zapier) | n8n-nodes-base.webhook | Trigger | None | Clean up the lead | |
| Clean up the lead | n8n-nodes-base.code | Data Transformation | Website form, Lead webhook (other sites, CRM, Zapier) | Qualify the lead (AI) | |
| Qualify the lead (AI) | @n8n/n8n-nodes-langchain.informationExtractor | AI Processing | Clean up the lead | Build the lead record | |
| Gemini | @n8n/n8n-nodes-langchain.lmChatGoogleGemini | AI Model Provider | None | Qualify the lead (AI) | |
| Build the lead record | n8n-nodes-base.code | Data Transformation | Qualify the lead (AI) | Save to Leads table | |
| Save to Leads table | n8n-nodes-base.dataTable | Database Write | Build the lead record | Hot lead? | |
| Hot lead? | n8n-nodes-base.if | Conditional Branch | Save to Leads table | Take the lead record | |
| Take the lead record | n8n-nodes-base.code | Data Transformation | Hot lead? | Add to Hot leads table | |
| Add to Hot leads table | n8n-nodes-base.dataTable | Database Write | Take the lead record | None | |

---

### 4. Reproducing the Workflow from Scratch

Follow these sequential steps to manually recreate the workflow in n8n:

1. **Create Data Tables:**
   - Create two n8n Data Tables named `leads` and `hot_leads`.
   - Add the following text columns to both tables: `received_at`, `source`, `name`, `email`, `company`, `budget`, `message`, `category`, `service`, `urgency`, `summary`, `reason`, `reply_draft`, and `next_step`.

2. **Add Trigger Nodes:**
   - **Node 1:** Create a **Form Trigger** (`n8n-nodes-base.formTrigger`) named `Website form`.
     - Set Path to `contact`.
     - Configure Form Title to "Tell us about your project".
     - Add fields: Name (Required), Email (Email type, Required), Company, Budget (Dropdown with options: Under $500, $500 - $1,000, $1,000 - $5,000, More than $5,000, Not sure yet; Required), and Message (Textarea, Required).
   - **Node 2:** Create a **Webhook** (`n8n-nodes-base.webhook`) named `Lead webhook (other sites, CRM, Zapier)`.
     - Set HTTP Method to `POST` and Path to `lead`.

3. **Add Data Normalization Code Node:**
   - Create a **Code** node (`n8n-nodes-base.code`) named `Clean up the lead`.
   - Connect both `Website form` and `Lead webhook (other sites, CRM, Zapier)` outputs to this node.
   - Insert JavaScript code that normalizes multi-source payloads into standard lead properties (`name`, `email`, `company`, `budget`, `message`, `source`, `received_at`, `business`, `sign_off`).

4. **Add AI Processing Chain:**
   - **Node 3:** Create an **Information Extractor** node (`@n8n/n8n-nodes-langchain.informationExtractor`) named `Qualify the lead (AI)`.
     - Set Input Text template using expressions for Name, Company, Budget, and Message.
     - Provide the system prompt template configuring categorization rules, plain text drafting requirements, and sign-off placeholders.
     - Configure the Manual JSON Schema with properties: `category` (enum: hot, warm, cold, spam), `service`, `urgency` (enum: high, normal, low), `summary`, `reason`, and `reply_draft`. All marked required.
   - **Node 4:** Create a **Google Gemini Chat Model** node (`@n8n/n8n-nodes-langchain.lmChatGoogleGemini`) named `Gemini`.
     - Set Model Name to `models/gemini-3.5-flash-lite`.
     - Set Temperature to `0.2`.
     - Configure Google Gemini API credentials.
     - Connect the Gemini model node to the AI language model input of `Qualify the lead (AI)`.
   - Connect `Clean up the lead` output to `Qualify the lead (AI)`.

5. **Add Record Assembly Code Node:**
   - Create a **Code** node (`n8n-nodes-base.code`) named `Build the lead record`.
   - Connect `Qualify the lead (AI)` output to this node.
   - Insert JavaScript code to merge original lead data with AI classifications, apply safe category fallbacks (defaulting unexpected outputs to `warm`), and generate tailored next-step actions.

6. **Add Primary Storage Node:**
   - Create a **Data Table** node (`n8n-nodes-base.dataTable`) named `Save to Leads table`.
   - Connect `Build the lead record` output to this node.
   - Select the `leads` table and set mapping mode to auto-map input data.

7. **Add Hot Lead Conditional Logic and Routing:**
   - **Node 5:** Create an **If** node (`n8n-nodes-base.if`) named `Hot lead?`.
   - Connect `Save to Leads table` output to this node.
   - Set condition rule to evaluate if `{{ $('Build the lead record').item.json.category }}` equals `hot`.
   - **Node 6:** Create a **Code** node (`n8n-nodes-base.code`) named `Take the lead record`.
   - Connect the true branch of `Hot lead?` to this node.
   - Insert JavaScript code that references `$('Build the lead record').itemMatching(index).json` to pass the full lead payload.
   - **Node 7:** Create a **Data Table** node (`n8n-nodes-base.dataTable`) named `Add to Hot leads table`.
   - Connect `Take the lead record` output to this node.
   - Select the `hot_leads` table and set mapping mode to auto-map input data.

8. **Finalize:**
   - Set workflow execution order configuration to `v1`.
   - Save and publish the workflow.

---

### 5. General Notes & Resources

| Note Content | Context or Link |
| :--- | :--- |
| Full project, sample leads, and setup script on GitHub | github.com/mkaku2400-lang/n8n-ai-lead-inbox |
| Get a free Google Gemini API key | aistudio.google.com |