Triage and reply to Gmail with OpenAI trust levels and human approval

https://n8nworkflows.xyz/workflows/triage-and-reply-to-gmail-with-openai-trust-levels-and-human-approval-23262


# Triage and reply to Gmail with OpenAI trust levels and human approval

### 1. Workflow Overview

This workflow functions as an intelligent personal email assistant designed to automate email categorization, response drafting, and human-in-the-loop approvals. It polls a Gmail inbox, analyzes messages using a combination of deterministic guardrails and an OpenAI chat model, and assigns one of three trust levels (`auto`, `draft`, or `human`). Depending on the classification, the workflow executes low-risk actions automatically, requests human validation via interactive email buttons for medium-risk items, or escalates high-risk messages for manual handling.

The logical execution is organized into the following functional blocks:
- **1.1 Input Reception & Deduplication:** Polls new emails from Gmail, injects workflow configuration parameters, and filters out messages that have already been processed and logged.
- **1.2 Deterministic Guardrails:** Scans incoming email text against strict keyword lists to bypass AI processing for sensitive topics (e.g., finance, legal, security).
- **1.3 AI Processing & Fallback:** Evaluates unhandled emails using an OpenAI agent paired with a structured output parser, falling back to a safe classification if errors or timeouts occur.
- **1.4 Trust Routing & Execution:** Splits execution based on the determined trust level (`auto`, `draft`, or `human`), performing actions such as marking emails as read, sending interactive approval requests, or dispatching alert notifications.
- **1.5 Centralized Audit Logging:** Records a structured audit entry for every processed email into an n8n Data Table, tracking the decision source, rationale, and final action taken.

---

### 2. Block-by-Block Analysis

#### Block 1.1: Input Reception & Deduplication
- **Overview:** This block initializes the workflow execution upon receiving a new email, binds global configuration settings, and prevents duplicate processing by cross-referencing an n8n Data Table.
- **Nodes Involved:** `New email`, `Config`, `Skip already handled`

##### Node Details:
- **New email**
  - **Type & Technical Role:** `n8n-nodes-base.gmailTrigger` (v1.4) — Triggers execution when new emails arrive matching specified search parameters.
  - **Configuration Choices:** Configured to poll every minute with a maximum batch size of 10 results. Filters for unread status and the search query `subject:AI-test`.
  - **Key Expressions / Variables:** None.
  - **Input/Output Connections:** Input: None (Trigger). Output: `Config`.
  - **Version-Specific Requirements:** Requires n8n Gmail Trigger v1.4+.
  - **Edge Cases & Failure Types:** Authentication token expiration; failure to poll due to API rate limits.
  - **Sub-workflow Reference:** None.

- **Config**
  - **Type & Technical Role:** `n8n-nodes-base.set` (v3.4) — Injects static configuration parameters and operational rules into the data stream.
  - **Configuration Choices:** Manual assignment mode defining parameters such as `approval_email`, operational rules for `auto_rules`, `draft_rules`, `human_rules`, security `human_keywords`, and response guidelines (`reply_style`).
  - **Key Expressions / Variables:** Static string definitions.
  - **Input/Output Connections:** Input: `New email`. Output: `Skip already handled`.
  - **Version-Specific Requirements:** None.
  - **Edge Cases & Failure Types:** Missing required configuration fields (e.g., placeholder email address not updated).
  - **Sub-workflow Reference:** None.

- **Skip already handled**
  - **Type & Technical Role:** `n8n-nodes-base.dataTable` (v1.1) — Queries an n8n Data Table to check whether a message ID has already been recorded.
  - **Configuration Choices:** Configured with operation `rowNotExists`, matching rows where `message_id` equals the incoming email ID (`{{ $json.id }}`).
  - **Key Expressions / Variables:** `{{ $json.id }}`
  - **Input/Output Connections:** Input: `Config`. Output: `Hard rules`.
  - **Version-Specific Requirements:** Requires a pre-created n8n Data Table with a `message_id` text column.
  - **Edge Cases & Failure Types:** Data Table schema mismatch or missing Data Table reference ID.
  - **Sub-workflow Reference:** None.

