Send WhatsApp poll reminders and reschedule appointments with Google Sheets and Supergreen

https://n8nworkflows.xyz/workflows/send-whatsapp-poll-reminders-and-reschedule-appointments-with-google-sheets-and-supergreen-22968


# Send WhatsApp poll reminders and reschedule appointments with Google Sheets and Supergreen

### 1. Workflow Overview

This workflow automates appointment management for clinics, salons, coaching practices, and field services by integrating Google Sheets, Google Calendar, and Supergreen (WhatsApp). It enables interactive 1-tap WhatsApp confirmation polls without requiring Meta Business template approvals.

The workflow is divided into two primary logical blocks:

- **1.1 Flow A (Outbound Hourly Dispatch):** Periodically scans Google Sheets for upcoming scheduled appointments that fall within the configured reminder window and have not yet been sent a reminder. It cross-checks Google Calendar to ensure the event is still active, sends an interactive 3-option WhatsApp poll via Supergreen, and updates the spreadsheet to mark the reminder as sent.
- **1.2 Flow B (Real-Time Inbound Vote Callback):** Listens for incoming WhatsApp poll votes in real time via webhook. It matches the voter’s phone number to their nearest active booking in Google Sheets, updates their booking status, responds automatically on WhatsApp with confirmation or a self-serve rescheduling link, and escalates to a staff group chat if the client is running late or needs to reschedule.

---

### 2. Block-by-Block Analysis

#### 2.1 Flow A (Outbound Hourly Dispatch)
- **Overview:** This block handles the scheduled evaluation of appointment data, filters out bookings outside the target window or already notified, validates calendar status, and dispatches the interactive WhatsApp poll.
- **Nodes Involved:** 
  - `Scan Bookings Every Hour`
  - `Configure Clinic Settings`
  - `Fetch Appointments Rows`
  - `Filter Unsent Bookings in 24h Window`
  - `Verify Google Calendar Event`
  - `Is Calendar Event Still Active?`
  - `Send Interactive Poll Reminder`
  - `Mark Reminder Sent in Sheet`
  - `Sync Cancelled Calendar Status`

- **Node Details:**
  - **Scan Bookings Every Hour**
    - *Type and technical role:* `n8n-nodes-base.scheduleTrigger` (Trigger node)
    - *Configuration:* Triggers execution every 1 hour.
    - *Input/Output:* No inputs; outputs execution timestamp.
    - *Failure types:* None typical.
  - **Configure Clinic Settings**
    - *Type and technical role:* `n8n-nodes-base.set` (Data transformation / configuration)
    - *Configuration:* Assigns constants for `businessName`, `spreadsheetId`, `calendarId`, and `reminderWindowHours` (24).
    - *Input/Output:* Input from `Scan Bookings Every Hour`; outputs clinic configuration parameters.
    - *Failure types:* Incorrect ID strings.
  - **Fetch Appointments Rows**
    - *Type and technical role:* `n8n-nodes-base.googleSheets` (Data retrieval)
    - *Configuration:* Reads all rows from the `Appointments` sheet using the `spreadsheetId` from upstream configuration.
    - *Input/Output:* Input from `Configure Clinic Settings`; outputs all spreadsheet rows.
    - *Credentials:* Google Sheets OAuth2 API.
    - *Failure types:* API rate limits, invalid credentials, missing spreadsheet.
  - **Filter Unsent Bookings in 24h Window**
    - *Type and technical role:* `n8n-nodes-base.code` (JavaScript logic execution)
    - *Configuration:* Filters rows to keep only those where phone length $\ge 8$, status is `scheduled`, `reminderSent` is not `yes`, and appointment time is between 15 minutes and 24 hours from now. Formats phone numbers and timestamps.
    - *Input/Output:* Input from `Fetch Appointments Rows`; outputs filtered, cleaned appointment objects.
    - *Failure types:* Malformed date formats in `appointmentIso`.
  - **Verify Google Calendar Event**
    - *Type and technical role:* `n8n-nodes-base.googleCalendar` (API integration)
    - *Configuration:* Retrieves calendar event details using `calendarEventId` and `calendarId`. Configured with `onError: continueRegularOutput`.
    - *Credentials:* Google Calendar OAuth2 API.
    - *Failure types:* 404 errors if the event was deleted (handled gracefully via error continuation).
  - **Is Calendar Event Still Active?**
    - *Type and technical role:* `n8n-nodes-base.if` (Conditional branching)
    - *Configuration:* Evaluates if the event has no ID, or if the status is not cancelled and no error occurred.
    - *Input/Output:* Input from `Verify Google Calendar Event`. Output branch 0 (true) goes to `Send Interactive Poll Reminder`; branch 1 (false) goes to `Sync Cancelled Calendar Status`.
  - **Send Interactive Poll Reminder**
    - *Type and technical role:* `n8n-nodes-supergreen.supergreen` (WhatsApp integration)
    - *Configuration:* Sends a poll with resource type `poll`, operation `sendPoll`, options (`Confirm attendance`, `Running 10 min late`, `Need to reschedule`), and dynamic message text.
    - *Credentials:* Supergreen API.
    - *Failure types:* Invalid phone number format, network errors.
  - **Mark Reminder Sent in Sheet**
    - *Type and technical role:* `n8n-nodes-base.googleSheets` (Data update)
    - *Configuration:* Updates the row matching `bookingId`, setting `reminderSent` to `yes` and `reminderSentAt` to the current ISO timestamp.
    - *Credentials:* Google Sheets OAuth2 API.
    - *Failure types:* Sheet matching errors.
  - **Sync Cancelled Calendar Status**
    - *Type and technical role:* `n8n-nodes-base.googleSheets` (Data update)
    - *Configuration:* Updates the row matching `bookingId`, setting `status` to `Cancelled on Calendar`.
    - *Credentials:* Google Sheets OAuth2 API.

