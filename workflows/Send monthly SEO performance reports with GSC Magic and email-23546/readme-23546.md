Send monthly SEO performance reports with GSC Magic and email

https://n8nworkflows.xyz/workflows/send-monthly-seo-performance-reports-with-gsc-magic-and-email-23546


# Send monthly SEO performance reports with GSC Magic and email

### 1. Workflow Overview

This automated workflow generates and sends a KPI-focused monthly SEO performance report for a specified client using Google Search Console data via GSC Magic. It executes automatically on the 1st of every month, evaluates data, formats an HTML email with performance metrics and a daily clicks chart, and routes the message either to internal review or directly to the client depending on configuration settings.

The execution logic is structured into four main functional blocks:
- **1.1 Schedule & Configuration Initialization:** Triggers execution on a monthly schedule, initializes agency branding, and defines target client parameters.
- **1.2 Data Preprocessing & Validation:** Computes the previous month's date boundaries and validates whether the mandatory client parameters are present and correctly formatted.
- **1.3 Search Console Data Retrieval:** Interacts sequentially with the GSC Magic API to fetch daily clicks (with an attached PNG chart), traffic movers/drops, and keyword optimization opportunities.
- **1.4 Report Generation & Dispatch:** Compiles a mobile-friendly HTML email containing analytics, processes error handling routines if data retrieval fails, and routes the final output via SMTP based on the review mode status.

---

### 2. Block-by-Block Analysis

#### 2.1 Block 1: Schedule & Configuration Initialization
This block handles the scheduled start of the automation sequence and loads agency branding parameters, review preferences, and target client details.

- **Nodes Involved:**
  - `1st of every month at 07:00`
  - `Settings`

- **Node Details:**
  - **1st of every month at 07:00**
    - *Type & Technical Role:* `n8n-nodes-base.scheduleTrigger` (Trigger Node)
    - *Configuration Choices:* Configured to trigger on a monthly interval, specifically on day 1 of every month at 07:00 AM.
    - *Key Expressions/Variables:* Uses the instance/workflow time zone configuration.
    - *Input/Output Connections:* Output connects to the `Settings` node.
    - *Version Requirements:* v1.2
    - *Edge Cases/Failure Types:* Will fail to fire if the n8n instance is offline, paused, or suspended during the scheduled timestamp.

  - **Settings**
    - *Type & Technical Role:* `n8n-nodes-base.set` (Data Transformation / Initialization Node)
    - *Configuration Choices:* Assigns static variables representing agency metadata and client configurations.
    - *Key Expressions/Variables:* Defines fields including `agencyName`, `senderEmail`, `brandColor`, `reviewMode` (boolean), `reviewEmail`, `clientSite`, `clientName`, and `clientEmail`.
    - *Input/Output Connections:* Input from `1st of every month at 07:00`; output connects to `Read client and last month`.
    - *Version Requirements:* v3.4
    - *Edge Cases/Failure Types:* Incorrect data types (e.g., passing a string where boolean is expected for `reviewMode`) can trigger evaluation errors downstream.

---

#### 2.2 Block 2: Data Preprocessing & Validation
This block calculates the exact UTC date range for the previous calendar month, checks for data completeness, and branches execution based on validity.

- **Nodes Involved:**
  - `Read client and last month`
  - `Client details complete?`
  - `Explain the missing details`

