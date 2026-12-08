Send clinic appointment reminders from Google Calendar with WhatsApp and Gmail

https://n8nworkflows.xyz/workflows/send-clinic-appointment-reminders-from-google-calendar-with-whatsapp-and-gmail-22758


# Send clinic appointment reminders from Google Calendar with WhatsApp and Gmail

### 1. Workflow Overview

This workflow automates clinic appointment notifications by periodically fetching entries from Google Calendar and dispatching WhatsApp template reminders to patients. It operates on two distinct schedules: a daily run at 10:00 for the following day’s appointments, and an hourly run (07:00–19:00) targeting appointments happening 2 to 3 hours in the future. 

The architecture is divided into the following logical blocks:
- **1.1 Input Reception & Configuration:** Handles schedule triggers, assigns run types (`day_before` or `two_hours`), merges global clinic settings, and dynamically calculates execution time windows.
- **1.2 Calendar Ingestion & Parsing:** Fetches raw events from Google Calendar and processes descriptions to extract patient details, validate mobile numbers, and check for opt-outs.
- **1.3 Iterative Dispatch & Delivery:** Iterates through valid appointments one by one, routes them by run type, sends the appropriate WhatsApp Cloud API template, and categorizes delivery states (`Sent`, `Failed`, or `Skipped`).
- **1.4 Reporting & Team Notification:** Aggregates delivery results into a structured summary and emails the clinic operations team via Gmail based on run conditions and failure metrics.

---

### 2. Block-by-Block Analysis

#### Block 1.1: Input Reception & Configuration
- **Overview:** Triggers the workflow execution based on time rules, injects runtime type markers and core system parameters, and establishes exact ISO timestamp boundaries for calendar queries.
- **Nodes Involved:** `Every day at 10:00`, `Every hour, 7am to 7pm`, `Day-before run`, `2-hour run`, `Settings`, `Work out time window`.
- **Node Details:**
  - **Every day at 10:00**
    - *Type & Technical Role:* `n8n-nodes-base.scheduleTrigger` (Schedule Trigger). Initiates daily batch processing.
    - *Configuration:* Cron/interval rule set to execute daily at hour 10.
    - *Outputs:* Passes empty execution payload to `Day-before run`.
    - *Failure Modes:* Missed executions if n8n instance is offline.
  - **Every hour, 7am to 7pm**
    - *Type & Technical Role:* `n8n-nodes-base.scheduleTrigger` (Schedule Trigger). Initiates hourly near-term checks.
    - *Configuration:* Cron expression `0 7-19 * * *`.
    - *Outputs:* Passes empty execution payload to `2-hour run`.
    - *Failure Modes:* Missed executions if n8n instance is offline.
  - **Day-before run**
    - *Type & Technical Role:* `n8n-nodes-base.set` (Edit Fields). Assigns execution classification.
    - *Configuration:* Creates assignment parameter `reminder_type` = `day_before`.
    - *Outputs:* Feeds into `Settings`.
  - **2-hour run**
    - *Type & Technical Role:* `n8n-nodes-base.set` (Edit Fields). Assigns execution classification.
    - *Configuration:* Creates assignment parameter `reminder_type` = `two_hours`.
    - *Outputs:* Feeds into `Settings`.
  - **Settings**
    - *Type & Technical Role:* `n8n-nodes-base.set` (Edit Fields). Merges global clinic configurations.
    - *Configuration:* Assigns `clinic_name`, `default_country_code` (e.g., `44`), `timezone` (`Europe/London`), and `team_email`. Includes other fields.
    - *Outputs:* Feeds into `Work out time window`.
  - **Work out time window**
    - *Type & Technical Role:* `n8n-nodes-base.code` (Code Node - JavaScript/Luxon). Computes absolute time windows.
    - *Key Expressions/Variables:* Uses `DateTime` from Luxon to establish `window_start` and `window_end` ISO strings based on whether `reminder_type` is `day_before` or `two_hours`.
    - *Outputs:* Feeds into `Get appointments`.
    - *Failure Modes:* Timezone mismatch errors if host server lacks correct local time settings.

