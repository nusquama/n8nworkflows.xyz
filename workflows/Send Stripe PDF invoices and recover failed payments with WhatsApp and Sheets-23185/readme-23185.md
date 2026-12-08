Send Stripe PDF invoices and recover failed payments with WhatsApp and Sheets

https://n8nworkflows.xyz/workflows/send-stripe-pdf-invoices-and-recover-failed-payments-with-whatsapp-and-sheets-23185


# Send Stripe PDF invoices and recover failed payments with WhatsApp and Sheets

### 1. Workflow Overview

This workflow automates the post-payment and dunning lifecycle for subscription businesses using Stripe, Google Sheets, WhatsApp (via Supergreen), and Slack. Its primary purpose is to deliver instant, seamless PDF payment receipts for successful charges and to initiate interactive, self-service payment recovery (dunning) flows when invoices fail. 

The logic is structured into four distinct functional blocks:

- **1.1 Stripe Event Ingestion & Processing Router:** Listens for Stripe webhook events (`invoice.payment_succeeded` and `invoice.payment_failed`), deduplicates retries, fetches the complete customer profile, and routes the invoice based on its payment outcome.
- **1.2 Successful Payment & PDF Receipt Delivery:** Downloads the official Stripe PDF receipt, delivers it directly to the customer via WhatsApp, and updates the Google Sheets ledger to mark the invoice as "Paid".
- **1.3 Failed Payment Dunning & Interactive Poll Handling:** Generates a secure Stripe Billing Portal session for failed charges, sends a portal link and a 3-option interactive WhatsApp poll, and processes customer votes in real time to immediately retry charges, snooze reminders for 3 days, or escalate to human support in Slack.
- **1.4 Daily Scheduler & Error Alerting:** Runs a daily check at 09:00 to re-prompt customers with expired snoozes or past-due statuses (up to a 2-retry cap) and posts workflow execution errors to Slack.

---

### 2. Block-by-Block Analysis

---

#### 1.1 Stripe Event Ingestion & Processing Router

- **Overview:** Captures incoming webhook events from Stripe, eliminates duplicate event executions, injects global configuration variables, fetches the underlying customer profile, and normalizes all payload data for subsequent branching.
- **Nodes Involved:**
  - On Stripe Invoice Event
  - Deduplicate Stripe Events
  - Workflow Configuration
  - Fetch Stripe Customer Profile
  - Normalize Invoice and Phone
  - Did Payment Succeed?

- **Node Details:**
  - **On Stripe Invoice Event**
    - *Type and technical role:* `n8n-nodes-base.stripeTrigger` (Trigger node). Listens for real-time Stripe webhook events.
    - *Configuration choices:* Subscribed events set to `invoice.payment_succeeded` and `invoice.payment_failed`.
    - *Key expressions:* Uses webhook ID `b7070007-7777-4777-8777-100000000010`.
    - *Input/Output:* No inputs; outputs event payload to `Deduplicate Stripe Events`.
    - *Version requirements:* TypeVersion 1.
    - *Edge cases/Failures:* Webhook delivery failures from Stripe; network timeouts.
  - **Deduplicate Stripe Events**
    - *Type and technical role:* `n8n-nodes-base.removeDuplicates` (Data transformation node). Prevents duplicate processing of repeated webhook deliveries.
    - *Configuration choices:* Scope set to `node`, history size of 5000 items.
    - *Key expressions:* `={{ $json.id }}`
    - *Input/Output:* Input from `On Stripe Invoice Event`; output to `Workflow Configuration`.
    - *Version requirements:* TypeVersion 2.
    - *Edge cases/Failures:* None critical; purely cache-dependent.
  - **Workflow Configuration**
    - *Type and technical role:* `n8n-nodes-base.set` (Parameter definition node). Injects global workflow constants into the execution context.
    - *Configuration choices:* Manual assignment of `companyName`, `spreadsheetId`, `portalReturnUrl`, and `slackBillingChannelId`.
    - *Key expressions:* Hardcoded string values (placeholders require updating).
    - *Input/Output:* Input from `Deduplicate Stripe Events`; output to `Fetch Stripe Customer Profile`.
    - *Version requirements:* TypeVersion 3.4.
    - *Edge cases/Failures:* Missing or placeholder configuration IDs causing subsequent API errors.
  - **Fetch Stripe Customer Profile**
    - *Type and technical role:* `n8n-nodes-base.stripe` (API integration node). Retrieves complete customer details from Stripe.
    - *Configuration choices:* Resource set to `customer`, operation set to `get`.
    - *Key expressions:* `={{ $('On Stripe Invoice Event').item.json.data.object.customer }}`
    - *Input/Output:* Input from `Workflow Configuration`; output to `Normalize Invoice and Phone`.
    - *Version requirements:* TypeVersion 1.
    - *Edge cases/Failures:* Invalid customer ID or deleted customer in Stripe.
  - **Normalize Invoice and Phone**
    - *Type and technical role:* `n8n-nodes-base.code` (JavaScript transformation node). Extracts, cleans, and validates phone numbers (E.164 format) and formats invoice currency and numbers.
    - *Configuration choices:* Custom JavaScript processing.
    - *Key expressions:* Accesses upstream Stripe event and customer JSON data; applies regex `/\D/g` to clean phone strings.
    - *Input/Output:* Input from `Fetch Stripe Customer Profile`; output to `Did Payment Succeed?`.
    - *Version requirements:* TypeVersion 2.
    - *Edge cases/Failures:* Incomplete phone numbers shorter than 8 digits return an empty array, gracefully halting the branch.
  - **Did Payment Succeed?**
    - *Type and technical role:* `n8n-nodes-base.if` (Conditional routing node). Splits the workflow based on the Stripe invoice event type.
    - *Configuration choices:* Boolean check evaluating event type and PDF URL availability.
    - *Key expressions:* `={{ $json.eventType === 'invoice.payment_succeeded' && $json.invoicePdfUrl.startsWith('https://') }}`
    - *Input/Output:* Input from `Normalize Invoice and Phone`; outputs to `Download Stripe Invoice PDF` (true branch) or `Create Stripe Billing Portal Session` (false branch).
    - *Version requirements:* TypeVersion 2.
    - *Edge cases/Failures:* Missing PDF URL on successful events defaults to the failure path.

---

#### 1.2 Successful Payment & PDF Receipt Delivery

