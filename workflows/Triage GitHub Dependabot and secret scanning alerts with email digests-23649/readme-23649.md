Triage GitHub Dependabot and secret scanning alerts with email digests

https://n8nworkflows.xyz/workflows/triage-github-dependabot-and-secret-scanning-alerts-with-email-digests-23649


# Triage GitHub Dependabot and secret scanning alerts with email digests

### 1. Workflow Overview

This workflow automates the daily monitoring, scoring, and triaging of open GitHub Dependabot alerts and secret scanning alerts across multiple repositories or an entire organization. It calculates risk-based SLAs, tracks historical states using static workflow storage, and distributes findings via email digests or immediate urgent alerts.

The execution logic is divided into four functional blocks:

- **1.1 Input Reception & Request Preparation:** Initializes execution via scheduled cron or manual triggers, ingests global configuration parameters, and compiles target API endpoints.
- **1.2 Data Retrieval & Iteration:** Sequentially queries the GitHub REST API across all pagination pages for each configured target while handling network anomalies and disabled security features gracefully.
- **1.3 Triage, Scoring, and Routing Engine:** Normalizes alerts, scores them against severity windows and EPSS thresholds, compares them against previously saved runs, and determines whether to dispatch an urgent notification, a weekly digest, or no email.
- **1.4 State Persistence & Error Handling:** Commits run states only after successful email transmission and captures workflow-level failures via an independent error-trigger branch.

---

### 2. Block-by-Block Analysis

---

#### Block 1.1: Input Reception & Request Preparation
- **Overview:** Initializes the automation cycle either on a fixed daily schedule or via manual debugging, standardizes user-defined scanning parameters, and constructs individual GitHub API payload targets.
- **Nodes Involved:** 
  - `Every morning at 07:00`
  - `Test run`
  - `Set repositories and rules`
  - `Build one request per repository`

- **Node Details:**
  - **Every morning at 07:00**
    - *Type and Technical Role:* Schedule Trigger (`n8n-nodes-base.scheduleTrigger`, v1.2) — Runs the workflow automatically every day at 07:00.
    - *Configuration Choices:* Trigger rule configured for 07:00 AM daily.
    - *Input/Output:* Output connects to `Set repositories and rules`.
    - *Edge Cases/Failures:* Missed executions if n8n instance is offline during the trigger window.
  - **Test run**
    - *Type and Technical Role:* Manual Trigger (`n8n-nodes-base.manualTrigger`, v1) — Allows manual execution for dry runs and immediate digest generation.
    - *Input/Output:* Output connects to `Set repositories and rules`.
  - **Set repositories and rules**
    - *Type and Technical Role:* Set Node (`n8n-nodes-base.set`, v3.4) — Defines global configuration parameters (repositories, organization, SLAs, thresholds, email routing addresses, and API base URL).
    - *Key Expressions/Variables:* Assigns properties including `repositories` (`octo-org/website, octo-org/api`), `checkSecretScanning` (`true`), `slaDays` (`critical=7, high=30, medium=90, low=180`), `urgentSeverity` (`critical`), `urgentEpssPercent` (`10`), `digestWeekday` (`Monday`), `failuresBeforeAlert` (`2`), `emailFrom`, `emailTo`, and `apiBaseUrl`.
    - *Input/Output:* Inputs from both triggers; output connects to `Build one request per repository`.
    - *Edge Cases/Failures:* Malformed repository strings or invalid weekday inputs throw custom validation errors in downstream nodes.
  - **Build one request per repository**
    - *Type and Technical Role:* Code Node (`n8n-nodes-base.code`, v2) — Parses targets, validates formats (`owner/name`), handles organization scoping, and generates formatted HTTP request objects for Dependabot and Secret Scanning endpoints.
    - *Key Expressions/Variables:* Reads settings via `$('Set repositories and rules').first().json`.
    - *Input/Output:* Input from `Set repositories and rules`; output connects to `One request at a time`.
    - *Edge Cases/Failures:* Throws explicit runtime errors if no valid repositories or organizations are specified.

---

