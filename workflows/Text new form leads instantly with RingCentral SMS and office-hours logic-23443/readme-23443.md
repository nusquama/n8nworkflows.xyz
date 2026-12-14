Text new form leads instantly with RingCentral SMS and office-hours logic

https://n8nworkflows.xyz/workflows/text-new-form-leads-instantly-with-ringcentral-sms-and-office-hours-logic-23443


# Text new form leads instantly with RingCentral SMS and office-hours logic

### 1. Workflow Overview

This workflow automates the “speed-to-lead” process by receiving inbound leads via webhook, checking business hours, filtering out spam, preventing duplicate messages, and sending tailored SMS notifications using the RingCentral API. Additionally, it handles inbound customer replies (including opt-outs via "STOP"), schedules after-hours leads for the next business morning, sends automated follow-ups if a lead remains unresponsive, and logs failures to Slack.

The workflow logic is divided into the following functional blocks:
- **1.1 Input Reception & Configuration:** Ingests events from webhooks (new leads, incoming replies, 10-minute schedules, or manual triggers), injects global operational configurations, and evaluates current office hours using time-zone-aware logic.
- **1.2 New Lead Filtering & Deduplication:** Cleans incoming lead phone numbers to standard E.164 format, applies regex-based spam filters, checks local Data Tables to prevent duplicate messaging, and queues after-hours leads for future delivery.
- **1.3 Inbound Reply & Opt-Out Management:** Processes webhook payloads from RingCentral when a recipient texts back, updating lead statuses to `replied` or handling opt-outs (`opted_out`) based on keywords like "STOP".
- **1.4 Authentication & Token Generation:** Acquires an OAuth bearer token from RingCentral via JWT bearer grant before processing outbound messages or subscription setups.
- **1.5 Message Generation & Dispatch:** Compiles dynamic SMS templates (first-touch or follow-up), routes them to the RingCentral SMS API, validates transmission success, updates lead states in Data Tables, and triggers Slack alerts upon failure.
- **1.6 Queue Processing & Subscriptions:** Periodically polls the Data Table every 10 minutes to dispatch due queued leads, check for leads needing a 24-hour follow-up, and register webhook subscriptions with RingCentral.

---

### 2. Block-by-Block Analysis

#### 1.1 Input Reception & Configuration
- **Overview:** Acts as the multi-channel entry point for the automation, setting up global parameters and determining current office hours based on configured business calendars.
- **Nodes Involved:** `New lead webhook`, `Reply webhook`, `Every 10 minutes`, `Register reply webhook (run once)`, `Confirm to RingCentral`, `Configure`, `Office clock`, `Which trigger?`
- **Node Details:**
  - **New lead webhook**
    - Type and technical role: `n8n-nodes-base.webhook` (Webhook Trigger). Receives incoming lead data payloads via HTTP POST.
    - Configuration choices: Path set to `speed-to-lead-sms`, HTTP Method `POST`, response mode `onReceived`.
    - Key expressions/variables: Ingests incoming JSON payload fields (`first_name`, `phone`, `project`, `message`).
    - Connections: Output connects to `Configure`.
    - Edge cases/failure types: Invalid payload structures or timeouts if the originating form fails.
  - **Reply webhook**
    - Type and technical role: `n8n-nodes-base.webhook` (Webhook Trigger). Listens for inbound SMS notifications forwarded by RingCentral.
    - Configuration choices: Path set to `speed-to-lead-replies`, HTTP Method `POST`, response mode `responseNode`.
    - Connections: Output connects to `Confirm to RingCentral`.
  - **Every 10 minutes**
    - Type and technical role: `n8n-nodes-base.scheduleTrigger` (Schedule Trigger). Triggers queue execution and follow-up checks at regular intervals.
    - Configuration choices: Interval set to every 10 minutes.
    - Connections: Output connects to `Configure`.
  - **Register reply webhook (run once)**
    - Type and technical role: `n8n-nodes-base.manualTrigger` (Manual Trigger). Used for initial setup to register the reply webhook subscription with RingCentral.
    - Connections: Output connects to `Configure`.
  - **Confirm to RingCentral**
    - Type and technical role: `n8n-nodes-base.respondToWebhook` (Respond to Webhook). Responds to RingCentral's webhook validation challenge.
    - Configuration choices: Response code `200`, header `Validation-Token` mapped from incoming headers.
    - Key expressions: `={{ $json.headers['validation-token'] ?? '' }}`.
    - Connections: Input from `Reply webhook`, output connects to `Configure`.
  - **Configure**
    - Type and technical role: `n8n-nodes-base.set` (Edit Fields). Injects central operational parameters into the workflow data stream.
    - Configuration choices: Manual assignment of business details (`business_name`, `sender_name`, `sender_number`, `direct_phone`, `booking_link`, `time_zone`, `work_days`, `open_minutes`, `close_minutes`, `followup_enabled`, `followup_after_hours`, `slack_webhook_url`, `reply_webhook_url`).
    - Connections: Input from triggers/response node, output connects to `Office clock`.
  - **Office clock**
    - Type and technical role: `n8n-nodes-base.set` (Edit Fields). Calculates whether the current time falls within configured business hours and determines the next opening timestamp.
    - Configuration choices: JavaScript execution using Luxon via `$now.setZone($json.time_zone)` to compute boolean `is_office_hours` and ISO string `next_open_utc`.
    - Connections: Input from `Configure`, output connects to `Which trigger?`.
  - **Which trigger?**
    - Type and technical role: `n8n-nodes-base.switch` (Switch). Directs execution flow based on which node initiated the current run.
    - Configuration choices: Mode set to expression, checking execution states of preceding triggers across 4 output indexes.
    - Connections: Input from `Office clock`, outputs route to respective functional pathways.

