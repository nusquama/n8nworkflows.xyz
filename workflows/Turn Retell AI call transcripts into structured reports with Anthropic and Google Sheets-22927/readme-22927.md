Turn Retell AI call transcripts into structured reports with Anthropic and Google Sheets

https://n8nworkflows.xyz/workflows/turn-retell-ai-call-transcripts-into-structured-reports-with-anthropic-and-google-sheets-22927


# Turn Retell AI call transcripts into structured reports with Anthropic and Google Sheets

### 1. Workflow Overview

This workflow processes post-call webhook events from Retell AI voice agents, extracts structured intelligence via Anthropic, logs call metrics in Google Sheets, sends email notifications, and manages emergency escalations via Twilio SMS with a timeout/backup mechanism. It also includes a scheduled morning digest to report on the previous 24 hours of activity.

The logic is divided into the following functional blocks:
- **1.1 Input Reception & Configuration:** Receives webhooks, immediately responds to Retell to prevent timeouts, and establishes runtime configuration parameters or triggers daily via schedule.
- **1.2 Request Verification:** Validates webhook authenticity using HMAC signatures, validates event type, checks timestamps against replay attacks, and filters out voicemails or short transcripts.
- **1.3 Caller Context Lookup:** Eliminates duplicate execution based on call IDs and queries Google Sheets historical records for prior calls from the same phone number.
- **1.4 AI Report Generation:** Uses Anthropic Claude to analyze transcripts against a strict schema, incorporating caller history and fallback logic for missing attributes.
- **1.5 Persistence & Notifications:** Appends the structured report row to Google Sheets and sends an email summary to the team.
- **1.6 Emergency Escalation:** Evaluates urgency criteria, sends an SMS to the on-call staff via Twilio containing an interactive confirmation link, waits for confirmation, and escalates to backup staff if a timeout occurs.
- **1.7 Morning Digest:** Aggregates call statistics, unconfirmed escalations, and open follow-ups from the previous 24 hours every morning at 8:00 AM.

---

### 2. Block-by-Block Analysis

#### 1.1 Input Reception & Configuration
- **Overview:** Handles incoming webhook triggers from Retell AI, instantly responds with HTTP 204 to prevent caller/agent timeout, and provides a centralized configuration data store alongside a daily morning trigger.
- **Nodes Involved:** `Receive Retell call event`, `Answer Retell right away`, `Every morning at 8:00`, `Set report settings`, `Is it a Retell call?`

##### Node Details:
- **Receive Retell call event**
  - Type: `n8n-nodes-base.webhook`
  - Technical Role: Webhook trigger listening for incoming POST requests.
  - Configuration Choices: Path set to `retell-call-events`, raw body preservation enabled (`rawBody: true`), response mode set to external response node.
  - Key Expressions: None.
  - Input/Output: Input: External HTTP POST. Output: JSON payload with binary raw body to `Answer Retell right away`.
  - Failure Types: Connection timeouts, unreachable endpoint URLs.
- **Answer Retell right away**
  - Type: `n8n-nodes-base.respondToWebhook`
  - Technical Role: Instantly acknowledges the webhook.
  - Configuration Choices: Responds with no data and HTTP status code `204`.
  - Key Expressions: None.
  - Input/Output: Input: `Receive Retell call event`. Output: Triggers `Set report settings`.
  - Failure Types: Misconfigured response headers or status codes.
- **Every morning at 8:00**
  - Type: `n8n-nodes-base.scheduleTrigger`
  - Technical Role: Time-based trigger executing daily at 8:00 AM.
  - Configuration Choices: Interval set to days at hour 8.
  - Key Expressions: None.
  - Input/Output: Input: None (Cron start). Output: Triggers `Set report settings`.
  - Failure Types: Server time zone discrepancies.
- **Set report settings**
  - Type: `n8n-nodes-base.set`
  - Technical Role: Centralizes workflow configuration parameters.
  - Configuration Choices: Defines constants including `acceptedEvent` (`call_analyzed`), `minTranscriptChars` (`20`), `verifySignature` (`true`), spreadsheet URL, sheet name, email addresses, escalation rules, phone numbers, and timeout windows.
  - Key Expressions: Static property assignments for settings.
  - Input/Output: Input: `Answer Retell right away` or `Every morning at 8:00`. Output: Branching path to `Is it a Retell call?`.
  - Failure Types: Invalid data types in configuration fields.