#### Block 1.2: Data Retrieval & Iteration
- **Overview:** Loops through generated target request lists one-by-one, fetches all paginated results from GitHub, and safely aggregates alerts while capturing network timeouts or disabled features.
- **Nodes Involved:**
  - `One request at a time`
  - `Get open alerts from GitHub`
  - `Keep the repository with its alerts`

- **Node Details:**
  - **One request at a time**
    - *Type and Technical Role:* Split In Batches (`n8n-nodes-base.splitInBatches`, v3) — Iterates through requests sequentially to prevent rate limiting and organize data flow.
    - *Input/Output:* Input from `Build one request per repository`. Outputs branch to `Get open alerts from GitHub` (loop processing) and `Triage alerts and decide what to send` (completion loop exit).
  - **Get open alerts from GitHub**
    - *Type and Technical Role:* HTTP Request (`n8n-nodes-base.httpRequest`, v4.2) — Calls GitHub REST endpoints using predefined credentials with built-in automatic pagination and error-resilient settings.
    - *Configuration Choices:* Uses `githubApi` credentials, sets headers (`Accept: application/vnd.github+json`, API Version `2022-11-28`), enables response continuation on failure (`neverError: true`), and uses link-header pagination.
    - *Input/Output:* Input from `One request at a time`; output connects to `Keep the repository with its alerts`.
    - *Edge Cases/Failures:* Rate limiting (HTTP 403), invalid credentials (HTTP 401), or network dropouts are captured without halting the entire workflow via error continuation settings.
  - **Keep the repository with its alerts**
    - *Type and Technical Role:* Code Node (`n8n-nodes-base.code`, v2) — Merges paginated HTTP responses per target, extracts error messages or status flags, and formats a unified repository payload.
    - *Input/Output:* Input from `Get open alerts from GitHub`; output feeds back into `One request at a time` to drive the loop.

---

#### Block 1.3: Triage, Scoring, and Routing Engine
- **Overview:** Analyzes all aggregated alerts, calculates vulnerability scores and SLAs, compares state against previous workflow runs, and directs output to urgent alerts, weekly digests, or silence.
- **Nodes Involved:**
  - `Triage alerts and decide what to send`
  - `Urgent, digest or nothing?`
  - `Send the urgent alert`
  - `Send the weekly digest`
  - `Nothing to send today`

- **Node Details:**
  - **Triage alerts and decide what to send**
    - *Type and Technical Role:* Code Node (`n8n-nodes-base.code`, v2) — Comprehensive triage engine processing alerts against configuration SLAs, EPSS thresholds, reachability, malware status, and persistent static state.
    - *Key Expressions/Variables:* Accesses static workflow storage via `$getWorkflowStaticData('global')`. Determines email routing mode (`urgent`, `digest`, or `quiet`).
    - *Input/Output:* Input from `One request at a time` loop completion; output connects to `Urgent, digest or nothing?`.
  - **Urgent, digest or nothing?**
    - *Type and Technical Role:* Switch (`n8n-nodes-base.switch`, v3.2) — Routes the workflow branch based on the computed `route` property.
    - *Configuration Choices:* Evaluates `{{ $json.route }}` against rules: `urgent`, `digest`, and `quiet`.
    - *Input/Output:* Input from triage node; outputs connect to the respective email or no-op nodes.
  - **Send the urgent alert**
    - *Type and Technical Role:* Email Send (`n8n-nodes-base.emailSend`, v2.1) — Sends immediate notification emails for critical findings or security incidents.
    - *Configuration Choices:* Plain text format, dynamic recipient/sender bindings, automatic retry up to 3 attempts. Requires SMTP credentials.
    - *Input/Output:* Input from switch (`Urgent`); output connects to `Remember this run`.
  - **Send the weekly digest**
    - *Type and Technical Role:* Email Send (`n8n-nodes-base.emailSend`, v2.1) — Sends aggregated weekly security summaries.
    - *Configuration Choices:* Plain text format, dynamic bindings, retry on failure. Requires SMTP credentials.
    - *Input/Output:* Input from switch (`Digest`); output connects to `Remember this run`.
  - **Nothing to send today**
    - *Type and Technical Role:* No-Op (`n8n-nodes-base.noOp`, v1) — Placeholder node when no notifications are required for the current run (`quiet` route).
    - *Input/Output:* Input from switch (`Nothing to send`); output connects to `Remember this run`.