- **Overview:** Handles successful payment events by downloading the official invoice PDF from Stripe, sending it to the customer via WhatsApp, and updating the Google Sheets accounting ledger.
- **Nodes Involved:**
  - Download Stripe Invoice PDF
  - Send PDF Receipt on WhatsApp
  - Upsert Paid Invoice in Sheet

- **Node Details:**
  - **Download Stripe Invoice PDF**
    - *Type and technical role:* `n8n-nodes-base.httpRequest` (Download node). Fetches binary PDF files from Stripe's hosted URL.
    - *Configuration choices:* HTTP GET method, response format configured as a file outputting to property `data`.
    - *Key expressions:* `={{ $json.invoicePdfUrl }}`
    - *Input/Output:* Input from `Did Payment Succeed?` (true branch); output to `Send PDF Receipt on WhatsApp`.
    - *Version requirements:* TypeVersion 4.2.
    - *Edge cases/Failures:* Expired or inaccessible Stripe URLs resulting in HTTP 404/403.
  - **Send PDF Receipt on WhatsApp**
    - *Type and technical role:* `n8n-nodes-supergreen.supergreen` (Messaging integration node). Delivers media files via WhatsApp using the Supergreen API.
    - *Configuration choices:* Resource set to `media`, operation set to `sendMedia`, media source set to `binary`.
    - *Key expressions:* 
      - Phone: `={{ $('Normalize Invoice and Phone').item.json.cleanPhone }}`
      - Caption: `=Hi {{ ... }}, thank you for your payment of {{ ... }}...`
      - Filename: `={{ $('Normalize Invoice and Phone').item.json.invoiceNumber + '.pdf' }}`
    - *Input/Output:* Input from `Download Stripe Invoice PDF`; output to `Upsert Paid Invoice in Sheet`.
    - *Version requirements:* TypeVersion 1.
    - *Edge cases/Failures:* Supergreen API rate limits, invalid phone numbers, or unsupported MIME types.
  - **Upsert Paid Invoice in Sheet**
    - *Type and technical role:* `n8n-nodes-base.googleSheets` (Spreadsheet integration node). Records or updates the invoice status as Paid in Google Sheets.
    - *Configuration choices:* Operation set to `appendOrUpdate`, matching columns set to `invoiceId`.
    - *Key expressions:* Maps phone, amount, status (`Paid`), invoice ID, and ISO timestamp (`={{ $now.toISO() }}`).
    - *Input/Output:* Input from `Send PDF Receipt on WhatsApp`; terminal node for this branch.
    - *Version requirements:* TypeVersion 4.5.
    - *Edge cases/Failures:* Google Sheets API rate limits, permission errors, or locked spreadsheets.

---

#### 1.3 Failed Payment Dunning & Interactive Poll Handling

- **Overview:** Manages failed invoice renewals by generating a Stripe Billing Portal session, sending dunning messages and interactive WhatsApp polls, and processing customer votes to retry charges, snooze reminders, or escalate to support.
- **Nodes Involved:**
  - Create Stripe Billing Portal Session
  - Send Portal Update Link on WhatsApp
  - Send Interactive Dunning Poll
  - Prepare Past-Due Ledger Record
  - Upsert Past-Due Invoice in Sheet
  - When Customer Votes on Dunning Poll
  - Vote Handler Configuration
  - Lookup Invoice by Poll Message ID
  - Validate Poll Choice and Invoice
  - Route Dunning Poll Action
  - Retry Stripe Invoice Charge Now
  - Did Live Charge Succeed?
  - Mark Invoice Recovered in Sheet
  - Confirm Payment Recovery on WhatsApp
  - Notify Customer Card Still Declined
  - Save 3-Day Snooze in Sheet
  - Confirm 3-Day Grace Window on WhatsApp
  - Mark Invoice Escalated in Sheet
  - Alert Finance Team in Slack
  - Confirm Billing Handoff on WhatsApp

