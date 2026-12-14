Send daily SAM.gov contract digests to Slack and Gmail

https://n8nworkflows.xyz/workflows/send-daily-sam-gov-contract-digests-to-slack-and-gmail-23492


# Send daily SAM.gov contract digests to Slack and Gmail

### 1. Workflow Overview

This workflow automates the collection and delivery of fresh federal contracting opportunities from the official SAM.gov Get Opportunities Public API. It queries matching notices based on user-defined NAICS codes, keywords, set-asides, geographical states, and procurement types, deduplicates them across runs, and routes a combined digest to both Slack and Gmail.

The workflow logic is grouped into five functional blocks:
- **1.1 Input Reception & Configuration:** Manually or automatically triggers the execution and establishes configuration parameters (NAICS, keywords, target dates, credentials placeholders).
- **1.2 API Query Generation & Execution:** Translates configuration settings into the proper URL-encoded query format and queries the SAM.gov v2 search endpoint.
- **1.3 Data Normalization, Filtering, & Deduplication:** Cleans and maps raw API responses, validates constraints against localized filters, and cross-references identifiers against execution history to prevent duplicate notifications.
- **1.4 Multichannel Digest Delivery:** Formats filtered opportunities into human-readable Slack text blocks and structured HTML email payloads, dispatching them in parallel.
- **1.5 Comprehensive Error Handling:** Captures HTTP request failures and general workflow faults, scrubbing sensitive API keys before broadcasting alerts to Slack.

---

### 2. Block-by-Block Analysis

#### 2.1 Input Reception & Configuration
- **Overview:** Initializes the workflow execution via a manual trigger or a daily schedule and assigns configuration settings for search constraints and delivery channels.
- **Nodes Involved:** 
  - `Run once now`
  - `Every day at 7:00`
  - `Configure: NAICS, keywords and set-asides`
- **Node Details:**
  - **Run once now**
    - Type: `n8n-nodes-base.manualTrigger`
    - Role: Manual entry point for testing.
    - Input Connections: None
    - Output Connections: `Configure: NAICS, keywords and set-asides`
  - **Every day at 7:00**
    - Type: `n8n-nodes-base.scheduleTrigger`
    - Role: Automated cron schedule execution (default: daily at 07:00 America/New_York).
    - Input Connections: None
    - Output Connections: `Configure: NAICS, keywords and set-asides`
  - **Configure: NAICS, keywords and set-asides**
    - Type: `n8n-nodes-base.set`
    - Role: Stores execution parameters (API key placeholder, NAICS, keywords, set-asides, procurement types, states, date windows, and target channel/email).
    - Key Expressions / Variables: Static assignments for `apiKey`, `naics`, `keywords`, `setAsides`, `procurementTypes`, `states`, `postedDays`, `limit`, `quietFirstRun`, `slackChannel`, `emailTo`.
    - Input Connections: `Run once now`, `Every day at 7:00`
    - Output Connections: `Build SAM.gov search`
    - Edge Cases: Leaving `apiKey` set to the placeholder string causes the downstream script node to throw a descriptive configuration error.

#### 2.2 API Query Generation & Execution
- **Overview:** Validates authentication, calculates relative date boundaries in `MM/dd/yyyy` format, builds search parameters, and executes a GET request against the SAM.gov Public API.
- **Nodes Involved:**
  - `Build SAM.gov search`
  - `Search SAM.gov opportunities`
- **Node Details:**
  - **Build SAM.gov search**
    - Type: `n8n-nodes-base.code`
    - Role: Transforms raw configuration into a structured query object for the SAM.gov v2 API endpoint.
    - Key Expressions / Variables: Uses `$now`, `$input.first().json`, string manipulation arrays.
    - Input Connections: `Configure: NAICS, keywords and set-asides`
    - Output Connections: `Search SAM.gov opportunities`
    - Edge Cases: Throws an explicit error if the API key is missing or set to the default placeholder.
  - **Search SAM.gov opportunities**
    - Type: `n8n-nodes-base.httpRequest`
    - Role: Communicates with the SAM.gov API (`https://api.sam.gov/opportunities/v2/search`).
    - Configuration: GET method, 60-second timeout, JSON response format, query parameters injected via stringified JSON.
    - Input Connections: `Build SAM.gov search`
    - Output Connections: Main output to `Normalize, filter and key notices`; error output routed to `Format SAM.gov fetch error`.
    - Version Requirements: Type version 4.2.
    - Edge Cases: Rate limits, network timeouts, or invalid API credentials route through the error output branch.