- **Is it a Retell call?**
  - Type: `n8n-nodes-base.if`
  - Technical Role: Routes execution depending on whether the trigger originated from the webhook or the morning schedule.
  - Configuration Choices: Evaluates execution status of `Receive Retell call event`.
  - Key Expressions: `={{ $('Receive Retell call event').isExecuted }}`
  - Input/Output: Input: `Set report settings`. Output: True branch proceeds to signature verification; False branch proceeds to morning digest data reading.
  - Failure Types: Expression evaluation errors.

---

#### 1.2 Request Verification
- **Overview:** Extracts HMAC signature headers and raw payloads, computes the expected cryptographic signature, and validates event types, timestamps, and minimum transcript criteria.
- **Nodes Involved:** `Prepare signature check`, `Compute expected signature`, `Validate signature and payload`, `Is it a valid finished call?`, `Ignore this event`

##### Node Details:
- **Prepare signature check**
  - Type: `n8n-nodes-base.code`
  - Technical Role: JavaScript code node extracting raw bytes and HTTP headers.
  - Configuration Choices: Parses `x-retell-signature` for timestamp (`v`) and hex digest (`d`), extracting the exact raw body string.
  - Key Expressions: JavaScript regex matching on headers.
  - Input/Output: Input: `Is it a Retell call?`. Output: Payload containing `signed_payload`, `signature_timestamp`, and `signature_digest`.
  - Failure Types: Missing headers causing regex matching to fail gracefully.
- **Compute expected signature**
  - Type: `n8n-nodes-base.crypto`
  - Technical Role: Computes HMAC-SHA256 signature.
  - Configuration Choices: Action set to `hmac`, algorithm `SHA256`, encoding `hex`, property name `expected_signature`.
  - Credentials: `Retell API key (HMAC)`
  - Key Expressions: `={{ $json.signed_payload }}`
  - Input/Output: Input: `Prepare signature check`. Output: Appends `expected_signature` to item data. Error handling set to continue regular output.
  - Failure Types: Invalid or missing API key credentials.
- **Validate signature and payload**
  - Type: `n8n-nodes-base.code`
  - Technical Role: Validates signature cryptographic matching, age (< 5 minutes), event type (`call_analyzed`), voicemail presence, and transcript length.
  - Configuration Choices: Implements constant-time digest comparison and extracts flattened call properties.
  - Key Expressions: Reads configurations from `Set report settings`.
  - Input/Output: Input: `Compute expected signature`. Output: Item containing `is_valid` boolean and extracted call metadata.
  - Failure Types: Payload parsing errors if Retell schema alters.
- **Is it a valid finished call?**
  - Type: `n8n-nodes-base.if`
  - Technical Role: Filters valid calls from ignored payloads.
  - Configuration Choices: Evaluates `is_valid === true`.
  - Key Expressions: `={{ $json.is_valid }}`
  - Input/Output: Input: `Validate signature and payload`. Output: True branch proceeds to duplication checks; False branch proceeds to `Ignore this event`.
  - Failure Types: Expression evaluation failures.
- **Ignore this event**
  - Type: `n8n-nodes-base.noOp`
  - Technical Role: Terminal point for filtered-out webhook events.
  - Configuration Choices: None.
  - Input/Output: Input: `Is it a valid finished call?`. Output: None.
  - Failure Types: None.

---

#### 1.3 Caller Context Lookup
- **Overview:** Filters out duplicate webhook retries for the same call ID and queries Google Sheets for historical interactions associated with the caller's phone number.
- **Nodes Involved:** `Skip calls already processed`, `Look up earlier calls from this number`, `Summarize caller history`

##### Node Details:
- **Skip calls already processed**
  - Type: `n8n-nodes-base.removeDuplicates`
  - Technical Role: Prevents duplicate execution for identical call IDs.
  - Configuration Choices: Deduplication value based on `call_id`, scoped to previous executions.
  - Key Expressions: `={{ $json.call_id }}`
  - Input/Output: Input: `Is it a valid finished call?`. Output: Unique call items.
  - Failure Types: Missing `call_id` property.