---

#### 1.2 New Lead Filtering & Deduplication
- **Overview:** Validates incoming lead data, strips out spam inquiries, normalizes telephone numbers to E.164 formats, verifies database history to prevent duplicate messaging, and handles after-hours queueing.
- **Nodes Involved:** `Clean lead`, `Real lead with US phone?`, `Find lead by phone`, `Never texted before?`, `Save lead`, `Office hours now?`, `Queued for opening time`, `Already texted, skip`, `Spam or bad phone, skip`, `Open right now?`
- **Node Details:**
  - **Clean lead**
    - Type and technical role: `n8n-nodes-base.set` (Edit Fields). Sanitizes lead inputs and runs regex validation against common spam patterns.
    - Configuration choices: Evaluates message bodies against keywords (e.g., SEO, marketing, jobs) and formats 10-digit US phone numbers to `+1XXXXXXXXXX`.
    - Connections: Input from `Which trigger?` (branch 0), output connects to `Real lead with US phone?`.
  - **Real lead with US phone?**
    - Type and technical role: `n8n-nodes-base.if` (If). Checks whether a valid normalized phone number was successfully generated.
    - Connections: Input from `Clean lead`, true branch to `Find lead by phone`, false branch to `Spam or bad phone, skip`.
  - **Find lead by phone**
    - Type and technical role: `n8n-nodes-base.dataTable` (Data Table). Queries the local database to check if the lead's phone number already exists.
    - Configuration choices: Operation `get`, filter condition `phone` equals current lead phone.
    - Connections: Input from `Real lead with US phone?` (true), output connects to `Never texted before?`.
  - **Never texted before?**
    - Type and technical role: `n8n-nodes-base.if` (If). Evaluates whether an existing record was returned from the database query.
    - Connections: Input from `Find lead by phone`, true branch to `Save lead`, false branch to `Already texted, skip`.
  - **Save lead**
    - Type and technical role: `n8n-nodes-base.dataTable` (Data Table). Inserts a new lead record into the database with initial status set to `queued`.
    - Configuration choices: Operation `insert`, mapping fields for phone, first name, project, message, status, send time, and after-hours flag.
    - Connections: Input from `Never texted before?` (true), output connects to `Office hours now?`.
  - **Office hours now?**
    - Type and technical role: `n8n-nodes-base.if` (If). Determines if the lead arrived during business hours.
    - Connections: Input from `Save lead`, true branch to `Get RingCentral token`, false branch to `Queued for opening time`.
  - **Queued for opening time**
    - Type and technical role: `n8n-nodes-base.noOp` (No Operation). Terminal point for after-hours leads awaiting scheduled dispatch.
    - Connections: Input from `Office hours now?` (false).
  - **Already texted, skip** / **Spam or bad phone, skip**
    - Type and technical role: `n8n-nodes-base.noOp` (No Operation). Terminal points for filtered or duplicate leads.
    - Connections: Input from respective `If` nodes.
  - **Open right now?**
    - Type and technical role: `n8n-nodes-base.if` (If). Verifies business hours status before proceeding from schedule triggers.
    - Connections: Input from `Which trigger?` (branch 2), true branch connects to `Get RingCentral token`.

---