---

#### Block 1.4: State Persistence & Error Handling
- **Overview:** Commits runtime state updates to static storage only after email transmission succeeds and handles workflow exceptions by dispatching administrative failure alerts.
- **Nodes Involved:**
  - `Remember this run`
  - `When this workflow fails`
  - `Send the failure alert`

- **Node Details:**
  - **Remember this run**
    - *Type and Technical Role:* Code Node (`n8n-nodes-base.code`, v2) — Overwrites global static workflow data with the newly calculated state (`nextState`) to ensure failed deliveries retry on subsequent runs.
    - *Input/Output:* Input from email or no-op nodes.
  - **When this workflow fails**
    - *Type and Technical Role:* Error Trigger (`n8n-nodes-base.errorTrigger`, v1) — Activates automatically if any unhandled exception occurs in the workflow.
    - *Configuration Choices:* Must be registered as the workflow's designated Error Workflow in settings.
    - *Input/Output:* Output connects to `Send the failure alert`.
  - **Send the failure alert**
    - *Type and Technical Role:* Email Send (`n8n-nodes-base.emailSend`, v2.1) — Emails administrators containing execution error messages, last executed nodes, and run links.
    - *Configuration Choices:* Hardcoded fallback recipient/sender addresses (`you@example.com`, `automations@example.com`). Requires SMTP credentials.
    - *Input/Output:* Input from error trigger.

---

### 3. Summary Table