- **Node Details:**
  - **Read client and last month**
    - *Type & Technical Role:* `n8n-nodes-base.code` (JavaScript Execution Node)
    - *Configuration Choices:* Executes custom JavaScript to parse configuration values and dynamically calculate the first and last day of the previous calendar month in UTC format.
    - *Key Expressions/Variables:* Reads `$('Settings').first().json`. Generates `startDate`, `endDate`, `monthName`, and an email regex validation check (`emailOk`).
    - *Input/Output Connections:* Input from `Settings`; output connects to `Client details complete?`.
    - *Version Requirements:* v2
    - *Edge Cases/Failure Types:* JavaScript runtime failures if Settings fields are undefined. Invalid regex evaluation if email strings contain abnormal characters.

  - **Client details complete?**
    - *Type & Technical Role:* `n8n-nodes-base.if` (Conditional Branching Node)
    - *Configuration Choices:* Evaluates the boolean property `$json.valid`.
    - *Key Expressions/Variables:* `={{ $json.valid }}`
    - *Input/Output Connections:* Input from `Read client and last month`. True branch connects to `GSC Magic: daily clicks with chart`; False branch connects to `Explain the missing details`.
    - *Version Requirements:* v2.2
    - *Edge Cases/Failure Types:* Misconfigured client parameters route execution into the error path unnecessarily.

  - **Explain the missing details**
    - *Type & Technical Role:* `n8n-nodes-base.code` (JavaScript Execution Node)
    - *Configuration Choices:* Runs once per item to generate an HTML warning template detailing which settings are missing or incomplete.
    - *Key Expressions/Variables:* Incorporates custom inline CSS styling blocks (`emailLayout`) and outputs alert parameters.
    - *Input/Output Connections:* Input from the False branch of `Client details complete?`; output connects to `Tell me it failed`.
    - *Version Requirements:* v2
    - *Edge Cases/Failure Types:* Execution halts if internal template syntax throws runtime errors.

---

#### 2.3 Block 3: Search Console Data Retrieval
This block communicates with the GSC Magic API sequentially to retrieve performance metrics, visual charts, traffic movers, and keyword optimization opportunities.

- **Nodes Involved:**
  - `GSC Magic: daily clicks with chart`
  - `Keep chart and totals`
  - `GSC Magic: top movers`
  - `GSC Magic: opportunities`

- **Node Details:**
  - **GSC Magic: daily clicks with chart**
    - *Type & Technical Role:* `n8n-nodes-base.httpRequest` (API Request Node)
    - *Configuration Choices:* Sends a JSON-RPC payload via POST to the GSC Magic endpoint requesting daily analytics and chart generation. Configured with a 180,000ms timeout and error continuation (`onError: continueRegularOutput`).
    - *Key Expressions/Variables:* Uses `={{ JSON.stringify({ jsonrpc: '2.0', id: 1, method: 'tools/call', params: { name: 'gsc_query_analytics', arguments: { site: $json.site, dimensions: ['date'], start_date: $json.startDate, end_date: $json.endDate, limit: 31, data_state: 'final', chart: true } } }) }}`.
    - *Input/Output Connections:* Input from the True branch of `Client details complete?`; output connects to `Keep chart and totals`.
    - *Version Requirements:* v4.2
    - *Credential Requirements:* Requires an HTTP Bearer Auth credential mapped to a valid GSC Magic access token.
    - *Edge Cases/Failure Types:* HTTP 401 Unauthorized errors if access tokens are invalid or expired; timeout issues if the remote MCP service experiences latency.

  - **Keep chart and totals**
    - *Type & Technical Role:* `n8n-nodes-base.code` (JavaScript Execution Node)
    - *Configuration Choices:* Unwraps the JSON-RPC response, aggregates total impressions, computes weighted average position, and extracts the generated PNG chart binary stream.
    - *Key Expressions/Variables:* Accesses `$('Read client and last month').item.json` and parses incoming binary image payloads.
    - *Input/Output Connections:* Input from `GSC Magic: daily clicks with chart`; output connects to `GSC Magic: top movers`.
    - *Version Requirements:* v2
    - *Edge Cases/Failure Types:* Parsing failures if the API returns malformed text instead of structured JSON.

  - **GSC Magic: top movers**
    - *Type & Technical Role:* `n8n-nodes-base.httpRequest` (API Request Node)
    - *Configuration Choices:* Sends a JSON-RPC POST request to retrieve traffic drops and gains for pages during the specified timeframe. Timeout set to 180,000ms.
    - *Key Expressions/Variables:* References site, `startDate`, and `endDate` from `$('Read client and last month').item.json`.
    - *Input/Output Connections:* Input from `Keep chart and totals`; output connects to `GSC Magic: opportunities`.
    - *Version Requirements:* v4.2
    - *Credential Requirements:* HTTP Bearer Auth credential (GSC Magic token).
    - *Edge Cases/Failure Types:* API rate limiting or subscription plan restrictions.

  - **GSC Magic: opportunities**
    - *Type & Technical Role:* `n8n-nodes-base.httpRequest` (API Request Node)
    - *Configuration Choices:* Sends a JSON-RPC POST request querying quick-win ranking opportunities (minimum 50 impressions, limit 3).
    - *Key Expressions/Variables:* Uses parameters from `Read client and last month`.
    - *Input/Output Connections:* Input from `GSC Magic: top movers`; output connects to `Write the report email`.
    - *Version Requirements:* v4.2
    - *Credential Requirements:* HTTP Bearer Auth credential.
    - *Edge Cases/Failure Types:* Empty response arrays if the site has insufficient impression volume.