- **Node Details:**
  - **Create Stripe Billing Portal Session**
    - *Type and technical role:* `n8n-nodes-base.httpRequest` (API integration node). Generates a customer-facing Stripe billing session URL.
    - *Configuration choices:* HTTP POST to `https://api.stripe.com/v1/billing_portal/sessions`, content-type form-urlencoded, predefined Stripe API credential authentication.
    - *Key expressions:* Body parameters for `customer` and `return_url`.
    - *Input/Output:* Input from `Did Payment Succeed?` (false branch); output to `Send Portal Update Link on WhatsApp`.
    - *Version requirements:* TypeVersion 4.2.
    - *Edge cases/Failures:* Stripe API authentication failure or invalid customer ID.
  - **Send Portal Update Link on WhatsApp**
    - *Type and technical role:* `n8n-nodes-supergreen.supergreen` (Messaging integration node). Sends the payment update link text message to the customer.
    - *Configuration choices:* Resource set to `message`, operation set to `send`, link preview enabled.
    - *Key expressions:* Message constructs fallback logic between portal URL and hosted invoice URL.
    - *Input/Output:* Input from `Create Stripe Billing Portal Session`; output to `Send Interactive Dunning Poll`.
    - *Version requirements:* TypeVersion 1.
    - *Edge cases/Failures:* Messaging delivery failures.
  - **Send Interactive Dunning Poll**
    - *Type and technical role:* `n8n-nodes-supergreen.supergreen` (Messaging integration node). Sends a 3-option interactive poll via WhatsApp.
    - *Configuration choices:* Resource set to `poll`, operation set to `sendPoll`. Options: `Card updated - retry now`, `Remind me in 3 days`, `Talk to billing support`.
    - *Key expressions:* Phone number fetched from normalized data.
    - *Input/Output:* Input from `Send Portal Update Link on WhatsApp`; output to `Prepare Past-Due Ledger Record`.
    - *Version requirements:* TypeVersion 1.
    - *Edge cases/Failures:* Poll format rejection by WhatsApp Business API.
  - **Prepare Past-Due Ledger Record**
    - *Type and technical role:* `n8n-nodes-base.code` (JavaScript transformation node). Extracts poll message IDs and calculates a 72-hour future retry timestamp.
    - *Configuration choices:* Custom JavaScript processing.
    - *Key expressions:* Calculates `nextRetryAt` via `Date.now() + 72 * 3600 * 1000`.
    - *Input/Output:* Input from `Send Interactive Dunning Poll`; output to `Upsert Past-Due Invoice in Sheet`.
    - *Version requirements:* TypeVersion 2.
    - *Edge cases/Failures:* Missing poll identifiers.
  - **Upsert Past-Due Invoice in Sheet**
    - *Type and technical role:* `n8n-nodes-base.googleSheets` (Spreadsheet integration node). Records past-due invoice details, portal URLs, and poll message IDs in Google Sheets.
    - *Configuration choices:* Operation set to `appendOrUpdate`, matching columns set to `invoiceId`.
    - *Key expressions:* Maps dynamic JSON fields for status (`Past Due`), retry counts, and timestamps.
    - *Input/Output:* Input from `Prepare Past-Due Ledger Record`; terminal node for the failed payment creation branch.
    - *Version requirements:* TypeVersion 4.5.
    - *Edge cases/Failures:* Google Sheets connectivity or schema mismatch.
  - **When Customer Votes on Dunning Poll**
    - *Type and technical role:* `n8n-nodes-supergreen.supergreenTrigger` (Webhook trigger node). Listens for incoming WhatsApp poll vote events.
    - *Configuration choices:* Events set to `vote`, network set to `whatsapp`, incoming only.
    - *Key expressions:* Webhook ID `b7070007-7777-4777-8777-300000000030`.
    - *Input/Output:* No inputs; outputs vote payload to `Vote Handler Configuration`.
    - *Version requirements:* TypeVersion 1.
    - *Edge cases/Failures:* Webhook delivery failure from Supergreen.
  - **Vote Handler Configuration**
    - *Type and technical role:* `n8n-nodes-base.set` (Parameter definition node). Injects vote-handling configuration variables.
    - *Configuration choices:* Manual assignment of `spreadsheetId` and `slackBillingChannelId`.
    - *Key expressions:* Placeholder string values.
    - *Input/Output:* Input from `When Customer Votes on Dunning Poll`; output to `Lookup Invoice by Poll Message ID`.
    - *Version requirements:* TypeVersion 3.4.
    - *Edge cases/Failures:* Unconfigured IDs.
  - **Lookup Invoice by Poll Message ID**
    - *Type and technical role:* `n8n-nodes-base.googleSheets` (Spreadsheet integration node). Queries the Google Sheets ledger for the invoice matching the voted poll message ID.
    - *Configuration choices:* Operation set to `read`, filters UI matching `pollMessageId` against incoming vote message ID.
    - *Key expressions:* `={{ $('When Customer Votes on Dunning Poll').item.json.messageId }}`
    - *Input/Output:* Input from `Vote Handler Configuration`; output to `Validate Poll Choice and Invoice`.
    - *Version requirements:* TypeVersion 4.5.
    - *Edge cases/Failures:* Non-existent poll message ID in sheet returning empty arrays.
  - **Validate Poll Choice and Invoice**
    - *Type and technical role:* `n8n-nodes-base.code` (JavaScript transformation node). Validates invoice existence, ensures it isn't already paid, and maps the selected poll index to a workflow action.
    - *Configuration choices:* Custom JavaScript validation.
    - *Key expressions:* Maps indices 0, 1, and 2 to `retry_now`, `snooze_3d`, and `support_escalation`.
    - *Input/Output:* Input from `Lookup Invoice by Poll Message ID`; output to `Route Dunning Poll Action`.
    - *Version requirements:* TypeVersion 2.
    - *Edge cases/Failures:* Out-of-bounds index or already paid invoices return empty arrays, terminating execution.
  - **Route Dunning Poll Action**
    - *Type and technical role:* `n8n-nodes-base.switch` (Conditional routing node). Routes execution based on the chosen dunning action.
    - *Configuration choices:* Three rules matching `retry_now`, `snooze_3d`, and `support_escalation`.
    - *Key expressions:* `={{ $json.action }}`
    - *Input/Output:* Input from `Validate Poll Choice and Invoice`; outputs to `Retry Stripe Invoice Charge Now`, `Save 3-Day Snooze in Sheet`, or `Mark Invoice Escalated in Sheet`.
    - *Version requirements:* TypeVersion 3.2.
    - *Edge cases/Failures:* Unrecognized action strings causing unhandled routing.
  - **Retry Stripe Invoice Charge Now**
    - *Type and technical role:* `n8n-nodes-base.httpRequest` (API integration node). Immediately attempts to charge the invoice in Stripe.
    - *Configuration choices:* HTTP POST to `https://api.stripe.com/v1/invoices/{id}/pay`, predefined Stripe API credential authentication. `onError` configured to `continueRegularOutput` to capture card declines gracefully.
    - *Key expressions:* `={{ 'https://api.stripe.com/v1/invoices/' + $json.invoiceId + '/pay' }}`
    - *Input/Output:* Input from `Route Dunning Poll Action` (Retry branch); output to `Did Live Charge Succeed?`.
    - *Version requirements:* TypeVersion 4.2.
    - *Edge cases/Failures:* Card declines (handled by `continueRegularOutput` branch).
  - **Did Live Charge Succeed?**
    - *Type and technical role:* `n8n-nodes-base.if` (Conditional routing node). Evaluates whether the immediate retry charge succeeded or failed.
    - *Configuration choices:* Boolean check verifying if invoice status equals `paid`.
    - *Key expressions:* `={{ $json.status === 'paid' }}`
    - *Input/Output:* Input from `Retry Stripe Invoice Charge Now`; outputs to `Mark Invoice Recovered in Sheet` (true) or `Notify Customer Card Still Declined` (false).
    - *Version requirements:* TypeVersion 2.
    - *Edge cases/Failures:* Malformed Stripe API response structures.
  - **Mark Invoice Recovered in Sheet**
    - *Type and technical role:* `n8n-nodes-base.googleSheets` (Spreadsheet integration node). Updates invoice status to "Recovered" in Google Sheets.
    - *Configuration choices:* Operation set to `update`, matching columns set to `invoiceId`.
    - *Key expressions:* Updates status and ISO timestamp.
    - *Input/Output:* Input from `Did Live Charge Succeed?` (true); output to `Confirm Payment Recovery on WhatsApp`.
    - *Version requirements:* TypeVersion 4.5.
    - *Edge cases/Failures:* Spreadsheet sync errors.
  - **Confirm Payment Recovery on WhatsApp**
    - *Type and technical role:* `n8n-nodes-supergreen.supergreen` (Messaging integration node). Sends a WhatsApp payment confirmation message.
    - *Configuration choices:* Resource set to `message`, operation set to `send`.
    - *Key expressions:* Recipient chat ID and invoice details.
    - *Input/Output:* Input from `Mark Invoice Recovered in Sheet`; terminal node for successful recovery branch.
    - *Version requirements:* TypeVersion 1.
    - *Edge cases/Failures:* Delivery failures.
  - **Notify Customer Card Still Declined**
    - *Type and technical role:* `n8n-nodes-supergreen.supergreen` (Messaging integration node). Notifies the customer that their card was still declined and provides the billing portal link.
    - *Configuration choices:* Resource set to `message`, operation set to `send`, link preview enabled.
    - *Key expressions:* Recipient chat ID and portal URL.
    - *Input/Output:* Input from `Did Live Charge Succeed?` (false); terminal node for failed recovery branch.
    - *Version requirements:* TypeVersion 1.
    - *Edge cases/Failures:* Delivery failures.
  - **Save 3-Day Snooze in Sheet**
    - *Type and technical role:* `n8n-nodes-base.googleSheets` (Spreadsheet integration node). Updates invoice status to "Snoozed" and sets the next retry date.
    - *Configuration choices:* Operation set to `update`, matching columns set to `invoiceId`.
    - *Key expressions:* Status set to `Snoozed`, updates `nextRetryAt` with snooze ISO timestamp.
    - *Input/Output:* Input from `Route Dunning Poll Action` (Snooze branch); output to `Confirm 3-Day Grace Window on WhatsApp`.
    - *Version requirements:* TypeVersion 4.5.
    - *Edge cases/Failures:* Sheet update errors.
  - **Confirm 3-Day Grace Window on WhatsApp**
    - *Type and technical role:* `n8n-nodes-supergreen.supergreen` (Messaging integration node). Sends confirmation of the 3-day grace period on WhatsApp.
    - *Configuration choices:* Resource set to `message`, operation set to `send`.
    - *Key expressions:* Recipient chat ID.
    - *Input/Output:* Input from `Save 3-Day Snooze in Sheet`; terminal node for snooze branch.
    - *Version requirements:* TypeVersion 1.
    - *Edge cases/Failures:* Delivery failures.
  - **Mark Invoice Escalated in Sheet**
    - *Type and technical role:* `n8n-nodes-base.googleSheets` (Spreadsheet integration node). Marks invoice status as "Escalated" in Google Sheets.
    - *Configuration choices:* Operation set to `update`, matching columns set to `invoiceId`.
    - *Key expressions:* Status set to `Escalated`.
    - *Input/Output:* Input from `Route Dunning Poll Action` (Support branch); output to `Alert Finance Team in Slack`.
    - *Version requirements:* TypeVersion 4.5.
    - *Edge cases/Failures:* Sheet update errors.
  - **Alert Finance Team in Slack**
    - *Type and technical role:* `n8n-nodes-base.slack` (Messaging integration node). Posts billing support escalation details to a Slack channel.
    - *Configuration choices:* Select set to `channel`, link to workflow disabled.
    - *Key expressions:* Channel ID from configuration; text compiles customer name, phone, invoice number, amount, and Stripe ID.
    - *Input/Output:* Input from `Mark Invoice Escalated in Sheet`; output to `Confirm Billing Handoff on WhatsApp`.
    - *Version requirements:* TypeVersion 2.5.
    - *Edge cases/Failures:* Invalid Slack channel ID or unauthenticated token.
  - **Confirm Billing Handoff on WhatsApp**
    - *Type and technical role:* `n8n-nodes-supergreen.supergreen` (Messaging integration node). Confirms to the customer that support has been notified.
    - *Configuration choices:* Resource set to `message`, operation set to `send`.
    - *Key expressions:* Recipient chat ID.
    - *Input/Output:* Input from `Alert Finance Team in Slack`; terminal node for support escalation branch.
    - *Version requirements:* TypeVersion 1.
    - *Edge cases/Failures:* Delivery failures.