#### 1.3 Inbound Reply & Opt-Out Management
- **Overview:** Intercepts incoming messages from the RingCentral webhook, parses recipient data, checks for opt-out keywords (such as "STOP"), and updates lead records accordingly.
- **Nodes Involved:** `Inbound text?`, `Read reply`, `Mark lead as replied`
- **Node Details:**
  - **Inbound text?**
    - Type and technical role: `n8n-nodes-base.if` (If). Confirms that the incoming webhook payload represents an inbound message direction.
    - Configuration choices: Evaluates `direction` equals `Inbound`.
    - Connections: Input from `Which trigger?` (branch 1), true branch connects to `Read reply`.
  - **Read reply**
    - Type and technical role: `n8n-nodes-base.set` (Edit Fields). Extracts sender phone number, trims reply text, and tests for opt-out regex patterns.
    - Configuration choices: Evaluates regex `/^\s*(stop|stopall|unsubscribe|cancel|end|quit)\s*$/i`.
    - Connections: Input from `Inbound text?` (true), output connects to `Mark lead as replied`.
  - **Mark lead as replied**
    - Type and technical role: `n8n-nodes-base.dataTable` (Data Table). Updates the matching lead record status to `opted_out` or `replied`.
    - Configuration choices: Operation `update`, matching on `phone`, updating status, last reply text, and reply timestamp.
    - Connections: Input from `Read reply`.

---

#### 1.4 Authentication & Token Generation
- **Overview:** Authenticates with the RingCentral platform using a JWT bearer token to obtain an OAuth access token for subsequent API requests.
- **Nodes Involved:** `Get RingCentral token`, `Got a token?`
- **Node Details:**
  - **Get RingCentral token**
    - Type and technical role: `n8n-nodes-base.httpRequest` (HTTP Request). Requests an OAuth token from RingCentral.
    - Configuration choices: URL `https://platform.ringcentral.com/restapi/oauth/token`, method `POST`, authentication via `Custom Auth` credential passing Basic auth headers and JWT assertion body. Content-Type `application/x-www-form-urlencoded`.
    - Connections: Input from multiple branching paths (`Office hours now?`, `Open right now?`, `What to send?` branch 2), output connects to `Got a token?`.
  - **Got a token?**
    - Type and technical role: `n8n-nodes-base.if` (If). Validates that an `access_token` was successfully returned.
    - Connections: Input from `Get RingCentral token`, true branch connects to `What to send?`, false branch connects to `Write token failure alert`.

---

#### 1.5 Message Generation & Dispatch
- **Overview:** Formulates SMS messages (first-touch or follow-up), transmits them via the RingCentral SMS API, validates response codes, updates database statuses, and logs alert notifications on failure.
- **Nodes Involved:** `What to send?`, `Use saved lead`, `Write first text`, `Texts to send`, `Send SMS`, `Sent?`, `Mark as texted`, `Mark as failed`, `Write SMS failure alert`, `Write token failure alert`, `Slack alerts on?`, `Send Slack alert`
- **Node Details:**
  - **What to send?**
    - Type and technical role: `n8n-nodes-base.switch` (Switch). Routes execution based on whether the run originated from a new lead, a scheduled queue check, or webhook subscription setup.
    - Connections: Input from `Got a token?` (true), outputs route to `Use saved lead` (index 0), queue/follow-up processors (index 1), or subscription creation (index 2).
  - **Use saved lead**
    - Type and technical role: `n8n-nodes-base.set` (Edit Fields). Serializes newly saved lead records for message composition.
    - Connections: Input from `What to send?` (index 0), output connects to `Write first text`.
  - **Write first text**
    - Type and technical role: `n8n-nodes-base.set` (Edit Fields). Generates the initial SMS copy based on business hours and project parameters.
    - Connections: Input from `Use saved lead`, output connects to `Texts to send`.
  - **Texts to send**
    - Type and technical role: `n8n-nodes-base.noOp` (No Operation). Aggregates text generation outputs before dispatch.
    - Connections: Inputs from `Write first text` and `Write follow-up text`, output connects to `Send SMS`.
  - **Send SMS**
    - Type and technical role: `n8n-nodes-base.httpRequest` (HTTP Request). Dispatches outbound SMS via the RingCentral API.
    - Configuration choices: URL `https://platform.ringcentral.com/restapi/v1.0/account/~/extension/~/sms`, method `POST`, JSON body containing sender number, recipient number, and text content. Authorization header set to bearer token.
    - Connections: Input from `Texts to send`, output connects to `Sent?`.
  - **Sent?**
    - Type and technical role: `n8n-nodes-base.if` (If). Checks if the HTTP response status code is `200`.
    - Connections: Input from `Send SMS`, true branch connects to `Mark as texted`, false branch connects to `Mark as failed`.
  - **Mark as texted**
    - Type and technical role: `n8n-nodes-base.dataTable` (Data Table). Updates the lead row status to `sent` or `followed_up` and records the message ID.
    - Configuration choices: Operation `update`, matching on database record ID.
    - Connections: Input from `Sent?` (true).
  - **Mark as failed**
    - Type and technical role: `n8n-nodes-base.dataTable` (Data Table). Updates the lead row status to `failed` and records the error message.
    - Configuration choices: Operation `update`, matching on database record ID.
    - Connections: Input from `Sent?` (false), output connects to `Write SMS failure alert`.
  - **Write SMS failure alert** / **Write token failure alert**
    - Type and technical role: `n8n-nodes-base.set` (Edit Fields). Compiles warning messages for Slack alerts upon failure.
    - Connections: Inputs from error handlers, output connects to `Slack alerts on?`.
  - **Slack alerts on?**
    - Type and technical role: `n8n-nodes-base.if` (If). Verifies whether a Slack webhook URL has been configured.
    - Connections: Input from error formatters, true branch connects to `Send Slack alert`.
  - **Send Slack alert**
    - Type and technical role: `n8n-nodes-base.httpRequest` (HTTP Request). Posts failure alerts to a Slack channel.
    - Configuration choices: Method `POST`, JSON body containing alert text.
    - Connections: Input from `Slack alerts on?` (true).