---

#### 2.4 Block 4: Report Generation & Dispatch
This block compiles all gathered metrics and attachments into a cohesive HTML email, verifies building success, and routes the message to the designated recipient.

- **Nodes Involved:**
  - `Write the report email`
  - `Report built?`
  - `Send the report`
  - `Tell me it failed`

- **Node Details:**
  - **Write the report email**
    - *Type & Technical Role:* `n8n-nodes-base.code` (JavaScript Execution Node)
    - *Configuration Choices:* Combines data streams from previous steps, handles error conditions, builds responsive HTML layout structures, and packages the binary chart attachment.
    - *Key Expressions/Variables:* Interrogates upstream nodes via expression calls including `$('Keep chart and totals').item` and `$('GSC Magic: top movers').item.json`.
    - *Input/Output Connections:* Input from `GSC Magic: opportunities`; output connects to `Report built?`.
    - *Version Requirements:* v2
    - *Edge Cases/Failure Types:* Script exceptions if payload data structures do not match expected schemas.

  - **Report built?**
    - *Type & Technical Role:* `n8n-nodes-base.if` (Conditional Branching Node)
    - *Configuration Choices:* Evaluates the boolean parameter `$json.ok` to determine whether the report compilation succeeded.
    - *Key Expressions/Variables:* `={{ $json.ok }}`
    - *Input/Output Connections:* Input from `Write the report email`. True branch connects to `Send the report`; False branch connects to `Tell me it failed`.
    - *Version Requirements:* v2.2
    - *Edge Cases/Failure Types:* Misrouted notifications if data flags are improperly set.

  - **Send the report**
    - *Type & Technical Role:* `n8n-nodes-base.emailSend` (Email Dispatch Node)
    - *Configuration Choices:* Sends an HTML-formatted email message with binary attachment support enabled for the chart image.
    - *Key Expressions/Variables:* 
      - To: `={{ $json.to }}`
      - From: `={{ $('Settings').first().json.senderEmail }}`
      - Subject: `={{ $json.subject }}`
      - HTML Body: `={{ $json.html }}`
      - Attachments: `chart`
    - *Input/Output Connections:* Input from the True branch of `Report built?`. Terminal node.
    - *Version Requirements:* v2.1
    - *Credential Requirements:* SMTP (or alternative email service provider) credentials.
    - *Edge Cases/Failure Types:* SMTP authentication errors, rejection by recipient mail servers due to sender policy framework (SPF/DKIM) mismatches, or file size limits on attachments.

  - **Tell me it failed**
    - *Type & Technical Role:* `n8n-nodes-base.emailSend` (Email Dispatch Node)
    - *Configuration Choices:* Sends an error notification email explaining why the SEO report could not be compiled or sent.
    - *Key Expressions/Variables:* 
      - To: `={{ $json.to }}`
      - From: `={{ $('Settings').first().json.senderEmail }}`
      - Subject: `={{ $json.subject }}`
      - HTML Body: `={{ $json.html }}`
    - *Input/Output Connections:* Inputs from `Explain the missing details` and the False branch of `Report built?`. Terminal node.
    - *Version Requirements:* v2.1
    - *Credential Requirements:* SMTP credentials.
    - *Edge Cases/Failure Types:* Delivery failures if internal review addresses are invalid.