- **Look up earlier calls from this number**
  - Type: `n8n-nodes-base.googleSheets`
  - Technical Role: Retrieves rows matching the caller's phone number from Google Sheets.
  - Configuration Choices: Operation set to `lookup`, matching on column `from_number`, configured to always output data.
  - Credentials: `Google Sheets account`
  - Key Expressions: `={{ $json.from_number || 'no-number' }}` (lookup value), spreadsheet URL and sheet name from settings.
  - Input/Output: Input: `Skip calls already processed`. Output: Historical row matching data. Error handling set to continue regular output.
  - Failure Types: API rate limits, invalid spreadsheet IDs, or unauthorized Google Sheets access.
- **Summarize caller history**
  - Type: `n8n-nodes-base.code`
  - Technical Role: Processes historical sheet rows to format a concise summary of recent calls from the same phone number.
  - Configuration Choices: Filters calls within the configured `historyDays` window, sorts chronologically, and limits output to the top 5 prior interactions.
  - Key Expressions: Reads global settings.
  - Input/Output: Input: `Look up earlier calls from this number`. Output: Enriched payload containing `previous_calls` count and `caller_history` text block.
  - Failure Types: Schema mismatches if sheet columns are renamed.

---

#### 1.4 AI Report Generation
- **Overview:** Sends the call transcript and historical context to Anthropic Claude to generate a structured JSON report mapping call details, urgency, and repeat issues.
- **Nodes Involved:** `Extract call report fields`, `Anthropic chat model`, `Apply fallbacks and build report row`

##### Node Details:
- **Extract call report fields**
  - Type: `@n8n/n8n-nodes-langchain.informationExtractor`
  - Technical Role: LangChain information extraction node enforcing a structured schema.
  - Configuration Choices: Schema type manual, input schema defining properties: `caller_name`, `location`, `what_happened`, `urgency` (enum: emergency, high, normal, low), `follow_up_needed` (boolean), `follow_up_reason`, `repeat_issue` (boolean). System prompt enforces factual constraints and mapping rules.
  - Key Expressions: `={{ $json.caller_history }}` and `={{ $json.transcript }}`
  - Input/Output: Input: `Summarize caller history` and model link from `Anthropic chat model`. Output: JSON object containing extracted attributes in `.output`. Error handling set to continue regular output.
  - Failure Types: AI model hallucinations, rate limits, token limit truncations.
- **Anthropic chat model**
  - Type: `@n8n/n8n-nodes-langchain.lmChatAnthropic`
  - Technical Role: Language model provider integration for the information extractor.
  - Configuration Choices: Model set to `claude-haiku-4-5-20251001`, temperature `0`, max tokens `1024`.
  - Credentials: `Anthropic account`
  - Key Expressions: None.
  - Input/Output: Input: None. Output: AI model binding to `Extract call report fields`.
  - Failure Types: Invalid Anthropic API credentials, API service outages.
- **Apply fallbacks and build report row**
  - Type: `n8n-nodes-base.code`
  - Technical Role: Merges AI output with call metadata, applies default values for missing fields, flags anomalies for review, and determines escalation requirements.
  - Configuration Choices: Validates urgency enums, injects fallback summaries if AI fails, calculates `repeat_issue`, and evaluates escalation criteria.
  - Key Expressions: Reads parameters from `Set report settings`.
  - Input/Output: Input: `Extract call report fields`. Output: Standardized row object for persistence and notification.
  - Failure Types: Malformed JSON output structures from LLM.

---

#### 1.5 Persistence & Notifications
- **Overview:** Appends the structured report row to Google Sheets and dispatches an email summary of the call to the team.
- **Nodes Involved:** `Append call report to Google Sheets`, `Email call summary`

##### Node Details:
- **Append call report to Google Sheets**
  - Type: `n8n-nodes-base.googleSheets`
  - Technical Role: Appends a new row to the tracking worksheet.
  - Configuration Choices: Operation set to `append`, mapping mode auto-map input data, extra data handling set to insert in new column, cell format RAW.
  - Credentials: `Google Sheets account`
  - Key Expressions: Spreadsheet URL and sheet name from settings.
  - Input/Output: Input: `Apply fallbacks and build report row`. Output: Confirmation of appended row.
  - Failure Types: Locked spreadsheet rows, schema mismatches, quota exceedance.