---

#### 1.4 Daily Scheduler & Error Alerting

- **Overview:** Executes a daily cron schedule at 09:00 to check for expired snooze or past-due invoices under the retry cap, dispatches follow-up dunning polls, and alerts operations via Slack if any workflow node errors occur.
- **Nodes Involved:**
  - Daily 9am Grace-Expiry Sweep
  - Sweep Configuration
  - Read Open Invoices from Sheet
  - Filter Expired Snoozes Under Retry Cap
  - Send Follow-Up Dunning Poll
  - Update Poll ID and Retry Count
  - On Billing Workflow Error
  - Alert Ops in Slack on Error

- **Node Details:**
  - **Daily 9am Grace-Expiry Sweep**
    - *Type and technical role:* `n8n-nodes-base.scheduleTrigger` (Trigger node). Triggers execution on a daily cron schedule.
    - *Configuration choices:* Cron expression set to `0 9 * * *`.
    - *Key expressions:* None.
    - *Input/Output:* No inputs; output to `Sweep Configuration`.
    - *Version requirements:* TypeVersion 1.2.
    - *Edge cases/Failures:* Timezone misconfigurations.
  - **Sweep Configuration**
    - *Type and technical role:* `n8n-nodes-base.set` (Parameter definition node). Injects spreadsheet configuration for the sweep.
    - *Configuration choices:* Manual assignment of `spreadsheetId`.
    - *Key expressions:* Placeholder string value.
    - *Input/Output:* Input from `Daily 9am Grace-Expiry Sweep`; output to `Read Open Invoices from Sheet`.
    - *Version requirements:* TypeVersion 3.4.
    - *Edge cases/Failures:* Unconfigured spreadsheet ID.
  - **Read Open Invoices from Sheet**
    - *Type and technical role:* `n8n-nodes-base.googleSheets` (Spreadsheet integration node). Reads all rows from the invoices ledger.
    - *Configuration choices:* Operation set to `read`.
    - *Key expressions:* Spreadsheet ID from configuration.
    - *Input/Output:* Input from `Sweep Configuration`; output to `Filter Expired Snoozes Under Retry Cap`.
    - *Version requirements:* TypeVersion 4.5.
    - *Edge cases/Failures:* Google Sheets API rate limits or empty sheets.
  - **Filter Expired Snoozes Under Retry Cap**
    - *Type and technical role:* `n8n-nodes-base.code` (JavaScript transformation node). Filters invoices for status (`Past Due` or `Snoozed`), ensures retry count is under 2, and verifies that `nextRetryAt` is in the past.
    - *Configuration choices:* Custom JavaScript array filtering and mapping.
    - *Key expressions:* Compares row dates against `Date.now()`.
    - *Input/Output:* Input from `Read Open Invoices from Sheet`; output to `Send Follow-Up Dunning Poll`.
    - *Version requirements:* TypeVersion 2.
    - *Edge cases/Failures:* Malformed date strings causing parsing errors.
  - **Send Follow-Up Dunning Poll**
    - *Type and technical role:* `n8n-nodes-supergreen.supergreen` (Messaging integration node). Sends a follow-up dunning poll for overdue invoices.
    - *Configuration choices:* Resource set to `poll`, operation set to `sendPoll`.
    - *Key expressions:* Dynamic poll title with invoice number and amount; recipient phone number.
    - *Input/Output:* Input from `Filter Expired Snoozes Under Retry Cap`; output to `Update Poll ID and Retry Count`.
    - *Version requirements:* TypeVersion 1.
    - *Edge cases/Failures:* Invalid phone numbers or Supergreen API errors.
  - **Update Poll ID and Retry Count**
    - *Type and technical role:* `n8n-nodes-base.googleSheets` (Spreadsheet integration node). Updates the ledger with the new poll message ID, increments retry count, and sets the next snooze timestamp.
    - *Configuration choices:* Operation set to `update`, matching columns set to `invoiceId`.
    - *Key expressions:* Maps updated retry count, ISO timestamps, and new poll message ID.
    - *Input/Output:* Input from `Send Follow-Up Dunning Poll`; terminal node for sweep branch.
    - *Version requirements:* TypeVersion 4.5.
    - *Edge cases/Failures:* Sheet synchronization errors.
  - **On Billing Workflow Error**
    - *Type and technical role:* `n8n-nodes-base.errorTrigger` (Error trigger node). Catches uncaught workflow execution errors across the entire workflow.
    - *Configuration choices:* Global error catching.
    - *Key expressions:* None.
    - *Input/Output:* No inputs; output to `Alert Ops in Slack on Error`.
    - *Version requirements:* TypeVersion 1.
    - *Edge cases/Failures:* None.
  - **Alert Ops in Slack on Error**
    - *Type and technical role:* `n8n-nodes-base.slack` (Messaging integration node). Posts error diagnostics to an operations Slack channel.
    - *Configuration choices:* Select set to `channel`, link to workflow disabled.
    - *Key expressions:* Channel ID placeholder; extracts last executed node name and error message from `$json.execution`.
    - *Input/Output:* Input from `On Billing Workflow Error`; terminal node for error handling branch.
    - *Version requirements:* TypeVersion 2.5.
    - *Edge cases/Failures:* Slack API authentication issues.

