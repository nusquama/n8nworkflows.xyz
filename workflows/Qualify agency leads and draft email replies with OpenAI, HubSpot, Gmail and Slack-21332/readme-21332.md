Qualify agency leads and draft email replies with OpenAI, HubSpot, Gmail and Slack

https://n8nworkflows.xyz/workflows/qualify-agency-leads-and-draft-email-replies-with-openai--hubspot--gmail-and-slack-21332


# Qualify agency leads and draft email replies with OpenAI, HubSpot, Gmail and Slack

### 1. Workflow Overview

This workflow is designed to automate the intake, qualification, research, and CRM tracking of incoming business enquiries for web, design, or automation agencies. It processes free-text leads submitted via an authenticated webhook, enriches company data securely via website scraping (when permitted), utilizes OpenAI to extract structured briefs and draft personalized replies, scores the lead based on explicit deterministic rules, synchronizes records with HubSpot and Gmail, and alerts account managers via Slack.

The workflow logic is divided into five functional blocks:
- **1.1 Authenticated Intake & Replay Protection:** Receives incoming POST requests, applies header-based authentication, initializes operational configuration parameters, normalizes and validates payloads, and checks HubSpot for existing deal entries to prevent duplicate processing.
- **1.2 Bounded Website Research:** Evaluates domain allowlists to safely scrape company homepages with strict timeouts and sanitization, generating factual evidence for the AI layer.
- **1.3 Structured Brief & Explainable AI Scoring:** Uses OpenAI structured outputs to analyze lead data, followed by strict deterministic code-based scoring (budget, services, urgency, research evidence) and owner routing.
- **1.4 CRM, Human Review & Response:** Upserts contact records and creates associated deals in HubSpot, saves a draft reply in Gmail, notifies the assigned owner in Slack, and returns success payloads.
- **1.5 Operational Failure Handling:** Catches downstream processing errors, alerts the Slack channel with the execution ID, and returns HTTP 502 responses to the client.

---

### 2. Block-by-Block Analysis

#### 2.1 Authenticated Intake & Replay Protection
- **Overview:** This block acts as the secure entry point for inbound lead data. It authenticates requests via HTTP headers, loads global runtime settings, validates input integrity against strict sanitation rules, and queries HubSpot to ensure identical submissions are not processed twice.
- **Nodes Involved:** `Agency lead webhook`, `Settings`, `Validate and normalise lead`, `Valid submission?`, `Return validation errors`, `Find existing HubSpot enquiry`, `Enquiry already exists?`, `Return existing deal`

- **Node Details:**
  - **Agency lead webhook**
    - *Type:* `n8n-nodes-base.webhook` (v2)
    - *Technical Role:* Entry point for HTTP POST requests.
    - *Configuration:* Path: `agency-ai-qualified-lead`, Method: `POST`, Authentication: `headerAuth`.
    - *Inputs/Outputs:* Input: HTTP Request -> Output: `Settings` node.
    - *Edge Cases:* Unauthenticated requests or invalid webhook paths return 401/404 errors.
  - **Settings**
    - *Type:* `n8n-nodes-base.set` (v3.4)
    - *Technical Role:* Global configuration store providing agency name, model parameters, allowed services, minimum budgets, score weights, owner maps, pipeline IDs, and Slack routing channels.
    - *Inputs/Outputs:* Input: `Agency lead webhook` -> Output: `Validate and normalise lead`.
  - **Validate and normalise lead**
    - *Type:* `n8n-nodes-base.code` (v2)
    - *Technical Role:* Normalizes string inputs, filters out honeypot fields, validates email regex and request ID length, and parses domain safety rules.
    - *Expressions:* Reads payload fields from `Agency lead webhook` and configuration fields from `Settings`.
    - *Inputs/Outputs:* Input: `Settings` -> Output: `Valid submission?`.
    - *Edge Cases:* Malformed emails or missing names populate the `errors` array, flagging validation failure.
  - **Valid submission?**
    - *Type:* `n8n-nodes-base.if` (v2.2)
    - *Technical Role:* Branches execution based on the validation status.
    - *Expressions:* `={{ $json.valid }}` (checks if true).
    - *Inputs/Outputs:* Input: `Validate and normalise lead` -> Outputs: True path to `Find existing HubSpot enquiry`, False path to `Return validation errors`.
  - **Return validation errors**
    - *Type:* `n8n-nodes-base.respondToWebhook` (v1.1)
    - *Technical Role:* Responds to the HTTP client with HTTP 400 and validation error messages.
    - *Inputs/Outputs:* Input: `Valid submission?` (False) -> Output: Client response.
  - **Find existing HubSpot enquiry**
    - *Type:* `n8n-nodes-base.httpRequest` (v4.2)
    - *Technical Role:* Queries HubSpot Deals API by exact deterministic deal name (`deal_key`) to check for duplicates.
    - *Configuration:* POST request to `https://api.hubapi.com/crm/v3/objects/deals/search`, Credential: `hubspotAppToken`.
    - *Inputs/Outputs:* Input: `Valid submission?` (True) -> Output: `Enquiry already exists?`.
    - *Edge Cases:* API rate limits or invalid tokens trigger error outputs routed to failure handlers.
  - **Enquiry already exists?**
    - *Type:* `n8n-nodes-base.if` (v2.2)
    - *Technical Role:* Determines if the search results returned an existing deal.
    - *Expressions:* `={{ ($json.results || []).length > 0 }}`.
    - *Inputs/Outputs:* Input: `Find existing HubSpot enquiry` -> Outputs: True path to `Return existing deal`, False path to `Website domain approved?`.
  - **Return existing deal**
    - *Type:* `n8n-nodes-base.respondToWebhook` (v1.1)
    - *Technical Role:* Returns an existing deal ID to the caller without duplicating CRM writes or email drafts.
    - *Expressions:* `={{ JSON.stringify({ok:true,duplicate:true,dealId:$json.results[0].id}) }}`.
    - *Inputs/Outputs:* Input: `Enquiry already exists?` (True) -> Output: Client response.