---

### 3. Summary Table

| Node Name | Node Type | Functional Role | Input Node(s) | Output Node(s) | Sticky Note |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `1st of every month at 07:00` | `scheduleTrigger` | Triggers execution monthly | None | `Settings` | ## Monthly client SEO report by email<br>On the 1st of every month this workflow writes your client an email about the month that just ended... (truncated, see Overview note) |
| `Settings` | `set` | Initializes agency and client variables | `1st of every month at 07:00` | `Read client and last month` | ## Step 1: Configure<br>- **agencyName**: shown in the email header and signature.<br>- **senderEmail**: the From address... |
| `Read client and last month` | `code` | Computes date ranges and parses client settings | `Settings` | `Client details complete?` | ## Step 2: Check the client<br>Reads the client from Settings and works out last month's dates. Missing details get a "not sent" email and cost no calls. |
| `Client details complete?` | `if` | Validates presence of necessary configuration data | `Read client and last month` | `GSC Magic: daily clicks with chart`, `Explain the missing details` | ## Step 2: Check the client<br>Reads the client from Settings and works out last month's dates. Missing details get a "not sent" email and cost no calls. |
| `Explain the missing details` | `code` | Generates HTML notification for incomplete settings | `Client details complete?` | `Tell me it failed` | ## Step 2: Check the client<br>Reads the client from Settings and works out last month's dates. Missing details get a "not sent" email and cost no calls. |
| `GSC Magic: daily clicks with chart` | `httpRequest` | Fetches daily performance metrics and chart image | `Client details complete?` | `Keep chart and totals` | ## Step 3: Pull the month<br>Three calls: daily clicks with a chart, top movers against the previous period, opportunities. |
| `Keep chart and totals` | `code` | Processes raw GSC payload and extracts binary assets | `GSC Magic: daily clicks with chart` | `GSC Magic: top movers` | ## Step 3: Pull the month<br>Three calls: daily clicks with a chart, top movers against the previous period, opportunities. |
| `GSC Magic: top movers` | `httpRequest` | Fetches top gaining and losing pages | `Keep chart and totals` | `GSC Magic: opportunities` | ## Step 3: Pull the month<br>Three calls: daily clicks with a chart, top movers against the previous period, opportunities. |
| `GSC Magic: opportunities` | `httpRequest` | Retrieves quick-win keyword opportunities | `GSC Magic: top movers` | `Write the report email` | ## Step 3: Pull the month<br>Three calls: daily clicks with a chart, top movers against the previous period, opportunities. |
| `Write the report email` | `code` | Compiles analytics into a responsive HTML email | `GSC Magic: opportunities` | `Report built?` | ## Step 4: Write and send<br>Builds the email with the chart attached. Review mode sends it to you; a failed report gets a "not sent" email. |
| `Report built?` | `if` | Verifies successful report generation | `Write the report email` | `Send the report`, `Tell me it failed` | ## Step 4: Write and send<br>Builds the email with the chart attached. Review mode sends it to you; a failed report gets a "not sent" email. |
| `Send the report` | `emailSend` | Dispatches the compiled SEO report to client or review inbox | `Report built?` | None | ## Step 4: Write and send<br>Builds the email with the chart attached. Review mode sends it to you; a failed report gets a "not sent" email. |
| `Tell me it failed` | `emailSend` | Sends error reports to the agency review address | `Explain the missing details`, `Report built?` | None | ## Step 4: Write and send<br>Builds the email with the chart attached. Review mode sends it to you; a failed report gets a "not sent" email. |

---

### 4. Reproducing the Workflow from Scratch

To rebuild this workflow manually from scratch in an n8n instance, follow these sequential steps:

