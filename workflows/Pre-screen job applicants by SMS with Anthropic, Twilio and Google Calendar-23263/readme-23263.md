Pre-screen job applicants by SMS with Anthropic, Twilio and Google Calendar

https://n8nworkflows.xyz/workflows/pre-screen-job-applicants-by-sms-with-anthropic--twilio-and-google-calendar-23263


# Pre-screen job applicants by SMS with Anthropic, Twilio and Google Calendar

### 1. Workflow Overview

This workflow functions as an AI-powered recruiting assistant that automates the applicant pre-screening and interview scheduling process via SMS, Google Sheets, Google Calendar, and email. It ingests candidate data from inbound Twilio webhooks, web forms, scheduled intervals, or internal sub-workflow calls. It evaluates responses, enforces business logic, coordinates AI conversational screening using Anthropic Claude, manages calendar bookings, and alerts recruiters when human intervention is required.

The logical blocks are organized as follows:
- **1.1 Trigger Reception & Routing:** Ingests external events (SMS, forms, schedules, sub-workflow tool calls) and routes execution based on the originating trigger.
- **1.2 Settings Initialization:** Centralizes all company, job, and schedule variables into an assignment node.
- **1.3 Inbound SMS Security & Pre-Processing:** Validates Twilio HMAC signatures, filters duplicates, normalizes SMS payloads, and handles explicit keywords (STOP, START, HELP).
- **1.4 New Application Intake:** Processes form submissions, formats numbers to E.164 standard, handles duplicate entries, and initializes database rows.
- **1.5 AI Chat & Conversation Management:** Evaluates applicant state, invokes the Anthropic AI agent, checks outputs against conversational rules, delivers SMS messages via Twilio, and records operational states.
- **1.6 Scheduled Outbound Messaging:** Periodically evaluates applicant statuses to transmit initial SMS outreach, interview reminders, or engagement nudges while respecting quiet hours.
- **1.7 Recruiter Reporting:** Compiles daily operational metrics, pipeline counts, and upcoming interviews into an automated morning summary email.
- **1.8 Calendar Management Tools:** Dynamically queries Google Calendar free/busy schedules, calculates open interview slots matching business rules, creates events, and removes conflicting bookings.

---

### 2. Block-by-Block Analysis

#### 2.1 Trigger Reception & Routing
- **Overview:** Receives inbound payloads from webhooks, forms, cron schedules, or sub-workflow executions and normalizes routing into execution paths.
- **Nodes Involved:** 
  - `Receive applicant SMS`
  - `Answer Twilio right away`
  - `Application form`
  - `Every 5 minutes`
  - `Every morning at 8:00`
  - `Calendar tool call`
  - `Route by trigger`

- **Node Details:**
  - **Receive applicant SMS (`n8n-nodes-base.webhook`):**
    - Type/Role: Webhook trigger listening for POST requests from Twilio.
    - Config: Path `recruiting-sms`, response mode set to use a separate response node.
    - Inputs/Outputs: Input none; Output connects to `Answer Twilio right away`.
    - Edge cases: Unreachable public URL leads to dropped SMS payloads from Twilio.
  - **Answer Twilio right away (`n8n-nodes-base.respondToWebhook`):**
    - Type/Role: Webhook responder.
    - Config: Responds with text `content-type: text/xml` returning an empty TwiML response (`<Response></Response>`).
    - Inputs/Outputs: Input `Receive applicant SMS`; Output connects to `Set recruiting settings`.
  - **Application form (`n8n-nodes-base.formTrigger`):**
    - Type/Role: Web form trigger.
    - Config: Path `job-application`, collects full name, mobile phone, email, and SMS consent.
    - Inputs/Outputs: Input none; Output connects to `Set recruiting settings`.
  - **Every 5 minutes (`n8n-nodes-base.scheduleTrigger`):**
    - Type/Role: Cron interval trigger.
    - Config: Runs every 5 minutes.
    - Inputs/Outputs: Input none; Output connects to `Set recruiting settings`.
  - **Every morning at 8:00 (`n8n-nodes-base.scheduleTrigger`):**
    - Type/Role: Cron daily trigger.
    - Config: Runs daily at 08:00.
    - Inputs/Outputs: Input none; Output connects to `Set recruiting settings`.
  - **Calendar tool call (`n8n-nodes-base.executeWorkflowTrigger`):**
    - Type/Role: Sub-workflow execution trigger invoked by the AI agent.
    - Config: Receives schema inputs (`action`, `phone`, `applicant_name`, `slot_start`, `preference`, `notes`).
    - Inputs/Outputs: Input none; Output connects to `Set recruiting settings`.
  - **Route by trigger (`n8n-nodes-base.switch`):**
    - Type/Role: Multi-path router.
    - Config: Evaluates `.isExecuted` flags from preceding triggers to route items into distinct execution branches.
    - Inputs/Outputs: Input `Set recruiting settings`; Outputs branch to SMS verification, form ingestion, scheduled texting, morning summary, or calendar tool calculation.