---

#### 2.2 Bounded Website Research
- **Overview:** Safely fetches company homepages for approved domains only, sanitizes HTML text, and prepares bounded textual evidence for AI evaluation without exposing the workflow to SSRF risks or untrusted script execution.
- **Nodes Involved:** `Website domain approved?`, `Fetch company homepage`, `Prepare research evidence`

- **Node Details:**
  - **Website domain approved?**
    - *Type:* `n8n-nodes-base.if` (v2.2)
    - *Technical Role:* Verifies if the lead's domain is present in the allowlist (`enrichmentAllowedDomains`).
    - *Expressions:* `={{ $('Validate and normalise lead').first().json.can_fetch }}`.
    - *Inputs/Outputs:* Input: `Enquiry already exists?` (False) -> Outputs: True path to `Fetch company homepage`, False path to `Prepare research evidence`.
  - **Fetch company homepage**
    - *Type:* `n8n-nodes-base.httpRequest` (v4.2)
    - *Technical Role:* Fetches the company URL with strict constraints (12-second timeout, redirects disabled, text response format).
    - *Configuration:* GET request to website URL; `neverError: true` enabled to prevent workflow failure on unreachable websites.
    - *Inputs/Outputs:* Input: `Website domain approved?` (True) -> Output: `Prepare research evidence`.
    - *Edge Cases:* Network timeouts or DNS failures gracefully degrade to unenriched lead qualification.
  - **Prepare research evidence**
    - *Type:* `n8n-nodes-base.code` (v2)
    - *Technical Role:* Strips HTML tags, scripts, and styles from the retrieved page, truncates text to maximum configured characters, and establishes research status.
    - *Inputs/Outputs:* Inputs: `Fetch company homepage` (or bypassed via `Website domain approved?` False path) -> Output: `Extract lead brief and draft`.

---

#### 2.3 Structured Brief & Explainable AI Scoring
- **Overview:** Leverages OpenAI with structured output parsing to extract lead attributes, validate intent, draft an initial email response, and calculate a deterministic score based on objective evidence rather than AI hallucination.
- **Nodes Involved:** `Extract lead brief and draft`, `Lead research chat model`, `Lead brief schema`, `Score evidence and assign owner`, `Use manual qualification fallback`