#### 2.3 Data Normalization, Filtering, & Deduplication
- **Overview:** Parses raw opportunity JSON responses, applies multi-attribute filters, extracts notice identifiers for state tracking, and strips out previously seen opportunities.
- **Nodes Involved:**
  - `Normalize, filter and key notices`
  - `Skip notices already alerted`
  - `Quiet first run`
- **Node Details:**
  - **Normalize, filter and key notices**
    - Type: `n8n-nodes-base.code`
    - Role: Normalizes field names across v2 records, filters items against keyword/NAICS/set-aside/state parameters, and formats alert keys.
    - Input Connections: `Search SAM.gov opportunities`
    - Output Connections: `Skip notices already alerted`
    - Edge Cases: Malformed API responses or empty datasets trigger data validation exceptions.
  - **Skip notices already alerted**
    - Type: `n8n-nodes-base.removeDuplicates`
    - Role: Cross-references execution history to drop notices sharing an already-seen `noticeId`.
    - Configuration: Scope set to workflow, history size 10,000, evaluates `={{ $json.alertKey }}`.
    - Input Connections: `Normalize, filter and key notices`
    - Output Connections: `Quiet first run`
  - **Quiet first run**
    - Type: `n8n-nodes-base.code`
    - Role: Establishes a baseline of seen notices on the first execution without triggering notifications when `quietFirstRun` is enabled.
    - Input Connections: `Skip notices already alerted`
    - Output Connections: `Build Slack and Gmail digests`

#### 2.4 Multichannel Digest Delivery
- **Overview:** Compiles incoming items into a unified Markdown payload for Slack and an HTML table payload for Gmail, then dispatches them simultaneously.
- **Nodes Involved:**
  - `Build Slack and Gmail digests`
  - `Post digest to Slack`
  - `Send email digest`
- **Node Details:**
  - **Build Slack and Gmail digests**
    - Type: `n8n-nodes-base.code`
    - Role: Formats structured lists into consolidated text strings and email templates.
    - Input Connections: `Quiet first run`
    - Output Connections: `Post digest to Slack`, `Send email digest`
  - **Post digest to Slack**
    - Type: `n8n-nodes-base.slack`
    - Role: Sends the formatted message to the designated channel.
    - Configuration: Uses Slack credential, channel name dynamically pulled from `Configure` settings.
    - Input Connections: `Build Slack and Gmail digests`
    - Output Connections: None
  - **Send email digest**
    - Type: `n8n-nodes-base.gmail`
    - Role: Delivers the HTML-formatted table of contract opportunities.
    - Configuration: Uses Gmail OAuth2 credential, recipient address pulled from `Configure` settings.
    - Input Connections: `Build Slack and Gmail digests`
    - Output Connections: None

#### 2.5 Comprehensive Error Handling
- **Overview:** Captures failures originating from the API request or unexpected workflow crashes, redacting secrets, and notifying the team via Slack.
- **Nodes Involved:**
  - `Format SAM.gov fetch error`
  - `Slack: SAM.gov request failed`
  - `On workflow error`
  - `Slack: workflow failed`
- **Node Details:**
  - **Format SAM.gov fetch error**
    - Type: `n8n-nodes-base.code`
    - Role: Parses HTTP error responses and redacts any exposed API keys.
    - Input Connections: `Search SAM.gov opportunities` (Error output)
    - Output Connections: `Slack: SAM.gov request failed`
  - **Slack: SAM.gov request failed**
    - Type: `n8n-nodes-base.slack`
    - Role: Posts API failure warnings to Slack.
    - Input Connections: `Format SAM.gov fetch error`
    - Output Connections: None
  - **On workflow error**
    - Type: `n8n-nodes-base.errorTrigger`
    - Role: Captures unhandled global exceptions across the entire workflow.
    - Input Connections: None
    - Output Connections: `Slack: workflow failed`
    - Version Requirements: Type version 1.
  - **Slack: workflow failed**
    - Type: `n8n-nodes-base.slack`
    - Role: Sends global runtime failure reports.
    - Input Connections: `On workflow error`
    - Output Connections: None

