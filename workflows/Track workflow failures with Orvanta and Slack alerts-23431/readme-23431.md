Track workflow failures with Orvanta and Slack alerts

https://n8nworkflows.xyz/workflows/track-workflow-failures-with-orvanta-and-slack-alerts-23431


# Track workflow failures with Orvanta and Slack alerts

### 1. Workflow Overview

This workflow functions as a centralized error-handling and incident-management system for n8n deployments. Its primary purpose is to capture execution failures across multiple monitored workflows, sanitize sensitive payloads by stripping credentials and personal data, report incidents to the Orvanta analytics and monitoring platform, and orchestrate automated responses (such as deactivating persistently failing workflows or alerting engineering teams via Slack).

The system architecture groups logically into five distinct blocks:
- **1.1 Input Reception & Sanitization:** Captures native n8n failure states and strips out sensitive patterns (e.g., tokens, emails, API keys) from error strings.
- **1.2 Incident Reporting:** Dispatches sanitized error payloads to the Orvanta API with built-in retry logic and handles connection fallback scenarios.
- **1.3 Pause & Deactivation Branch:** Evaluates Orvanta’s control parameters to automatically disable workflows experiencing repeated failures and broadcasts a notification to Slack.
- **1.4 Access & Logging Branch:** Inspects Orvanta responses for authentication-related incidents to trigger a one-time reconnection alert or safely terminate execution via a No-Op node.
- **1.5 Fallback & Unreachable Branch:** Directly notifies the engineering team via Slack if the primary Orvanta API endpoint fails after maximum retry attempts.

---

### 2. Block-by-Block Analysis

#### 2.1 Input Reception & Sanitization
- **Overview:** This block catches system-wide execution faults and extracts core contextual parameters, formatting and scrubbing the error string to remove sensitive data before downstream transmission.
- **Nodes Involved:** 
  - `Workflow Failure Trigger`
  - `Set Error Summary`
- **Node Details:**
  - **Workflow Failure Trigger**
    - *Type & Role:* `n8n-nodes-base.errorTrigger` (Error Trigger Node). Initiates the workflow whenever any monitored n8n workflow execution fails.
    - *Configuration Choices:* Default parameters with no specific sub-properties configured.
    - *Input/Output:* No incoming connections; outputs execution context JSON to the Set node.
    - *Edge Cases / Failures:* Fails to fire if the error workflow reference is not correctly bound in the target workflow settings.
  - **Set Error Summary**
    - *Type & Role:* `n8n-nodes-base.set` (Edit Fields / Set Node). Transforms raw error objects into a structured, sanitized data model.
    - *Configuration Choices:* Maps explicit fields for workflow metadata and sanitizes the raw error string via chained JavaScript `String.replace()` regex methods.
    - *Key Expressions:* 
      - `workflow`: `={{ $json.workflow.name }}`
      - `workflow_id`: `={{ $json.workflow.id }}`
      - `failed_node`: `={{ $json.execution.lastNodeExecuted || ($json.trigger && $json.trigger.error ? 'trigger' : 'unknown step') }}`
      - `error`: Strips emails, OAuth tokens, basic/bearer headers, and API keys (`sk`, `pk`, `ghp`, etc.), truncating output to 1,000 characters.
      - `http_code`: Extracts status codes from error contexts or trigger parameters.
      - `execution_url`: `={{ $json.execution.url || '' }}`
    - *Input/Output:* Receives input from `Workflow Failure Trigger`; passes sanitized JSON to `Post Failure to Orvanta API`.
    - *Edge Cases / Failures:* Complex deeply nested custom errors may occasionally resolve as `'Unknown error'` if the property path changes across n8n version upgrades.

#### 2.2 Incident Reporting
- **Overview:** Transmits the sanitized telemetry payload to the external Orvanta tracking service using secure header authentication and handles routing based on API reachability.
- **Nodes Involved:**
  - `Post Failure to Orvanta API`