1. **Create the Trigger Node**
   - Add a **Schedule Trigger** node (`n8n-nodes-base.scheduleTrigger`).
   - Configure the rule to trigger on interval: `Months`, at hour `7`, on day of month `1`.
   - Name the node: `1st of every month at 07:00`.

2. **Add the Configuration Node**
   - Add a **Set** node (`n8n-nodes-base.set`).
   - Connect the schedule trigger output to this node.
   - Name the node: `Settings`.
   - Assign the following string, boolean, and configuration fields under assignments:
     - `agencyName` (String): Your Agency
     - `senderEmail` (String): reports@your-agency.com
     - `brandColor` (String): #2563eb
     - `reviewMode` (Boolean): true
     - `reviewEmail` (String): you@your-agency.com
     - `clientSite` (String): example.com
     - `clientName` (String): Example Inc.
     - `clientEmail` (String): client@example.com

3. **Add Date Processing & Validation**
   - Add a **Code** node (`n8n-nodes-base.code`) named `Read client and last month`. Connect it to `Settings`.
   - Insert JavaScript code that reads the `Settings` assignments, calculates the start and end dates of the previous UTC calendar month, formats ISO strings, and sets a validation flag (`valid`).
   - Add an **If** node (`n8n-nodes-base.if`) named `Client details complete?`. Connect `Read client and last month` to it.
   - Configure the condition to check if `{{ $json.valid }}` equals `true`.
   - Add a second **Code** node named `Explain the missing details`. Connect the *False* output branch of `Client details complete?` to this node.

4. **Set up GSC Magic API Requests**
   - Create a generic HTTP Bearer Auth credential using your GSC Magic access token (`gsm_...`).
   - Add an **HTTP Request** node (`n8n-nodes-base.httpRequest`) named `GSC Magic: daily clicks with chart`. Connect it to the *True* output of `Client details complete?`.
     - Method: `POST`
     - URL: `https://mcp.gscmagic.com/mcp`
     - Authentication: Generic Credential Type -> HTTP Bearer Auth
     - Timeout: `180000`
     - Error handling: Set **On Error** to `Continue Regular Output`.
     - Body Type: `JSON`
     - Body Content: JSON-RPC payload invoking `gsc_query_analytics` with `chart: true`.
   - Add a **Code** node named `Keep chart and totals`. Connect it to `GSC Magic: daily clicks with chart`.
   - Add a second **HTTP Request** node named `GSC Magic: top movers`. Connect it to `Keep chart and totals`.
     - Configure with method `POST`, URL `https://mcp.gscmagic.com/mcp`, and Bearer Auth.
     - Body: JSON-RPC payload invoking `report_traffic_drops`.
   - Add a third **HTTP Request** node named `GSC Magic: opportunities`. Connect it to `GSC Magic: top movers`.
     - Configure with method `POST`, URL `https://mcp.gscmagic.com/mcp`, and Bearer Auth.
     - Body: JSON-RPC payload invoking `report_quick_wins`.

5. **Format and Dispatch the Email Report**
   - Add a **Code** node named `Write the report email`. Connect it to `GSC Magic: opportunities`.
   - Add an **If** node named `Report built?`. Connect `Write the report email` to it.
     - Condition: check if `{{ $json.ok }}` equals `true`.
   - Add an **Email Send** node (`n8n-nodes-base.emailSend`) named `Send the report`. Connect it to the *True* output of `Report built?`.
     - Configure recipient, sender, subject, and HTML body expressions.
     - Include binary options to attach `chart`.
     - Configure SMTP credentials.
   - Add a second **Email Send** node named `Tell me it failed`. Connect it to both the *False* output of `Report built?` and the output of `Explain the missing details`.
     - Configure error notification email parameters and SMTP credentials.

---

### 5. General Notes & Resources

| Note Content | Context or Link |
| :--- | :--- |
| GSC Magic Dashboard & Access Token Generation | [GSC Magic Dashboard](https://app.gscmagic.com) |
| Platform Branding & Implementation Instructions | Monthly SEO report email template with GSC Magic integration. |