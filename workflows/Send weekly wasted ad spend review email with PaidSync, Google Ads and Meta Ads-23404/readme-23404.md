Send weekly wasted ad spend review email with PaidSync, Google Ads and Meta Ads

https://n8nworkflows.xyz/workflows/send-weekly-wasted-ad-spend-review-email-with-paidsync--google-ads-and-meta-ads-23404


# Send weekly wasted ad spend review email with PaidSync, Google Ads and Meta Ads

### 1. Workflow Overview

This workflow automates the weekly collection and analysis of wasted advertising spend across Google Ads and Meta Ads. Designed for marketers, agencies, and operations teams, it runs every Monday morning to fetch performance data via PaidSync, rank actionable fixes using an OpenAI language model, and deliver a concise, mobile-friendly HTML email report. 

The workflow is strictly read-only; it queries reporting tools and never modifies ad campaigns, bids, or budgets. If a platform encounters an API error, the failure is captured and noted in the email rather than halting execution.

The logic is organized into the following functional blocks:
- **1.1 Trigger & Configuration:** Handles scheduled or manual execution and establishes global runtime parameters (account IDs, lookback windows, and notification addresses).
- **1.2 Data Ingestion:** Conditionally queries PaidSync via Model Context Protocol (MCP) clients to extract Google Ads wasted spend and Meta Ads performance metrics.
- **1.3 Data Aggregation & Validation:** Consolidates raw payloads, filters for highest-impact items, aggregates performance totals, and logs collection errors.
- **1.4 AI Processing & Output Parsing:** Leverages a chat model constrained by a structured output schema to prioritize fixes by financial impact.
- **1.5 Notification & Delivery:** Generates an HTML-formatted summary of ranked fixes or sends a failure notice if data retrieval or AI processing fails.

---

### 2. Block-by-Block Analysis

#### 2.1 Trigger & Configuration
- **Overview:** Initiates the workflow either automatically on a weekly schedule or manually for debugging, subsequently populating necessary environment variables and target settings.
- **Nodes Involved:** `Every Monday at 8:00`, `Run it now (test)`, `Settings`.
- **Node Details:**
  - **Every Monday at 8:00**
    - *Type:* `n8n-nodes-base.scheduleTrigger` (v1.2)
    - *Role:* Triggers the automation weekly on Mondays at 8:00 AM.
    - *Configuration:* Interval set to weeks, targeting day 1 at hour 8.
    - *Connections:* Outputs to `Settings`.
  - **Run it now (test)**
    - *Type:* `n8n-nodes-base.manualTrigger` (v1)
    - *Role:* Provides a manual entry point for immediate testing.
    - *Connections:* Outputs to `Settings`.
  - **Settings**
    - *Type:* `n8n-nodes-base.set` (v3.4)
    - *Role:* Establishes execution configuration variables.
    - *Configuration:* Assigns `google_ads_customer_id`, `meta_ad_account_id`, `lookback_days` (default: 7), `max_fixes` (default: 5), `email_to`, and `email_from`.
    - *Expressions:* None (static values).
    - *Connections:* Input from triggers; output to `Google Ads account set?`.

#### 2.2 Data Ingestion
- **Overview:** Evaluates whether platform IDs are configured and requests performance and waste reports from PaidSync via MCP Client nodes.
- **Nodes Involved:** `Google Ads account set?`, `Google Ads wasted spend (PaidSync)`, `Meta Ads account set?`, `Meta Ads results (PaidSync)`.
- **Node Details:**
  - **Google Ads account set?**
    - *Type:* `n8n-nodes-base.if` (v2.2)
    - *Role:* Validates if a Google Ads customer ID is provided.
    - *Configuration:* Checks if `google_ads_customer_id` is not empty.
    - *Expressions:* `={{ $('Settings').item.json.google_ads_customer_id }}`
    - *Connections:* True branch goes to `Google Ads wasted spend (PaidSync)`; false branch bypasses to `Meta Ads account set?`.
  - **Google Ads wasted spend (PaidSync)**
    - *Type:* `@n8n/n8n-nodes-langchain.mcpClient` (v1.1)
    - *Role:* Requests a wasted spend report from PaidSync using MCP protocol.
    - *Configuration:* Uses HTTP Streamable endpoint (`https://mcp.paidsync.ai/mcp`) with Bearer Token authentication. Timeout set to 120,000ms. Error handling set to continue regular output (`onError: continueRegularOutput`).
    - *Expressions:* `={{ JSON.stringify({ tool: 'get_wasted_spend_report', params: { days: $('Settings').item.json.lookback_days }, account_id: String($('Settings').item.json.google_ads_customer_id).replace(/-/g, ''), platform: 'google_ads' }) }}`
    - *Connections:* Input from conditional check; output to `Meta Ads account set?`.
    - *Failure Modes:* Invalid API keys, network timeouts, or malformed customer IDs will pass through unparsed and be caught downstream.
  - **Meta Ads account set?**
    - *Type:* `n8n-nodes-base.if` (v2.2)
    - *Role:* Validates if a Meta ad account ID is provided.
    - *Configuration:* Checks if `meta_ad_account_id` is not empty. Executes once.
    - *Expressions:* `={{ $('Settings').item.json.meta_ad_account_id }}`
    - *Connections:* True branch goes to `Meta Ads results (PaidSync)`; false branch goes to `Combine PaidSync reports`.
  - **Meta Ads results (PaidSync)**
    - *Type:* `@n8n/n8n-nodes-langchain.mcpClient` (v1.1)
    - *Role:* Requests Meta Ads campaign performance from PaidSync.
    - *Configuration:* HTTP Streamable endpoint with Bearer Token authentication and 120,000ms timeout. Error handling continues regular output.
    - *Expressions:* `={{ JSON.stringify({ tool: 'get_fb_performance', params: { date_preset: $('Settings').item.json.lookback_days <= 7 ? 'last_7d' : ($('Settings').item.json.lookback_days <= 14 ? 'last_14d' : 'last_30d') }, account_id: $('Settings').item.json.meta_ad_account_id, platform: 'facebook' }) }}`
    - *Connections:* Input from conditional check; output to `Combine PaidSync reports`.