- **Node Details:**
  - **Extract lead brief and draft**
    - *Type:* `@n8n/n8n-nodes-langchain.chainLlm` (v1.7)
    - *Technical Role:* Executes prompt engineering instructions to parse unstructured enquiries into structured JSON.
    - *Inputs/Outputs:* Inputs connected to `Lead research chat model`, `Lead brief schema`, and `Prepare research evidence` -> Output: `Score evidence and assign owner` (or `Use manual qualification fallback` on error).
  - **Lead research chat model**
    - *Type:* `@n8n/n8n-nodes-langchain.lmChatOpenAi` (v1.2)
    - *Technical Role:* Configures the OpenAI LLM instance.
    - *Configuration:* Model ID bound dynamically from `Settings` (e.g., `gpt-4o-mini`), Temperature: `0`.
    - *Inputs/Outputs:* Output connected to `Extract lead brief and draft`.
  - **Lead brief schema**
    - *Type:* `@n8n/n8n-nodes-langchain.outputParserStructured` (v1.3)
    - *Technical Role:* Forces the LLM output to match a strict JSON schema containing service type, budget, currency, urgency, intent, company summary, and reply draft.
    - *Inputs/Outputs:* Output connected to `Extract lead brief and draft`.
  - **Score evidence and assign owner**
    - *Type:* `n8n-nodes-base.code` (v2)
    - *Technical Role:* Calculates a deterministic score (0–100) based strictly on verified criteria (minimum budget threshold, supported service, explicit urgency, and website evidence). Maps lead to an appropriate owner ID and Slack member mention.
    - *Inputs/Outputs:* Input: `Extract lead brief and draft` -> Outputs: Success path to `Build CRM payload`, Error path to `Use manual qualification fallback`.
    - *Edge Cases:* Schema validation errors or malformed AI responses throw errors, triggering the fallback code node.
  - **Use manual qualification fallback**
    - *Type:* `n8n-nodes-base.code` (v2)
    - *Technical Role:* Provides default fallback parameters and a generic email draft if AI processing or schema parsing fails.
    - *Inputs/Outputs:* Input: Error output from `Extract lead brief and draft` or `Score evidence and assign owner` -> Output: `Build CRM payload`.

---

#### 2.4 CRM, Human Review & Response
- **Overview:** Manages downstream CRM synchronization by upserting the contact in HubSpot, creating an associated deal with structured metadata, saving a plain-text draft in Gmail, alerting the lead owner in Slack, and returning success status to the webhook caller.
- **Nodes Involved:** `Build CRM payload`, `Upsert HubSpot contact`, `Create associated HubSpot deal`, `Save personalised Gmail draft`, `Notify lead owner for review`, `Return qualification result`

- **Node Details:**
  - **Build CRM payload**
    - *Type:* `n8n-nodes-base.code` (v2)
    - *Technical Role:* Aggregates scores, summaries, rationale, and metadata into a formatted description string for HubSpot.
    - *Inputs/Outputs:* Input: `Score evidence and assign owner` or `Use manual qualification fallback` -> Output: `Upsert HubSpot contact`.
  - **Upsert HubSpot contact**
    - *Type:* `n8n-nodes-base.hubspot` (v2.2)
    - *Technical Role:* Creates or updates a HubSpot contact record based on email address.
    - *Configuration:* Resource: `contact`, Operation: `upsert`, Authentication: `appToken`.
    - *Inputs/Outputs:* Input: `Build CRM payload` -> Outputs: Success path to `Create associated HubSpot deal`, Error path to `Alert agency processing failure`.
  - **Create associated HubSpot deal**
    - *Type:* `n8n-nodes-base.hubspot` (v2.2)
    - *Technical Role:* Creates a HubSpot deal associated with the upserted contact ID, attaching pipeline stages, owners, amounts, and descriptions.
    - *Configuration:* Resource: `deal`, Operation: `create`, Authentication: `appToken`.
    - *Inputs/Outputs:* Input: `Upsert HubSpot contact` -> Outputs: Success path to `Save personalised Gmail draft`, Error path to `Alert agency processing failure`.
  - **Save personalised Gmail draft**
    - *Type:* `n8n-nodes-base.gmail` (v2.1)
    - *Technical Role:* Creates a plain-text email draft inside the connected Gmail account for review by the account manager before sending.
    - *Configuration:* Resource: `draft`, Operation: `create`, Email Type: `text`.
    - *Inputs/Outputs:* Input: `Create associated HubSpot deal` -> Outputs: Success path to `Notify lead owner for review`, Error path to `Alert agency processing failure`.
  - **Notify lead owner for review**
    - *Type:* `n8n-nodes-base.slack` (v2.3)
    - *Technical Role:* Posts an alert message to the configured Slack channel tagging the assigned lead owner with brief details, tier, score, and deal ID.
    - *Configuration:* Select: `channel`, Channel ID bound dynamically from `Settings`.
    - *Inputs/Outputs:* Input: `Save personalised Gmail draft` -> Outputs: Success path to `Return qualification result`, Error path to `Alert agency processing failure`.
  - **Return qualification result**
    - *Type:* `n8n-nodes-base.respondToWebhook` (v1.1)
    - *Technical Role:* Returns a successful JSON response to the original webhook caller containing deal ID, score, tier, and duplicate status.
    - *Expressions:* `={{ JSON.stringify({ok:true,duplicate:false,requestId:$('Build CRM payload').first().json.requestId,dealId:$('Create associated HubSpot deal').first().json.dealId || $('Create associated HubSpot deal').first().json.id,score:$('Build CRM payload').first().json.score,tier:$('Build CRM payload').first().json.tier,draftCreated:true}) }}`.
    - *Inputs/Outputs:* Input: `Notify lead owner for review` -> Output: Client response.

