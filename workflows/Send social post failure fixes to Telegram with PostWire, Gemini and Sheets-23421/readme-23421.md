Send social post failure fixes to Telegram with PostWire, Gemini and Sheets

https://n8nworkflows.xyz/workflows/send-social-post-failure-fixes-to-telegram-with-postwire--gemini-and-sheets-23421


# Send social post failure fixes to Telegram with PostWire, Gemini and Sheets

### 1. Workflow Overview

This workflow automates the monitoring, filtering, and remediation of social media publishing failures captured via PostWire. When a post fails or an account loses authentication, the workflow translates technical errors into plain language, checks for duplicate alerts to prevent notification spam, assesses the broader impact on scheduled posts, and delivers actionable alerts via Telegram (with a Gmail fallback).

The workflow logic is divided into the following functional blocks:
- **1.1 Input Reception & Normalization:** Captures failure webhooks, sets global alert parameters, and parses raw errors into human-readable causes and fixes.
- **1.2 Deduplication & Initial Logging:** Queries Google Sheets to check whether a similar alert was sent recently, logging repeat events silently if they fall within the quiet window.
- **1.3 Impact Assessment & Gemini Fallback:** Checks platform connection health, counts at-risk queued posts, and uses Google Gemini to generate fixes for unrecognized error codes.
- **1.4 Reconnection Handling & Notification Delivery:** Generates time-limited reconnect links when sessions expire, formats messages for Telegram, handles email fallbacks, and records final statuses in Google Sheets.

---

### 2. Block-by-Block Analysis

#### 1.1 Input Reception & Normalization
- **Overview:** Initializes upon receiving failure webhooks from PostWire, sets global variables for notification targets and time zones, and transforms technical error payloads into structured, readable event objects.
- **Nodes Involved:** `When a post fails or a login expires`, `Alert settings`, `Explain the failure`
- **Node Details:**
  - **When a post fails or a login expires**
    - Type and technical role: `n8n-nodes-postwire.postWireTrigger` (Webhook Trigger)
    - Configuration: Listens to events `post.failed` and `connection.reauth_required`. Requires a publicly reachable n8n instance via HTTPS.
    - Input connections: None (Entry point)
    - Output connections: `Alert settings`
    - Failure types: Webhook delivery failures if n8n is offline or unreachable publicly.
  - **Alert settings**
    - Type and technical role: `n8n-nodes-base.set` (Parameters Setter)
    - Configuration: Defines global string and number variables (`telegram_chat_id`, `email`, `timezone`, `quiet_minutes`).
    - Input connections: `When a post fails or a login expires`
    - Output connections: `Explain the failure`
    - Failure types: Missing or incorrect parameter types.
  - **Explain the failure**
    - Type and technical role: `n8n-nodes-base.code` (JavaScript Data Transformation)
    - Configuration: Maps platform identifiers, parses error codes against a dictionary of known causes/fixes, and builds a composite lookup key (`network:brand_id:code`).
    - Input connections: `Alert settings`
    - Output connections: `Read the alert log`
    - Failure types: JavaScript execution errors if incoming event payloads are malformed.

#### 1.2 Deduplication & Initial Logging
- **Overview:** Reads the historical alert log from Google Sheets to determine if the current issue is a duplicate within the configured quiet window.
- **Nodes Involved:** `Read the alert log`, `Is it a repeat?`, `New problem?`, `Log the repeat`
- **Node Details:**
  - **Read the alert log**
    - Type and technical role: `n8n-nodes-base.googleSheets` (Spreadsheet Reader)
    - Configuration: Performs a row lookup matching the generated `key` column.
    - Input connections: `Explain the failure`
    - Output connections: `Is it a repeat?`
    - Failure types: Google Sheets API authentication failure, missing spreadsheet ID, or rate limiting.
  - **Is it a repeat?**
    - Type and technical role: `n8n-nodes-base.code` (JavaScript Data Analysis)
    - Configuration: Compares log timestamps against the current time minus `quiet_minutes` to flag repeated events.
    - Input connections: `Read the alert log`
    - Output connections: `New problem?`
    - Failure types: Timezone parsing errors.
  - **New problem?**
    - Type and technical role: `n8n-nodes-base.if` (Conditional Branching)
    - Configuration: Evaluates whether the `repeat` property is `false`.
    - Input connections: `Is it a repeat?`
    - Output connections: `Check the connection` (if true), `Log the repeat` (if false)
  - **Log the repeat**
    - Type and technical role: `n8n-nodes-base.googleSheets` (Spreadsheet Writer)
    - Configuration: Appends a row indicating the event is a duplicate within the quiet window.
    - Input connections: `New problem?` (false branch)
    - Output connections: None (Terminal node for repeats)
    - Failure types: Spreadsheet write errors or schema mismatches.