- **Email call summary**
  - Type: `n8n-nodes-base.emailSend`
  - Technical Role: Sends an email notification to the team with call details.
  - Configuration Choices: Format set to text, attribution disabled, dynamic subject prefix based on escalation status.
  - Credentials: `SMTP account`
  - Key Expressions: Sender/recipient email fields mapped from configuration; subject and text body expressions referencing item properties.
  - Input/Output: Input: `Append call report to Google Sheets`. Output: Email dispatch confirmation.
  - Failure Types: SMTP authentication failure, invalid recipient addresses, connection timeouts.

---

#### 1.6 Emergency Escalation
- **Overview:** Determines if an emergency or high-urgency repeat call requires immediate staff intervention, sends a Twilio SMS with an interactive confirmation link, and waits for staff response before defaulting to backup notifications.
- **Nodes Involved:** `Does it need the on-call person?`, `Text the on-call person`, `Wait for confirmation`, `Did the on-call person confirm?`, `Show confirmation page`, `Mark as confirmed`, `Text the backup person`, `Mark as sent to backup`, `Update escalation status`

##### Node Details:
- **Does it need the on-call person?**
  - Type: `n8n-nodes-base.if`
  - Technical Role: Evaluates whether call escalation is required.
  - Configuration Choices: Checks if escalation property is not equal to `not needed`.
  - Key Expressions: `={{ $json.escalation }}`
  - Input/Output: Input: `Append call report to Google Sheets`. Output: True branch proceeds to SMS text notification; False branch terminates.
  - Failure Types: Expression evaluation errors.
- **Text the on-call person**
  - Type: `n8n-nodes-base.twilio`
  - Technical Role: Sends an emergency SMS via Twilio to the primary on-call contact.
  - Configuration Choices: SMS message includes snippet, caller phone, and execution resume URL.
  - Credentials: `Twilio account`
  - Key Expressions: `={{ $('Set report settings').first().json.onCallPhone }}`, `={{ $('Set report settings').first().json.smsFrom }}`, and `$execution.resumeUrl`.
  - Input/Output: Input: `Does it need the on-call person?`. Output: Twilio message SID and status.
  - Failure Types: Invalid phone numbers, insufficient Twilio funds, carrier delivery failures.
- **Wait for confirmation**
  - Type: `n8n-nodes-base.wait`
  - Technical Role: Pauses execution waiting for an external HTTP callback or time-interval expiration.
  - Configuration Choices: Limit type after time interval, resume via webhook GET request, timeout value bound to `confirmMinutes`.
  - Key Expressions: `={{ $('Set report settings').first().json.confirmMinutes }}`
  - Input/Output: Input: `Text the on-call person`. Output: Resumes either via webhook confirmation or timeout.
  - Failure Types: Webhook route expiration if execution takes too long.
- **Did the on-call person confirm?**
  - Type: `n8n-nodes-base.if`
  - Technical Role: Checks whether the workflow resumed due to an incoming HTTP confirmation click or a timeout expiration.
  - Configuration Choices: Evaluates the existence of HTTP headers in the incoming resume payload.
  - Key Expressions: `={{ $json.headers !== undefined }}`
  - Input/Output: Input: `Wait for confirmation`. Output: True branch proceeds to confirmation page; False branch proceeds to backup notification.
  - Failure Types: Payload schema variations.
- **Show confirmation page**
  - Type: `n8n-nodes-base.respondToWebhook`
  - Technical Role: Renders an HTTP text response to the user who clicked the confirmation link.
  - Configuration Choices: Response content type `text/plain; charset=utf-8`, response body confirms successful status logging.
  - Key Expressions: None.
  - Input/Output: Input: `Did the on-call person confirm?` (True). Output: HTTP response sent to browser, triggers `Mark as confirmed`.
  - Failure Types: Browser connection loss.
- **Mark as confirmed**
  - Type: `n8n-nodes-base.set`
  - Technical Role: Updates call status payload to indicate on-call confirmation.
  - Configuration Choices: Sets `call_id` and timestamped escalation status.
  - Key Expressions: `={{ $('Apply fallbacks and build report row').first().json.call_id }}` and `$now.toISO()`.
  - Input/Output: Input: `Show confirmation page`. Output: Updated JSON payload to `Update escalation status`.
  - Failure Types: None.