---

#### 2.2 Settings Initialization
- **Overview:** Establishes global configuration parameters, thresholds, templates, and operational constraints used across subsequent workflow nodes.
- **Nodes Involved:**
  - `Set recruiting settings`

- **Node Details:**
  - **Set recruiting settings (`n8n-nodes-base.set`):**
    - Type/Role: Variable assignment node.
    - Config: Assigns company name, job title, details, screening questions, timezone, Twilio numbers, operational flags, quiet hours, Google Sheet URL/tab name, calendar ID, and recruiter email.
    - Inputs/Outputs: Input from any trigger path; Output connects to `Route by trigger`.
    - Edge cases: Missing placeholders or invalid spreadsheet URLs will cause subsequent Google Sheets API operations to fail.

---

#### 2.3 Inbound SMS Security & Pre-Processing
- **Overview:** Ensures authenticity of incoming Twilio messages via cryptographic signature validation, eliminates duplicates, and processes system keywords like STOP and START.
- **Nodes Involved:**
  - `Prepare signature check`
  - `Compute Twilio signature`
  - `Validate signature and message`
  - `Is it a valid text?`
  - `Ignore this request`
  - `Skip messages already handled`
  - `Find the applicant by phone`
  - `Decide who answers`

- **Node Details:**
  - **Prepare signature check (`n8n-nodes-base.code`):**
    - Type/Role: JavaScript execution block.
    - Config: Rebuilds the signed payload string (webhook URL combined with sorted POST body fields).
    - Inputs/Outputs: Input `Route by trigger`; Output connects to `Compute Twilio signature`.
  - **Compute Twilio signature (`n8n-nodes-base.crypto`):**
    - Type/Role: Cryptographic utility.
    - Config: Computes HMAC-SHA1 signature using Base64 encoding based on Twilio Auth Token credential.
    - Credentials: `Twilio Auth Token (HMAC)`.
    - Inputs/Outputs: Input `Prepare signature check`; Output connects to `Validate signature and message`.
  - **Validate signature and message (`n8n-nodes-base.code`):**
    - Type/Role: JavaScript execution block.
    - Config: Securely compares computed signature against `x-twilio-signature` header; parses body to flag keywords (STOP, START, HELP).
    - Inputs/Outputs: Input `Compute Twilio signature`; Output connects to `Is it a valid text?`.
  - **Is it a valid text? (`n8n-nodes-base.if`):**
    - Type/Role: Conditional router.
    - Config: Evaluates `$json.is_valid`.
    - Inputs/Outputs: Input `Validate signature and message`; Outputs connect to `Skip messages already handled` (true) or `Ignore this request` (false).
  - **Ignore this request (`n8n-nodes-base.noOp`):**
    - Type/Role: Termination node for invalid messages.
    - Inputs/Outputs: Input `Is it a valid text?`; Output none.
  - **Skip messages already handled (`n8n-nodes-base.removeDuplicates`):**
    - Type/Role: Deduplication filter.
    - Config: Drops items matching previously seen `message_sid` values across executions.
    - Inputs/Outputs: Input `Is it a valid text?`; Output connects to `Find the applicant by phone`.
  - **Find the applicant by phone (`n8n-nodes-base.googleSheets`):**
    - Type/Role: Google Sheets lookup.
    - Config: Reads row where `phone` matches incoming applicant phone number.
    - Credentials: `Google Sheets account`.
    - Inputs/Outputs: Input `Skip messages already handled`; Output connects to `Decide who answers`.
  - **Decide who answers (`n8n-nodes-base.code`):**
    - Type/Role: JavaScript execution block.
    - Config: Manages conversation history string truncation, checks opt-out status, handles human handoff routing, and formats the contextual prompt for the AI agent.
    - Inputs/Outputs: Input `Find the applicant by phone`; Output connects to `Is it a new number?`.

---

#### 2.4 New Application Intake
- **Overview:** Processes web form entries, normalizes mobile numbers to E.164 format, prevents duplicate profile creation, and initializes database tracking rows.
- **Nodes Involved:**
  - `Read applicants for the form`
  - `Prepare the new applicant`
  - `Is it a new phone number?`
  - `Add a row for the applicant`
  - `Back to the applicant`
  - `Save the new applicant`