---

#### 2.2 Flow B (Real-Time Inbound Vote Callback)
- **Overview:** Listens for incoming WhatsApp poll votes via webhook, matches the voter to their nearest upcoming booking, updates the status in Google Sheets, replies to the client, and optionally notifies staff.
- **Nodes Involved:** 
  - `When Client Votes on WhatsApp Poll`
  - `Configure Callback Settings`
  - `Lookup Voter Bookings in Sheet`
  - `Match Active Booking and Classify Vote`
  - `Update Booking Status in Sheet`
  - `Send Client Follow-Up on WhatsApp`
  - `Should Alert Staff Group?`
  - `Notify Front Desk WhatsApp Group`

- **Node Details:**
  - **When Client Votes on WhatsApp Poll**
    - *Type and technical role:* `n8n-nodes-supergreen.supergreenTrigger` (Webhook trigger)
    - *Configuration:* Listens for incoming `vote` events on `whatsapp` network.
    - *Credentials:* Supergreen API.
    - *Failure types:* Webhook endpoint registration issues.
  - **Configure Callback Settings**
    - *Type and technical role:* `n8n-nodes-base.set` (Data transformation / configuration)
    - *Configuration:* Assigns `spreadsheetId`, `rescheduleUrl`, and `staffGroupChatId`.
    - *Failure types:* None typical.
  - **Lookup Voter Bookings in Sheet**
    - *Type and technical role:* `n8n-nodes-base.googleSheets` (Data retrieval)
    - *Configuration:* Reads all rows from the `Appointments` sheet.
    - *Credentials:* Google Sheets OAuth2 API.
  - **Match Active Booking and Classify Vote**
    - *Type and technical role:* `n8n-nodes-base.code` (JavaScript logic execution)
    - *Configuration:* Extracts the voter's phone number and poll option index (`0`: Confirmed, `1`: Running Late, `2`: Reschedule Requested), matches against active upcoming bookings within a 2-hour past window, maps the status, and generates tailored response text and staff alert flags.
  - **Update Booking Status in Sheet**
    - *Type and technical role:* `n8n-nodes-base.googleSheets` (Data update)
    - *Configuration:* Updates `status` and `lastVoteAt` in the sheet based on `bookingId`.
    - *Credentials:* Google Sheets OAuth2 API.
  - **Send Client Follow-Up on WhatsApp**
    - *Type and technical role:* `n8n-nodes-supergreen.supergreen` (WhatsApp messaging)
    - *Configuration:* Sends text message reply to `chatId` using `replyText` with `linkPreview` enabled.
    - *Credentials:* Supergreen API.
  - **Should Alert Staff Group?**
    - *Type and technical role:* `n8n-nodes-base.if` (Conditional branching)
    - *Configuration:* Evaluates if `shouldAlertStaff` is true.
    - *Input/Output:* Passes execution to `Notify Front Desk WhatsApp Group` if true.
  - **Notify Front Desk WhatsApp Group**
    - *Type and technical role:* `n8n-nodes-supergreen.supergreen` (WhatsApp messaging)
    - *Configuration:* Sends escalation alert message to `staffGroupChatId`.
    - *Credentials:* Supergreen API.