- **Text the backup person**
  - Type: `n8n-nodes-base.twilio`
  - Technical Role: Sends an escalation SMS to the backup contact when the primary on-call staff fails to respond within the timeout window.
  - Configuration Choices: Twilio SMS configuration targeting `backupPhone`.
  - Credentials: `Twilio account`
  - Key Expressions: Maps phone numbers and message content from settings and prior nodes.
  - Input/Output: Input: `Did the on-call person confirm?` (False). Output: Twilio message dispatch status.
  - Failure Types: Twilio API errors, incorrect phone configurations.
- **Mark as sent to backup**
  - Type: `n8n-nodes-base.set`
  - Technical Role: Updates call status payload indicating backup escalation.
  - Configuration Choices: Sets `call_id` and backup escalation status.
  - Key Expressions: `={{ $('Apply fallbacks and build report row').first().json.call_id }}` and `$now.toISO()`.
  - Input/Output: Input: `Text the backup person`. Output: Updated JSON payload to `Update escalation status`.
  - Failure Types: None.
- **Update escalation status**
  - Type: `n8n-nodes-base.googleSheets`
  - Technical Role: Updates the existing row in Google Sheets with the final escalation resolution (confirmed or backup texted).
  - Configuration Choices: Operation set to `update`, matching column set to `call_id`.
  - Credentials: `Google Sheets account`
  - Key Expressions: Spreadsheet URL and sheet name from settings.
  - Input/Output: Input: `Mark as confirmed` or `Mark as sent to backup`. Output: Sheet update confirmation.
  - Failure Types: Row matching failures if `call_id` is missing in the sheet index.

---

#### 1.7 Morning Digest
- **Overview:** Reads all call reports from Google Sheets daily, filters entries from the past 24 hours, aggregates statistics, and emails a plain-text digest summary.
- **Nodes Involved:** `Read all call reports`, `Build morning digest`, `Email morning digest`

##### Node Details:
- **Read all call reports**
  - Type: `n8n-nodes-base.googleSheets`
  - Technical Role: Reads all rows from the report worksheet.
  - Configuration Choices: Operation set to `get` (default read sheet).
  - Credentials: `Google Sheets account`
  - Key Expressions: Spreadsheet URL and sheet name from settings.
  - Input/Output: Input: `Is it a Retell call?` (False branch). Output: Array of all call report rows.
  - Failure Types: Large sheet performance degradation or API connectivity issues.
- **Build morning digest**
  - Type: `n8n-nodes-base.code`
  - Technical Role: Aggregates recent call metrics, unconfirmed escalations, urgent calls, and open follow-ups.
  - Configuration Choices: Filters rows based on `digestHours` window. Returns empty array if zero calls match, suppressing email dispatch.
  - Key Expressions: Reads global settings.
  - Input/Output: Input: `Read all call reports`. Output: Digest payload with `subject` and `text` properties.
  - Failure Types: Date parsing errors on malformed timestamp values.
- **Email morning digest**
  - Type: `n8n-nodes-base.emailSend`
  - Technical Role: Emails the morning summary to the team.
  - Configuration Choices: Plain text format, attribution disabled.
  - Credentials: `SMTP account`
  - Key Expressions: Subject and text mapped from `Build morning digest` output; recipient and sender emails from settings.
  - Input/Output: Input: `Build morning digest`. Output: Email delivery confirmation.
  - Failure Types: SMTP credential errors.

---

### 3. Summary Table