---

### 3. Summary Table

| Node Name | Node Type | Functional Role | Input Node(s) | Output Node(s) | Sticky Note |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Workflow Overview | n8n-nodes-base.stickyNote | Documentation and architecture overview | None | None | ## Closed-Loop Stripe PDF Receipts & Failed-Payment Dunning Engine on WhatsApp<br><br>### Who this is for<br>SaaS teams, subscription businesses, and agencies on Stripe losing MRR to unread dunning emails who want instant WhatsApp PDF receipts on paid renewals plus interactive, self-serve payment recovery polls when cards fail.<br><br>### Architecture (4 Coordinated Flows)<br>1. **Flow 1 - Real-Time Stripe Invoice Router (Paid PDF vs. Failed Dunning):**<br>   - **Stripe Trigger** listens for `invoice.payment_succeeded` and `invoice.payment_failed`, deduplicates retries via **Remove Duplicates**, and fetches the full **Stripe Customer** record so phone numbers stored on either the customer or `metadata.whatsapp_phone` are resolved reliably.<br>   - **Paid path:** Downloads the official Stripe `invoice_pdf` binary, delivers the named PDF receipt over WhatsApp via **Supergreen**, and upserts `Paid` in the **Google Sheets** `Invoices` ledger.<br>   - **Failed path:** Creates a live **Stripe Billing Portal Session** (`POST /v1/billing_portal/sessions`) for 1-click card updates, sends the portal link on WhatsApp, follows up with a 3-option **WhatsApp Poll** (`Card updated - retry now`, `Remind me in 3 days`, `Talk to billing support`), and records `pollMessageId` + `Past Due` in Google Sheets.<br>2. **Flow 2 - Interactive Poll Vote & Live Stripe Charge Retry:**<br>   - **Supergreen Trigger** (`vote`) matches the customer's tap back to the exact invoice row via `pollMessageId`.<br>   - **Option 0 (`Card updated - retry now`):** Calls Stripe `POST /v1/invoices/{id}/pay` immediately (`continueRegularOutput` on card decline). Marks `Recovered` and confirms on WhatsApp if paid, or sends the exact decline notice + portal URL if the card still fails.<br>   - **Option 1 (`Remind me in 3 days`):** Sets `status = Snoozed` and `nextRetryAt = +72h` in Google Sheets and confirms the grace period on WhatsApp.<br>   - **Option 2 (`Talk to billing support`):** Marks `Escalated`, posts customer + Stripe invoice details to **Slack**, and confirms human follow-up on WhatsApp.<br>3. **Flow 3 - Daily Snooze Expiry & Retry Scheduler:**<br>   - Runs daily at 09:00, finds expired `Snoozed` / `Past Due` invoices (`retryCount < 2`), sends a fresh recovery poll on WhatsApp, and updates `pollMessageId` + `retryCount`.<br>4. **Flow 4 - Billing Failure Alerting:**<br>   - **Error Trigger** posts failed node diagnostics to Slack so billing automations never fail silently.<br><br>### Setup<br>1. Install **n8n-nodes-supergreen** (`v0.1.5+`, verified on n8n Cloud & self-hosted) and connect **Stripe API**, **Supergreen API**, **Google Sheets OAuth2**, and **Slack OAuth2**.<br>2. Create a Google Sheet tab named `Invoices` with columns: `invoiceId`, `invoiceNumber`, `customerId`, `phone`, `customerName`, `amount`, `status`, `pollMessageId`, `portalUrl`, `retryCount`, `nextRetryAt`, `updatedAt`.<br>3. Fill in **Workflow Configuration** (`companyName`, `spreadsheetId`, `portalReturnUrl`, `slackBillingChannelId`). |
| Flow 1 Sticky | n8n-nodes-base.stickyNote | Visual section header for Flow 1 | None | None | ## Flow 1: Stripe Webhook Deduplication, Customer Lookup, PDF Receipt Delivery & Self-Serve Billing Portal Dunning<br><br>Resolves customer E.164 WhatsApp numbers from Stripe, delivers official PDF receipts on paid renewals, and launches a Stripe Billing Portal session + interactive WhatsApp Poll on failed renewals. |
| Flow 2 Sticky | n8n-nodes-base.stickyNote | Visual section header for Flow 2 | None | None | ## Flow 2: Real-Time WhatsApp Poll Vote Handler & Live Stripe Charge Retry (`POST /v1/invoices/{id}/pay`)<br><br>Matches poll votes by `pollMessageId`, immediately attempts to collect payment in Stripe when a customer updates their card, schedules 72-hour grace snoozes, or escalates to Finance in Slack. |
| Flow 3 & 4 Sticky | n8n-nodes-base.stickyNote | Visual section header for Flows 3 & 4 | None | None | ## Flows 3 & 4: Daily Expired-Snooze Follow-Up Scheduler & Error Alerting<br><br>Re-prompts overdue snoozed invoices up to 2 times with fresh WhatsApp polls and alerts Slack immediately if any billing workflow node errors. |
| On Stripe Invoice Event | n8n-nodes-base.stripeTrigger | Triggers on Stripe invoice events | None | Deduplicate Stripe Events | |
| Deduplicate Stripe Events | n8n-nodes-base.removeDuplicates | Deduplicates incoming Stripe webhook events | On Stripe Invoice Event | Workflow Configuration | |
| Workflow Configuration | n8n-nodes-base.set | Sets global configuration variables | Deduplicate Stripe Events | Fetch Stripe Customer Profile | |
| Fetch Stripe Customer Profile | n8n-nodes-base.stripe | Retrieves customer data from Stripe | Workflow Configuration | Normalize Invoice and Phone | |
| Normalize Invoice and Phone | n8n-nodes-base.code | Normalizes phone numbers and invoice fields | Fetch Stripe Customer Profile | Did Payment Succeed? | |
| Did Payment Succeed? | n8n-nodes-base.if | Routes based on payment success | Normalize Invoice and Phone | Download Stripe Invoice PDF, Create Stripe Billing Portal Session | |
| Download Stripe Invoice PDF | n8n-nodes-base.httpRequest | Downloads PDF invoice from Stripe | Did Payment Succeed? | Send PDF Receipt on WhatsApp | |
| Send PDF Receipt on WhatsApp | n8n-nodes-supergreen.supergreen | Sends PDF receipt via WhatsApp | Download Stripe Invoice PDF | Upsert Paid Invoice in Sheet | |
| Upsert Paid Invoice in Sheet | n8n-nodes-base.googleSheets | Upserts paid invoice in Google Sheets | Send PDF Receipt on WhatsApp | None | |
| Create Stripe Billing Portal Session | n8n-nodes-base.httpRequest | Creates Stripe Billing Portal session | Did Payment Succeed? | Send Portal Update Link on WhatsApp | |
| Send Portal Update Link on WhatsApp | n8n-nodes-supergreen.supergreen | Sends portal link via WhatsApp | Create Stripe Billing Portal Session | Send Interactive Dunning Poll | |
| Send Interactive Dunning Poll | n8n-nodes-supergreen.supergreen | Sends 3-option dunning poll via WhatsApp | Send Portal Update Link on WhatsApp | Prepare Past-Due Ledger Record | |
| Prepare Past-Due Ledger Record | n8n-nodes-base.code | Prepares past-due record data | Send Interactive Dunning Poll | Upsert Past-Due Invoice in Sheet | |
| Upsert Past-Due Invoice in Sheet | n8n-nodes-base.googleSheets | Upserts past-due invoice in Google Sheets | Prepare Past-Due Ledger Record | None | |
| When Customer Votes on Dunning Poll | n8n-nodes-supergreen.supergreenTrigger | Triggers on incoming WhatsApp poll votes | None | Vote Handler Configuration | |
| Vote Handler Configuration | n8n-nodes-base.set | Sets vote handler configuration variables | When Customer Votes on Dunning Poll | Lookup Invoice by Poll Message ID | |
| Lookup Invoice by Poll Message ID | n8n-nodes-base.googleSheets | Looks up invoice in sheet by poll message ID | Vote Handler Configuration | Validate Poll Choice and Invoice | |
| Validate Poll Choice and Invoice | n8n-nodes-base.code | Validates poll vote and maps action | Lookup Invoice by Poll Message ID | Route Dunning Poll Action | |
| Route Dunning Poll Action | n8n-nodes-base.switch | Routes based on poll action | Validate Poll Choice and Invoice | Retry Stripe Invoice Charge Now, Save 3-Day Snooze in Sheet, Mark Invoice Escalated in Sheet | |
| Retry Stripe Invoice Charge Now | n8n-nodes-base.httpRequest | Retries charging Stripe invoice | Route Dunning Poll Action | Did Live Charge Succeed? | |
| Did Live Charge Succeed? | n8n-nodes-base.if | Routes based on live charge result | Retry Stripe Invoice Charge Now | Mark Invoice Recovered in Sheet, Notify Customer Card Still Declined | |
| Mark Invoice Recovered in Sheet | n8n-nodes-base.googleSheets | Updates invoice status to Recovered | Did Live Charge Succeed? | Confirm Payment Recovery on WhatsApp | |
| Confirm Payment Recovery on WhatsApp | n8n-nodes-supergreen.supergreen | Confirms payment recovery via WhatsApp | Mark Invoice Recovered in Sheet | None | |
| Notify Customer Card Still Declined | n8n-nodes-supergreen.supergreen | Notifies customer card is still declined | Did Live Charge Succeed? | None | |
| Save 3-Day Snooze in Sheet | n8n-nodes-base.googleSheets | Updates invoice status to Snoozed | Route Dunning Poll Action | Confirm 3-Day Grace Window on WhatsApp | |
| Confirm 3-Day Grace Window on WhatsApp | n8n-nodes-supergreen.supergreen | Confirms grace window via WhatsApp | Save 3-Day Snooze in Sheet | None | |
| Mark Invoice Escalated in Sheet | n8n-nodes-base.googleSheets | Updates invoice status to Escalated | Route Dunning Poll Action | Alert Finance Team in Slack | |
| Alert Finance Team in Slack | n8n-nodes-base.slack | Alerts finance team in Slack | Mark Invoice Escalated in Sheet | Confirm Billing Handoff on WhatsApp | |
| Confirm Billing Handoff on WhatsApp | n8n-nodes-supergreen.supergreen | Confirms billing handoff via WhatsApp | Alert Finance Team in Slack | None | |
| Daily 9am Grace-Expiry Sweep | n8n-nodes-base.scheduleTrigger | Triggers daily at 09:00 | None | Sweep Configuration | |
| Sweep Configuration | n8n-nodes-base.set | Sets sweep configuration variables | Daily 9am Grace-Expiry Sweep | Read Open Invoices from Sheet | |
| Read Open Invoices from Sheet | n8n-nodes-base.googleSheets | Reads open invoices from sheet | Sweep Configuration | Filter Expired Snoozes Under Retry Cap | |
| Filter Expired Snoozes Under Retry Cap | n8n-nodes-base.code | Filters expired snoozes under retry cap | Read Open Invoices from Sheet | Send Follow-Up Dunning Poll | |
| Send Follow-Up Dunning Poll | n8n-nodes-supergreen.supergreen | Sends follow-up dunning poll via WhatsApp | Filter Expired Snoozes Under Retry Cap | Update Poll ID and Retry Count | |
| Update Poll ID and Retry Count | n8n-nodes-base.googleSheets | Updates poll ID and retry count in sheet | Send Follow-Up Dunning Poll | None | |
| On Billing Workflow Error | n8n-nodes-base.errorTrigger | Triggers on workflow errors | None | Alert Ops in Slack on Error | |
| Alert Ops in Slack on Error | n8n-nodes-base.slack | Alerts ops in Slack on error | On Billing Workflow Error | None | |