- **Node Details:**
  - **Read applicants for the form (`n8n-nodes-base.googleSheets`):**
    - Type/Role: Google Sheets reader.
    - Config: Reads existing applicant records from the configured sheet.
    - Credentials: `Google Sheets account`.
    - Inputs/Outputs: Input `Route by trigger`; Output connects to `Prepare the new applicant`.
  - **Prepare the new applicant (`n8n-nodes-base.code`):**
    - Type/Role: JavaScript execution block.
    - Config: Maps form fields, converts phone numbers to E.164 format, validates SMS consent, and constructs the initial applicant record object.
    - Inputs/Outputs: Input `Read applicants for the form`; Output connects to `Is it a new phone number?`.
  - **Is it a new phone number? (`n8n-nodes-base.if`):**
    - Type/Role: Conditional router.
    - Config: Checks whether the applicant phone number already exists in the sheet.
    - Inputs/Outputs: Input `Prepare the new applicant`; Outputs connect to `Add a row for the applicant` (true) or `Save the new applicant` (false).
  - **Add a row for the applicant (`n8n-nodes-base.httpRequest`):**
    - Type/Role: HTTP Request to Google Sheets API v4.
    - Config: Appends a new row containing the applicant phone number.
    - Credentials: `Google Sheets account`.
    - Inputs/Outputs: Input `Is it a new phone number?`; Output connects to `Back to the applicant`.
  - **Back to the applicant (`n8n-nodes-base.set`):**
    - Type/Role: Assignment node passing prepared applicant attributes.
    - Inputs/Outputs: Input `Add a row for the applicant`; Output connects to `Save the new applicant`.
  - **Save the new applicant (`n8n-nodes-base.googleSheets`):**
    - Type/Role: Google Sheets upsert node.
    - Config: Appends or updates the applicant row matching the phone column with complete form details.
    - Credentials: `Google Sheets account`.
    - Inputs/Outputs: Inputs from `Is it a new phone number?` or `Back to the applicant`; Output none.

---

#### 2.5 AI Chat & Conversation Management
- **Overview:** Orchestrates the conversational AI agent using Anthropic Claude, evaluates agent outputs against safety and structural constraints, dispatches SMS via Twilio, updates database logs, and notifies recruiters of handoffs.
- **Nodes Involved:**
  - `Is it a new number?`
  - `Add a row for the new number`
  - `Should the AI answer?`
  - `Recruiting agent`
  - `Anthropic chat model`
  - `Find open interview slots`
  - `Book the interview`
  - `Read the applicant row again`
  - `Check the agent answer`
  - `Text the reply`
  - `Record the reply result`
  - `Save the conversation`
  - `Does the recruiter need to know?`
  - `Email the recruiter`
  - `Keep only sheet columns`
  - `Save the text`
  - `Does a recruiter own this chat?`
  - `Forward the text to the recruiter`

- **Node Details:**
  - **Is it a new number? (`n8n-nodes-base.if`):**
    - Type/Role: Conditional router.
    - Config: Checks if an inbound SMS caller has an existing database record.
    - Inputs/Outputs: Input `Decide who answers`; Outputs connect to `Add a row for the new number` (true) or `Should the AI answer?` (false).
  - **Add a row for the new number (`n8n-nodes-base.httpRequest`):**
    - Type/Role: HTTP Request to Google Sheets API.
    - Config: Appends a blank row with the caller's phone number.
    - Credentials: `Google Sheets account`.
    - Inputs/Outputs: Input `Is it a new number?`; Output connects to `Should the AI answer?`.
  - **Should the AI answer? (`n8n-nodes-base.if`):**
    - Type/Role: Conditional router.
    - Config: Evaluates if routing equals `agent`.
    - Inputs/Outputs: Inputs from `Is it a new number?` or `Add a row for the new number`; Outputs connect to `Recruiting agent` (true) or `Keep only sheet columns` (false).
  - **Recruiting agent (`@n8n/n8n-nodes-langchain.agent`):**
    - Type/Role: LangChain AI Agent.
    - Config: Uses system prompt instructions to screen applicants, enforce sequential question asking, and invoke calendar tools.
    - Inputs/Outputs: Connected to `Anthropic chat model` (LLM) and tool workflows (`Find open interview slots`, `Book the interview`); Output connects to `Read the applicant row again`.
  - **Anthropic chat model (`@n8n/n8n-nodes-langchain.lmChatAnthropic`):**
    - Type/Role: LLM Provider.
    - Config: Uses model `Claude Haiku 4.5` with temperature `0.2`.
    - Credentials: `Anthropic account`.
    - Inputs/Outputs: Connected to `Recruiting agent`.
  - **Find open interview slots & Book the interview (`@n8n/n8n-nodes-langchain.toolWorkflow`):**
    - Type/Role: LangChain tool nodes invoking sub-workflow actions.
    - Config: References current workflow ID to execute calendar operations dynamically.
  - **Read the applicant row again (`n8n-nodes-base.googleSheets`):**
    - Type/Role: Google Sheets reader.
    - Config: Fetches fresh applicant row data to confirm booking status after agent execution.
    - Credentials: `Google Sheets account`.
    - Inputs/Outputs: Input `Recruiting agent`; Output connects to `Check the agent answer`.
  - **Check the agent answer (`n8n-nodes-base.code`):**
    - Type/Role: JavaScript execution block.
    - Config: Validates JSON output structure from the agent, enforces fallback handling for broken responses, checks consecutive unclear answers, and constructs notification payloads.
    - Inputs/Outputs: Input `Read the applicant row again`; Output connects to `Text the reply`.
  - **Text the reply (`n8n-nodes-base.httpRequest`):**
    - Type/Role: HTTP Request to Twilio Messages API.
    - Config: Sends SMS reply with `Never Error` configuration enabled to capture API error codes.
    - Credentials: `Twilio account`.
    - Inputs/Outputs: Input `Check the agent answer`; Output connects to `Record the reply result`.
  - **Record the reply result (`n8n-nodes-base.code`):**
    - Type/Role: JavaScript execution block.
    - Config: Inspects Twilio response, logs delivery timestamps, handles carrier opt-out errors (code 21610), and updates status flags.
    - Inputs/Outputs: Input `Text the reply`; Output connects to `Save the conversation`.
  - **Save the conversation (`n8n-nodes-base.googleSheets`):**
    - Type/Role: Google Sheets upsert node.
    - Config: Updates applicant record in sheet matching phone number.
    - Credentials: `Google Sheets account`.
    - Inputs/Outputs: Input `Record the reply result`; Output connects to `Does the recruiter need to know?`.
  - **Does the recruiter need to know? (`n8n-nodes-base.if`):**
    - Type/Role: Conditional router.
    - Config: Evaluates whether `notify === true` or message delivery failed.
    - Inputs/Outputs: Input `Save the conversation`; Outputs connect to `Email the recruiter` (true) or termination (false).
  - **Email the recruiter (`n8n-nodes-base.emailSend`):**
    - Type/Role: SMTP Email sender.
    - Config: Sends handoff or error alert to recruiter email.
    - Credentials: `SMTP account`.
    - Inputs/Outputs: Input `Does the recruiter need to know?`; Output none.
  - **Keep only sheet columns / Save the text / Does a recruiter own this chat? / Forward the text to the recruiter:**
    - Type/Role: Handling branch for non-AI responses (STOP, HELP, recruiter-owned chats). Saves inbound text and conditionally forwards to recruiter email via SMTP.