| Node Name | Node Type | Functional Role | Input Node(s) | Output Node(s) | Sticky Note |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Sticky Note | n8n-nodes-base.stickyNote | Documentation block for overall workflow architecture, setup guide, and customisation. | None | None | ## Triage Retell AI calls and escalate emergencies... |
| Sticky Note1 | n8n-nodes-base.stickyNote | Documentation block for workflow triggers. | None | None | ## Triggers<br>Retell webhook for every call. The schedule sends the morning digest... |
| Sticky Note2 | n8n-nodes-base.stickyNote | Documentation block for webhook validation. | None | None | ## 1. Verify the request<br>Only signed, fresh call_analyzed events with a call ID and a real transcript go on. |
| Sticky Note3 | n8n-nodes-base.stickyNote | Documentation block for deduplication and sheet lookups. | None | None | ## 2. Know the caller<br>Skips Retell retries, then finds earlier calls from the same number in the sheet. |
| Sticky Note4 | n8n-nodes-base.stickyNote | Documentation block for AI report extraction. | None | None | ## 3. AI report<br>Strict schema, safe defaults on a bad answer, escalation decided in code. |
| Sticky Note5 | n8n-nodes-base.stickyNote | Documentation block for sheet persistence and email notification. | None | None | ## 4. Save and notify<br>One row per call, one short email. |
| Sticky Note6 | n8n-nodes-base.stickyNote | Documentation block for Twilio SMS escalation and timeout/backup handling. | None | None | ## 5. Escalate<br>Text the on-call person with a confirm link. No confirmation in time: text the backup person... |
| Sticky Note7 | n8n-nodes-base.stickyNote | Documentation block for morning digest processing. | None | None | ## Morning digest<br>Counts, urgent calls, open follow-ups and unconfirmed escalations... |
| Receive Retell call event | n8n-nodes-base.webhook | Webhook trigger listening for POST events. | None | Answer Retell right away | Triggers |
| Answer Retell right away | n8n-nodes-base.respondToWebhook | Immediately responds to webhook with HTTP 204. | Receive Retell call event | Set report settings | Triggers |
| Every morning at 8:00 | n8n-nodes-base.scheduleTrigger | Daily schedule trigger for morning digest. | None | Set report settings | Triggers |
| Set report settings | n8n-nodes-base.set | Defines global configuration constants and parameters. | Answer Retell right away, Every morning at 8:00 | Is it a Retell call? | Triage Retell AI calls and escalate emergencies |
| Is it a Retell call? | n8n-nodes-base.if | Routes execution path based on trigger type. | Set report settings | Prepare signature check, Read all call reports | Triage Retell AI calls and escalate emergencies |
| Prepare signature check | n8n-nodes-base.code | Extracts raw body bytes and signature timestamp/digest. | Is it a Retell call? | Compute expected signature | 1. Verify the request |
| Compute expected signature | n8n-nodes-base.crypto | Computes HMAC-SHA256 expected signature hash. | Prepare signature check | Validate signature and payload | 1. Verify the request |
| Validate signature and payload | n8n-nodes-base.code | Validates HMAC signature, timestamp age, and payload integrity. | Compute expected signature | Is it a valid finished call? | 1. Verify the request |
| Is it a valid finished call? | n8n-nodes-base.if | Filters valid finished call payloads. | Validate signature and payload | Skip calls already processed, Ignore this event | 1. Verify the request |
| Ignore this event | n8n-nodes-base.noOp | Terminal node for unverified or ignored events. | Is it a valid finished call? | None | 1. Verify the request |
| Skip calls already processed | n8n-nodes-base.removeDuplicates | Deduplicates items based on call ID. | Is it a valid finished call? | Look up earlier calls from this number | 2. Know the caller |
| Look up earlier calls from this number | n8n-nodes-base.googleSheets | Queries Google Sheets for prior calls from the caller's phone number. | Skip calls already processed | Summarize caller history | 2. Know the caller |
| Summarize caller history | n8n-nodes-base.code | Formats historical interactions into a concise context block. | Look up earlier calls from this number | Extract call report fields | 2. Know the caller |
| Extract call report fields | @n8n/n8n-nodes-langchain.informationExtractor | Extracts structured call data using Anthropic Claude. | Summarize caller history, Anthropic chat model | Apply fallbacks and build report row | 3. AI report |
| Anthropic chat model | @n8n/n8n-nodes-langchain.lmChatAnthropic | LLM provider configuration for the extraction node. | None | Extract call report fields | 3. AI report |
| Apply fallbacks and build report row | n8n-nodes-base.code | Merges AI output, applies safe defaults, and checks escalation rules. | Extract call report fields | Append call report to Google Sheets | 3. AI report |
| Append call report to Google Sheets | n8n-nodes-base.googleSheets | Appends the final structured report row to Google Sheets. | Apply fallbacks and build report row | Email call summary, Does it need the on-call person? | 4. Save and notify |
| Email call summary | n8n-nodes-base.emailSend | Sends call summary email notification to the team. | Append call report to Google Sheets | None | 4. Save and notify |
| Does it need the on-call person? | n8n-nodes-base.if | Checks if call requires staff escalation. | Append call report to Google Sheets | Text the on-call person | 5. Escalate |
| Text the on-call person | n8n-nodes-base.twilio | Sends an emergency SMS to the on-call staff with a confirm link. | Does it need the on-call person? | Wait for confirmation | 5. Escalate |
| Wait for confirmation | n8n-nodes-base.wait | Pauses execution awaiting confirmation click or timeout. | Text the on-call person | Did the on-call person confirm? | 5. Escalate |
| Did the on-call person confirm? | n8n-nodes-base.if | Checks if confirmation webhook was received or timeout occurred. | Wait for confirmation | Show confirmation page, Text the backup person | 5. Escalate |
| Show confirmation page | n8n-nodes-base.respondToWebhook | Responds to browser confirmation click with success text. | Did the on-call person confirm? | Mark as confirmed | 5. Escalate |
| Mark as confirmed | n8n-nodes-base.set | Prepares data payload reflecting on-call confirmation. | Show confirmation page | Update escalation status | 5. Escalate |
| Text the backup person | n8n-nodes-base.twilio | Sends backup SMS notification upon confirmation timeout. | Did the on-call person confirm? | Mark as sent to backup | 5. Escalate |
| Mark as sent to backup | n8n-nodes-base.set | Prepares data payload reflecting backup escalation. | Text the backup person | Update escalation status | 5. Escalate |
| Update escalation status | n8n-nodes-base.googleSheets | Updates the tracking sheet row with the escalation resolution. | Mark as confirmed, Mark as sent to backup | None | 5. Escalate |
| Read all call reports | n8n-nodes-base.googleSheets | Reads all call records from Google Sheets for the digest. | Is it a Retell call? | Build morning digest | Morning digest |
| Build morning digest | n8n-nodes-base.code | Aggregates 24-hour call statistics and unconfirmed escalations. | Read all call reports | Email morning digest | Morning digest |
| Email morning digest | n8n-nodes-base.emailSend | Sends the daily morning digest email to the team. | Build morning digest | None | Morning digest |