---

### 4. Reproducing the Workflow from Scratch

1. **Prerequisites & Credentials Setup**
   - Install the community node `n8n-nodes-supergreen` (v0.1.5 or higher).
   - Configure credentials for:
     - **Stripe API** (`stripeApi`)
     - **Supergreen API** (`supergreenApi`)
     - **Google Sheets OAuth2** (`gsheetsOAuth2Api`)
     - **Slack OAuth2** (`slackOAuth2Api`)
   - Create a Google Sheet containing a tab named `Invoices` with the following column headers:
     `invoiceId`, `invoiceNumber`, `customerId`, `phone`, `customerName`, `amount`, `status`, `pollMessageId`, `portalUrl`, `retryCount`, `nextRetryAt`, `updatedAt`.

2. **Building Flow 1: Stripe Event Ingestion & Processing Router**
   - **Node 1 (`On Stripe Invoice Event`):** Create a `Stripe Trigger` node. Set events to `invoice.payment_succeeded` and `invoice.payment_failed`.
   - **Node 2 (`Deduplicate Stripe Events`):** Create a `Remove Duplicates` node. Connect input from Node 1. Set scope to `node` and deduplicate value to `={{ $json.id }}`.
   - **Node 3 (`Workflow Configuration`):** Create a `Set` node. Connect input from Node 2. Assign string fields: `companyName` (e.g., `CloudPulse SaaS`), `spreadsheetId` (your Google Sheet ID), `portalReturnUrl` (your billing URL), and `slackBillingChannelId` (your Slack channel ID).
   - **Node 4 (`Fetch Stripe Customer Profile`):** Create a `Stripe` node. Connect input from Node 3. Set resource to `customer`, operation to `get`, and customer ID to `={{ $('On Stripe Invoice Event').item.json.data.object.customer }}` using Stripe API credentials.
   - **Node 5 (`Normalize Invoice and Phone`):** Create a `Code` node. Connect input from Node 4. Paste the normalization JavaScript to clean E.164 phone numbers and format amounts.
   - **Node 6 (`Did Payment Succeed?`):** Create an `If` node. Connect input from Node 5. Set condition to check `={{ $json.eventType === 'invoice.payment_succeeded' && $json.invoicePdfUrl.startsWith('https://') }}`.