---

#### 1.6 Queue Processing & Subscriptions
- **Overview:** Periodically queries Data Tables for due queued leads and unresponsive contacts, and provisions reply webhooks with RingCentral.
- **Nodes Involved:** `Get queued leads that are due`, `Follow-ups on?`, `Get leads with no reply`, `Write follow-up text`, `Create reply subscription`, `Subscription result`
- **Node Details:**
  - **Get queued leads that are due**
    - Type and technical role: `n8n-nodes-base.dataTable` (Data Table). Fetches queued leads whose send timestamp is due.
    - Configuration choices: Operation `get`, filter conditions where status equals `queued` and `send_after` is less than or equal to current UTC time. Return all enabled.
    - Connections: Input from `What to send?` (index 1), output connects to `Write first text`.
  - **Follow-ups on?**
    - Type and technical role: `n8n-nodes-base.if` (If). Checks if follow-up messaging is enabled in operational settings.
    - Connections: Input from `What to send?` (index 1), true branch connects to `Get leads with no reply`.
  - **Get leads with no reply**
    - Type and technical role: `n8n-nodes-base.dataTable` (Data Table). Retrieves sent leads that have not received a reply within the configured timeframe.
    - Configuration choices: Operation `get`, filters status equals `sent` and `last_sms_at` older than the configured follow-up hours threshold.
    - Connections: Input from `Follow-ups on?` (true), output connects to `Write follow-up text`.
  - **Write follow-up text**
    - Type and technical role: `n8n-nodes-base.set` (Edit Fields). Generates follow-up SMS copy for unresponsive leads.
    - Connections: Input from `Get leads with no reply`, output connects to `Texts to send`.
  - **Create reply subscription**
    - Type and technical role: `n8n-nodes-base.httpRequest` (HTTP Request). Registers a webhook subscription for inbound SMS events with RingCentral.
    - Configuration choices: URL `https://platform.ringcentral.com/restapi/v1.0/subscription`, method `POST`, JSON body configuring event filters for SMS and webhook delivery mode using the reply webhook URL.
    - Connections: Input from `What to send?` (index 2), output connects to `Subscription result`.
  - **Subscription result**
    - Type and technical role: `n8n-nodes-base.set` (Edit Fields). Evaluates subscription registration status codes.
    - Connections: Input from `Create reply subscription`.

---

### 3. Summary Table