---

### 3. Summary Table

| Node Name | Node Type | Functional Role | Input Node(s) | Output Node(s) | Sticky Note |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Workflow Overview | n8n-nodes-base.stickyNote | Documentation & Setup Guide | None | None | ## Automate WhatsApp Appointment Reminders, Poll Confirmations & Rescheduling<br><br>### Who this is for... (See full text in JSON) |
| Flow A Note | n8n-nodes-base.stickyNote | Flow A Documentation | None | None | ## Flow A: Hourly Reminder Scanner, Calendar Cross-Check & Interactive WhatsApp Poll<br><br>Scans `Appointments` hourly... |
| Flow B Note | n8n-nodes-base.stickyNote | Flow B Documentation | None | None | ## Flow B: Real-Time WhatsApp Poll Vote Listener, Sheet Sync & Staff Escalation<br><br>Captures native WhatsApp `vote` events... |
| Scan Bookings Every Hour | n8n-nodes-base.scheduleTrigger | Triggers Flow A hourly | None | Configure Clinic Settings | Flow A: Hourly Reminder Scanner, Calendar Cross-Check & Interactive WhatsApp Poll |
| Configure Clinic Settings | n8n-nodes-base.set | Defines clinic variables | Scan Bookings Every Hour | Fetch Appointments Rows | Flow A: Hourly Reminder Scanner, Calendar Cross-Check & Interactive WhatsApp Poll |
| Fetch Appointments Rows | n8n-nodes-base.googleSheets | Reads appointment data | Configure Clinic Settings | Filter Unsent Bookings in 24h Window | Flow A: Hourly Reminder Scanner, Calendar Cross-Check & Interactive WhatsApp Poll |
| Filter Unsent Bookings in 24h Window | n8n-nodes-base.code | Filters valid upcoming bookings | Fetch Appointments Rows | Verify Google Calendar Event | Flow A: Hourly Reminder Scanner, Calendar Cross-Check & Interactive WhatsApp Poll |
| Verify Google Calendar Event | n8n-nodes-base.googleCalendar | Checks calendar event status | Filter Unsent Bookings in 24h Window | Is Calendar Event Still Active? | Flow A: Hourly Reminder Scanner, Calendar Cross-Check & Interactive WhatsApp Poll |
| Is Calendar Event Still Active? | n8n-nodes-base.if | Evaluates event validity | Verify Google Calendar Event | Send Interactive Poll Reminder, Sync Cancelled Calendar Status | Flow A: Hourly Reminder Scanner, Calendar Cross-Check & Interactive WhatsApp Poll |
| Send Interactive Poll Reminder | n8n-nodes-supergreen.supergreen | Sends WhatsApp poll | Is Calendar Event Still Active? | Mark Reminder Sent in Sheet | Flow A: Hourly Reminder Scanner, Calendar Cross-Check & Interactive WhatsApp Poll |
| Mark Reminder Sent in Sheet | n8n-nodes-base.googleSheets | Updates reminder flag | Send Interactive Poll Reminder | None | Flow A: Hourly Reminder Scanner, Calendar Cross-Check & Interactive WhatsApp Poll |
| Sync Cancelled Calendar Status | n8n-nodes-base.googleSheets | Updates cancelled status | Is Calendar Event Still Active? | None | Flow A: Hourly Reminder Scanner, Calendar Cross-Check & Interactive WhatsApp Poll |
| When Client Votes on WhatsApp Poll | n8n-nodes-supergreen.supergreenTrigger | Listens for vote webhooks | None | Configure Callback Settings | Flow B: Real-Time WhatsApp Poll Vote Listener, Sheet Sync & Staff Escalation |
| Configure Callback Settings | n8n-nodes-base.set | Defines callback variables | When Client Votes on WhatsApp Poll | Lookup Voter Bookings in Sheet | Flow B: Real-Time WhatsApp Poll Vote Listener, Sheet Sync & Staff Escalation |
| Lookup Voter Bookings in Sheet | n8n-nodes-base.googleSheets | Reads bookings for matching | Configure Callback Settings | Match Active Booking and Classify Vote | Flow B: Real-Time WhatsApp Poll Vote Listener, Sheet Sync & Staff Escalation |
| Match Active Booking and Classify Vote | n8n-nodes-base.code | Matches voter & classifies vote | Lookup Voter Bookings in Sheet | Update Booking Status in Sheet | Flow B: Real-Time WhatsApp Poll Vote Listener, Sheet Sync & Staff Escalation |
| Update Booking Status in Sheet | n8n-nodes-base.googleSheets | Updates booking status | Match Active Booking and Classify Vote | Send Client Follow-Up on WhatsApp | Flow B: Real-Time WhatsApp Poll Vote Listener, Sheet Sync & Staff Escalation |
| Send Client Follow-Up on WhatsApp | n8n-nodes-supergreen.supergreen | Sends follow-up message | Update Booking Status in Sheet | Should Alert Staff Group? | Flow B: Real-Time WhatsApp Poll Vote Listener, Sheet Sync & Staff Escalation |
| Should Alert Staff Group? | n8n-nodes-base.if | Checks if staff alert is needed | Send Client Follow-Up on WhatsApp | Notify Front Desk WhatsApp Group | Flow B: Real-Time WhatsApp Poll Vote Listener, Sheet Sync & Staff Escalation |
| Notify Front Desk WhatsApp Group | n8n-nodes-supergreen.supergreen | Alerts staff group chat | Should Alert Staff Group? | None | Flow B: Real-Time WhatsApp Poll Vote Listener, Sheet Sync & Staff Escalation |