3. **Building Flow 1 (Paid Branch)**
   - **Node 7 (`Download Stripe Invoice PDF`):** Create an `HTTP Request` node. Connect input from Node 6 (true branch). Set method to `GET`, URL to `={{ $json.invoicePdfUrl }}`, and response format to file with output property `data`.
   - **Node 8 (`Send PDF Receipt on WhatsApp`):** Create a `Supergreen` node. Connect input from Node 7. Set resource to `media`, operation to `sendMedia`, media source to `binary`, binary property to `data`, recipient to `={{ $('Normalize Invoice and Phone').item.json.cleanPhone }}`, and configure filename and caption expressions using Supergreen API credentials.
   - **Node 9 (`Upsert Paid Invoice in Sheet`):** Create a `Google Sheets` node. Connect input from Node 8. Set operation to `appendOrUpdate`, spreadsheet ID from config, sheet name `Invoices`, matching columns `invoiceId`, and map fields for phone, amount, status (`Paid`), customer ID, customer name, invoice number, and timestamp `={{ $now.toISO() }}` using Google Sheets credentials.

4. **Building Flow 1 (Failed Branch)**
   - **Node 10 (`Create Stripe Billing Portal Session`):** Create an `HTTP Request` node. Connect input from Node 6 (false branch). Set method to `POST`, URL to `https://api.stripe.com/v1/billing_portal/sessions`, content type to `form-urlencoded`, authenticate with Stripe API credentials, and add body parameters `customer` and `return_url`.
   - **Node 11 (`Send Portal Update Link on WhatsApp`):** Create a `Supergreen` node. Connect input from Node 10. Set resource to `message`, operation to `send`, recipient to phone, message text with billing link expression, and enable link preview using Supergreen API credentials.
   - **Node 12 (`Send Interactive Dunning Poll`):** Create a `Supergreen` node. Connect input from Node 11. Set resource to `poll`, operation to `sendPoll`, recipient to phone, poll name/prompt, and options `Card updated - retry now, Remind me in 3 days, Talk to billing support` using Supergreen API credentials.
   - **Node 13 (`Prepare Past-Due Ledger Record`):** Create a `Code` node. Connect input from Node 12. Add JavaScript to extract poll message ID and calculate `nextRetryAt` (+72 hours).
   - **Node 14 (`Upsert Past-Due Invoice in Sheet`):** Create a `Google Sheets` node. Connect input from Node 13. Set operation to `appendOrUpdate`, matching columns `invoiceId`, sheet `Invoices`, and map fields for status (`Past Due`), retryCount (`0`), portalUrl, pollMessageId, and timestamps using Google Sheets credentials.