---

#### 2.5 Operational Failure Handling
- **Overview:** Catches failures occurring during CRM writes, draft creation, or Slack notifications, alerting the team and returning a safe HTTP 502 response with execution tracing identifiers.
- **Nodes Involved:** `Alert agency processing failure`, `Return recoverable processing error`

- **Node Details:**
  - **Alert agency processing failure**
    - *Type:* `n8n-nodes-base.slack` (v2.3)
    - *Technical Role:* Sends an emergency notification to the Slack channel indicating a processing failure and referencing the execution ID.
    - *Inputs/Outputs:* Inputs connected to error outputs of CRM, Gmail, and Slack nodes -> Output: `Return recoverable processing error`.
  - **Return recoverable processing error**
    - *Type:* `n8n-nodes-base.respondToWebhook` (v1.1)
    - *Technical Role:* Responds to the webhook caller with HTTP 502, indicating that processing failed and partial writes should be inspected.
    - *Expressions:* `={{ JSON.stringify({ok:false,error:'Processing failed; inspect partial CRM/draft writes before retrying',requestId:$('Validate and normalise lead').first().json.requestId,executionId:$execution.id}) }}`.
    - *Inputs/Outputs:* Input: `Alert agency processing failure` -> Output: Client response.

---

### 3. Summary Table

| Node Name | Node Type | Functional Role | Input Node(s) | Output Node(s) | Sticky Note |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Overview | `n8n-nodes-base.stickyNote` | Documentation and metadata note | None | None | Agency lead research → explainable qualification → CRM and reply draft |
| Stage: 1 · Authenticated intake and replay check | `n8n-nodes-base.stickyNote` | Section header note | None | None | 1 · Authenticated intake and replay check |
| Agency lead webhook | `n8n-nodes-base.webhook` | Inbound HTTP POST entry point | None | Settings | |
| Settings | `n8n-nodes-base.set` | Global configuration store | Agency lead webhook | Validate and normalise lead | |
| Validate and normalise lead | `n8n-nodes-base.code` | Payload sanitization & validation | Settings | Valid submission? | |
| Valid submission? | `n8n-nodes-base.if` | Validation router | Validate and normalise lead | Find existing HubSpot enquiry, Return validation errors | |
| Return validation errors | `n8n-nodes-base.respondToWebhook` | Returns HTTP 400 validation error | Valid submission? | None | |
| Find existing HubSpot enquiry | `n8n-nodes-base.httpRequest` | Searches HubSpot deals for duplicates | Valid submission? | Enquiry already exists? | |
| Enquiry already exists? | `n8n-nodes-base.if` | Duplicate check router | Find existing HubSpot enquiry | Return existing deal, Website domain approved? | |
| Return existing deal | `n8n-nodes-base.respondToWebhook` | Returns existing deal ID | Enquiry already exists? | None | |
| Stage: 2 · Bounded website research | `n8n-nodes-base.stickyNote` | Section header note | None | None | 2 · Bounded website research |
| Website domain approved? | `n8n-nodes-base.if` | Allowlist domain check | Enquiry already exists? | Fetch company homepage, Prepare research evidence | |
| Fetch company homepage | `n8n-nodes-base.httpRequest` | Retrieves company website HTML | Website domain approved? | Prepare research evidence | |
| Prepare research evidence | `n8n-nodes-base.code` | Sanitizes website HTML text | Fetch company homepage, Website domain approved? | Extract lead brief and draft | |
| Stage: 3 · Structured brief and explainable score | `n8n-nodes-base.stickyNote` | Section header note | None | None | 3 · Structured brief and explainable score |
| Extract lead brief and draft | `@n8n/n8n-nodes-langchain.chainLlm` | LLM chain for brief extraction | Lead research chat model, Lead brief schema, Prepare research evidence | Score evidence and assign owner, Use manual qualification fallback | |
| Lead research chat model | `@n8n/n8n-nodes-langchain.lmChatOpenAi` | OpenAI model configuration | None | Extract lead brief and draft | |
| Lead brief schema | `@n8n/n8n-nodes-langchain.outputParserStructured` | JSON schema parser for LLM | None | Extract lead brief and draft | |
| Score evidence and assign owner | `n8n-nodes-base.code` | Deterministic scoring & assignment | Extract lead brief and draft | Build CRM payload, Use manual qualification fallback | |
| Use manual qualification fallback | `n8n-nodes-base.code` | Fallback qualification on AI error | Extract lead brief and draft, Score evidence and assign owner | Build CRM payload | |
| Build CRM payload | `n8n-nodes-base.code` | Formats CRM description field | Score evidence and assign owner, Use manual qualification fallback | Upsert HubSpot contact | |
| Stage: 4 · CRM, human review and response | `n8n-nodes-base.stickyNote` | Section header note | None | None | 4 · CRM, human review and response |
| Upsert HubSpot contact | `n8n-nodes-base.hubspot` | Creates or updates contact in CRM | Build CRM payload | Create associated HubSpot deal, Alert agency processing failure | |
| Create associated HubSpot deal | `n8n-nodes-base.hubspot` | Creates associated deal in CRM | Upsert HubSpot contact | Save personalised Gmail draft, Alert agency processing failure | |
| Save personalised Gmail draft | `n8n-nodes-base.gmail` | Creates email draft in Gmail | Create associated HubSpot deal | Notify lead owner for review, Alert agency processing failure | |
| Notify lead owner for review | `n8n-nodes-base.slack` | Sends Slack notification to owner | Save personalised Gmail draft | Return qualification result, Alert agency processing failure | |
| Return qualification result | `n8n-nodes-base.respondToWebhook` | Returns HTTP 200 success response | Notify lead owner for review | None | |
| Stage: 5 · Operational failure | `n8n-nodes-base.stickyNote` | Section header note | None | None | 5 · Operational failure |
| Alert agency processing failure | `n8n-nodes-base.slack` | Sends Slack error notification | Upsert HubSpot contact, Create associated HubSpot deal, Save personalised Gmail draft, Notify lead owner for review | Return recoverable processing error | |
| Return recoverable processing error | `n8n-nodes-base.respondToWebhook` | Returns HTTP 502 error response | Alert agency processing failure | None | |