---

#### Block 1.2: Deterministic Guardrails
- **Overview:** Inspects the email subject and snippet against sensitive keyword filters using a deterministic code script, immediately intercepting high-risk messages before they reach the language model.
- **Nodes Involved:** `Hard rules`, `Matched a hard rule?`

##### Node Details:
- **Hard rules**
  - **Type & Technical Role:** `n8n-nodes-base.code` (v2.0) — Executes custom JavaScript to perform regex matching against sensitive keywords defined in configuration.
  - **Configuration Choices:** Runs once per item, combining subject and snippet text, sanitizing keywords, and searching for boundary-safe keyword matches.
  - **Key Expressions / Variables:** Uses `$().item.json` to retrieve configuration keywords and evaluates text fields.
  - **Input/Output Connections:** Input: `Skip already handled`. Output: `Matched a hard rule?`.
  - **Version-Specific Requirements:** None.
  - **Edge Cases & Failure Types:** Script runtime exceptions due to unexpected null fields in email payloads.
  - **Sub-workflow Reference:** None.

- **Matched a hard rule?**
  - **Type & Technical Role:** `n8n-nodes-base.if` (v2.2) — Evaluates whether a deterministic hard keyword match was triggered.
  - **Configuration Choices:** Evaluates condition where `{{ $json.rule_hit }}` is not empty.
  - **Key Expressions / Variables:** `{{ $json.rule_hit }}`
  - **Input/Output Connections:** Input: `Hard rules`. Outputs: True branch connects to `Rule: human only`; False branch connects to `AI trust check`.
  - **Version-Specific Requirements:** None.
  - **Edge Cases & Failure Types:** Type mismatch during condition evaluation.
  - **Sub-workflow Reference:** None.

---

#### Block 1.3: AI Processing & Fallback
- **Overview:** Passes safe emails to an OpenAI agent configured with structured output parsing to evaluate trust levels, generate response drafts, and handle failures gracefully via error branching.
- **Nodes Involved:** `Rule: human only`, `AI trust check`, `OpenAI Chat Model`, `Structured Output Parser`, `Use AI decision`, `AI failed: human only`

##### Node Details:
- **Rule: human only**
  - **Type & Technical Role:** `n8n-nodes-base.set` (v3.4) — Formats payload for emails that triggered a hard security rule, assigning a `human` trust level.
  - **Configuration Choices:** Sets `level` to `human`, `source` to `rule`, and formats a dynamic reason string containing the matched keyword.
  - **Key Expressions / Variables:** `{{ $json.rule_hit }}`
  - **Input/Output Connections:** Input: `Matched a hard rule?` (True). Output: `Trust level`.
  - **Version-Specific Requirements:** None.
  - **Edge Cases & Failure Types:** None.
  - **Sub-workflow Reference:** None.

- **AI trust check**
  - **Type & Technical Role:** `@n8n/n8n-nodes-langchain.agent` (v3.1) — LangChain AI Agent node that processes email context against defined trust criteria.
  - **Configuration Choices:** Configured with 3 max retries (`retryOnFail`), a 3000ms wait between retries, and error handling routed to the error output (`continueErrorOutput`).
  - **Key Expressions / Variables:** Dynamically injects evaluation guidelines, auto/draft/human rules, reply style, and email metadata from the configuration and trigger nodes.
  - **Input/Output Connections:** Inputs: `Matched a hard rule?` (False), `OpenAI Chat Model` (AI Model), `Structured Output Parser` (AI Parser). Outputs: Main output connects to `Use AI decision`; Error output connects to `AI failed: human only`.
  - **Version-Specific Requirements:** Requires LangChain core nodes and linked language model nodes.
  - **Edge Cases & Failure Types:** API timeout, rate limits, or invalid model responses exceeding retry thresholds.
  - **Sub-workflow Reference:** None.