#### Block 1.2: Calendar Ingestion & Parsing
- **Overview:** Queries Google Calendar using the generated boundaries, parses appointment event descriptions into structured patient data, validates telephone formats, and filters out cancellations or opt-outs.
- **Nodes Involved:** `Get appointments`, `Read patient details`.
- **Node Details:**
  - **Get appointments**
    - *Type & Technical Role:* `n8n-nodes-base.googleCalendar` (Google Calendar Node). Retrieves calendar events.
    - *Configuration:* Operation set to `getAll`, `returnAll: true`, using expressions `{{ $json.window_start }}` and `{{ $json.window_end }}` for time boundaries.
    - *Credentials Required:* Google Calendar OAuth2 API.
    - *Outputs:* Passes raw calendar event items to `Read patient details`.
    - *Failure Modes:* API authentication expiration, rate limits, or missing calendar ID selection.
  - **Read patient details**
    - *Type & Technical Role:* `n8n-nodes-base.code` (Code Node - JavaScript). Parses raw event properties.
    - *Key Expressions/Variables:* Sanitizes HTML event descriptions via regex, matches fields like `Name:` and `Mobile:`, evaluates opt-outs (`WhatsApp: no`), converts numbers to E.164 format, and computes chronological sorting.
    - *Outputs:* Passes cleaned patient objects to `Loop Over Items`.
    - *Failure Modes:* Unrecognized appointment description layout causing extraction failures.

#### Block 1.3: Iterative Dispatch & Delivery
- **Overview:** Loops through the extracted patient array item-by-item, evaluates send eligibility, selects the correct WhatsApp message template, executes API calls, and records execution states.
- **Nodes Involved:** `Loop Over Items`, `Can we send?`, `Day-before reminder?`, `Send day-before reminder`, `Send 2-hour reminder`, `Mark as sent`, `Mark as failed`, `Mark as not sent`.
- **Node Details:**
  - **Loop Over Items**
    - *Type & Technical Role:* `n8n-nodes-base.splitInBatches` (Split In Batches). Processes appointments sequentially.
    - *Outputs:* Branch 0 leads to `Build team summary` (upon loop completion); Branch 1 leads to `Can we send?` (for item processing).
  - **Can we send?**
    - *Type & Technical Role:* `n8n-nodes-base.if` (If Node). Validates send readiness.
    - *Configuration:* Evaluates boolean condition `{{ $json.can_send }}` equals true.
    - *Outputs:* True branch leads to `Day-before reminder?`; False branch leads to `Mark as not sent`.
  - **Day-before reminder?**
    - *Type & Technical Role:* `n8n-nodes-base.if` (If Node). Splits routing based on template category.
    - *Configuration:* Evaluates string comparison `{{ $json.reminder_type }}` equals `day_before`.
    - *Outputs:* True branch leads to `Send day-before reminder`; False branch leads to `Send 2-hour reminder`.
  - **Send day-before reminder**
    - *Type & Technical Role:* `n8n-nodes-base.whatsApp` (WhatsApp Cloud API Node). Dispatches template messages.
    - *Configuration:* Operation `sendTemplate`, template `appointment_reminder_day_before|en_GB`. Maps parameters: `first_name`, `clinic_name`, `appointment_date`, `appointment_time`. Error handling set to `continueErrorOutput`.
    - *Credentials Required:* WhatsApp Cloud API.
    - *Outputs:* Main branch leads to `Mark as sent`; Error branch leads to `Mark as failed`.
    - *Failure Modes:* Invalid recipient phone format, expired access token, or unapproved template status in WhatsApp Manager.
  - **Send 2-hour reminder**
    - *Type & Technical Role:* `n8n-nodes-base.whatsApp` (WhatsApp Cloud API Node). Dispatches near-term template messages.
    - *Configuration:* Operation `sendTemplate`, template `appointment_reminder_2h|en_GB`. Maps parameters: `first_name`, `clinic_name`, `appointment_time`. Error handling set to `continueErrorOutput`.
    - *Credentials Required:* WhatsApp Cloud API.
    - *Outputs:* Main branch leads to `Mark as sent`; Error branch leads to `Mark as failed`.
  - **Mark as sent**
    - *Type & Technical Role:* `n8n-nodes-base.set` (Edit Fields). Records successful delivery attributes.
    - *Outputs:* Loops back to `Loop Over Items`.
  - **Mark as failed**
    - *Type & Technical Role:* `n8n-nodes-base.set` (Edit Fields). Captures API delivery error descriptions.
    - *Outputs:* Loops back to `Loop Over Items`.
  - **Mark as not sent**
    - *Type & Technical Role:* `n8n-nodes-base.set` (Edit Fields). Records cancellation or validation skip reasons.
    - *Outputs:* Loops back to `Loop Over Items`.