---

#### 2.6 Scheduled Outbound Messaging
- **Overview:** Periodically scans the spreadsheet every 5 minutes to dispatch initial outreach texts, upcoming interview reminders, and inactivity nudges while respecting configured quiet hours.
- **Nodes Involved:**
  - `Read applicants for scheduled texts`
  - `Plan outgoing texts`
  - `Send the scheduled text`
  - `Record what was sent`
  - `Save the scheduled text`

- **Node Details:**
  - **Read applicants for scheduled texts (`n8n-nodes-base.googleSheets`):**
    - Type/Role: Google Sheets reader.
    - Config: Reads all applicant rows.
    - Credentials: `Google Sheets account`.
    - Inputs/Outputs: Input `Route by trigger`; Output connects to `Plan outgoing texts`.
  - **Plan outgoing texts (`n8n-nodes-base.code`):**
    - Type/Role: JavaScript execution block.
    - Config: Enforces quiet hours constraints, checks consent, identifies pending reminders, uncontacted new applicants, and inactive candidate thresholds.
    - Inputs/Outputs: Input `Read applicants for scheduled texts`; Output connects to `Send the scheduled text`.
  - **Send the scheduled text (`n8n-nodes-base.httpRequest`):**
    - Type/Role: HTTP Request to Twilio Messages API.
    - Config: Dispatches scheduled SMS with `Never Error` configuration enabled.
    - Credentials: `Twilio account`.
    - Inputs/Outputs: Input `Plan outgoing texts`; Output connects to `Record what was sent`.
  - **Record what was sent (`n8n-nodes-base.code`):**
    - Type/Role: JavaScript execution block.
    - Config: Parses Twilio error codes (e.g., 21211, 21614 for invalid numbers; 21610 for opt-outs) and updates row attributes.
    - Inputs/Outputs: Input `Send the scheduled text`; Output connects to `Save the scheduled text`.
  - **Save the scheduled text (`n8n-nodes-base.googleSheets`):**
    - Type/Role: Google Sheets update node.
    - Config: Updates specific rows in the sheet by matching `row_number`.
    - Credentials: `Google Sheets account`.
    - Inputs/Outputs: Input `Record what was sent`; Output none.

---

#### 2.7 Recruiter Reporting
- **Overview:** Compiles daily operational analytics, pipeline status counts, interview schedules, and items requiring attention into a morning summary email.
- **Nodes Involved:**
  - `Read applicants for the summary`
  - `Build the morning summary`
  - `Email the morning summary`

- **Node Details:**
  - **Read applicants for the summary (`n8n-nodes-base.googleSheets`):**
    - Type/Role: Google Sheets reader.
    - Config: Reads all applicant rows.
    - Credentials: `Google Sheets account`.
    - Inputs/Outputs: Input `Route by trigger`; Output connects to `Build the morning summary`.
  - **Build the morning summary (`n8n-nodes-base.code`):**
    - Type/Role: JavaScript execution block.
    - Config: Aggregates candidate counts by status, identifies interviews scheduled for today/tomorrow, compiles silent candidates, and formats email body text.
    - Inputs/Outputs: Input `Read applicants for the summary`; Output connects to `Email the morning summary`.
  - **Email the morning summary (`n8n-nodes-base.emailSend`):**
    - Type/Role: SMTP Email sender.
    - Config: Sends formatted morning summary to recruiter email address.
    - Credentials: `SMTP account`.
    - Inputs/Outputs: Input `Build the morning summary`; Output none.