| Node Name | Node Type | Functional Role | Input Node(s) | Output Node(s) | Sticky Note |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Sticky Note overview | n8n-nodes-base.stickyNote | Documentation container covering general workflow architecture and setup requirements. | None | None | ## Triage Dependabot and secret scanning alerts across your GitHub repositories<br><br>### Who it's for<br>Maintainers and small teams with repositories across owners or personal accounts. It turns open alerts into fix deadlines and one prioritized weekly list, and interrupts you only for what cannot wait. No AI or paid service.<br><br>### How it works<br>1. Every morning it reads open **Dependabot** and **secret scanning** alerts for each repository (or an organization), all pages.<br>2. Each alert gets a fix window from its severity (critical 7 days, high 30, medium 90, low 180) and a priority from severity, reachability, fix availability, scope and EPSS.<br>3. It remembers what it saw. New exposed secrets, new critical or malware alerts, EPSS jumps and critical alerts passing their window are emailed the same day. Everything else, including closed alerts, goes into a weekly digest by repository. Repositories it could not read are listed, never shown as clean.<br><br>### Setup<br>1. Create a GitHub token. Fine-grained: read-only **Dependabot alerts**, **Secret scanning alerts** and **Metadata** on the repositories (for an organization, the organization must own the token). Classic: `repo` and `security_events`. Add it as a **GitHub API** credential in **Get open alerts from GitHub**.<br>2. In **Set repositories and rules**, list `repositories` as owner/name, or set `organization` (needs an owner or security manager).<br>3. Add one SMTP credential to the three email nodes and set the addresses, also in **Send the failure alert**.<br>4. In the workflow settings, set **Error workflow** to this workflow.<br>5. Click **Execute workflow** (starts at **Test run**) for the full digest now, then publish (activate) it. The first scheduled run sends a baseline.<br><br>### Limitations<br>Secret scanning needs a public repository or GitHub Secret Protection. The secret itself is never fetched or emailed. GitHub Enterprise Server: set `apiBaseUrl`. Tested on n8n 2.46. |
| Sticky Note start | n8n-nodes-base.stickyNote | Documentation container covering initialization parameters. | None | None | ## Start and settings<br>Runs every morning. **Test run** always emails the full digest. Change everything in **Set repositories and rules**. |
| Sticky Note ask | n8n-nodes-base.stickyNote | Documentation container covering GitHub API data fetching logic. | None | None | ## 1. Ask GitHub, one request at a time<br>Open Dependabot alerts and open secret scanning alerts for each repository, or once for the organization (the secret itself is never requested). Every page is fetched and each answer keeps its repository, so a repository with Dependabot switched off or a wrong name is reported, not skipped. |
| Sticky Note decide | n8n-nodes-base.stickyNote | Documentation container detailing triage, scoring, and routing logic. | None | None | ## 2. Triage and decide what to send<br>Each alert gets a fix window from its severity (`slaDays`) and a priority: severity, exposed secrets, overdue, reachable, fix available, runtime scope, EPSS. **Urgent** goes out now: a new exposed secret; a new alert that is malware, at `urgentSeverity` or above, or at `urgentEpssPercent` EPSS or above; a known alert whose EPSS or severity rises past those lines; an urgent-severity alert passing its window; a request failing `failuresBeforeAlert` runs in a row. Everything else waits for the **weekly digest** on `digestWeekday`. A repository added later starts with its own baseline. |
| Sticky Note warn | n8n-nodes-base.stickyNote | Documentation container highlighting email credential requirements. | None | None | ### Set up email first<br>Add one SMTP credential to these two email nodes (and to **Send the failure alert**), and set emailFrom and emailTo in **Set repositories and rules**. |
| Sticky Note finish | n8n-nodes-base.stickyNote | Documentation container explaining state persistence after runs. | None | None | ## Remember this run<br>Saves what this run saw only after the email went out (or nothing needed sending), so a failed send is reported again next run. |
| Every morning at 07:00 | n8n-nodes-base.scheduleTrigger | Triggers the daily automated check at 07:00 AM. | None | Set repositories and rules | ## Start and settings<br>Runs every morning. **Test run** always emails the full digest. Change everything in **Set repositories and rules**. |
| Test run | n8n-nodes-base.manualTrigger | Allows manual execution for dry runs and testing. | None | Set repositories and rules | ## Start and settings<br>Runs every morning. **Test run** always emails the full digest. Change everything in **Set repositories and rules**. |
| Set repositories and rules | n8n-nodes-base.set | Assigns global configuration rules, repository targets, and thresholds. | Every morning at 07:00, Test run | Build one request per repository | ## Start and settings<br>Runs every morning. **Test run** always emails the full digest. Change everything in **Set repositories and rules**. |
| Build one request per repository | n8n-nodes-base.code | Compiles configuration rules into structured GitHub API request items. | Set repositories and rules | One request at a time | ## 1. Ask GitHub, one request at a time<br>Open Dependabot alerts and open secret scanning alerts for each repository, or once for the organization (the secret itself is never requested). Every page is fetched and each answer keeps its repository, so a repository with Dependabot switched off or a wrong name is reported, not skipped. |
| One request at a time | n8n-nodes-base.splitInBatches | Sequentially processes API requests to prevent rate limiting. | Build one request per repository, Keep the repository with its alerts | Get open alerts from GitHub, Triage alerts and decide what to send | ## 1. Ask GitHub, one request at a time<br>Open Dependabot alerts and open secret scanning alerts for each repository, or once for the organization (the secret itself is never requested). Every page is fetched and each answer keeps its repository, so a repository with Dependabot switched off or a wrong name is reported, not skipped. |
| Get open alerts from GitHub | n8n-nodes-base.httpRequest | Executes paginated API calls against GitHub security endpoints. | One request at a time | Keep the repository with its alerts | ## 1. Ask GitHub, one request at a time<br>Open Dependabot alerts and open secret scanning alerts for each repository, or once for the organization (the secret itself is never requested). Every page is fetched and each answer keeps its repository, so a repository with Dependabot switched off or a wrong name is reported, not skipped. |
| Keep the repository with its alerts | n8n-nodes-base.code | Aggregates paginated GitHub responses and handles error status codes. | Get open alerts from GitHub | One request at a time | ## 1. Ask GitHub, one request at a time<br>Open Dependabot alerts and open secret scanning alerts for each repository, or once for the organization (the secret itself is never requested). Every page is fetched and each answer keeps its repository, so a repository with Dependabot switched off or a wrong name is reported, not skipped. |
| Triage alerts and decide what to send | n8n-nodes-base.code | Scores alerts, compares against historical state, and determines email route. | One request at a time | Urgent, digest or nothing? | ## 2. Triage and decide what to send<br>Each alert gets a fix window from its severity (`slaDays`) and a priority: severity, exposed secrets, overdue, reachable, fix available, runtime scope, EPSS. **Urgent** goes out now: a new exposed secret; a new alert that is malware, at `urgentSeverity` or above, or at `urgentEpssPercent` EPSS or above; a known alert whose EPSS or severity rises past those lines; an urgent-severity alert passing its window; a request failing `failuresBeforeAlert` runs in a row. Everything else waits for the **weekly digest** on `digestWeekday`. A repository added later starts with its own baseline. |
| Urgent, digest or nothing? | n8n-nodes-base.switch | Routes workflow execution based on the calculated delivery route. | Triage alerts and decide what to send | Send the urgent alert, Send the weekly digest, Nothing to send today | ## 2. Triage and decide what to send<br>Each alert gets a fix window from its severity (`slaDays`) and a priority: severity, exposed secrets, overdue, reachable, fix available, runtime scope, EPSS. **Urgent** goes out now: a new exposed secret; a new alert that is malware, at `urgentSeverity` or above, or at `urgentEpssPercent` EPSS or above; a known alert whose EPSS or severity rises past those lines; an urgent-severity alert passing its window; a request failing `failuresBeforeAlert` runs in a row. Everything else waits for the **weekly digest** on `digestWeekday`. A repository added later starts with its own baseline. |
| Send the urgent alert | n8n-nodes-base.emailSend | Sends immediate email notifications for urgent security findings. | Urgent, digest or nothing? (Urgent) | Remember this run | ### Set up email first<br>Add one SMTP credential to these two email nodes (and to **Send the failure alert**), and set emailFrom and emailTo in **Set repositories and rules**. |
| Send the weekly digest | n8n-nodes-base.emailSend | Sends aggregated weekly security digest emails. | Urgent, digest or nothing? (Digest) | Remember this run | ### Set up email first<br>Add one SMTP credential to these two email nodes (and to **Send the failure alert**), and set emailFrom and emailTo in **Set repositories and rules**. |
| Nothing to send today | n8n-nodes-base.noOp | Dummy node executed when no email notifications are required. | Urgent, digest or nothing? (Nothing to send) | Remember this run | None |
| Remember this run | n8n-nodes-base.code | Updates global static workflow storage with the current run's state. | Send the urgent alert, Send the weekly digest, Nothing to send today | None | ## Remember this run<br>Saves what this run saw only after the email went out (or nothing needed sending), so a failed send is reported again next run. |
| Sticky Note failure | n8n-nodes-base.stickyNote | Documentation container explaining error workflow configuration and failure alerts. | None | None | ## 3. If the workflow itself fails<br>In the workflow settings, set **Error workflow** to this workflow. When a run fails (a typo in `slaDays`, an SMTP outage), n8n starts here and emails the error. Set the two addresses in this email node too: the settings node did not run. It needs the SMTP credential too. |
| When this workflow fails | n8n-nodes-base.errorTrigger | Triggers execution when an unhandled workflow error occurs. | None | Send the failure alert | ## 3. If the workflow itself fails<br>In the workflow settings, set **Error workflow** to this workflow. When a run fails (a typo in `slaDays`, an SMTP outage), n8n starts here and emails the error. Set the two addresses in this email node too: the settings node did not run. It needs the SMTP credential too. |
| Send the failure alert | n8n-nodes-base.emailSend | Sends workflow failure diagnostic emails to administrators. | When this workflow fails | None | ## 3. If the workflow itself fails<br>In the workflow settings, set **Error workflow** to this workflow. When a run fails (a typo in `slaDays`, an SMTP outage), n8n starts here and emails the error. Set the two addresses in this email node too: the settings node did not run. It needs the SMTP credential too. |