- **Node Details:**
  - **Post Failure to Orvanta API**
    - *Type & Role:* `n8n-nodes-base.httpRequest` (HTTP Request Node). Sends structured event payloads to Orvanta.
    - *Configuration Choices:* Method `POST` targeting `https://app.orvantahq.io/api/v1/events`. Configured with automatic retry behavior (`retryOnFail: true`, `maxTries: 3`, `waitBetweenTries: 3000ms`) and error branch routing (`onError: continueErrorOutput`).
    - *Key Expressions:* JSON body constructs an event payload mapping `kind`, `success`, `action`, `target`, `error_code`, `error_message`, and `meta`. Headers include dynamic `X-Agent` encoding.
    - *Input/Output:* Input from `Set Error Summary`. Outputs via standard success path to `Check Orvanta Pause Status`, and via failure output path (if all retries fail) to `Notify Slack: Orvanta Unreachable`.
    - *Edge Cases / Failures:* Network timeouts (>15,000ms) or invalid Bearer tokens route execution to the error output pin, initiating the fallback Slack notification block.

#### 2.3 Pause & Deactivation Branch
- **Overview:** Evaluates control signals returned by Orvanta to determine if a workflow has breached failure thresholds, executing an automated deactivation in n8n and alerting the team.
- **Nodes Involved:**
  - `Check Orvanta Pause Status`
  - `Deactivate Workflow in n8n`
  - `Notify Slack: Workflow Deactivated`
- **Node Details:**
  - **Check Orvanta Pause Status**
    - *Type & Role:* `n8n-nodes-base.if` (If Node). Evaluates boolean conditional logic against Orvanta's response payload.
    - *Configuration Choices:* Loose type validation; checks if `{{ $json.control.paused }}` equals true.
    - *Input/Output:* Input from `Post Failure to Orvanta API`. True output connects to `Deactivate Workflow in n8n`; false output connects to `Check for Access Issues`.
    - *Edge Cases / Failures:* If Orvanta returns an unexpected data type for the control object, the loose validation prevents expression evaluation errors.
  - **Deactivate Workflow in n8n**
    - *Type & Role:* `n8n-nodes-base.n8n` (n8n API Node). Programmatically disables the failing workflow via the internal n8n REST API.
    - *Configuration Choices:* Resource `workflow`, operation `deactivate`.
    - *Key Expressions:* Workflow ID dynamically pulled via `={{ $('Set Error Summary').item.json.workflow_id }}`.
    - *Input/Output:* Input from `Check Orvanta Pause Status` (true branch); outputs to `Notify Slack: Workflow Deactivated`.
    - *Edge Cases / Failures:* Requires active n8n API credentials with administrative permissions. Fails on self-hosted instances if the API is disabled in configuration settings.
  - **Notify Slack: Workflow Deactivated**
    - *Type & Role:* `n8n-nodes-base.slack` (Slack Node). Broadcasts a rich-text operational alert to a specified Slack channel.
    - *Configuration Choices:* Action set to post a message to channel name `#alerts`.
    - *Key Expressions:* References item data from upstream nodes to outline the workflow name, pause reason, failing node, error message, and direct execution link.
    - *Input/Output:* Input from `Deactivate Workflow in n8n`. Terminal node.
    - *Edge Cases / Failures:* Authentication issues with the Slack integration or missing channel permissions will block message delivery.

#### 2.4 Access & Logging Branch
- **Overview:** Inspects active Orvanta alerts for authorization or token expiration flags, sending a targeted reconnection warning or safely terminating operational flow.
- **Nodes Involved:**
  - `Check for Access Issues`
  - `Notify Slack: Reconnect Needed`
  - `Log Orvanta Alerts`