---

### 3. Summary Table

| Node Name | Node Type | Functional Role | Input Node(s) | Output Node(s) | Sticky Note |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Workflow overview | n8n-nodes-base.stickyNote | Comprehensive architectural documentation, purpose statement, setup steps, and rate limit notes. | None | None | For small-business capture teams, consultants and federal contractors who want a daily digest of *new* SAM.gov contract opportunities that match their NAICS codes, keywords and set-asides — without a paid bid service and without Apify. [View official API documentation](https://api.sam.gov/opportunities/v2/search). |
| Section: schedule and settings | n8n-nodes-base.stickyNote | Visual grouping note for schedule and configuration nodes. | None | None | 1. Schedule and settings: Runs daily at 07:00, or use Run once now. Edit Configure: replace the apiKey placeholder in a private copy (or attach Query Auth and clear it), set naics, keywords, setAsides, postedDays, optional states and procurementTypes, plus slackChannel and emailTo. |
| Section: call the official API | n8n-nodes-base.stickyNote | Visual grouping note for API query builder and execution nodes. | None | None | 2. Search SAM.gov: One GET to https://api.sam.gov/opportunities/v2/search. limit is sent explicitly because the API default is 1 (max 1000). A failed request takes the red error output to Slack. |
| Section: normalize, filter and dedupe | n8n-nodes-base.stickyNote | Visual grouping note for data normalization, filtering, and deduplication logic. | None | None | 3. Normalize, filter, remember: Records in opportunitiesData are mapped to one schema. Keywords are matched in the workflow. Remove Duplicates is keyed on noticeId across executions. |
| Section: deliver digests | n8n-nodes-base.stickyNote | Visual grouping note for delivery output nodes. | None | None | 4. Deliver digests: One Slack message and one Gmail HTML table per run, with a title link, agency, NAICS, set-aside, deadline and posted date. |
| Section: error handling | n8n-nodes-base.stickyNote | Visual grouping note for error handling and alerting nodes. | None | None | 5. Error handling: The HTTP node's error output posts a Slack alert when the SAM.gov request fails. The Error Trigger catches any other failure. |
| Run once now | n8n-nodes-base.manualTrigger | Manual entry point for testing execution. | None | Configure: NAICS, keywords and set-asides | Use this to test. Cross-run dedupe and the quiet-first-run flag stick reliably on active, trigger-started runs. |
| Every day at 7:00 | n8n-nodes-base.scheduleTrigger | Daily schedule trigger configured for 07:00. | None | Configure: NAICS, keywords and set-asides | Uses the workflow timezone (America/New_York by default). One API request per run by default. |
| Configure: NAICS, keywords and set-asides | n8n-nodes-base.set | Sets configuration variables for parameters, limits, and destinations. | Run once now, Every day at 7:00 | Build SAM.gov search | apiKey is the placeholder YOUR_SAM_GOV_API_KEY only. Never paste a real key into a copy you export or submit. |
| Build SAM.gov search | n8n-nodes-base.code | Generates date boundaries and query structure. | Configure: NAICS, keywords and set-asides | Search SAM.gov opportunities | Builds postedFrom/postedTo (MM/dd/yyyy) and the official query params. Refuses the placeholder key. |
| Search SAM.gov opportunities | n8n-nodes-base.httpRequest | Executes HTTP GET request to fetch opportunity records from SAM.gov. | Build SAM.gov search | Normalize, filter and key notices, Format SAM.gov fetch error | Official Get Opportunities Public API v2. Query includes the Configure placeholder or, if you switch this node to Query Auth, your credential. |
| Normalize, filter and key notices | n8n-nodes-base.code | Parses responses, filters records, and assigns alert keys. | Search SAM.gov opportunities | Skip notices already alerted | Maps opportunitiesData; filters keywords/NAICS/set-asides; sets alertKey = noticeId. |
| Skip notices already alerted | n8n-nodes-base.removeDuplicates | Filters out notices processed in previous executions. | Normalize, filter and key notices | Quiet first run | Remembers noticeId across executions so each opportunity alerts only once. |
| Quiet first run | n8n-nodes-base.code | Suppresses notifications during the first successful run to establish a baseline. | Skip notices already alerted | Build Slack and Gmail digests | If quietFirstRun is true, the first run stores the baseline and sends nothing. |
| Build Slack and Gmail digests | n8n-nodes-base.code | Compiles matched items into formatted Slack messages and HTML tables. | Quiet first run | Post digest to Slack, Send email digest | Builds one Slack message and one HTML email. Returns no items when there is nothing new. |
| Post digest to Slack | n8n-nodes-base.slack | Posts the compiled notice digest to Slack. | Build Slack and Gmail digests | None | Attach your own Slack credential. Channel comes from Configure. |
| Send email digest | n8n-nodes-base.gmail | Sends the HTML email digest via Gmail. | Build Slack and Gmail digests | None | Attach your own Gmail OAuth2 credential. Recipient comes from Configure. |
| Format SAM.gov fetch error | n8n-nodes-base.code | Sanitizes and formats HTTP failure responses. | Search SAM.gov opportunities | Slack: SAM.gov request failed | Formats the HTTP error and redacts api_key if it appears in the message. |
| Slack: SAM.gov request failed | n8n-nodes-base.slack | Dispatches API failure alerts to Slack. | Format SAM.gov fetch error | None | Receives the HTTP node's error output, after it is formatted. |
| On workflow error | n8n-nodes-base.errorTrigger | Triggers on unexpected global workflow execution crashes. | None | Slack: workflow failed | Fires only if this workflow is selected as its own Error workflow in Workflow settings. |
| Slack: workflow failed | n8n-nodes-base.slack | Sends global execution failure reports to Slack. | On workflow error | None | Set the channel here too (error runs do not pass through Configure). |

---

### 4. Reproducing the Workflow from Scratch

1. **Create Workflow Settings:**
   - Set Timezone to `America/New_York`.
   - Set Execution Order to `v1`.

2. **Add Input Nodes:**
   - **Node 1:** Create a **Manual Trigger** (`n8n-nodes-base.manualTrigger`) named `Run once now`.
   - **Node 2:** Create a **Schedule Trigger** (`n8n-nodes-base.scheduleTrigger`) named `Every day at 7:00`. Configure interval to run every `1` day at hour `7`, minute `0`.

3. **Add Configuration Node:**
   - **Node 3:** Create an **Edit Fields (Set)** node (`n8n-nodes-base.set`) named `Configure: NAICS, keywords and set-asides`.
   - Configure assignments:
     - `apiKey` (String): `YOUR_SAM_GOV_API_KEY`
     - `naics` (String): `541511, 541512, 541519`
     - `keywords` (String): `software, information technology, cloud`
     - `setAsides` (String): `SBA, 8A, SDVOSBC, WOSB, HZC`
     - `procurementTypes` (String): `o, k, p, r`
     - `states` (String): ``
     - `postedDays` (Number): `7`
     - `limit` (Number): `200`
     - `quietFirstRun` (Boolean): `true`
     - `slackChannel` (String): `#bid-alerts`
     - `emailTo` (String): `you@example.com`
   - Connect both `Run once now` and `Every day at 7:00` to this node.

4. **Add Query Builder Node:**
   - **Node 4:** Create a **Code** node (`n8n-nodes-base.code`) named `Build SAM.gov search`.
   - Set Mode to `Run Once for All Items`.
   - Paste the JavaScript logic from the original node to handle date calculations (`MM/dd/yyyy`) and query parameter generation.
   - Connect `Configure: NAICS, keywords and set-asides` to this node.

5. **Add HTTP Request Node:**
   - **Node 5:** Create an **HTTP Request** node (`n8n-nodes-base.httpRequest`) named `Search SAM.gov opportunities`.
   - Set Method to `GET`, URL to `https://api.sam.gov/opportunities/v2/search`.
   - Under Options, set Timeout to `60000` and Response Format to `JSON`.
   - Under Parameters, enable **Specify Query Parameters**, choose **Using JSON**, and set expression to `={{ JSON.stringify($json.query) }}`.
   - Set **On Error** to `Continue Using Error Output`.
   - Connect `Build SAM.gov search` to this node.

6. **Add Normalization & Filtering Node:**
   - **Node 6:** Create a **Code** node (`n8n-nodes-base.code`) named `Normalize, filter and key notices`.
   - Set Mode to `Run Once for All Items`.
   - Paste the normalization and filtering script logic.
   - Connect the main output of `Search SAM.gov opportunities` to this node.

7. **Add Deduplication Node:**
   - **Node 7:** Create a **Remove Duplicates** node (`n8n-nodes-base.removeDuplicates`) named `Skip notices already alerted`.
   - Set Operation to `Remove items seen in previous executions`.
   - Set Scope to `Workflow`, History Size to `10000`.
   - Set Dedupe Value expression to `={{ $json.alertKey }}`.
   - Connect `Normalize, filter and key notices` to this node.

8. **Add Quiet First Run Node:**
   - **Node 8:** Create a **Code** node (`n8n-nodes-base.code`) named `Quiet first run`.
   - Set Mode to `Run Once for All Items`.
   - Paste execution state check script logic.
   - Connect `Skip notices already alerted` to this node.

9. **Add Digest Builder Node:**
   - **Node 9:** Create a **Code** node (`n8n-nodes-base.code`) named `Build Slack and Gmail digests`.
   - Set Mode to `Run Once for All Items`.
   - Paste HTML and Slack string formatting logic.
   - Connect `Quiet first run` to this node.

10. **Add Output Delivery Nodes:**
    - **Node 10:** Create a **Slack** node (`n8n-nodes-base.slack`) named `Post digest to Slack`.
      - Configure resource and operation to post message.
      - Set Text expression to `={{ $json.slackText }}`.
      - Set Channel to name: `={{ $('Configure: NAICS, keywords and set-asides').first().json.slackChannel }}`.
      - Attach a Slack credential.
    - **Node 11:** Create a **Gmail** node (`n8n-nodes-base.gmail`) named `Send email digest`.
      - Configure resource to message, operation to send.
      - Set Send To expression to `={{ $('Configure: NAICS, keywords and set-asides').first().json.emailTo }}`.
      - Set Subject expression to `={{ $json.subject }}`.
      - Set Email Type to `HTML`, Message expression to `={{ $json.html }}`.
      - Attach a Gmail OAuth2 credential.
    - Connect `Build Slack and Gmail digests` to both delivery nodes in parallel.

11. **Add Error Handling Path:**
    - **Node 12:** Create a **Code** node (`n8n-nodes-base.code`) named `Format SAM.gov fetch error`.
      - Paste error scrubbing logic.
      - Connect to the error output of `Search SAM.gov opportunities`.
    - **Node 13:** Create a **Slack** node (`n8n-nodes-base.slack`) named `Slack: SAM.gov request failed`.
      - Set Text expression to `={{ $json.text }}`.
      - Set Channel name expression matching configuration.
      - Connect `Format SAM.gov fetch error` to this node.
    - **Node 14:** Create an **Error Trigger** node (`n8n-nodes-base.errorTrigger`) named `On workflow error`.
    - **Node 15:** Create a **Slack** node (`n8n-nodes-base.slack`) named `Slack: workflow failed`.
      - Set Text expression to `=:rotating_light: Workflow "{{ $json.workflow.name }}" failed at node "{{ $json.execution.lastNodeExecuted }}": {{ $json.execution.error.message }} {{ $json.execution.url || '' }}`.
      - Set Channel name to `#bid-alerts`.
      - Connect `On workflow error` to this node.
    - *(Note: Open Workflow Settings and designate this workflow as its own Error Workflow to activate the global error trigger).*

---

### 5. General Notes & Resources

| Note Content | Context or Link |
| :--- | :--- |
| Official SAM.gov API Documentation | [API Documentation](https://api.sam.gov/opportunities/v2/search) |
| Builder Credits | Built by Tallow Lane Labs. Unofficial; not affiliated with SAM.gov, GSA, Slack, or Google. |