---

### 4. Reproducing the Workflow from Scratch

Follow these steps to manually recreate the workflow in n8n:

1. **Create Trigger Nodes:**
   - Add a **Schedule Trigger** node (`Every morning at 07:00`) configured to run daily at `07:00`.
   - Add a **Manual Trigger** node (`Test run`).

2. **Add Configuration Node:**
   - Add a **Set** node (`Set repositories and rules`).
   - Configure string assignments: `repositories` (`octo-org/website, octo-org/api`), `organization` (empty), `slaDays` (`critical=7, high=30, medium=90, low=180`), `urgentSeverity` (`critical`), `digestWeekday` (`Monday`), `emailFrom` (`automations@example.com`), `emailTo` (`you@example.com`), `apiBaseUrl` (`https://api.github.com`).
   - Configure boolean assignments: `checkSecretScanning` (`true`), `includeDevelopmentDependencies` (`true`).
   - Configure number assignments: `urgentEpssPercent` (`10`), `failuresBeforeAlert` (`2`).
   - *Connections:* Connect both triggers to `Set repositories and rules`.

3. **Build API Request Generator:**
   - Add a **Code** node (`Build one request per repository`).
   - Paste the JavaScript code snippet that parses settings and generates GitHub REST API endpoints for Dependabot and secret scanning.
   - *Connection:* Connect `Set repositories and rules` to `Build one request per repository`.