---

### 4. Reproducing the Workflow from Scratch

Follow these step-by-step instructions to rebuild the workflow manually in n8n:

1. **Create the Webhook Trigger:**
   - Add a **Webhook** node named `Receive Retell call event`. Set HTTP Method to `POST`, path to `retell-call-events`, response mode to `Response Node`, and enable `Raw Body` in options.
2. **Add Immediate Webhook Response:**
   - Add a **Respond to Webhook** node named `Answer Retell right away`. Set response code to `204` and respond with `No Data`. Connect `Receive Retell call event` output here.
3. **Add Schedule Trigger:**
   - Add a **Schedule Trigger** node named `Every morning at 8:00`. Configure interval to days at hour `8`.
4. **Configure Global Settings:**
   - Add a **Set** node named `Set report settings`. Add string, number, and boolean assignments corresponding to your spreadsheet URL, sheet name, email addresses, phone numbers, Twilio sender number, and timeout thresholds. Connect both `Answer Retell right away` and `Every morning at 8:00` outputs to this node.
5. **Add Branching Routing:**
   - Add an **If** node named `Is it a Retell call?`. Condition checks `={{ $('Receive Retell call event').isExecuted }}` is true. Connect `Set report settings` to this node.
6. **Implement Webhook Verification Chain:**
   - Add a **Code** node named `Prepare signature check`. Paste JavaScript logic parsing the `x-retell-signature` header and raw body bytes. Connect the `True` output of `Is It a Retell Call?` here.
   - Add a **Crypto** node named `Compute expected signature`. Set action to `hmac`, algorithm to `SHA256`, encoding to `hex`, data property name to `expected_signature`, and configure with a **Crypto** credential containing your Retell API key secret. Set error handling to continue regular output. Connect `Prepare signature check` here.
   - Add a **Code** node named `Validate signature and payload`. Paste validation logic verifying signatures, timestamps, event types, and transcript lengths. Connect `Compute expected signature` here.
   - Add an **If** node named `Is it a valid finished call?` evaluating `={{ $json.is_valid }}`. Connect `Validate signature and payload` here.
   - Add a **NoOp** node named `Ignore this event` connected to the `False` output of `Is it a valid finished call?`.