- **OpenAI Chat Model**
  - **Type & Technical Role:** `@n8n/n8n-nodes-langchain.lmChatOpenAi` (v1.2) — Language model integration node providing the chat completion engine for the AI agent.
  - **Configuration Choices:** Utilizes the `gpt-5-mini` model configuration.
  - **Key Expressions / Variables:** None.
  - **Input/Output Connections:** Output connects to `AI trust check` via `ai_languageModel`.
  - **Version-Specific Requirements:** Requires OpenAI API credentials.
  - **Edge Cases & Failure Types:** OpenAI API authentication errors or quota exhaustion.
  - **Sub-workflow Reference:** None.

- **Structured Output Parser**
  - **Type & Technical Role:** `@n8n/n8n-nodes-langchain.outputParserStructured` (v1.2) — Enforces a rigid JSON schema output format for the AI agent response.
  - **Configuration Choices:** Defined with a JSON schema example containing keys `level`, `reason`, and `reply`.
  - **Key Expressions / Variables:** None.
  - **Input/Output Connections:** Output connects to `AI trust check` via `ai_outputParser`.
  - **Version-Specific Requirements:** None.
  - **Edge Cases & Failure Types:** Model returning malformed JSON failing schema validation.
  - **Sub-workflow Reference:** None.

- **Use AI decision**
  - **Type & Technical Role:** `n8n-nodes-base.set` (v3.4) — Normalizes and validates the structured JSON output returned by the AI agent.
  - **Configuration Choices:** Validates that `level` resolves to one of `auto`, `draft`, or `human` (defaulting to `human` if invalid), assigns `source` as `ai`, and extracts `reason` and `reply`.
  - **Key Expressions / Variables:** Uses ternary validation logic checking `$json.output`.
  - **Input/Output Connections:** Input: `AI trust check`. Output: `Trust level`.
  - **Version-Specific Requirements:** None.
  - **Edge Cases & Failure Types:** Missing output properties resulting in fallback assignments.
  - **Sub-workflow Reference:** None.

- **AI failed: human only**
  - **Type & Technical Role:** `n8n-nodes-base.set` (v3.4) — Fallback handler executed when the AI agent exhausts all retries.
  - **Configuration Choices:** Assigns `level` to `human`, `source` to `fallback`, and captures the error message in the `reason` field.
  - **Key Expressions / Variables:** `{{ $json.error?.message || $json.error || 'unknown' }}`
  - **Input/Output Connections:** Input: `AI trust check` (Error output). Output: `Trust level`.
  - **Version-Specific Requirements:** None.
  - **Edge Cases & Failure Types:** None.
  - **Sub-workflow Reference:** None.

---

#### Block 1.4: Trust Routing & Execution
- **Overview:** Directs the processed email based on its assigned trust level, executing automated read actions, interactive approval requests, or manual review notifications.
- **Nodes Involved:** `Trust level`, `Auto: mark as read`, `Ask for approval`, `Approved?`, `Send approved reply`, `Notify: needs your decision`

##### Node Details:
- **Trust level**
  - **Type & Technical Role:** `n8n-nodes-base.switch` (v3.2) — Routes execution flow based on the assigned trust level.
  - **Configuration Choices:** Configured with three rules matching `level` equals `auto`, `draft`, or `human`, with a fallback output routing to `human`.
  - **Key Expressions / Variables:** `{{ $json.level }}`
  - **Input/Output Connections:** Inputs: `Use AI decision`, `Rule: human only`, `AI failed: human only`. Outputs: Route 1 (`auto`) connects to `Auto: mark as read`; Route 2 (`draft`) connects to `Ask for approval`; Route 3 (`human`) connects to `Notify: needs your decision`.
  - **Version-Specific Requirements:** None.
  - **Edge Cases & Failure Types:** Unrecognized trust level values falling back to manual review.
  - **Sub-workflow Reference:** None.

- **Auto: mark as read**
  - **Type & Technical Role:** `n8n-nodes-base.gmail` (v2.1) — Gmail integration node executing API operations on email items.
  - **Configuration Choices:** Configured with `markAsRead` operation using the original message ID, with 3 retries on failure.
  - **Key Expressions / Variables:** `{{ $('New email').item.json.id }}`
  - **Input/Output Connections:** Input: `Trust level` (auto route). Output: `Log decision`.
  - **Version-Specific Requirements:** Requires Gmail OAuth2 credentials.
  - **Edge Cases & Failure Types:** Gmail API permission errors or missing message IDs.
  - **Sub-workflow Reference:** None.