#### Block 1.4: Reporting & Team Notification
- **Overview:** Aggregates execution outcomes from the loop, determines whether operational notification thresholds are met, and emails the compiled overview to the clinic team.
- **Nodes Involved:** `Build team summary`, `Email the clinic team`.
- **Node Details:**
  - **Build team summary**
    - *Type & Technical Role:* `n8n-nodes-base.code` (Code Node - JavaScript). Compiles delivery logs.
    - *Key Expressions/Variables:* Filters items by `reminder_status`, isolates failures, constructs plain-text email subjects and bodies, and suppresses 2-hour summaries if no failures occurred.
    - *Outputs:* Feeds into `Email the clinic team`.
  - **Email the clinic team**
    - *Type & Technical Role:* `n8n-nodes-base.gmail` (Gmail Node). Dispatches summary emails.
    - *Configuration:* Maps `sendTo` to `{{ $json.to }}`, subject, and message body. Email type set to text.
    - *Credentials Required:* Gmail OAuth2 API.
    - *Outputs:* Terminal node.
    - *Failure Modes:* Gmail authentication revocation, invalid recipient address, or daily sending quota limits.

---

### 3. Summary Table

| Node Name | Node Type | Functional Role | Input Node(s) | Output Node(s) | Sticky Note |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Note: overview | n8n-nodes-base.stickyNote | Workflow description and setup instructions | None | None | ## Send WhatsApp appointment reminders from Google Calendar... |
| Note: when | n8n-nodes-base.stickyNote | Visual group header for trigger block | None | None | ## 1. When reminders go out<br>A daily run for tomorrow's appointments, and an hourly run (7am to 7pm) for appointments 2 hours away. |
| Note: settings | n8n-nodes-base.stickyNote | Visual group header for configuration block | None | None | ## 2. Settings and time window<br>Your clinic details, and the time window each run checks. |
| Note: calendar | n8n-nodes-base.stickyNote | Visual group header for calendar block | None | None | ## 3. Read the calendar<br>Gets appointments in the window and reads each patient's name and mobile from the description. |
| Note: send | n8n-nodes-base.stickyNote | Visual group header for processing block | None | None | ## 4. Send the WhatsApp reminders<br>Goes through the appointments one at a time. Patients with a valid mobile get the day-before or 2-hour template; anyone else is marked for a call. |
| Note: team | n8n-nodes-base.stickyNote | Visual group header for notification block | None | None | ## 5. Tell the team<br>When every appointment is done, emails your team a summary so someone can call patients who weren't reminded. |
| Note: templates | n8n-nodes-base.stickyNote | Template syntax reference guide | None | None | ### Before you publish<br>Create two **Utility** templates (English UK) in WhatsApp Manager and wait for approval... |
| Every day at 10:00 | n8n-nodes-base.scheduleTrigger | Daily schedule trigger | None | Day-before run | |
| Every hour, 7am to 7pm | n8n-nodes-base.scheduleTrigger | Hourly schedule trigger | None | 2-hour run | |
| Day-before run | n8n-nodes-base.set | Sets run type flag | Every day at 10:00 | Settings | |
| 2-hour run | n8n-nodes-base.set | Sets run type flag | Every hour, 7am to 7pm | Settings | |
| Settings | n8n-nodes-base.set | Defines global clinic settings | Day-before run, 2-hour run | Work out time window | |
| Work out time window | n8n-nodes-base.code | Calculates absolute time ranges | Settings | Get appointments | |
| Get appointments | n8n-nodes-base.googleCalendar | Fetches calendar events | Work out time window | Read patient details | |
| Read patient details | n8n-nodes-base.code | Parses and sanitizes event descriptions | Get appointments | Loop Over Items | |
| Loop Over Items | n8n-nodes-base.splitInBatches | Iterates over patient items sequentially | Read patient details, Mark as sent, Mark as failed, Mark as not sent | Build team summary, Can we send? | |
| Can we send? | n8n-nodes-base.if | Evaluates send eligibility | Loop Over Items | Day-before reminder?, Mark as not sent | |
| Day-before reminder? | n8n-nodes-base.if | Routes by reminder type | Can we send? | Send day-before reminder, Send 2-hour reminder | |
| Send day-before reminder | n8n-nodes-base.whatsApp | Sends day-before WhatsApp template | Day-before reminder? | Mark as sent, Mark as failed | |
| Send 2-hour reminder | n8n-nodes-base.whatsApp | Sends 2-hour WhatsApp template | Day-before reminder? | Mark as sent, Mark as failed | |
| Mark as sent | n8n-nodes-base.set | Records successful delivery | Send day-before reminder, Send 2-hour reminder | Loop Over Items | |
| Mark as failed | n8n-nodes-base.set | Captures API error states | Send day-before reminder, Send 2-hour reminder | Loop Over Items | |
| Mark as not sent | n8n-nodes-base.set | Records skip/opt-out reasons | Can we send? | Loop Over Items | |
| Build team summary | n8n-nodes-base.code | Aggregates logs and constructs email content | Loop Over Items | Email the clinic team | |
| Email the clinic team | n8n-nodes-base.gmail | Sends report email to staff | Build team summary | None | |