---

#### 2.8 Calendar Management Tools
- **Overview:** Sub-workflow block executed by the AI agent to list available interview slots using Google Calendar free/busy data, validate business hours/buffers, book confirmed times, and remove conflicting events.
- **Nodes Involved:**
  - `Work out the time window`
  - `Get busy times`
  - `Pick slots or confirm the time`
  - `Can the interview be booked?`
  - `Read the applicant row`
  - `Create the interview event`
  - `Was there an earlier interview?`
  - `Remove the earlier interview event`
  - `Booking details for the sheet`
  - `Save the booking`
  - `Return the booking to the agent`
  - `Return the answer to the agent`

- **Node Details:**
  - **Work out the time window (`n8n-nodes-base.code`):**
    - Type/Role: JavaScript execution block.
    - Config: Calculates search time range (`timeMin` / `timeMax`) or parses specific booking timestamps based on action type (`find` vs `book`).
    - Inputs/Outputs: Input `Route by trigger`; Output connects to `Get busy times`.
  - **Get busy times (`n8n-nodes-base.googleCalendar`):**
    - Type/Role: Google Calendar availability checker.
    - Config: Queries calendar availability (`resource: calendar`, `operation: availability`) returning booked slots.
    - Credentials: `Google Calendar account`.
    - Inputs/Outputs: Input `Work out the time window`; Output connects to `Pick slots or confirm the time`.
  - **Pick slots or confirm the time (`n8n-nodes-base.code`):**
    - Type/Role: JavaScript execution block.
    - Config: Filters available time slots against interview days, working hours, minimum notice periods, and buffer constraints.
    - Inputs/Outputs: Input `Get busy times`; Output connects to `Can the interview be booked?`.
  - **Can the interview be booked? (`n8n-nodes-base.if`):**
    - Type/Role: Conditional router.
    - Config: Checks whether `can_book === true`.
    - Inputs/Outputs: Input `Pick slots or confirm the time`; Outputs connect to `Read the applicant row` (true) or `Return the answer to the agent` (false).
  - **Read the applicant row (`n8n-nodes-base.googleSheets`):**
    - Type/Role: Google Sheets reader.
    - Config: Looks up applicant record by phone number.
    - Credentials: `Google Sheets account`.
    - Inputs/Outputs: Input `Can the interview be booked?`; Output connects to `Create the interview event`.
  - **Create the interview event (`n8n-nodes-base.googleCalendar`):**
    - Type/Role: Google Calendar event creation.
    - Config: Creates calendar event with applicant summary, location, and screening notes.
    - Credentials: `Google Calendar account`.
    - Inputs/Outputs: Input `Read the applicant row`; Output connects to `Was there an earlier interview?`.
  - **Was there an earlier interview? (`n8n-nodes-base.if`):**
    - Type/Role: Conditional router.
    - Config: Checks if an existing `interview_event_id` is present on the applicant record.
    - Inputs/Outputs: Input `Create the interview event`; Outputs connect to `Remove the earlier interview event` (true) or `Booking details for the sheet` (false).
  - **Remove the earlier interview event (`n8n-nodes-base.googleCalendar`):**
    - Type/Role: Google Calendar event deletion.
    - Config: Deletes the outdated calendar event ID.
    - Credentials: `Google Calendar account`.
    - Inputs/Outputs: Input `Was there an earlier interview?`; Output connects to `Booking details for the sheet`.
  - **Booking details for the sheet & Save the booking (`n8n-nodes-base.googleSheets`):**
    - Type/Role: Data preparation and upsert nodes.
    - Config: Updates applicant record with new booking start time, event ID, and status (`booked`).
    - Credentials: `Google Sheets account`.
  - **Return the booking to the agent (`n8n-nodes-base.set`):**
    - Type/Role: Output formatting node returning success text to the AI agent.

---

### 3. Summary Table