- **Node Details:**
  - **Check for Access Issues**
    - *Type & Role:* `n8n-nodes-base.if` (If Node). Evaluates array contents in Orvanta’s response to isolate authentication-specific incidents.
    - *Configuration Choices:* Evaluates JavaScript array iteration: `{{ ($json.alerts || []).some(a => a.new && a.kind === 'auth') }}`.
    - *Input/Output:* Input from `Check Orvanta Pause Status` (false branch). True output connects to `Notify Slack: Reconnect Needed`; false output connects to `Log Orvanta Alerts`.
    - *Edge Cases / Failures:* Safe navigation operators (`|| []`) prevent runtime evaluation faults if the `alerts` property is omitted from the JSON payload.
  - **Notify Slack: Reconnect Needed**
    - *Type & Role:* `n8n-nodes-base.slack` (Slack Node). Sends a targeted credential-expiration warning to the engineering channel.
    - *Configuration Choices:* Posts to channel `#alerts`.
    - *Key Expressions:* Utilizes expressions pointing to `Set Error Summary` to display workflow names, failed nodes, and execution URLs.
    - *Input/Output:* Input from `Check for Access Issues` (true branch). Terminal node.
    - *Edge Cases / Failures:* Subject to Slack API rate limits or invalid channel assignments.
  - **Log Orvanta Alerts**
    - *Type & Role:* `n8n-nodes-base.noOp` (No Operation Node). Acts as a safe pass-through termination point for standard events already grouped by Orvanta.
    - *Configuration Choices:* Default parameters (empty execution block).
    - *Input/Output:* Input from `Check for Access Issues` (false branch). Terminal node.
    - *Edge Cases / Failures:* None.

#### 2.5 Fallback & Unreachable Branch
- **Overview:** Ensures the engineering team remains informed even if the external monitoring API experiences downtime or network connectivity failures.
- **Nodes Involved:**
  - `Notify Slack: Orvanta Unreachable`
- **Node Details:**
  - **Notify Slack: Orvanta Unreachable**
    - *Type & Role:* `n8n-nodes-base.slack` (Slack Node). Posts a critical warning indicating monitoring platform downtime.
    - *Configuration Choices:* Posts to channel `#alerts`.
    - *Key Expressions:* Pulls context from `Set Error Summary` to detail the original failure parameters alongside a connectivity warning.
    - *Input/Output:* Input connected directly to the error output pin of `Post Failure to Orvanta API`. Terminal node.
    - *Edge Cases / Failures:* Will fail if Slack connectivity is simultaneously impacted by network outages.

---

### 3. Summary Table