4. **Setup Iteration Loop:**
   - Add a **Split In Batches** node (`One request at a time`) with default options.
   - *Connection:* Connect `Build one request per repository` to `One request at a time`.

5. **Fetch GitHub Data:**
   - Add an **HTTP Request** node (`Get open alerts from GitHub`).
   - Set URL to `{{ $json.url }}`, method to GET, and enable authentication using a **GitHub API** credential (`githubApi`).
   - Add header parameters: `Accept: application/vnd.github+json` and `X-GitHub-Api-Version: 2022-11-28`.
   - Under options, set response handling to never error and configure pagination using response link headers (`rel="next"`).
   - *Connections:* Connect output 1 of `One request at a time` to `Get open alerts from GitHub`.

6. **Process Paginated Responses:**
   - Add a **Code** node (`Keep the repository with its alerts`).
   - Paste the JavaScript snippet that merges paginated pages and extracts HTTP status codes and error messages.
   - *Connections:* Connect `Get open alerts from GitHub` to `Keep the repository with its alerts`, and connect `Keep the repository with its alerts` back to `One request at a time` to continue the loop.

7. **Implement Triage & Scoring Engine:**
   - Add a **Code** node (`Triage alerts and decide what to send`).
   - Paste the JavaScript triage engine snippet that calculates SLAs, EPSS thresholds, scores, and compares states against workflow static storage.
   - *Connections:* Connect output 2 of `One request at a time` (loop completion) to `Triage alerts and decide what to send`.

8. **Add Routing Switch:**
   - Add a **Switch** node (`Urgent, digest or nothing?`).
   - Configure 3 output rules evaluating `{{ $json.route }}` for values `urgent`, `digest`, and `quiet`.
   - *Connection:* Connect `Triage alerts and decide what to send` to `Urgent, digest or nothing?`.

9. **Create Notification Handlers:**
   - Add three **Email Send** nodes: `Send the urgent alert`, `Send the weekly digest`, and `Send the failure alert` (for error triggering).
   - Add a **No-Op** node (`Nothing to send today`).
   - Configure SMTP credentials on all email nodes. Bind `subject`, `text`, `fromEmail`, and `toEmail` expressions using upstream data.
   - *Connections:* Connect Switch outputs to `Send the urgent alert`, `Send the weekly digest`, and `Nothing to send today`.

10. **Add State Persistence & Error Handling:**
    - Add a **Code** node (`Remember this run`) to commit runtime states to static workflow storage.
    - *Connections:* Connect `Send the urgent alert`, `Send the weekly digest`, and `Nothing to send today` to `Remember this run`.
    - Add an **Error Trigger** node (`When this workflow fails`) and connect it to `Send the failure alert`.
    - *Workflow Setting:* In n8n workflow settings, assign this workflow as the designated **Error Workflow**.

---

### 5. General Notes & Resources

| Note Content | Context or Link |
| :--- | :--- |
| GitHub Token Permission Requirements | Requires read permissions on Dependabot alerts, secret scanning alerts, and repository metadata (Fine-grained token or Classic `repo` + `security_events`). |
| GitHub Enterprise Server Compatibility | Customize the base URL parameter (`apiBaseUrl`) if targeting a self-hosted GitHub Enterprise instance. |
| Initial Baseline Execution | Run a manual execution (`Test run`) prior to activation to generate baseline security states without triggering a flood of alerts. |