#### 1.3 Impact Assessment & Gemini Fallback
- **Overview:** Evaluates connection health, scans queued posts at risk on the same platform, and invokes Google Gemini to generate plain-language explanations for unknown error codes.
- **Nodes Involved:** `Check the connection`, `Find the queued posts`, `Build the alert`, `Known error?`, `Explain it with Gemini`, `Add the Gemini fix`
- **Node Details:**
  - **Check the connection**
    - Type and technical role: `n8n-nodes-postwire.postWire` (API Request)
    - Configuration: Checks health status for the specified platform (`connection:checkHealth`). Set to continue execution on error.
    - Input connections: `New problem?` (true branch)
    - Output connections: `Find the queued posts`
    - Failure types: PostWire API timeouts or invalid credentials.
  - **Find the queued posts**
    - Type and technical role: `n8n-nodes-postwire.postWire` (API Request)
    - Configuration: Retrieves all scheduled posts (`scheduledPost:getAll`) to calculate blast radius.
    - Input connections: `Check the connection`
    - Output connections: `Build the alert`
    - Failure types: API rate limits or pagination limits.
  - **Build the alert**
    - Type and technical role: `n8n-nodes-base.code` (JavaScript Data Transformation)
    - Configuration: Aggregates connection health, queued post counts, and calculates at-risk totals.
    - Input connections: `Find the queued posts`
    - Output connections: `Known error?`
  - **Known error?**
    - Type and technical role: `n8n-nodes-base.if` (Conditional Branching)
    - Configuration: Evaluates whether `known` is true.
    - Input connections: `Build the alert`
    - Output connections: `Needs a new sign-in?` (if true), `Explain it with Gemini` (if false)
  - **Explain it with Gemini**
    - Type and technical role: `@n8n/n8n-nodes-langchain.googleGemini` (AI Text Generation)
    - Configuration: Uses model `models/gemini-2.5-flash` with a strict JSON system prompt to explain unrecognized errors.
    - Input connections: `Known error?` (false branch)
    - Output connections: `Add the Gemini fix`
    - Failure types: Gemini API rate limits, invalid output formatting, or auth errors.
  - **Add the Gemini fix**
    - Type and technical role: `n8n-nodes-base.code` (JavaScript Data Transformation)
    - Configuration: Parses Gemini's JSON output to extract cause and fix parameters.
    - Input connections: `Explain it with Gemini`
    - Output connections: `Needs a new sign-in?`