| Node Name | Node Type | Functional Role | Input Node(s) | Output Node(s) | Sticky Note |
| :--- | :--- | :--- | :--- | :--- | :--- |
| New lead webhook | n8n-nodes-base.webhook | Ingests new lead payloads | None | Configure | ## Speed-to-lead SMS with RingCentral: dedupe, after-hours queue, reply tracking and follow-up<br><br>Text every new lead from your RingCentral business number. Leads that arrive after hours wait until you open. A follow-up goes out only if the lead has not replied.<br><br>### How it works<br>1. A form or CRM posts the lead (first_name, phone, project, message) to **New lead webhook**.<br>2. The phone is cleaned to +1 format and spam (SEO pitches, job seekers, vendors) is skipped.<br>3. A **Data Table** keyed on the phone number makes sure nobody is texted twice.<br>4. In office hours the text goes out at once. After hours the lead is queued and **Every 10 minutes** sends it when you open.<br>5. **Reply webhook** marks leads that text back. STOP marks them opted out.<br>6. Leads with no reply after 24 hours get one follow-up text.<br>7. If RingCentral rejects a text or the login fails, the lead is marked failed and you get a Slack alert.<br><br>### Setup<br>1. Create a Data Table with the columns in the note below and select it in every Data Table node.<br>2. In the RingCentral Developer Console, create a REST API app with JWT auth and the SMS and Webhook Subscriptions permissions, then create a JWT. Add a **Custom Auth** credential on **Get RingCentral token** (format below).<br>3. Fill in **Configure**.<br>4. Activate the workflow, then run **Register reply webhook (run once)**.<br>5. Send your form to the **New lead webhook** Production URL. |
| Reply webhook | n8n-nodes-base.webhook | Receives inbound SMS notifications | None | Confirm to RingCentral | ## 1. Settings and routing<br>Every trigger reads Configure, checks if you are open right now, then routes to its job. RingCentral's webhook handshake is answered here. |
| Every 10 minutes | n8n-nodes-base.scheduleTrigger | Triggers periodic queue and follow-up checks | None | Configure | ## Speed-to-lead SMS with RingCentral: dedupe, after-hours queue, reply tracking and follow-up<br><br>Text every new lead from your RingCentral business number. Leads that arrive after hours wait until you open. A follow-up goes out only if the lead has not replied.<br><br>### How it works<br>1. A form or CRM posts the lead (first_name, phone, project, message) to **New lead webhook**.<br>2. The phone is cleaned to +1 format and spam (SEO pitches, job seekers, vendors) is skipped.<br>3. A **Data Table** keyed on the phone number makes sure nobody is texted twice.<br>4. In office hours the text goes out at once. After hours the lead is queued and **Every 10 minutes** sends it when you open.<br>5. **Reply webhook** marks leads that text back. STOP marks them opted out.<br>6. Leads with no reply after 24 hours get one follow-up text.<br>7. If RingCentral rejects a text or the login fails, the lead is marked failed and you get a Slack alert.<br><br>### Setup<br>1. Create a Data Table with the columns in the note below and select it in every Data Table node.<br>2. In the RingCentral Developer Console, create a REST API app with JWT auth and the SMS and Webhook Subscriptions permissions, then create a JWT. Add a **Custom Auth** credential on **Get RingCentral token** (format below).<br>3. Fill in **Configure**.<br>4. Activate the workflow, then run **Register reply webhook (run once)**.<br>5. Send your form to the **New lead webhook** Production URL. |
| Register reply webhook (run once) | n8n-nodes-base.manualTrigger | Manual trigger for initial subscription setup | None | Configure | ## Speed-to-lead SMS with RingCentral: dedupe, after-hours queue, reply tracking and follow-up<br><br>Text every new lead from your RingCentral business number. Leads that arrive after hours wait until you open. A follow-up goes out only if the lead has not replied.<br><br>### How it works<br>1. A form or CRM posts the lead (first_name, phone, project, message) to **New lead webhook**.<br>2. The phone is cleaned to +1 format and spam (SEO pitches, job seekers, vendors) is skipped.<br>3. A **Data Table** keyed on the phone number makes sure nobody is texted twice.<br>4. In office hours the text goes out at once. After hours the lead is queued and **Every 10 minutes** sends it when you open.<br>5. **Reply webhook** marks leads that text back. STOP marks them opted out.<br>6. Leads with no reply after 24 hours get one follow-up text.<br>7. If RingCentral rejects a text or the login fails, the lead is marked failed and you get a Slack alert.<br><br>### Setup<br>1. Create a Data Table with the columns in the note below and select it in every Data Table node.<br>2. In the RingCentral Developer Console, create a REST API app with JWT auth and the SMS and Webhook Subscriptions permissions, then create a JWT. Add a **Custom Auth** credential on **Get RingCentral token** (format below).<br>3. Fill in **Configure**.<br>4. Activate the workflow, then run **Register reply webhook (run once)**.<br>5. Send your form to the **New lead webhook** Production URL. |
| Confirm to RingCentral | n8n-nodes-base.respondToWebhook | Responds to webhook validation challenges | Reply webhook | Configure | ## 1. Settings and routing<br>Every trigger reads Configure, checks if you are open right now, then routes to its job. RingCentral's webhook handshake is answered here. |
| Configure | n8n-nodes-base.set | Assigns global operational variables | New lead webhook, Reply webhook, Every 10 minutes, Register reply webhook (run once), Confirm to RingCentral | Office clock | ## 1. Settings and routing<br>Every trigger reads Configure, checks if you are open right now, then routes to its job. RingCentral's webhook handshake is answered here. |
| Office clock | n8n-nodes-base.set | Evaluates business hours and opening schedules | Configure | Which trigger? | ## 1. Settings and routing<br>Every trigger reads Configure, checks if you are open right now, then routes to its job. RingCentral's webhook handshake is answered here. |
| Which trigger? | n8n-nodes-base.switch | Routes execution based on source trigger | Office clock | Clean lead, Inbound text?, Open right now?, Get RingCentral token | ## 1. Settings and routing<br>Every trigger reads Configure, checks if you are open right now, then routes to its job. RingCentral's webhook handshake is answered here. |
| Open right now? | n8n-nodes-base.if | Checks office hours status for scheduled triggers | Which trigger? | Get RingCentral token | ## 2. New lead<br>Cleans the phone, skips spam and repeat leads, saves the lead, then sends now or queues it for opening time. |
| Clean lead | n8n-nodes-base.set | Sanitizes lead data and filters spam | Which trigger? | Real lead with US phone? | ## 2. New lead<br>Cleans the phone, skips spam and repeat leads, saves the lead, then sends now or queues it for opening time. |
| Real lead with US phone? | n8n-nodes-base.if | Validates presence of a US phone number | Clean lead | Find lead by phone, Spam or bad phone, skip | ## 2. New lead<br>Cleans the phone, skips spam and repeat leads, saves the lead, then sends now or queues it for opening time. |
| Find lead by phone | n8n-nodes-base.dataTable | Queries database for existing lead records | Real lead with US phone? | Never texted before? | ## 2. New lead<br>Cleans the phone, skips spam and repeat leads, saves the lead, then sends now or queues it for opening time. |
| Never texted before? | n8n-nodes-base.if | Checks if lead has been previously contacted | Find lead by phone | Save lead, Already texted, skip | ## 2. New lead<br>Cleans the phone, skips spam and repeat leads, saves the lead, then sends now or queues it for opening time. |
| Save lead | n8n-nodes-base.dataTable | Inserts new lead record into database | Never texted before? | Office hours now? | ## 2. New lead<br>Cleans the phone, skips spam and repeat leads, saves the lead, then sends now or queues it for opening time. |
| Office hours now? | n8n-nodes-base.if | Branches based on current office hours status | Save lead | Get RingCentral token, Queued for opening time | ## 2. New lead<br>Cleans the phone, skips spam and repeat leads, saves the lead, then sends now or queues it for opening time. |
| Queued for opening time | n8n-nodes-base.noOp | Terminal point for after-hours leads | Office hours now? | None | ## 2. New lead<br>Cleans the phone, skips spam and repeat leads, saves the lead, then sends now or queues it for opening time. |
| Already texted, skip | n8n-nodes-base.noOp | Terminal point for duplicate leads | Never texted before? | None | ## 2. New lead<br>Cleans the phone, skips spam and repeat leads, saves the lead, then sends now or queues it for opening time. |
| Spam or bad phone, skip | n8n-nodes-base.noOp | Terminal point for filtered spam/bad numbers | Real lead with US phone? | None | ## 2. New lead<br>Cleans the phone, skips spam and repeat leads, saves the lead, then sends now or queues it for opening time. |
| Inbound text? | n8n-nodes-base.if | Confirms inbound message direction | Which trigger? | Read reply | ## 3. Replies<br>RingCentral posts every inbound text here. A reply marks the lead as replied, STOP marks it opted out. |
| Read reply | n8n-nodes-base.set | Parses reply text and opt-out keywords | Inbound text? | Mark lead as replied | ## 3. Replies<br>RingCentral posts every inbound text here. A reply marks the lead as replied, STOP marks it opted out. |
| Mark lead as replied | n8n-nodes-base.dataTable | Updates database status for replies and opt-outs | Read reply | None | ## 3. Replies<br>RingCentral posts every inbound text here. A reply marks the lead as replied, STOP marks it opted out. |
| Get RingCentral token | n8n-nodes-base.httpRequest | Requests OAuth token using JWT bearer grant | Which trigger?, Open right now?, Office hours now?, What to send? | Got a token? | ## 5. Send with RingCentral<br>One login per run, then each text is sent and the lead row is updated. |
| Got a token? | n8n-nodes-base.if | Validates successful OAuth token acquisition | Get RingCentral token | What to send?, Write token failure alert | ## 5. Send with RingCentral<br>One login per run, then each text is sent and the lead row is updated. |
| What to send? | n8n-nodes-base.switch | Routes execution after successful authentication | Got a token? | Use saved lead, Get queued leads that are due / Follow-ups on?, Create reply subscription | ## 5. Send with RingCentral<br>One login per run, then each text is sent and the lead row is updated. |
| Use saved lead | n8n-nodes-base.set | Serializes newly saved lead record | What to send? | Write first text | ## 5. Send with RingCentral<br>One login per run, then each text is sent and the lead row is updated. |
| Write first text | n8n-nodes-base.set | Generates first-touch SMS copy | Use saved lead, Get queued leads that are due | Texts to send | ## 5. Send with RingCentral<br>One login per run, then each text is sent and the lead row is updated. |
| Get queued leads that are due | n8n-nodes-base.dataTable | Fetches due queued leads | What to send? | Write first text | ## 4. Queue and follow-ups<br>Every 10 minutes during office hours: send queued leads, then one follow-up to leads with no reply. |
| Follow-ups on? | n8n-nodes-base.if | Checks if follow-up messaging is enabled | What to send? | Get leads with no reply | ## 4. Queue and follow-ups<br>Every 10 minutes during office hours: send queued leads, then one follow-up to leads with no reply. |
| Get leads with no reply | n8n-nodes-base.dataTable | Fetches sent leads needing follow-up | Follow-ups on? | Write follow-up text | ## 4. Queue and follow-ups<br>Every 10 minutes during office hours: send queued leads, then one follow-up to leads with no reply. |
| Write follow-up text | n8n-nodes-base.set | Generates follow-up SMS copy | Get leads with no reply | Texts to send | ## 4. Queue and follow-ups<br>Every 10 minutes during office hours: send queued leads, then one follow-up to leads with no reply. |
| Create reply subscription | n8n-nodes-base.httpRequest | Registers webhook subscription with RingCentral | What to send? | Subscription result | ## 7. Register replies (once)<br>Creates the RingCentral subscription that sends inbound texts to Reply webhook. |
| Subscription result | n8n-nodes-base.set | Evaluates subscription registration result | Create reply subscription | None | ## 7. Register replies (once)<br>Creates the RingCentral subscription that sends inbound texts to Reply webhook. |
| Texts to send | n8n-nodes-base.noOp | Aggregates outbound text payloads | Write first text, Write follow-up text | Send SMS | ## 5. Send with RingCentral<br>One login per run, then each text is sent and the lead row is updated. |
| Send SMS | n8n-nodes-base.httpRequest | Dispatches SMS via RingCentral API | Texts to send | Sent? | ## 5. Send with RingCentral<br>One login per run, then each text is sent and the lead row is updated. |
| Sent? | n8n-nodes-base.if | Validates SMS API response status code | Send SMS | Mark as texted, Mark as failed | ## 5. Send with RingCentral<br>One login per run, then each text is sent and the lead row is updated. |
| Mark as texted | n8n-nodes-base.dataTable | Updates lead status to sent or followed up | Sent? | None | ## 5. Send with RingCentral<br>One login per run, then each text is sent and the lead row is updated. |
| Mark as failed | n8n-nodes-base.dataTable | Updates lead status to failed | Sent? | Write SMS failure alert | ## 5. Send with RingCentral<br>One login per run, then each text is sent and the lead row is updated. |
| Write SMS failure alert | n8n-nodes-base.set | Formats SMS failure warning for Slack | Mark as failed | Slack alerts on? | ## 6. Alerts<br>Failed texts and failed logins post to Slack when slack_webhook_url is set. |
| Write token failure alert | n8n-nodes-base.set | Formats authentication failure warning for Slack | Got a token? | Slack alerts on? | ## 6. Alerts<br>Failed texts and failed logins post to Slack when slack_webhook_url is set. |
| Slack alerts on? | n8n-nodes-base.if | Checks if Slack webhook URL is configured | Write SMS failure alert, Write token failure alert | Send Slack alert | ## 6. Alerts<br>Failed texts and failed logins post to Slack when slack_webhook_url is set. |
| Send Slack alert | n8n-nodes-base.httpRequest | Posts alert to Slack channel | Slack alerts on? | None | ## 6. Alerts<br>Failed texts and failed logins post to Slack when slack_webhook_url is set. |