7. **Implement Caller Lookup Chain:**
   - Add a **Remove Duplicates** node named `Skip calls already processed` operating on dedupe value `={{ $json.call_id }}`. Connect the `True` output of `Is it a valid finished call?` here.
   - Add a **Google Sheets** node named `Look up earlier calls from this number`. Operation set to `lookup`, matching column `from_number`, lookup value `={{ $json.from_number || 'no-number' }}`, referencing the spreadsheet URL and sheet name from settings, with error handling set to continue regular output. Connect `Skip calls already processed` here.
   - Add a **Code** node named `Summarize caller history` to calculate prior interactions. Connect `Look up earlier calls from this number` here.
8. **Implement AI Extraction Chain:**
   - Add an **Information Extractor** node named `Extract call report fields`. Configure manual input schema with properties (`caller_name`, `location`, `what_happened`, `urgency`, `follow_up_needed`, `follow_up_reason`, `repeat_issue`) and appropriate system prompt rules. Connect `Summarize caller history` here.
   - Add an **Anthropic Chat Model** node named `Anthropic chat model`. Set model to `claude-haiku-4-5-20251001`, temperature to `0`, and configure with an **Anthropic account** credential. Bind to `Extract call report fields`.
   - Add a **Code** node named `Apply fallbacks and build report row` to merge AI output and determine escalation requirements. Connect `Extract call report fields` here.
9. **Implement Persistence & Email Notification:**
   - Add a **Google Sheets** node named `Append call report to Google Sheets`. Operation set to `append`, mapping mode auto-map input data. Configure with a **Google Sheets account** credential. Connect `Apply fallbacks and build report row` here.
   - Add an **Email Send** node named `Email call summary`. Configure with an **SMTP account** credential, plain text format, recipient/sender parameters from settings, and dynamic expressions for subject and body text. Connect to `Append call report to Google Sheets`.
10. **Implement Emergency Escalation Flow:**
    - Add an **If** node named `Does it need the on-call person?` checking if `={{ $json.escalation }}` does not equal `not needed`. Connect `Append call report to Google Sheets` here.
    - Add a **Twilio** node named `Text the on-call person`. Configure with a **Twilio account** credential, target `={{ $('Set report settings').first().json.onCallPhone }}`, sender `={{ $('Set report settings').first().json.smsFrom }}`, and message body including `$execution.resumeUrl`. Connect the `True` output of `Does it need the on-call person?` here.
    - Add a **Wait** node named `Wait for confirmation`. Set limit type to after time interval, resume via webhook GET request, and limit wait time bound to `confirmMinutes`. Connect `Text the on-call person` here.
    - Add an **If** node named `Did the on-call person confirm?` checking `={{ $json.headers !== undefined }}`. Connect `Wait for confirmation` here.
    - For the `True` branch (confirmation received):
      - Add a **Respond to Webhook** node named `Show confirmation page` responding with text confirming success.
      - Add a **Set** node named `Mark as confirmed` updating `escalation` status. Connect `Show confirmation page` here.
    - For the `False` branch (timeout reached):
      - Add a **Twilio** node named `Text the backup person` targeting `backupPhone` with a Twilio account credential. Connect `Did the on-call person confirm?` (`False`) here.
      - Add a **Set** node named `Mark as sent to backup` updating `escalation` status. Connect `Text the backup person` here.
    - Add a **Google Sheets** node named `Update escalation status`. Operation set to `update`, matching columns `call_id`. Connect both `Mark as confirmed` and `Mark as sent to backup` outputs here.
11. **Implement Morning Digest Flow:**
    - Add a **Google Sheets** node named `Read all call reports` configured to read the tracking worksheet. Connect the `False` output of `Is it a Retell call?` here.
    - Add a **Code** node named `Build morning digest` to aggregate statistics from the last 24 hours. Connect `Read all call reports` here.
    - Add an **Email Send** node named `Email morning digest` configured with an **SMTP account** credential to send the summary text. Connect `Build morning digest` here.

---

### 5. General Notes & Resources

| Note Content | Context or Link |
| :--- | :--- |
| Triage Retell AI calls and escalate emergencies workflow overview and deployment instructions. | Workflow Sticky Note Documentation |