| Node Name | Node Type | Functional Role | Input Node(s) | Output Node(s) | Sticky Note |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Receive applicant SMS | `n8n-nodes-base.webhook` | Ingests inbound Twilio SMS webhooks | None | Answer Twilio right away | Triggers |
| Answer Twilio right away | `n8n-nodes-base.respondToWebhook` | Returns empty TwiML response to Twilio | Receive applicant SMS | Set recruiting settings | Triggers |
| Application form | `n8n-nodes-base.formTrigger` | Ingests job application web submissions | None | Set recruiting settings | Triggers |
| Every 5 minutes | `n8n-nodes-base.scheduleTrigger` | Triggers scheduled outbound text checks | None | Set recruiting settings | Triggers |
| Every morning at 8:00 | `n8n-nodes-base.scheduleTrigger` | Triggers daily morning recruiter summary | None | Set recruiting settings | Triggers |
| Calendar tool call | `n8n-nodes-base.executeWorkflowTrigger` | Triggers calendar tool operations from AI | None | Set recruiting settings | Triggers |
| Set recruiting settings | `n8n-nodes-base.set` | Assigns global recruiting configuration | Receive applicant SMS, Application form, Every 5 minutes, Every morning at 8:00, Calendar tool call, Answer Twilio right away | Route by trigger | Fill in first |
| Route by trigger | `n8n-nodes-base.switch` | Routes execution based on active trigger | Set recruiting settings | Prepare signature check, Read applicants for the form, Read applicants for scheduled texts, Read applicants for the summary, Work out the time window | Triggers |
| Prepare signature check | `n8n-nodes-base.code` | Prepares signed payload string for Twilio | Route by trigger | Compute Twilio signature | Check the text |
| Compute Twilio signature | `n8n-nodes-base.crypto` | Computes HMAC-SHA1 signature | Prepare signature check | Validate signature and message | Check the text |
| Validate signature and message | `n8n-nodes-base.code` | Validates Twilio signature and parses body | Compute Twilio signature | Is it a valid text? | Check the text |
| Is it a valid text? | `n8n-nodes-base.if` | Filters valid incoming texts | Validate signature and message | Skip messages already handled, Ignore this request | Check the text |
| Ignore this request | `n8n-nodes-base.noOp` | Terminates invalid message execution | Is it a valid text? | None | Check the text |
| Skip messages already handled | `n8n-nodes-base.removeDuplicates` | Drops duplicate MessageSids | Is it a valid text? | Find the applicant by phone | Check the text |
| Find the applicant by phone | `n8n-nodes-base.googleSheets` | Looks up applicant row by phone number | Skip messages already handled | Decide who answers | Who answers |
| Decide who answers | `n8n-nodes-base.code` | Determines if AI, recruiter, or opt-out handles text | Find the applicant by phone | Is it a new number? | Who answers |
| Is it a new number? | `n8n-nodes-base.if` | Checks if caller has existing sheet row | Decide who answers | Add a row for the new number, Should the AI answer? | Who answers |
| Add a row for the new number | `n8n-nodes-base.httpRequest` | Appends new phone row in Google Sheets | Is it a new number? | Should the AI answer? | Who answers |
| Should the AI answer? | `n8n-nodes-base.if` | Routes to AI agent or no-AI handling | Is it a new number?, Add a row for the new number | Recruiting agent, Keep only sheet columns | AI recruiting agent |
| Recruiting agent | `@n8n/n8n-nodes-langchain.agent` | AI recruiting assistant powered by Anthropic | Should the AI answer? | Read the applicant row again | AI recruiting agent |
| Anthropic chat model | `@n8n/n8n-nodes-langchain.lmChatAnthropic` | Claude LLM provider for the agent | None | Recruiting agent | AI recruiting agent |
| Find open interview slots | `@n8n/n8n-nodes-langchain.toolWorkflow` | AI tool to list open calendar slots | None | Recruiting agent | AI recruiting agent |
| Book the interview | `@n8n/n8n-nodes-langchain.toolWorkflow` | AI tool to book interview slots | None | Recruiting agent | AI recruiting agent |
| Read the applicant row again | `n8n-nodes-base.googleSheets` | Reads applicant row post-agent execution | Recruiting agent | Check the agent answer | Check, reply and save |
| Check the agent answer | `n8n-nodes-base.code` | Validates agent output and booking state | Read the applicant row again | Text the reply | Check, reply and save |
| Text the reply | `n8n-nodes-base.httpRequest` | Sends SMS reply via Twilio API | Check the agent answer | Record the reply result | Check, reply and save |
| Record the reply result | `n8n-nodes-base.code` | Records SMS delivery outcome or error | Text the reply | Save the conversation | Check, reply and save |
| Save the conversation | `n8n-nodes-base.googleSheets` | Saves updated conversation back to sheet | Record the reply result | Does the recruiter need to know? | Check, reply and save |
| Does the recruiter need to know? | `n8n-nodes-base.if` | Evaluates if recruiter notification is required | Save the conversation | Email the recruiter, None | Check, reply and save |
| Email the recruiter | `n8n-nodes-base.emailSend` | Emails recruiter about handoffs or booking updates | Does the recruiter need to know? | None | Check, reply and save |
| Keep only sheet columns | `n8n-nodes-base.set` | Formats row data for no-AI branch | Should the AI answer? | Save the text | No AI reply |
| Save the text | `n8n-nodes-base.googleSheets` | Saves inbound text for non-AI applicants | Keep only sheet columns | Does a recruiter own this chat? | No AI reply |
| Does a recruiter own this chat? | `n8n-nodes-base.if` | Checks if recruiter owns the conversation | Save the text | Forward the text to the recruiter, None | No AI reply |
| Forward the text to the recruiter | `n8n-nodes-base.emailSend` | Forwards inbound text to recruiter email | Does a recruiter own this chat? | None | No AI reply |
| Read applicants for the form | `n8n-nodes-base.googleSheets` | Reads sheet data for form submissions | Route by trigger | Prepare the new applicant | New applications |
| Prepare the new applicant | `n8n-nodes-base.code` | Normalizes form data and checks duplicates | Read the applicants for the form | Is it a new phone number? | New applications |
| Is it a new phone number? | `n8n-nodes-base.if` | Checks if form applicant is new | Prepare the new applicant | Add a row for the applicant, Save the new applicant | New applications |
| Add a row for the applicant | `n8n-nodes-base.httpRequest` | Appends new phone row for form applicant | Is it a new phone number? | Back to the applicant | New applications |
| Back to the applicant | `n8n-nodes-base.set` | Passes prepared applicant record | Add a row for the applicant | Save the new applicant | New applications |
| Save the new applicant | `n8n-nodes-base.googleSheets` | Upserts new applicant record into sheet | Is it a new phone number?, Back to the applicant | None | New applications |
| Read applicants for scheduled texts | `n8n-nodes-base.googleSheets` | Reads applicant rows for scheduled checks | Route by trigger | Plan outgoing texts | Texts the workflow starts |
| Plan outgoing texts | `n8n-nodes-base.code` | Plans reminders, first texts, and nudges | Read applicants for scheduled texts | Send the scheduled text | Texts the workflow starts |
| Send the scheduled text | `n8n-nodes-base.httpRequest` | Sends scheduled SMS via Twilio API | Plan outgoing texts | Record what was sent | Texts the workflow starts |
| Record what was sent | `n8n-nodes-base.code` | Records delivery status or Twilio errors | Send the scheduled text | Save the scheduled text | Texts the workflow starts |
| Save the scheduled text | `n8n-nodes-base.googleSheets` | Updates scheduled text results in sheet | Record what was sent | None | Texts the workflow starts |
| Read applicants for the summary | `n8n-nodes-base.googleSheets` | Reads all rows for morning summary | Route by trigger | Build the morning summary | Morning summary |
| Build the morning summary | `n8n-nodes-base.code` | Builds morning summary text and metrics | Read applicants for the summary | Email the morning summary | Morning summary |
| Email the morning summary | `n8n-nodes-base.emailSend` | Sends morning summary email to recruiter | Build the morning summary | None | Morning summary |
| Work out the time window | `n8n-nodes-base.code` | Determines calendar search or book window | Route by trigger | Get busy times | Calendar tools |
| Get busy times | `n8n-nodes-base.googleCalendar` | Queries Google Calendar availability | Work out the time window | Pick slots or confirm the time | Calendar tools |
| Pick slots or confirm the time | `n8n-nodes-base.code` | Filters open interview slots | Get busy times | Can the interview be booked? | Calendar tools |
| Can the interview be booked? | `n8n-nodes-base.if` | Validates whether slot can be booked | Pick slots or confirm the time | Read the applicant row, Return the answer to the agent | Calendar tools |
| Read the applicant row | `n8n-nodes-base.googleSheets` | Reads applicant row for calendar event | Can the interview be booked? | Create the interview event | Calendar tools |
| Create the interview event | `n8n-nodes-base.googleCalendar` | Creates calendar interview event | Read the applicant row | Was there an earlier interview? | Calendar tools |
| Was there an earlier interview? | `n8n-nodes-base.if` | Checks for existing calendar event ID | Create the interview event | Remove the earlier interview event, Booking details for the sheet | Calendar tools |
| Remove the earlier interview event | `n8n-nodes-base.googleCalendar` | Deletes previous calendar interview event | Was there an earlier interview? | Booking details for the sheet | Calendar tools |
| Booking details for the sheet | `n8n-nodes-base.set` | Formats booking record data | Was there an earlier interview?, Remove the earlier interview event | Save the booking | Calendar tools |
| Save the booking | `n8n-nodes-base.googleSheets` | Saves booking details to sheet | Booking details for the sheet | Return the booking to the agent | Calendar tools |
| Return the booking to the agent | `n8n-nodes-base.set` | Returns booking confirmation to agent | Save the booking | None | Calendar tools |
| Return the answer to the agent | `n8n-nodes-base.set` | Returns failure/slot message to agent | Can the interview be booked? | None | Calendar tools |