---

### 4. Reproducing the Workflow from Scratch

1. **Create Data Table:** Set up a local n8n Data Table with the following columns:
   - Text columns: `phone`, `first_name`, `project`, `message`, `status`, `message_id`, `last_reply`, `last_error`
   - Boolean column: `after_hours`
   - DateTime columns: `send_after`, `last_sms_at`, `replied_at`
2. **Create Triggers:**
   - Add a **Webhook Trigger** node named `New lead webhook` with path `speed-to-lead-sms` and HTTP Method `POST`.
   - Add a **Webhook Trigger** node named `Reply webhook` with path `speed-to-lead-replies` and HTTP Method `POST`.
   - Add a **Schedule Trigger** node named `Every 10 minutes` configured for an interval of 10 minutes.
   - Add a **Manual Trigger** node named `Register reply webhook (run once)`.
3. **Handle Webhook Validation:**
   - Add a **Respond to Webhook** node named `Confirm to RingCentral` connected to `Reply webhook`, configured with response code `200` and header `Validation-Token` set to `={{ $json.headers['validation-token'] ?? '' }}`.
4. **Configure Operational Settings:**
   - Add an **Edit Fields** node named `Configure`. Assign global variables (`business_name`, `sender_name`, `sender_number`, `direct_phone`, `booking_link`, `time_zone`, `work_days`, `open_minutes`, `close_minutes`, `followup_enabled`, `followup_after_hours`, `slack_webhook_url`, `reply_webhook_url`). Connect `New lead webhook`, `Reply webhook`, `Every 10 minutes`, `Register reply webhook (run once)`, and `Confirm to RingCentral` to this node.
   - Add an **Edit Fields** node named `Office clock` connected after `Configure`. Use Luxon expressions to evaluate `is_office_hours` and `next_open_utc`.
   - Add a **Switch** node named `Which trigger?` connected after `Office clock` with 4 outputs using expression-based routing.