#### 2.3 Data Aggregation & Validation
- **Overview:** Combines responses from active platform requests, extracts high-spend segments, logs API errors, and determines if there is sufficient data for AI evaluation.
- **Nodes Involved:** `Combine PaidSync reports`, `Any report came back?`.
- **Node Details:**
  - **Combine PaidSync reports**
    - *Type:* `n8n-nodes-base.code` (v2)
    - *Role:* Normalizes payloads, sorts items by cost (micros or spend), builds error logs, and flags empty result sets.
    - *Configuration:* JavaScript execution processing incoming items from preceding nodes.
    - *Connections:* Inputs from Google/Meta MCP nodes; output to `Any report came back?`.
  - **Any report came back?**
    - *Type:* `n8n-nodes-base.if` (v2.2)
    - *Role:* Validates whether at least one valid report was successfully fetched.
    - *Configuration:* Strict boolean check against `$json.reports_ok`.
    - *Expressions:* `={{ $json.reports_ok }}`
    - *Connections:* True branch goes to `Rank the fixes with AI`; false branch goes to `Email: the review could not run`.

#### 2.4 AI Processing & Output Parsing
- **Overview:** Passes normalized report data to an OpenAI chat model configured to output a strict JSON array of prioritized fixes.
- **Nodes Involved:** `Rank the fixes with AI`, `OpenAI chat model`, `Fix list format`.
- **Node Details:**
  - **Rank the fixes with AI**
    - *Type:* `@n8n/n8n-nodes-langchain.chainLlm` (v1.7)
    - *Role:* Executes prompt instructions against the language model to analyze waste and extract recommendations.
    - *Configuration:* Max 3 retries with a 2000ms delay. Error handling routes to error output (`onError: continueErrorOutput`).
    - *Expressions:* `={{ JSON.stringify($json.report) }}` and references `max_fixes` from settings.
    - *Connections:* Inputs from report validator, chat model, and output parser; outputs to `Build the email` and `Email: the review could not run`.
  - **OpenAI chat model**
    - *Type:* `@n8n/n8n-nodes-langchain.lmChatOpenAi` (v1.2)
    - *Role:* Provides the underlying LLM engine (e.g., `gpt-5.4-mini`) with JSON response formatting forced.
    - *Connections:* Connected to `Rank the fixes with AI`.
  - **Fix list format**
    - *Type:* `@n8n/n8n-nodes-langchain.outputParserStructured` (v1.3)
    - *Role:* Enforces a strict JSON schema on the LLM output containing an array of fixes with properties for platform, target name, monetary impact, explanation, and action item.
    - *Connections:* Connected to `Rank the fixes with AI`.

#### 2.5 Notification & Delivery
- **Overview:** Converts structured JSON fixes into an HTML email or dispatches a failure notification email if issues occur.
- **Nodes Involved:** `Build the email`, `Send the weekly review`, `Email: the review could not run`.
- **Node Details:**
  - **Build the email**
    - *Type:* `n8n-nodes-base.code` (v2)
    - *Role:* Transforms structured AI output into a mobile-friendly HTML markup string with sorted financial impacts.
    - *Connections:* Input from `Rank the fixes with AI`; output to `Send the weekly review`.
  - **Send the weekly review**
    - *Type:* `n8n-nodes-base.emailSend` (v2.1)
    - *Role:* Dispatches the final weekly review email via SMTP.
    - *Configuration:* HTML email format.
    - *Expressions:* Uses dynamic subject and body from upstream JSON, targeting `email_to` and `email_from` from settings.
    - *Connections:* Input from `Build the email`.
  - **Email: the review could not run**
    - *Type:* `n8n-nodes-base.emailSend` (v2.1)
    - *Role:* Sends an error report email if data retrieval fails or the AI node encounters an unhandled exception.
    - *Configuration:* HTML email format.
    - *Expressions:* Pulls error arrays from execution state.
    - *Connections:* Input from error outputs of `Any report came back?` and `Rank the fixes with AI`.