---

### 4. Reproducing the Workflow from Scratch

1. **Create Webhook Node:** Add an `n8n-nodes-base.webhook` node named `Agency lead webhook`. Set HTTP Method to `POST`, Path to `agency-ai-qualified-lead`, and Authentication to `Header Auth`.
2. **Add Settings Node:** Create an `n8n-nodes-base.set` node named `Settings`. Configure assignments for `agencyName` (string), `model` (`gpt-4o-mini`), `services` (`["website", "automation", "seo"]`), `currency` (`GBP`), `minimumBudget` (`3000`), `qualifiedScore` (`60`), `scoreWeights` (JSON string), `ownerByService` (JSON string), `slackMentionByService` (JSON string), `pipelineId` (`default`), `dealStageId` (`appointmentscheduled`), `slackChannel` (channel ID), `enrichmentAllowedDomains` (`[]`), and `maxWebsiteChars` (`12000`). Connect `Agency lead webhook` -> `Settings`.
3. **Add Validation Node:** Create a Code node named `Validate and normalise lead`. Implement payload cleaning for `requestId`, `email`, `name`, `message`, `company`, and `website` with domain regex validation. Connect `Settings` -> `Validate and normalise lead`.
4. **Add Validation IF Node:** Create an IF node named `Valid submission?`. Check condition `{{ $json.valid }}` equals `true`. Connect `Validate and normalise lead` -> `Valid submission?`.
5. **Add Error Response Node:** Create a `Respond to Webhook` node named `Return validation errors`. Set Response Code to `400` and body to JSON stringified errors. Connect `Valid submission?` (False) -> `Return validation errors`.
6. **Add HubSpot Search Node:** Create an HTTP Request node named `Find existing HubSpot enquiry`. Configure POST to `https://api.hubapi.com/crm/v3/objects/deals/search` using HubSpot App Token credentials and JSON body filtering by `dealname`. Connect `Valid submission?` (True) -> `Find existing HubSpot enquiry`. Enable `Continue On Fail` for error handling.
7. **Add Duplicate Check IF Node:** Create an IF node named `Enquiry already exists?`. Condition: `{{ ($json.results || []).length > 0 }}`. Connect `Find existing HubSpot enquiry` -> `Enquiry already exists?`.
8. **Add Duplicate Response Node:** Create a `Respond to Webhook` node named `Return existing deal`. Return JSON containing `duplicate: true` and `dealId`. Connect `Enquiry already exists?` (True) -> `Return existing deal`.
9. **Add Domain Allowlist IF Node:** Create an IF node named `Website domain approved?`. Condition: `={{ $('Validate and normalise lead').first().json.can_fetch }}`. Connect `Enquiry already exists?` (False) -> `Website domain approved?`.
10. **Add Homepage Fetcher Node:** Create an HTTP Request node named `Fetch company homepage`. Method GET, URL from lead website, timeout 12 seconds, `neverError: true` enabled. Connect `Website domain approved?` (True) -> `Fetch company homepage`.
11. **Add Research Preparation Node:** Create a Code node named `Prepare research evidence`. Clean HTML tags and truncate text. Connect `Fetch company homepage` and `Website domain approved?` (False path) -> `Prepare research evidence`.
12. **Add AI LangChain Nodes:** 
    - Create an OpenAI Chat Model node named `Lead research chat model` (Model: `gpt-4o-mini`, Temperature: `0`).
    - Create a Structured Output Parser node named `Lead brief schema` with the required JSON schema example.
    - Create an Advanced AI LLM Chain node named `Extract lead brief and draft`. Connect `Lead research chat model`, `Lead brief schema`, and `Prepare research evidence` to it.