---

### 4. Reproducing the Workflow from Scratch

To manually rebuild this workflow in n8n without importing the JSON, follow these exact steps:

1. **Create the Google Sheet:**
   - Create a Google Sheet containing a tab named `Applicants`.
   - Add the exact header row: `phone`, `name`, `email`, `status`, `source`, `sms_consent`, `screening_notes`, `needs_attention`, `unclear_count`, `nudges_sent`, `interview_start`, `interview_event_id`, `booked_at`, `reminder_sent_at`, `last_inbound_at`, `last_outbound_at`, `created_at`, `updated_at`, `conversation`.

2. **Configure Credentials:**
   - Set up credentials for **Twilio API**, **Google Sheets OAuth2**, **Google Calendar OAuth2**, **Anthropic API**, **SMTP**, and a **Crypto** credential (HMAC SHA1 using your Twilio Auth Token).

3. **Place Triggers & Settings:**
   - Create a **Webhook** node (`Receive applicant SMS`, path `recruiting-sms`, POST). Connect it to a **Respond to Webhook** node responding with text/xml `<Response></Response>`.
   - Create a **Form Trigger** node (`Application form`, path `job-application`) with fields for Full name, Mobile phone, Email, and Text message consent.
   - Create two **Schedule Trigger** nodes (`Every 5 minutes` interval, `Every morning at 8:00` daily).
   - Create an **Execute Workflow Trigger** (`Calendar tool call`) with schema inputs: `action`, `phone`, `applicant_name`, `slot_start`, `preference`, `notes`.
   - Create a **Set** node (`Set recruiting settings`) containing all global configuration variables (`companyName`, `jobTitle`, `jobDetails`, `screeningQuestions`, `timezone`, `twilioAccountSid`, `smsFrom`, `spreadsheetUrl`, `sheetName`, `calendarId`, `recruiterEmail`, `emailFrom`, etc.). Connect all triggers into this Set node.