5. **Building Flow 2: Interactive Poll Vote Handler & Live Stripe Charge Retry**
   - **Node 15 (`When Customer Votes on Dunning Poll`):** Create a `Supergreen Trigger` node. Set events to `vote`, network to `whatsapp`, and incoming only.
   - **Node 16 (`Vote Handler Configuration`):** Create a `Set` node. Connect input from Node 15. Assign `spreadsheetId` and `slackBillingChannelId`.
   - **Node 17 (`Lookup Invoice by Poll Message ID`):** Create a `Google Sheets` node. Connect input from Node 16. Set operation to `read`, sheet `Invoices`, and filter UI matching `pollMessageId` to `={{ $('When Customer Votes on Dunning Poll').item.json.messageId }}` using Google Sheets credentials.
   - **Node 18 (`Validate Poll Choice and Invoice`):** Create a `Code` node. Connect input from Node 17. Add JavaScript to validate invoice state and map vote option indices (0, 1, 2) to `retry_now`, `snooze_3d`, and `support_escalation`.
   - **Node 19 (`Route Dunning Poll Action`):** Create a `Switch` node. Connect input from Node 18. Create 3 output rules matching `={{ $json.action }}` against `retry_now`, `snooze_3d`, and `support_escalation`.

6. **Building Flow 2 (Retry Action Sub-Branch)**
   - **Node 20 (`Retry Stripe Invoice Charge Now`):** Create an `HTTP Request` node. Connect input from Node 19 (output 0). Set method to `POST`, URL to `={{ 'https://api.stripe.com/v1/invoices/' + $json.invoiceId + '/pay' }}`, authenticate with Stripe API credentials, and set `onError` to `continueRegularOutput`.
   - **Node 21 (`Did Live Charge Succeed?`):** Create an `If` node. Connect input from Node 20. Set condition to check `={{ $json.status === 'paid' }}`.
   - **Node 22 (`Mark Invoice Recovered in Sheet`):** Create a `Google Sheets` node. Connect input from Node 21 (true). Set operation to `update`, matching columns `invoiceId`, sheet `Invoices`, and update status to `Recovered` using Google Sheets credentials.
   - **Node 23 (`Confirm Payment Recovery on WhatsApp`):** Create a `Supergreen` node. Connect input from Node 22. Set resource to `message`, operation to `send`, recipient to chat ID, and message text using Supergreen API credentials.
   - **Node 24 (`Notify Customer Card Still Declined`):** Create a `Supergreen` node. Connect input from Node 21 (false). Set resource to `message`, operation to `send`, recipient to chat ID, message text with portal URL, and enable link preview using Supergreen API credentials.

7. **Building Flow 2 (Snooze Action Sub-Branch)**
   - **Node 25 (`Save 3-Day Snooze in Sheet`):** Create a `Google Sheets` node. Connect input from Node 19 (output 1). Set operation to `update`, matching columns `invoiceId`, sheet `Invoices`, status to `Snoozed`, and update `nextRetryAt` using Google Sheets credentials.
   - **Node 26 (`Confirm 3-Day Grace Window on WhatsApp`):** Create a `Supergreen` node. Connect input from Node 25. Set resource to `message`, operation to `send`, recipient to chat ID, and confirmation message using Supergreen API credentials.

8. **Building Flow 2 (Support Escalation Sub-Branch)**
   - **Node 27 (`Mark Invoice Escalated in Sheet`):** Create a `Google Sheets` node. Connect input from Node 19 (output 2). Set operation to `update`, matching columns `invoiceId`, sheet `Invoices`, and status to `Escalated` using Google Sheets credentials.
   - **Node 28 (`Alert Finance Team in Slack`):** Create a `Slack` node. Connect input from Node 27. Set select to `channel`, channel ID from config, text compiling customer and invoice details, and authenticate with Slack OAuth2 credentials.
   - **Node 29 (`Confirm Billing Handoff on WhatsApp`):** Create a `Supergreen` node. Connect input from Node 28. Set resource to `message`, operation to `send`, recipient to chat ID, and confirmation message using Supergreen API credentials.

9. **Building Flow 3: Daily Snooze Expiry & Retry Scheduler**
   - **Node 30 (`Daily 9am Grace-Expiry Sweep`):** Create a `Schedule Trigger` node. Set interval cron expression to `0 9 * * *`.
   - **Node 31 (`Sweep Configuration`):** Create a `Set` node. Connect input from Node 30. Assign `spreadsheetId`.
   - **Node 32 (`Read Open Invoices from Sheet`):** Create a `Google Sheets` node. Connect input from Node 31. Set operation to `read`, sheet `Invoices` using Google Sheets credentials.
   - **Node 33 (`Filter Expired Snoozes Under Retry Cap`):** Create a `Code` node. Connect input from Node 32. Add JavaScript to filter for `Past Due` or `Snoozed` statuses where `retryCount < 2` and `nextRetryAt` is in the past.
   - **Node 34 (`Send Follow-Up Dunning Poll`):** Create a `Supergreen` node. Connect input from Node 33. Set resource to `poll`, operation to `sendPoll`, recipient phone, dynamic title, and poll options using Supergreen API credentials.
   - **Node 35 (`Update Poll ID and Retry Count`):** Create a `Google Sheets` node. Connect input from Node 34. Set operation to `update`, matching columns `invoiceId`, sheet `Invoices`, and update status, retryCount, nextRetryAt, and pollMessageId using Google Sheets credentials.

10. **Building Flow 4: Billing Failure Alerting**
    - **Node 36 (`On Billing Workflow Error`):** Create an `Error Trigger` node.
    - **Node 37 (`Alert Ops in Slack on Error`):** Create a `Slack` node. Connect input from Node 36. Set select to `channel`, channel ID, text expression fetching `$json.execution.lastNodeExecuted` and `$json.execution.error.message`, and authenticate with Slack OAuth2 credentials.

---

### 5. General Notes & Resources

| Note Content | Context or Link |
| :--- | :--- |
| Verified Community Node Requirement | Requires `n8n-nodes-supergreen` (v0.1.5+) installed on n8n Cloud or self-hosted instances. |
| Supergreen WhatsApp Webhook Configuration | Ensure your Supergreen workspace settings point WhatsApp vote webhooks to the Supergreen Trigger node webhook URL. |
| Stripe Webhook Endpoint Setup | Configure your Stripe Dashboard webhook endpoint to send `invoice.payment_succeeded` and `invoice.payment_failed` events to your n8n webhook URL. |