---

### 3. Summary Table

| Node Name | Node Type | Functional Role | Input Node(s) | Output Node(s) | Sticky Note |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Every Monday at 8:00 | scheduleTrigger | Triggers execution weekly on Mondays. | None | Settings | How it works |
| Run it now (test) | manualTrigger | Triggers manual execution for testing. | None | Settings | |
| Settings | set | Sets global configuration variables. | Every Monday at 8:00, Run it now (test) | Google Ads account set? | 1. Settings |
| Google Ads account set? | if | Validates Google Ads ID presence. | Settings | Google Ads wasted spend (PaidSync), Meta Ads account set? | |
| Google Ads wasted spend (PaidSync) | mcpClient | Fetches Google Ads wasted spend report. | Google Ads account set? | Meta Ads account set? | 2. Pull reports with PaidSync |
| Meta Ads account set? | if | Validates Meta Ad account ID presence. | Google Ads account set?, Google Ads wasted spend (PaidSync) | Meta Ads results (PaidSync), Combine PaidSync reports | 2. Pull reports with PaidSync |
| Meta Ads results (PaidSync) | mcpClient | Fetches Meta Ads campaign performance. | Meta Ads account set? | Combine PaidSync reports | 2. Pull reports with PaidSync |
| Combine PaidSync reports | code | Normalizes and aggregates raw reports. | Google Ads wasted spend (PaidSync), Meta Ads account set?, Meta Ads results (PaidSync) | Any report came back? | |
| Any report came back? | if | Verifies successful report retrieval. | Combine PaidSync reports | Rank the fixes with AI, Email: the review could not run | |
| Rank the fixes with AI | chainLlm | Prioritizes fixes using an LLM. | Any report came back?, OpenAI chat model, Fix list format | Build the email, Email: the review could not run | 3. AI ranks the fixes |
| OpenAI chat model | lmChatOpenAi | Configures LLM engine for AI ranking. | None | Rank the fixes with AI | 3. AI ranks the fixes |
| Fix list format | outputParserStructured | Enforces JSON output schema on LLM response. | None | Rank the fixes with AI | 3. AI ranks the fixes |
| Build the email | code | Generates HTML email template. | Rank the fixes with AI | Send the weekly review | 4. Email |
| Send the weekly review | emailSend | Sends successful weekly review email. | Build the email | None | 4. Email |
| Email: the review could not run | emailSend | Sends failure notification email. | Any report came back?, Rank the fixes with AI | None | |
| Sticky Note 1 | stickyNote | High-level overview and setup guide. | None | None | How it works |
| Sticky Note 2 | stickyNote | Describes Settings node configuration. | None | None | 1. Settings |
| Sticky Note 3 | stickyNote | Describes PaidSync report collection nodes. | None | None | 2. Pull reports with PaidSync |
| Sticky Note 4 | stickyNote | Describes AI ranking and parsing logic. | None | None | 3. AI ranks the fixes |
| Sticky Note 5 | stickyNote | Describes email output formatting. | None | None | 4. Email |

---

### 4. Reproducing the Workflow from Scratch

Follow these sequential steps to rebuild the workflow in an n8n canvas:

1. **Create Triggers:**
   - Add a **Schedule Trigger** node (`Every Monday at 8:00`). Set the interval rule to trigger weekly on Day 1 at Hour 8.
   - Add a **Manual Trigger** node (`Run it now (test)`).

2. **Configure Settings Node:**
   - Add a **Set** node named `Settings`.
   - Add the following string and number assignments:
     - `google_ads_customer_id` (String): `1234567890`
     - `meta_ad_account_id` (String): `act_1234567890`
     - `lookback_days` (Number): `7`
     - `max_fixes` (Number): `5`
     - `email_to` (String): `RECIPIENT_EMAIL`
     - `email_from` (String): `SENDER_EMAIL`
   - Connect both `Every Monday at 8:00` and `Run it now (test)` into `Settings`.