5. **Build New Lead Processing Path:**
   - Connect branch 0 of `Which trigger?` to an **Edit Fields** node named `Clean lead` that sanitizes inputs and filters spam via regex.
   - Connect to an **If** node named `Real lead with US phone?`.
   - Connect the true branch to a **Data Table** node named `Find lead by phone` (operation `get`).
   - Connect to an **If** node named `Never texted before?`.
   - Connect the true branch to a **Data Table** node named `Save lead` (operation `insert`).
   - Connect to an **If** node named `Office hours now?`. True branch proceeds to authentication; false branch connects to a **No Operation** node named `Queued for opening time`.
   - Connect false branches of `Real lead with US phone?` and `Never texted before?` to **No Operation** nodes (`Spam or bad phone, skip` and `Already texted, skip`).
   - Connect branch 2 of `Which trigger?` to an **If** node named `Open right now?`, routing true cases to authentication.
6. **Build Inbound Reply Processing Path:**
   - Connect branch 1 of `Which trigger?` to an **If** node named `Inbound text?` checking if direction equals `Inbound`.
   - Connect true branch to an **Edit Fields** node named `Read reply` to parse phone numbers and detect opt-out keywords (`STOP`).
   - Connect to a **Data Table** node named `Mark lead as replied` (operation `update`).