#### 1.4 Reconnection Handling & Notification Delivery
- **Overview:** Generates reconnect links when sessions expire, formats notification payloads, sends alerts via Telegram with a Gmail fallback, and records the final outcome in Google Sheets.
- **Nodes Involved:** `Needs a new sign-in?`, `Create a reconnect link`, `Add the reconnect link`, `Write the alert`, `Send the alert on Telegram`, `Email me the alert instead`, `Log the alert`
- **Node Details:**
  - **Needs a new sign-in?**
    - Type and technical role: `n8n-nodes-base.if` (Conditional Branching)
    - Configuration: Evaluates whether `needs_reconnect` is true.
    - Input connections: `Known error?` (true branch), `Add the Gemini fix`
    - Output connections: `Create a reconnect link` (if true), `Write the alert` (if false)
  - **Create a reconnect link**
    - Type and technical role: `n8n-nodes-postwire.postWire` (API Request)
    - Configuration: Generates a temporary connection link (`connection:createConnectLink`). Set to continue on error.
    - Input connections: `Needs a new sign-in?` (true branch)
    - Output connections: `Add the reconnect link`
    - Failure types: Expired or invalid PostWire tokens.
  - **Add the reconnect link**
    - Type and technical role: `n8n-nodes-base.code` (JavaScript Data Transformation)
    - Configuration: Injects the generated URL into the alert payload.
    - Input connections: `Create a reconnect link`
    - Output connections: `Write the alert`
  - **Write the alert**
    - Type and technical role: `n8n-nodes-base.code` (JavaScript Data Transformation)
    - Configuration: Generates HTML formatted strings for Telegram and plain text strings for email.
    - Input connections: `Needs a new sign-in?` (false branch), `Add the reconnect link`
    - Output connections: `Send the alert on Telegram`
  - **Send the alert on Telegram**
    - Type and technical role: `n8n-nodes-base.telegram` (Messaging)
    - Configuration: Sends an HTML-formatted message to the chat ID configured in `Alert settings`. Configured with error routing (`continueErrorOutput`).
    - Input connections: `Write the alert`
    - Output connections: `Log the alert` (success branch), `Email me the alert instead` (error branch)
    - Failure types: Invalid chat IDs, blocked bot permissions, or Telegram API outages.
  - **Email me the alert instead**
    - Type and technical role: `n8n-nodes-base.gmail` (Email)
    - Configuration: Sends plain-text fallback notification to the configured email address.
    - Input connections: `Send the alert on Telegram` (error branch)
    - Output connections: `Log the alert`
    - Failure types: OAuth2 token expiration or Gmail sending limits.
  - **Log the alert**
    - Type and technical role: `n8n-nodes-base.googleSheets` (Spreadsheet Writer)
    - Configuration: Appends the final notification status, error details, and links to the alert log sheet.
    - Input connections: `Send the alert on Telegram`, `Email me the alert instead`
    - Output connections: None (Terminal node)
    - Failure types: Spreadsheet write errors.

---

### 3. Summary Table