- **Ask for approval**
  - **Type & Technical Role:** `n8n-nodes-base.gmail` (v2.1) — Gmail integration node featuring interactive approval workflows.
  - **Configuration Choices:** Configured with `sendAndWait` operation, double approval type (`approvalType: "double"`), custom approve/disapprove labels (`Send reply` / `Don't send`), and recipient set to `approval_email`.
  - **Key Expressions / Variables:** Dynamically populates recipient email, snippet, AI reasoning, proposed reply, and email subject from preceding nodes.
  - **Input/Output Connections:** Input: `Trust level` (draft route). Output: `Approved?`.
  - **Version-Specific Requirements:** Requires Gmail OAuth2 credentials.
  - **Edge Cases & Failure Types:** Timeout waiting for human interaction in email client.
  - **Sub-workflow Reference:** None.

- **Approved?**
  - **Type & Technical Role:** `n8n-nodes-base.if` (v2.2) — Evaluates the boolean response returned by the human approval email buttons.
  - **Configuration Choices:** Checks condition where `{{ $json.data.approved }}` equals true.
  - **Key Expressions / Variables:** `{{ $json.data.approved }}`
  - **Input/Output Connections:** Input: `Ask for approval`. Outputs: True branch connects to `Send approved reply`; False branch connects to `Log decision`.
  - **Version-Specific Requirements:** None.
  - **Edge Cases & Failure Types:** Malformed approval callback payload.
  - **Sub-workflow Reference:** None.

- **Send approved reply**
  - **Type & Technical Role:** `n8n-nodes-base.gmail` (v2.1) — Gmail integration node sending replies to message threads.
  - **Configuration Choices:** Configured with `reply` operation, text email type, disabled attribution appending, and max 3 retries.
  - **Key Expressions / Variables:** `{{ $('Trust level').item.json.reply }}` and `{{ $('New email').item.json.id }}`
  - **Input/Output Connections:** Input: `Approved?` (True). Output: `Log decision`.
  - **Version-Specific Requirements:** Requires Gmail OAuth2 credentials.
  - **Edge Cases & Failure Types:** Thread ID resolution errors.
  - **Sub-workflow Reference:** None.

- **Notify: needs your decision**
  - **Type & Technical Role:** `n8n-nodes-base.gmail` (v2.1) — Gmail integration node dispatching alert notifications.
  - **Configuration Choices:** Configured to send a text email to `approval_email` containing the email snippet, AI reasoning, and decision source.
  - **Key Expressions / Variables:** Dynamically pulls recipient, sender, snippet, reason, source, and subject from context nodes.
  - **Input/Output Connections:** Input: `Trust level` (human route). Output: `Log decision`.
  - **Version-Specific Requirements:** Requires Gmail OAuth2 credentials.
  - **Edge Cases & Failure Types:** SMTP/Gmail API transmission failures.
  - **Sub-workflow Reference:** None.

---

#### Block 1.5: Centralized Audit Logging
- **Overview:** Captures execution details from all workflow branches and records a structured audit entry in an n8n Data Table.
- **Nodes Involved:** `Log decision`

##### Node Details:
- **Log decision**
  - **Type & Technical Role:** `n8n-nodes-base.dataTable` (v1.1) — Inserts audit rows into an n8n Data Table.
  - **Configuration Choices:** Configured with resource `row`, operation `insert`, and mapping mode defining columns for `message_id`, `sender`, `subject`, `level`, `source`, `reason`, and `action`. Action names are dynamically resolved based on the preceding node name.
  - **Key Expressions / Variables:** Uses multi-node lookups via `$().item.json` and dynamic action mapping dictionaries referencing `$prevNode.name`.
  - **Input/Output Connections:** Inputs: `Auto: mark as read`, `Approved?` (False), `Send approved reply`, `Notify: needs your decision`. Output: None (Terminal node).
  - **Version-Specific Requirements:** Requires an active n8n Data Table matching schema definitions.
  - **Edge Cases & Failure Types:** Database constraint violations or missing Data Table reference ID.
  - **Sub-workflow Reference:** None.