---

### 4. Reproducing the Workflow from Scratch

#### Step 1: Create Google Sheets Tab & Structure
1. Create a Google Sheet with a tab named `Appointments`.
2. Add the following column headers in the first row:
   `bookingId`, `phone`, `clientName`, `serviceName`, `appointmentIso`, `calendarEventId`, `status`, `reminderSent`, `reminderSentAt`, `lastVoteAt`.

#### Step 2: Build Flow A (Outbound Hourly Dispatch)
1. **Schedule Trigger:** Add a `Schedule Trigger` node (`Scan Bookings Every Hour`). Set interval to every `1` hour.
2. **Set Node (Clinic Settings):** Add a `Set` node (`Configure Clinic Settings`). Add string assignments for `businessName`, `spreadsheetId`, `calendarId`, and a number assignment for `reminderWindowHours` (`24`).
3. **Google Sheets Node (Fetch Rows):** Add a `Google Sheets` node (`Fetch Appointments Rows`). Set operation to `Read`, spreadsheet ID to `={{ $json.spreadsheetId }}`, and sheet name to `Appointments`. Connect Google Sheets OAuth2 credentials.
4. **Code Node (Filter Bookings):** Add a `Code` node (`Filter Unsent Bookings in 24h Window`). Paste the filtering JavaScript logic checking phone length, scheduled status, and time window.
5. **Google Calendar Node:** Add a `Google Calendar` node (`Verify Google Calendar Event`). Set resource to `Event`, operation to `Get`, calendar ID to `={{ $json.calendarId }}`, event ID to `={{ $json.calendarEventId }}`, and error handling option to `continueRegularOutput`. Connect Google Calendar OAuth2 credentials.
6. **If Node:** Add an `If` node (`Is Calendar Event Still Active?`). Add a condition checking `={{ !$('Filter Unsent Bookings in 24h Window').item.json.calendarEventId || ($json.status !== 'cancelled' && !$json.error) }}` equals `true`.
7. **Supergreen Node (Send Poll):** Connect output 0 of the If node to a `Supergreen` node (`Send Interactive Poll Reminder`). Set resource to `Poll`, operation to `Send Poll`, recipient number to `={{ $('Filter Unsent Bookings in 24h Window').item.json.cleanPhone }}`, poll name/question, and options to `Confirm attendance, Running 10 min late, Need to reschedule`. Connect Supergreen API credentials.
8. **Google Sheets Node (Mark Reminder Sent):** Connect the poll node to a `Google Sheets` node (`Mark Reminder Sent in Sheet`). Set operation to `Update`, sheet to `Appointments`, mapping mode to define below, matching columns to `bookingId`, and update `reminderSent` to `yes` and `reminderSentAt` to `={{ $now.toISO() }}`.
9. **Google Sheets Node (Sync Cancelled):** Connect output 1 of the If node to a `Google Sheets` node (`Sync Cancelled Calendar Status`). Set operation to `Update`, sheet to `Appointments`, matching columns to `bookingId`, and set `status` to `Cancelled on Calendar`.