| Node Name | Node Type | Functional Role | Input Node(s) | Output Node(s) | Sticky Note |
| :--- | :--- | :--- | :--- | :--- | :--- |
| When a post fails or a login expires | n8n-nodes-postwire.postWireTrigger | Webhook Trigger | None | Alert settings | ## A Telegram alert with the fix every time a social post fails<br>For anyone who posts from n8n or PostWire to TikTok, Instagram, YouTube, LinkedIn, Facebook or Bluesky and only finds out days later that a post never went out.<br><br>### How it works<br>1. **PostWire Trigger** starts on every failed post and every network login that expired, from any workflow, the dashboard or an AI assistant.<br>2. **Explain the failure** turns the error code into a plain-words cause and fix. Codes it does not know go to **Gemini**, which writes them for a non-technical reader.<br>3. **Read the alert log** (Google Sheets) keeps it to one alert per problem per hour: a broken login does not send twenty messages.<br>4. **Check the connection** and **Find the queued posts** (PostWire) say whether the account can still publish and how many scheduled posts on that network will fail the same way.<br>5. When the login is the problem, PostWire makes a **one-hour reconnect link** for that network.<br>6. The alert goes to Telegram (Gmail if Telegram fails) and every alert or skipped repeat is logged in the sheet.<br><br>### Setup<br>1. Install the verified **PostWire** node and add a **PostWire API** credential with your API key. n8n must be reachable at a public https address for the trigger.<br>2. Add Telegram, Gmail, Google Sheets and Gemini credentials. Make a sheet with the columns time, key, network, account, code, problem, fix, at_risk, status, label and link, and pick it in the three Sheets nodes.<br>3. Set your Telegram chat ID, email, time zone and quiet window in **Alert settings**, then activate the workflow.<br><br>### Customize<br>Add your own codes and fixes in **Explain the failure**, or filter the trigger by brand for one alert chat per client. |
| Alert settings | n8n-nodes-base.set | Parameters Setter | When a post fails or a login expires | Explain the failure | ## A post failed<br>The event, your settings and the cause and fix in plain words. |
| Explain the failure | n8n-nodes-base.code | Code Transformation | Alert settings | Read the alert log | ## A post failed<br>The event, your settings and the cause and fix in plain words. |
| Read the alert log | n8n-nodes-base.googleSheets | Spreadsheet Reader | Explain the failure | Is it a repeat? | ## 2. Once per problem<br>Repeats within the quiet window are only logged. |
| Is it a repeat? | n8n-nodes-base.code | Code Analysis | Read the alert log | New problem? | ## 2. Once per problem<br>Repeats within the quiet window are only logged. |
| New problem? | n8n-nodes-base.if | Conditional Branching | Is it a repeat? | Check the connection, Log the repeat | ## 2. Once per problem<br>Repeats within the quiet window are only logged. |
| Log the repeat | n8n-nodes-base.googleSheets | Spreadsheet Writer | New problem? | None | ## 2. Once per problem<br>Repeats within the quiet window are only logged. |
| Check the connection | n8n-nodes-postwire.postWire | API Request | New problem? | Find the queued posts | ## 3. What else will fail<br>Can the account still publish, and which queued posts are at risk. |
| Find the queued posts | n8n-nodes-postwire.postWire | API Request | Check the connection | Build the alert | ## 3. What else will fail<br>Can the account still publish, and which queued posts are at risk. |
| Build the alert | n8n-nodes-base.code | Code Transformation | Find the queued posts | Known error? | ## 4. Fix in plain words<br>Gemini explains the errors the table does not know. |
| Known error? | n8n-nodes-base.if | Conditional Branching | Build the alert | Needs a new sign-in?, Explain it with Gemini | ## 4. Fix in plain words<br>Gemini explains the errors the table does not know. |
| Explain it with Gemini | @n8n/n8n-nodes-langchain.googleGemini | AI Text Generation | Known error? | Add the Gemini fix | ## 4. Fix in plain words<br>Gemini explains the errors the table does not know. |
| Add the Gemini fix | n8n-nodes-base.code | Code Transformation | Explain it with Gemini | Needs a new sign-in? | ## 4. Fix in plain words<br>Gemini explains the errors the table does not know. |
| Needs a new sign-in? | n8n-nodes-base.if | Conditional Branching | Known error?, Add the Gemini fix | Create a reconnect link, Write the alert | ## 5. Alert and log<br>Reconnect link, Telegram or email, and a row in the log. |
| Create a reconnect link | n8n-nodes-postwire.postWire | API Request | Needs a new sign-in? | Add the reconnect link | ## 5. Alert and log<br>Reconnect link, Telegram or email, and a row in the log. |
| Add the reconnect link | n8n-nodes-base.code | Code Transformation | Create a reconnect link | Write the alert | ## 5. Alert and log<br>Reconnect link, Telegram or email, and a row in the log. |
| Write the alert | n8n-nodes-base.code | Code Transformation | Needs a new sign-in?, Add the reconnect link | Send the alert on Telegram | ## 5. Alert and log<br>Reconnect link, Telegram or email, and a row in the log. |
| Send the alert on Telegram | n8n-nodes-base.telegram | Messaging | Write the alert | Log the alert, Email me the alert instead | ## 5. Alert and log<br>Reconnect link, Telegram or email, and a row in the log. |
| Email me the alert instead | n8n-nodes-base.gmail | Email | Send the alert on Telegram (Error) | Log the alert | ## 5. Alert and log<br>Reconnect link, Telegram or email, and a row in the log. |
| Log the alert | n8n-nodes-base.googleSheets | Spreadsheet Writer | Send the alert on Telegram, Email me the alert instead | None | ## 5. Alert and log<br>Reconnect link, Telegram or email, and a row in the log. |

---

### 4. Reproducing the Workflow from Scratch