3. **Set Up Google Ads Verification & Retrieval:**
   - Add an **If** node named `Google Ads account set?`. Set condition to evaluate if `={{ $('Settings').item.json.google_ads_customer_id }}` is not empty. Connect `Settings` to this node.
   - Add an MCP Client node named `Google Ads wasted spend (PaidSync)` (`@n8n/n8n-nodes-langchain.mcpClient`). 
     - Set endpoint URL to `https://mcp.paidsync.ai/mcp`.
     - Configure authentication as Bearer Auth (requires PaidSync API key credential).
     - Set input mode to JSON and use expression: `={{ JSON.stringify({ tool: 'get_wasted_spend_report', params: { days: $('Settings').item.json.lookback_days }, account_id: String($('Settings').item.json.google_ads_customer_id).replace(/-/g, ''), platform: 'google_ads' }) }}`.
     - Set error handling (`onError`) to `continueRegularOutput`.
     - Connect the **true** branch of `Google Ads account set?` to this node.

4. **Set Up Meta Ads Verification & Retrieval:**
   - Add an **If** node named `Meta Ads account set?`. Check if `={{ $('Settings').item.json.meta_ad_account_id }}` is not empty. Connect the **false** branch of `Google Ads account set?` and the output of `Google Ads wasted spend (PaidSync)` to this node.
   - Add an MCP Client node named `Meta Ads results (PaidSync)` (`@n8n/n8n-nodes-langchain.mcpClient`).
     - Configure endpoint, authentication, and error handling identically to the Google Ads MCP node.
     - Use JSON input expression: `={{ JSON.stringify({ tool: 'get_fb_performance', params: { date_preset: $('Settings').item.json.lookback_days <= 7 ? 'last_7d' : ($('Settings').item.json.lookback_days <= 14 ? 'last_14d' : 'last_30d') }, account_id: $('Settings').item.json.meta_ad_account_id, platform: 'facebook' }) }}`.
     - Connect the **true** branch of `Meta Ads account set?` to this node.

5. **Aggregate Reports:**
   - Add a **Code** node named `Combine PaidSync reports`.
   - Connect the output of `Meta Ads results (PaidSync)` and the **false** branch of `Meta Ads account set?` to this node.
   - Paste the aggregation JavaScript snippet (which normalizes metrics, extracts high-spend items, and compiles error logs).
   - Add an **If** node named `Any report came back?`. Check if `={{ $json.reports_ok }}` equals `true` (strict type validation). Connect `Combine PaidSync reports` to this node.

6. **Configure AI Processing Subsystem:**
   - Add an **OpenAI Chat Model** node (`@n8n/n8n-nodes-langchain.lmChatOpenAi`). Select model `gpt-5.4-mini` and set response format to JSON object. Requires OpenAI credentials.
   - Add a **Structured Output Parser** node (`@n8n/n8n-nodes-langchain.outputParserStructured`). Configure the manual input schema with the `fixes` array property containing `platform`, `what`, `money_at_stake`, `why`, and `action`.
   - Add an **Advanced AI / LLM Chain** node named `Rank the fixes with AI` (`@n8n/n8n-nodes-langchain.chainLlm`).
     - Configure prompt type to define, setting the system text instructions to analyze the JSON report data and output prioritized fixes.
     - Set text expression to `={{ JSON.stringify($json.report) }}`.
     - Enable retry on fail (max 3 tries, 2000ms wait).
     - Set error handling (`onError`) to `continueErrorOutput`.
     - Connect the **true** branch of `Any report came back?` to the main input of this node. Connect the chat model and output parser to their respective inputs on this node.

7. **Configure Email Delivery Nodes:**
   - Add a **Code** node named `Build the email`. Connect the main output of `Rank the fixes with AI` to this node. Paste the HTML formatting JavaScript snippet.
   - Add an **Email Send** node named `Send the weekly review` (`n8n-nodes-base.emailSend`). 
     - Configure with SMTP credentials.
     - Set To Email to `={{ $('Settings').first().json.email_to }}` and From Email to `={{ $('Settings').first().json.email_from }}`.
     - Set Subject and HTML body expressions to map to `$json.subject` and `$json.html`.
     - Connect `Build the email` to this node.
   - Add an **Email Send** node named `Email: the review could not run`. 
     - Configure with SMTP credentials and matching sender/recipient expressions.
     - Set subject to `Wasted ad spend review could not run` and construct an HTML error body using `$json.errors`.
     - Connect the error outputs from `Any report came back?` (false branch) and `Rank the fixes with AI` (`onError` branch) to this node.

---

### 5. General Notes & Resources

| Note Content | Context or Link |
| :--- | :--- |
| PaidSync MCP Platform Integration | [PaidSync Platform](https://paidsync.ai/?utm_source=n8n&utm_medium=template&utm_campaign=weekly-wasted-spend) |
| Read-Only Operational Guarantee | The workflow only invokes read operations (`paidsync_read`) and cannot alter active ad bids, budgets, or campaign settings. |
| Error Resilience | Platform failures do not interrupt execution; errors are captured during aggregation and reported via email. |