4. **Build Inbound SMS & Security Branch:**
   - Add a **Switch** node (`Route by trigger`) to route execution based on which trigger fired.
   - For SMS: Add a **Code** node (`Prepare signature check`), a **Crypto** node (`Compute Twilio signature`, using the Crypto credential), a **Code** node (`Validate signature and message`), an **If** node (`Is it a valid text?`), a **NoOp** node (`Ignore this request`), a **Remove Duplicates** node (`Skip messages already handled` on `message_sid`), a **Google Sheets** reader (`Find the applicant by phone`), and a **Code** node (`Decide who answers`).

5. **Build New Application Branch:**
   - Connect the switch form output to a **Google Sheets** reader (`Read applicants for the form`), a **Code** node (`Prepare the new applicant`), an **If** node (`Is it a new phone number?`), an **HTTP Request** (`Add a row for the applicant`), a **Set** node (`Back to the applicant`), and a **Google Sheets** upsert (`Save the new applicant`).

6. **Build AI Agent & Conversation Pipeline:**
   - From `Decide who answers`, add an **If** node (`Is it a new number?`), an **HTTP Request** (`Add a row for the new number`), and an **If** node (`Should the AI answer?`).
   - For the AI branch, add an **AI Agent** (`Recruiting agent`), connected to an **Anthropic Chat Model** (`Claude Haiku 4.5`) and two **Tool Workflow** nodes (`Find open interview slots` and `Book the interview`, pointing back to this workflow ID).
   - Following the agent, add a **Google Sheets** reader (`Read the applicant row again`), a **Code** node (`Check the agent answer`), an **HTTP Request** (`Text the reply` to Twilio API), a **Code** node (`Record the reply result`), a **Google Sheets** upsert (`Save the conversation`), an **If** node (`Does the recruiter need to know?`), and an **Email Send** node (`Email the recruiter`).
   - For non-AI replies (STOP/START/HELP/handoffs), add a **Set** node (`Keep only sheet columns`), a **Google Sheets** upsert (`Save the text`), an **If** node (`Does a recruiter own this chat?`), and an **Email Send** node (`Forward the text to the recruiter`).

7. **Build Scheduled Outbound Messaging Pipeline:**
   - From the 5-minute schedule route, add a **Google Sheets** reader (`Read applicants for scheduled texts`), a **Code** node (`Plan outgoing texts`), an **HTTP Request** (`Send the scheduled text` to Twilio), a **Code** node (`Record what was sent`), and a **Google Sheets** update node (`Save the scheduled text`).

8. **Build Morning Summary Pipeline:**
   - From the morning schedule route, add a **Google Sheets** reader (`Read applicants for the summary`), a **Code** node (`Build the morning summary`), and an **Email Send** node (`Email the morning summary`).

9. **Build Calendar Tools Sub-Workflow Pipeline:**
   - From the calendar tool trigger route, add a **Code** node (`Work out the time window`), a **Google Calendar** availability node (`Get busy times`), a **Code** node (`Pick slots or confirm the time`), an **If** node (`Can the interview be booked?`), a **Google Sheets** reader (`Read the applicant row`), a **Google Calendar** create event node (`Create the interview event`), an **If** node (`Was there an earlier interview?`), a **Google Calendar** delete event node (`Remove the earlier interview event`), a **Set** node (`Booking details for the sheet`), a **Google Sheets** upsert (`Save the booking`), and **Set** nodes returning confirmation answers to the agent.

---

### 5. General Notes & Resources

| Note Content | Context or Link |
| :--- | :--- |
| Create Google Sheet with Applicants tab and specific headers | Setup requirement for database storage |
| Configure Twilio webhook URL to point to production webhook endpoint | Setup requirement for inbound SMS delivery |
| Create Crypto credential using Twilio Auth Token for HMAC signature verification | Setup requirement for secure request validation |