---

### 4. Reproducing the Workflow from Scratch

1. **Create Node:** `Every day at 10:00` (Type: `n8n-nodes-base.scheduleTrigger`)
   - Parameter: Set trigger interval to daily at hour `10`.
2. **Create Node:** `Every hour, 7am to 7pm` (Type: `n8n-nodes-base.scheduleTrigger`)
   - Parameter: Set trigger interval using cron expression `0 7-19 * * *`.
3. **Create Node:** `Day-before run` (Type: `n8n-nodes-base.set`)
   - Parameter: Add assignment string `reminder_type` = `day_before`.
   - *Connection:* Connect `Every day at 10:00` output to this node.
4. **Create Node:** `2-hour run` (Type: `n8n-nodes-base.set`)
   - Parameter: Add assignment string `reminder_type` = `two_hours`.
   - *Connection:* Connect `Every hour, 7am to 7pm` output to this node.
5. **Create Node:** `Settings` (Type: `n8n-nodes-base.set`)
   - Parameters: Add assignments for `clinic_name` (String, e.g., "Your Clinic Name"), `default_country_code` (String, e.g., "44"), `timezone` (String, e.g., "Europe/London"), and `team_email` (String, e.g., "team@example.com"). Enable `Include Other Fields`.
   - *Connection:* Connect outputs from both `Day-before run` and `2-hour run` into `Settings`.
6. **Create Node:** `Work out time window` (Type: `n8n-nodes-base.code`)
   - Parameter: Insert JavaScript code that computes `window_start`, `window_end`, and `window_label` using Luxon based on `reminder_type`.
   - *Connection:* Connect `Settings` output to `Work out time window`.
7. **Create Node:** `Get appointments` (Type: `n8n-nodes-base.googleCalendar`)
   - Parameters: Set operation to `getAll`, `returnAll` to `true`, `timeMin` to `{{ $json.window_start }}`, and `timeMax` to `{{ $json.window_end }}`. Select target calendar.
   - Credentials: Configure Google Calendar OAuth2.
   - *Connection:* Connect `Work out time window` output to `Get appointments`.
8. **Create Node:** `Read patient details` (Type: `n8n-nodes-base.code`)
   - Parameter: Insert JavaScript snippet to parse HTML descriptions, extract names, format mobile numbers to E.164, handle opt-outs, and build structured objects.
   - *Connection:* Connect `Get appointments` output to `Read patient details`.