7. **Configure Authentication:**
   - Add an **HTTP Request** node named `Get RingCentral token` targeting `https://platform.ringcentral.com/restapi/oauth/token` via POST using a **Custom Auth** credential configured with Basic auth headers and JWT assertion body.
   - Connect to an **If** node named `Got a token?`. If false, format token failure alert (`Write token failure alert`) and route to Slack check.
8. **Configure Queue & Follow-Up Path:**
   - Connect branch 1 of `What to send?` to a **Data Table** node named `Get queued leads that are due` (operation `get`, filtering queued status and due send times).
   - Connect to an **If** node named `Follow-ups on?`.
   - Connect true branch to a **Data Table** node named `Get leads with no reply` (operation `get`, filtering sent status and elapsed time).
   - Connect to an **Edit Fields** node named `Write follow-up text`.
9. **Configure Subscription Registration Path:**
   - Connect branch 2 of `What to send?` to an **HTTP Request** node named `Create reply subscription` targeting `https://platform.ringcentral.com/restapi/v1.0/subscription` via POST with RingCentral bearer token auth and JSON body registering SMS webhooks.
   - Connect to an **Edit Fields** node named `Subscription result`.
10. **Build Outbound Message Dispatch & Alert Path:**
    - Connect text generation nodes (`Write first text`, `Write follow-up text`) to a **No Operation** node named `Texts to send`.
    - Connect to an **HTTP Request** node named `Send SMS` targeting `https://platform.ringcentral.com/restapi/v1.0/account/~/extension/~/sms` via POST with bearer auth and JSON payload.
    - Connect to an **If** node named `Sent?` verifying response status code `200`.
    - Connect true branch to a **Data Table** node named `Mark as texted` (operation `update`).
    - Connect false branch to a **Data Table** node named `Mark as failed` (operation `update`), followed by `Write SMS failure alert`.
    - Connect alert formatters to an **If** node named `Slack alerts on?` checking if `slack_webhook_url` is not empty.
    - Connect true branch to an **HTTP Request** node named `Send Slack alert` posting the warning message.

---

### 5. General Notes & Resources

| Note Content | Context or Link |
| :--- | :--- |
| RingCentral Business SMS Setup Guide | [RingCentral Business SMS 10DLC Info](https://service.ringcentral.com) |
| RingCentral Developer Console & App Creation | [RingCentral Developer Console](https://developers.ringcentral.com/console) |
| Official Guide: JWT Authentication Configuration | [RingCentral JWT Config Guide](https://developers.ringcentral.com/guide/authentication/jwt/config-app) |
| Official Guide: Creating Credentials | [RingCentral Getting Started Guide](https://developers.ringcentral.com/guide/getting-started/create-credential) |