1. **Create Trigger Node:** Add a `PostWire Trigger` node (`When a post fails or a login expires`). Configure it to listen to `post.failed` and `connection.reauth_required` events. Ensure your n8n instance uses a public HTTPS URL. Set up PostWire API credentials.
2. **Create Settings Node:** Add a `Set` node named `Alert settings`. Add string assignments for `telegram_chat_id`, `email` (default: `you@example.com`), `timezone` (default: `America/New_York`), and a number assignment for `quiet_minutes` (default: `60`). Connect the trigger to this node.
3. **Create Failure Explanation Code Node:** Add a `Code` node named `Explain the failure`. Paste the JavaScript provided in the workflow JSON to map network names and error codes. Connect `Alert settings` to this node.
4. **Create Sheet Reader Node:** Add a `Google Sheets` node named `Read the alert log`. Set operation to `Read` with a lookup filter matching `key`. Connect `Explain the failure` to this node. Configure Google Sheets credentials and select your target document and sheet.
5. **Create Repeat Analysis Code Node:** Add a `Code` node named `Is it a repeat?` using the provided duplication-checking logic. Connect `Read the alert log` to this node.
6. **Create Repeat Evaluation IF Node:** Add an `IF` node named `New problem?`. Configure it to check whether `repeat` is `false`. Connect `Is it a repeat?` to this node.
7. **Create Repeat Logger Node:** Add a `Google Sheets` node named `Log the repeat`. Set operation to `Append` and map columns (`time`, `key`, `network`, `account`, `code`, `problem`, `fix`, `at_risk`, `status`, `label`, `link`). Connect the `false` branch of `New problem?` to this node.
8. **Create Connection Health Check Node:** Add a `PostWire` node named `Check the connection`. Set resource to `Connection`, operation to `checkHealth`, platform to `={{ $json.platform }}`, and enable `Continue Regular Output on Error`. Connect the `true` branch of `New problem?` to this node.
9. **Create Queued Posts Finder Node:** Add a `PostWire` node named `Find the queued posts`. Set resource to `Scheduled Post`, operation to `Get All`, and enable `Execute Once`. Connect `Check the connection` to this node.
10. **Create Alert Builder Code Node:** Add a `Code` node named `Build the alert` using the provided aggregation logic. Connect `Find the queued posts` to this node.
11. **Create Known Error IF Node:** Add an `IF` node named `Known error?`. Check whether `known` is `true`. Connect `Build the alert` to this node.
12. **Create Gemini AI Node:** Add a `Google Gemini Chat Model` node named `Explain it with Gemini`. Select model `models/gemini-2.5-flash`, set resource to `Text`, operation to `Message`, enable `JSON Output`, and provide the system message restricting output to `{"cause": "...", "fix": "..."}`. Connect the `false` branch of `Known error?` to this node. Configure Google Gemini credentials.
13. **Create Gemini Fix Code Node:** Add a `Code` node named `Add the Gemini fix` to parse Gemini's JSON response. Connect `Explain it with Gemini` to this node.
14. **Create Re-auth IF Node:** Add an `IF` node named `Needs a new sign-in?`. Check whether `needs_reconnect` is `true`. Connect both the `true` branch of `Known error?` and `Add the Gemini fix` to this node.
15. **Create Reconnect Link Node:** Add a `PostWire` node named `Create a reconnect link`. Set resource to `Connection`, operation to `Create Connect Link`, platform to `={{ $json.platform }}`, and enable `Continue Regular Output on Error`. Connect the `true` branch of `Needs a new sign-in?` to this node.
16. **Create Reconnect Link Code Node:** Add a `Code` node named `Add the reconnect link` to attach the URL. Connect `Create a reconnect link` to this node.
17. **Create Alert Formatter Code Node:** Add a `Code` node named `Write the alert` to generate HTML and plain text messages. Connect both the `false` branch of `Needs a new sign-in?` and `Add the reconnect link` to this node.
18. **Create Telegram Node:** Add a `Telegram` node named `Send the alert on Telegram`. Set resource to `Message`, operation to `Send Message`, chat ID to `={{ $('Alert settings').first().json.telegram_chat_id }}`, parse mode to `HTML`, and enable `Continue Error Output` on error connections. Connect `Write the alert` to this node. Configure Telegram Bot credentials.
19. **Create Gmail Fallback Node:** Add a `Gmail` node named `Email me the alert instead`. Set send to `={{ $('Alert settings').first().json.email }}`, subject to alert title, and email type to `Text`. Connect the error branch (`continueErrorOutput`) of `Send the alert on Telegram` to this node. Configure Gmail OAuth2 credentials.
20. **Create Final Log Node:** Add a `Google Sheets` node named `Log the alert`. Set operation to `Append` and map all columns referencing the alert output fields. Connect both the success branch of `Send the alert on Telegram` and the output of `Email me the alert instead` to this node.

---

### 5. General Notes & Resources

| Note Content | Context or Link |
| :--- | :--- |
| PostWire Node Setup | Requires a verified PostWire node and a valid PostWire API credential key. |
| Public Accessibility Requirement | The n8n instance must be reachable via a public HTTPS endpoint for the PostWire Trigger webhook to function correctly. |
| Google Sheets Schema Requirements | The target spreadsheet must contain the following columns: `time`, `key`, `network`, `account`, `code`, `problem`, `fix`, `at_risk`, `status`, `label`, and `link`. |