13. **Add Scoring Node:** Create a Code node named `Score evidence and assign owner`. Score budget, services, urgency, and research evidence. Connect `Extract lead brief and draft` -> `Score evidence and assign owner`. Enable error output.
14. **Add Manual Fallback Node:** Create a Code node named `Use manual qualification fallback`. Connect error outputs from `Extract lead brief and draft` and `Score evidence and assign owner` -> `Use manual qualification fallback`.
15. **Add CRM Payload Builder:** Create a Code node named `Build CRM payload`. Connect outputs from `Score evidence and assign owner` and `Use manual qualification fallback` -> `Build CRM payload`.
16. **Add HubSpot Upsert Contact Node:** Create a HubSpot node named `Upsert HubSpot contact` (Resource: `contact`, Operation: `upsert`, Credential: `appToken`). Connect `Build CRM payload` -> `Upsert HubSpot contact`. Enable error output.
17. **Add HubSpot Create Deal Node:** Create a HubSpot node named `Create associated HubSpot deal` (Resource: `deal`, Operation: `create`, Credential: `appToken`). Map amount, deal name, pipeline, stage, owner, description, and associated contact ID (`vid`). Connect `Upsert HubSpot contact` -> `Create associated HubSpot deal`. Enable error output.
18. **Add Gmail Draft Node:** Create a Gmail node named `Save personalised Gmail draft` (Resource: `draft`, Operation: `create`, Type: `text`, Credential: `gmailOAuth2`). Connect `Create associated HubSpot deal` -> `Save personalised Gmail draft`. Enable error output.
19. **Add Slack Notification Node:** Create a Slack node named `Notify lead owner for review` (Credential: `slackApi`). Connect `Save personalised Gmail draft` -> `Notify lead owner for review`. Enable error output.
20. **Add Success Response Node:** Create a `Respond to Webhook` node named `Return qualification result`. Return JSON with success, deal ID, score, and tier. Connect `Notify lead owner for review` -> `Return qualification result`.
21. **Add Failure Handler Nodes:**
    - Create a Slack node named `Alert agency processing failure` to post execution error alerts. Connect error outputs from HubSpot, Gmail, and Slack nodes to this node.
    - Create a `Respond to Webhook` node named `Return recoverable processing error` with Response Code `502`. Connect `Alert agency processing failure` -> `Return recoverable processing error`.

---

### 5. General Notes & Resources

| Note Content | Context or Link |
| :--- | :--- |
| Agency Lead Automation Architecture | Reference implementation for automated qualification, CRM syncing, and draft generation. |
| n8n Advanced AI Documentation | [n8n LangChain Nodes Overview](https://docs.n8n.io/integrations/builtin/cluster-nodes/sub-nodes/n8n-nodes-langchain.lmchatopeai/) |
| HubSpot CRM API v3 Reference | [HubSpot API Documentation](https://developers.hubspot.com/docs/api/crm/deals) |