---

### 3. Summary Table

| Node Name | Node Type | Functional Role | Input Node(s) | Output Node(s) | Sticky Note |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Overview** | `n8n-nodes-base.stickyNote` | Documentation / Architecture overview | None | None | ## Personal AI email assistant with 3 trust levels... |
| **Section: read and skip duplicates** | `n8n-nodes-base.stickyNote` | Documentation block for input handling | None | None | ### 1. Read, configure, skip duplicates... |
| **Section: decide the trust level** | `n8n-nodes-base.stickyNote` | Documentation block for AI & hard rules | None | None | ### 2. Decide the trust level... |
| **Section: auto** | `n8n-nodes-base.stickyNote` | Documentation block for auto branch | None | None | ### 3. 🟢 auto... |
| **Section: draft and approval** | `n8n-nodes-base.stickyNote` | Documentation block for draft approvals | None | None | ### 4. 🟡 draft → your approval... |
| **Section: human only** | `n8n-nodes-base.stickyNote` | Documentation block for human escalation | None | None | ### 5. 🔴 human only... |
| **Section: log** | `n8n-nodes-base.stickyNote` | Documentation block for audit logging | None | None | ### 6. Log every decision... |
| **New email** | `n8n-nodes-base.gmailTrigger` | Polls unread emails matching filter | None | Config | ## Personal AI email assistant with 3 trust levels... |
| **Config** | `n8n-nodes-base.set` | Injects global rules and variables | New email | Skip already handled | ### 1. Read, configure, skip duplicates... |
| **Skip already handled** | `n8n-nodes-base.dataTable` | Filters out previously processed message IDs | Config | Hard rules | ### 1. Read, configure, skip duplicates... |
| **Hard rules** | `n8n-nodes-base.code` | Evaluates text against keyword blocklists | Skip already handled | Matched a hard rule? | ### 2. Decide the trust level... |
| **Matched a hard rule?** | `n8n-nodes-base.if` | Branches based on hard keyword hits | Hard rules | Rule: human only, AI trust check | ### 2. Decide the trust level... |
| **Rule: human only** | `n8n-nodes-base.set` | Assigns human trust level on rule hit | Matched a hard rule? | Trust level | ### 2. Decide the trust level... |
| **AI trust check** | `@n8n/n8n-nodes-langchain.agent` | Analyzes email context using AI | Matched a hard rule?, OpenAI Chat Model, Structured Output Parser | Use AI decision, AI failed: human only | ### 2. Decide the trust level... |
| **OpenAI Chat Model** | `@n8n/n8n-nodes-langchain.lmChatOpenAi` | Provides language model for AI agent | None | AI trust check | ### 2. Decide the trust level... |
| **Structured Output Parser** | `@n8n/n8n-nodes-langchain.outputParserStructured` | Enforces JSON output schema for AI | None | AI trust check | ### 2. Decide the trust level... |
| **Use AI decision** | `n8n-nodes-base.set` | Normalizes and validates AI output | AI trust check | Trust level | ### 2. Decide the trust level... |
| **AI failed: human only** | `n8n-nodes-base.set` | Fallback handler on AI failure | AI trust check | Trust level | ### 2. Decide the trust level... |
| **Trust level** | `n8n-nodes-base.switch` | Routes execution based on trust level | Rule: human only, Use AI decision, AI failed: human only | Auto: mark as read, Ask for approval, Notify: needs your decision | ## Personal AI email assistant with 3 trust levels... |
| **Auto: mark as read** | `n8n-nodes-base.gmail` | Marks low-risk emails as read | Trust level | Log decision | ### 3. 🟢 auto... |
| **Ask for approval** | `n8n-nodes-base.gmail` | Sends interactive approval email | Trust level | Approved? | ### 4. 🟡 draft → your approval... |
| **Approved?** | `n8n-nodes-base.if` | Checks human button click response | Ask for approval | Send approved reply, Log decision | ### 4. 🟡 draft → your approval... |
| **Send approved reply** | `n8n-nodes-base.gmail` | Replies to email thread after approval | Approved? | Log decision | ### 4. 🟡 draft → your approval... |
| **Notify: needs your decision** | `n8n-nodes-base.gmail` | Sends escalation notice to human | Trust level | Log decision | ### 5. 🔴 human only... |
| **Log decision** | `n8n-nodes-base.dataTable` | Records audit entry in Data Table | Auto: mark as read, Approved?, Send approved reply, Notify: needs your decision | None | ### 6. Log every decision... |