| Node Name | Node Type | Functional Role | Input Node(s) | Output Node(s) | Sticky Note |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `Sticky Note` | `n8n-nodes-base.stickyNote` | Documentation container | None | None | Track n8n workflow failures, alert your team and switch off a failing workflow (Orvanta)<br><br>### How it works<br><br>This workflow runs whenever another n8n workflow fails. It hides emails, tokens and keys in the error message, then reports the failure to Orvanta under the failing workflow's own name, so each workflow is tracked and paused on its own. Orvanta sorts the error (expired access, rate limit, unreachable service) and groups repeated failures into one alert.<br><br>Based on Orvanta's answer, it switches off only the workflow that keeps failing (after 3 failures in a row), sends one Slack message when an expired credential starts failing (not one per failure), or just logs the event. If Orvanta can't be reached after two retries, the failure still goes to Slack.<br><br>### Setup steps<br><br>- In Orvanta (orvantahq.io): **Connections → Zapier → Create my Zapier key**. It is the workspace key (starts with `ozk_`) and it works here too.<br>- In **Post Failure to Orvanta API**, create a **Header Auth** credential: Name `Authorization`, Value `Bearer ozk_…` (keep the space after `Bearer`).<br>- **Deactivate Workflow in n8n** needs an **n8n API** credential (Settings → n8n API). The public API is not on every plan: without it, delete that node; the pause still shows in Orvanta and on Slack.<br>- Connect Slack in the three Slack nodes and pick your channel.<br>- Activate this workflow, then in **each workflow you want to watch**: Settings → Error workflow → select this one.<br><br>### Customization<br><br>Remove the `X-Agent-Sensitivity` header to only get alerts (no automatic switch-off), or change it per workflow in Orvanta. Swap Slack for Teams, Telegram or email. Add your own patterns to the redaction in **Set Error Summary**. |
| `Sticky Note1` | `n8n-nodes-base.stickyNote` | Documentation container | None | None | Capture failure details<br><br>Starts when a workflow fails and prepares a sanitized summary containing the workflow, workflow ID, failed node, and error details. |
| `Sticky Note2` | `n8n-nodes-base.stickyNote` | Documentation container | None | None | Report and route event<br><br>Sends the sanitized failure event to Orvanta, checks whether Orvanta requested a pause, and sends a fallback Slack alert if Orvanta cannot be reached. |
| `Sticky Note3` | `n8n-nodes-base.stickyNote` | Documentation container | None | None | Disable failing workflow<br><br>Handles the pause branch by switching the failing workflow off in n8n and notifying the team that it was disabled. |
| `Sticky Note4` | `n8n-nodes-base.stickyNote` | Documentation container | None | None | Access and logging outcomes<br><br>Checks for a new access or reconnect problem, alerts the team when reconnection is needed, or ends with a logged pass-through when Orvanta has grouped and alerted normally. |
| `Workflow Failure Trigger` | `n8n-nodes-base.errorTrigger` | Triggers on workflow failure | None | `Set Error Summary` | |
| `Set Error Summary` | `n8n-nodes-base.set` | Sanitizes error objects and extracts parameters | `Workflow Failure Trigger` | `Post Failure to Orvanta API` | |
| `Post Failure to Orvanta API` | `n8n-nodes-base.httpRequest` | Sends failure payload to Orvanta API | `Set Error Summary` | `Check Orvanta Pause Status`, `Notify Slack: Orvanta Unreachable` | |
| `Check Orvanta Pause Status` | `n8n-nodes-base.if` | Routes based on Orvanta pause instruction | `Post Failure to Orvanta API` | `Deactivate Workflow in n8n`, `Check for Access Issues` | |
| `Deactivate Workflow in n8n` | `n8n-nodes-base.n8n` | Disables the failing workflow in n8n | `Check Orvanta Pause Status` | `Notify Slack: Workflow Deactivated` | |
| `Notify Slack: Workflow Deactivated` | `n8n-nodes-base.slack` | Sends deactivation alert to Slack | `Deactivate Workflow in n8n` | None | |
| `Check for Access Issues` | `n8n-nodes-base.if` | Inspects response for authentication issues | `Check Orvanta Pause Status` | `Notify Slack: Reconnect Needed`, `Log Orvanta Alerts` | |
| `Notify Slack: Reconnect Needed` | `n8n-nodes-base.slack` | Sends reconnection alert to Slack | `Check for Access Issues` | None | |
| `Log Orvanta Alerts` | `n8n-nodes-base.noOp` | Terminates non-pausing, non-auth events safely | `Check for Access Issues` | None | |
| `Notify Slack: Orvanta Unreachable` | `n8n-nodes-base.slack` | Sends fallback alert when Orvanta is down | `Post Failure to Orvanta API` | None | |

---

### 4. Reproducing the Workflow from Scratch

1. **Create a new n8n workflow**, name it `Track n8n workflow failures, alert your team and switch off a failing workflow (Orvanta)`.
2. **Add Node 1:** Create an **Error Trigger** node (`Workflow Failure Trigger`). Leave default parameters untouched.
3. **Add Node 2:** Create an **Edit Fields (Set)** node named `Set Error Summary`. Connect `Workflow Failure Trigger` to its input.
   - Configure assignments as string fields:
     - `workflow`: `={{ $json.workflow.name }}`
     - `workflow_id`: `={{ $json.workflow.id }}`
     - `failed_node`: `={{ $json.execution.lastNodeExecuted || ($json.trigger && $json.trigger.error ? 'trigger' : 'unknown step') }}`
     - `error`: `={{ String(($json.execution.error && $json.execution.error.message) || 'Unknown error').replace(/[\w.+-]+@[\w-]+(\.[\w-]+)+/g, '[email]').replace(/([?&#](access_token|token|key|api_key|apikey|secret|signature|sig|code|password)=)[^&\s"']+/gi, '$1[hidden]').replace(/(bearer|basic)\s+[A-Za-z0-9._~+\/=-]{8,}/gi, '$1 [hidden]').replace(/\b(sk|pk|rk|xox[abpr]|ghp|gho|github_pat|ya29|AKIA)[-_A-Za-z0-9.]{10,}/g, '[secret]').slice(0, 1000) }}`
     - `http_code`: `={{ String(($json.execution.error && ($json.execution.error.httpCode || ($json.execution.error.context && $json.execution.error.context.httpCode))) || ($json.trigger && $json.trigger.error && $json.trigger.error.httpCode) || '') }}`
     - `execution_url`: `={{ $json.execution.url || '' }}`