#### Step 3: Build Flow B (Real-Time Inbound Vote Callback)
1. **Supergreen Trigger Node:** Add a `Supergreen Trigger` node (`When Client Votes on WhatsApp Poll`). Set network to `whatsapp`, events to `vote`, and `onlyIncoming` to `true`. Connect Supergreen API credentials.
2. **Set Node (Callback Settings):** Add a `Set` node (`Configure Callback Settings`). Assign `spreadsheetId`, `rescheduleUrl`, and `staffGroupChatId`.
3. **Google Sheets Node (Lookup Bookings):** Add a `Google Sheets` node (`Lookup Voter Bookings in Sheet`). Set operation to `Read`, sheet name to `Appointments`, and document ID to `={{ $json.spreadsheetId }}`.
4. **Code Node (Match & Classify Vote):** Add a `Code` node (`Match Active Booking and Classify Vote`). Paste the JavaScript code matching voter digits, evaluating option index (`0`, `1`, `2`), generating tailored replies, and determining staff alert flags.
5. **Google Sheets Node (Update Status):** Add a `Google Sheets` node (`Update Booking Status in Sheet`). Set operation to `Update`, sheet name to `Appointments`, matching columns to `bookingId`, and map `status` to `={{ $json.newStatus }}` and `lastVoteAt` to `={{ $now.toISO() }}`.
6. **Supergreen Node (Client Follow-Up):** Add a `Supergreen` node (`Send Client Follow-Up on WhatsApp`). Set resource to `Message`, operation to `Send`, recipient number to `={{ $('Match Active Booking and Classify Vote').item.json.chatId }}`, message to `={{ $('Match Active Booking and Classify Vote').item.json.replyText }}`, and enable `linkPreview` under additional fields.
7. **If Node (Staff Alert Check):** Add an `If` node (`Should Alert Staff Group?`). Set condition to check `={{ $('Match Active Booking and Classify Vote').item.json.shouldAlertStaff }}` equals `true`.
8. **Supergreen Node (Staff Group Alert):** Connect output 0 of the If node to a `Supergreen` node (`Notify Front Desk WhatsApp Group`). Set resource to `Message`, operation to `Send`, recipient number to `={{ $('Match Active Booking and Classify Vote').item.json.staffGroupChatId }}`, and message to format booking update details.

---

### 5. General Notes & Resources

| Note Content | Context or Link |
| :--- | :--- |
| Community Node: `n8n-nodes-supergreen` | Verified community node available on n8n Cloud and self-hosted instances (tested on v0.1.5). |
| Supergreen Documentation & Package | [npm package documentation](https://www.npmjs.com/package/n8n-nodes-supergreen) |
| Supergreen API Portal | [Supergreen Website](https://supergreen.cc) |