---

### 4. Reproducing the Workflow from Scratch

1. **Create an n8n Data Table:**
   - Create a new Data Table named `AI email decisions` with text columns: `message_id`, `sender`, `subject`, `level`, `source`, `reason`, and `action`.
2. **Create the Trigger Node:**
   - Add a **Gmail Trigger** node named `New email` (Version 1.4+).
   - Configure credentials with a valid Gmail OAuth2 account.
   - Set polling interval to every minute, max results to 10, filter by unread status, and set query filter to `subject:AI-test` (update later).
3. **Add the Configuration Node:**
   - Add a **Set** node named `Config`.
   - Add string assignments: `approval_email` (set to your target notification address), `auto_rules`, `draft_rules`, `human_rules`, `human_keywords`, and `reply_style`.
4. **Add Deduplication Logic:**
   - Add a **Data Table** node named `Skip already handled`.
   - Set operation to `rowNotExists`, select your Data Table, and configure a filter condition matching `message_id` equal to `{{ $json.id }}`.
5. **Add Hard Guardrails:**
   - Add a **Code** node named `Hard rules` running JavaScript to split `human_keywords` and perform regex checks against email subject and snippet.
   - Add an **If** node named `Matched a hard rule?` evaluating whether `{{ $json.rule_hit }}` is not empty.
6. **Configure AI Processing & Fallback Nodes:**
   - Add a **Set** node named `Rule: human only` to assign `level: human`, `source: rule`, and a dynamic reason.
   - Add an **AI Agent** node named `AI trust check` with error output enabled (`continueErrorOutput`) and 3 max retries.
   - Connect an **OpenAI Chat Model** node (using `gpt-5-mini` or compatible model) and a **Structured Output Parser** node to the AI Agent.
   - Add a **Set** node named `UseAI decision` to validate and normalize agent outputs.
   - Add a **Set** node named `AI failed: human only` connected to the AI Agent error output to handle failures.
7. **Configure Trust Routing & Execution:**
   - Add a **Switch** node named `Trust level` with rules evaluating `level` equals `auto`, `draft`, or `human`.
   - **Auto Branch:** Connect to a **Gmail** node named `Auto: mark as read` (`markAsRead` operation).
   - **Draft Branch:** Connect to a **Gmail** node named `Ask for approval` (`sendAndWait` operation with double approval, labels `Send reply` / `Don't send`).
   - Add an **If** node named `Approved?` checking `{{ $json.data.approved }}`.
   - Connect the True branch of `Approved?` to a **Gmail** node named `Send approved reply` (`reply` operation).
   - **Human Branch:** Connect to a **Gmail** node named `Notify: needs your decision` sending an alert email to `approval_email`.
8. **Configure Audit Logging:**
   - Add a **Data Table** node named `Log decision` configured with resource `row` and operation `insert`.
   - Map columns (`message_id`, `sender`, `subject`, `level`, `source`, `reason`, `action`) using expressions pulling from preceding context nodes.
9. **Establish Connections:**
   - Connect nodes sequentially as outlined in the block analysis and summary table, ensuring proper routing from the switch and conditional nodes into the central logging node.

---

### 5. General Notes & Resources

| Note Content | Context or Link |
| :--- | :--- |
| Personal AI email assistant with 3 trust levels (auto, draft for approval, human only) | Workflow title and core architectural concept |
| Built and tested on n8n 3.0 (AI Agent 3.1, Gmail Trigger 1.4) | Platform version compatibility guidelines |