9. **Create Node:** `Loop Over Items` (Type: `n8n-nodes-base.splitInBatches`)
   - *Connection:* Connect `Read patient details` output to item input.
10. **Create Node:** `Can we send?` (Type: `n8n-nodes-base.if`)
    - Parameter: Set condition value type validation strict, left value `{{ $json.can_send }}` equals true.
    - *Connection:* Connect Loop output (Batch output) to `Can we send?`.
11. **Create Node:** `Mark as not sent` (Type: `n8n-nodes-base.set`)
    - Parameters: Assign `reminder_status` to `={{ 'Not sent: ' + $('Loop Over Items').first().json.skip_reason }}` alongside item metadata.
    - *Connection:* Connect `Can we send?` false output to this node. Connect output back to `Loop Over Items`.
12. **Create Node:** `Day-before reminder?` (Type: `n8n-nodes-base.if`)
    - Parameter: Set condition `{{ $json.reminder_type }}` equals `day_before`.
    - *Connection:* Connect `Can we send?` true output to this node.
13. **Create Node:** `Send day-before reminder` (Type: `n8n-nodes-base.whatsApp`)
    - Parameters: Operation `sendTemplate`, template `appointment_reminder_day_before|en_GB`. Map component body parameters (`first_name`, `clinic_name`, `appointment_date`, `appointment_time`). Set On Error to `Continue (Using Error Output)`.
    - Credentials: Configure WhatsApp Cloud API.
    - *Connection:* Connect `Day-before reminder?` true output to this node.
14. **Create Node:** `Send 2-hour reminder` (Type: `n8n-nodes-base.whatsApp`)
    - Parameters: Operation `sendTemplate`, template `appointment_reminder_2h|en_GB`. Map component body parameters (`first_name`, `clinic_name`, `appointment_time`). Set On Error to `Continue (Using Error Output)`.
    - Credentials: Configure WhatsApp Cloud API.
    - *Connection:* Connect `Day-before reminder?` false output to this node.
15. **Create Node:** `Mark as sent` (Type: `n8n-nodes-base.set`)
    - Parameter: Assign `reminder_status` to `Sent` with preserved patient identifiers.
    - *Connection:* Connect main success outputs of both WhatsApp nodes to `Mark as sent`. Connect output back to `Loop Over Items`.
16. **Create Node:** `Mark as failed` (Type: `n8n-nodes-base.set`)
    - Parameter: Assign `reminder_status` to parse error payloads from WhatsApp nodes.
    - *Connection:* Connect error outputs of both WhatsApp nodes to `Mark as failed`. Connect output back to `Loop Over Items`.
17. **Create Node:** `Build team summary` (Type: `n8n-nodes-base.code`)
    - Parameter: Insert JavaScript snippet to aggregate loop results and structure email payloads.
    - *Connection:* Connect Loop completion output (Done output) to `Build team summary`.
18. **Create Node:** `Email the clinic team` (Type: `n8n-nodes-base.gmail`)
    - Parameters: Map `sendTo` to `{{ $json.to }}`, `subject` to `{{ $json.subject }}`, `message` to `{{ $json.body }}`. Email Type set to text.
    - Credentials: Configure Gmail OAuth2.
    - *Connection:* Connect `Build team summary` output to `Email the clinic team`.

---

### 5. General Notes & Resources

| Note Content | Context or Link |
| :--- | :--- |
| Cut no-shows without extra admin. This workflow reads your clinic's Google Calendar and sends each patient a WhatsApp reminder the day before and again 2 hours before their appointment. | High-Level Value Proposition |
| Add these lines to each appointment's description: Name: Jane Smith, Mobile: 07xxx xxxxxx, WhatsApp: no (optional opt-out). | Calendar Event Format Requirements |
| Create two Utility templates (English UK) in WhatsApp Manager (`appointment_reminder_day_before` and `appointment_reminder_2h`) with a Reschedule button and wait for approval. | WhatsApp Cloud API Prerequisites |