4. **Add Node 3:** Create an **HTTP Request** node named `Post Failure to Orvanta API`. Connect `Set Error Summary` to its input.
   - Set Method to `POST`, URL to `https://app.orvantahq.io/api/v1/events`.
   - Set Body Content Type to `JSON`.
   - Add JSON Body expression: `={{ JSON.stringify({ kind: 'error', success: false, action: $json.failed_node, target: $json.workflow, error_code: $json.http_code || undefined, error_message: $json.error, meta: { workflow_id: $json.workflow_id, execution_url: $json.execution_url } }) }}`
   - Configure Headers: `X-Agent` (`={{ encodeURIComponent($json.workflow) }}`), `X-Agent-Platform` (`n8n`), `X-Agent-Sensitivity` (`strict`).
   - Configure Authentication: Select **Header Auth** (`Authorization` header set to `Bearer ozk_[your_workspace_key]`).
   - Configure Options: Timeout `15000ms`, enable **Retry On Fail** (`maxTries: 3`, `waitBetweenTries: 3000ms`), and enable **On Error** (`continueErrorOutput`).
5. **Add Node 4:** Create an **If** node named `Check Orvanta Pause Status`. Connect the main output (success branch) of `Post Failure to Orvanta API` to its input.
   - Set condition: Left Value `={{ $json.control.paused }}` equals boolean value `true`.
6. **Add Node 5:** Create an **n8n API** node named `Deactivate Workflow in n8n`. Connect the **true** output of `Check Orvanta Pause Status` to its input.
   - Resource: `workflow`, Operation: `deactivate`.
   - Workflow ID: Set via expression `={{ $('Set Error Summary').item.json.workflow_id }}`.
   - Configure n8n API Credentials.
7. **Add Node 6:** Create a **Slack** node named `Notify Slack: Workflow Deactivated`. Connect `Deactivate Workflow in n8n` to its input.
   - Action: Post message to channel `#alerts`.
   - Message text: Include structured Markdown detailing the deactivated workflow, reason, failed node, and execution link.
   - Configure Slack OAuth2 credentials.
8. **Add Node 7:** Create an **If** node named `Check for Access Issues`. Connect the **false** output of `Check Orvanta Pause Status` to its input.
   - Set condition: Left Value `={{ ($json.alerts || []).some(a => a.new && a.kind === 'auth') }}` equals boolean value `true`.
9. **Add Node 8:** Create a **Slack** node named `Notify Slack: Reconnect Needed`. Connect the **true** output of `Check for Access Issues` to its input.
   - Action: Post message to channel `#alerts` indicating credential expiration.
   - Configure Slack credentials.
10. **Add Node 9:** Create a **No-Operation (NoOp)** node named `Log Orvanta Alerts`. Connect the **false** output of `Check for Access Issues` to its input.
11. **Add Node 10:** Create a **Slack** node named `Notify Slack: Orvanta Unreachable`. Connect the error output pin of `Post Failure to Orvanta API` to its input.
    - Action: Post message to channel `#alerts` warning that Orvanta could not be reached.
    - Configure Slack credentials.
12. **Finalize Configuration:** Activate the workflow. Open target workflows you wish to monitor, navigate to **Settings → Error workflow**, and select this workflow.

---

### 5. General Notes & Resources

| Note Content | Context or Link |
| :--- | :--- |
| Orvanta workspace key generation instructions | Obtain workspace keys via Orvanta portal (**Connections → Zapier → Create my Zapier key**, starting with `ozk_`) | [orvantahq.io](https://app.orvantahq.io) |
| n8n API credential requirements for automated workflow deactivation | Requires administrative n8n API access enabled in instance settings (**Settings → n8n API**) | [n8n API Docs](https://docs.n8n.io/api/) |