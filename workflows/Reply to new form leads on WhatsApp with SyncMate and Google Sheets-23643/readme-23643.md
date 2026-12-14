Reply to new form leads on WhatsApp with SyncMate and Google Sheets

https://n8nworkflows.xyz/workflows/reply-to-new-form-leads-on-whatsapp-with-syncmate-and-google-sheets-23643


# Reply to new form leads on WhatsApp with SyncMate and Google Sheets

### 1. Workflow Overview

This workflow is designed to automate lead capture, qualification, communication, and logging via an n8n web form and WhatsApp (integrated through SyncMate). It handles lead intake, number normalization, round-robin lead assignment, conditional validation, duplicate suppression, instant messaging, delayed follow-ups, sales team notifications, and centralized tracking in Google Sheets.

The architecture is divided into the following functional blocks:
- **1.1 Lead Reception & Configuration:** Captures submissions from an n8n form and injects centralized global business parameters.
- **1.2 Data Preparation & Deduplication:** Cleans and normalizes phone numbers, handles round-robin sales representative allocation, computes tailored follow-up times outside quiet hours, and filters out duplicate submissions.
- **1.3 Messaging Eligibility & Welcome Processing:** Evaluates whether a lead can be contacted via WhatsApp, drafts personalized welcome messages, dispatches them through SyncMate with automatic retries, and handles success or failure states.
- **1.4 Sales Team Notification & Follow-Up Routing:** Escalates lead activity to a dedicated sales WhatsApp group and manages delayed, conditional follow-up scheduling.
- **1.5 Follow-Up Execution & Logging:** Sends automated follow-up reminders after a designated delay, captures outcomes, and records all entries into Google Sheets.

---

### 2. Block-by-Block Analysis

#### 2.1 Lead Reception & Configuration
- **Overview:** Initializes the workflow whenever a new user submits the form, passing the form fields alongside baseline operational variables.
- **Nodes Involved:** `When Lead Form Submitted`, `Set Business Configuration`

- **Node Details:**
  - **When Lead Form Submitted**
    - *Type and Technical Role:* `n8n-nodes-base.formTrigger` (Trigger node)
    - *Configuration:* Configured as a web form titled "Get in touch" collecting Full Name, WhatsApp Number, Email, Interested In (Pricing, Demo, Partnership, Other), Message, and Contact Preference.
    - *Expressions/Variables:* Custom form submission success text returned to the user.
    - *Input/Output:* Output connects to `Set Business Configuration`.
    - *Edge Cases/Failures:* Form submission network drops or missing required fields handled by form-level validation.

  - **Set Business Configuration**
    - *Type and Technical Role:* `n8n-nodes-base.set` (Data transformation node)
    - *Configuration:* Assigns static variables including `businessName`, `bookingLink`, `salesGroupId`, `defaultCountryCode`, `salesReps`, `followUpEnabled`, `followUpDelayHours`, `quietHoursStart`, and `quietHoursEnd`.
    - *Expressions/Variables:* Hardcoded business settings merged with incoming item properties.
    - *Input/Output:* Input from `When Lead Form Submitted`; output connects to `Prepare Lead Data`.

---

#### 2.2 Data Preparation & Deduplication
- **Overview:** Standardizes phone numbers to international formats, executes round-robin assignment using workflow static data, calculates adjusted follow-up times respecting quiet hours, and drops duplicate submissions.
- **Nodes Involved:** `Prepare Lead Data`, `Deduplicate All Leads`

- **Node Details:**
  - **Prepare Lead Data**
    - *Type and Technical Role:* `n8n-nodes-base.code` (JavaScript execution node)
    - *Configuration:* Runs custom JavaScript (`runOnceForEachItem`) to normalize phone numbers, compute a deduplication key based on phone/email and current date, extract first names, assign round-robin representatives, and compute skip reasons.
    - *Expressions/Variables:* Uses `$getWorkflowStaticData('global')` for round-robin indexing and `$now` for time offsets.
    - *Input/Output:* Input from `Set Business Configuration`; output connects to `Deduplicate All Leads`.
    - *Edge Cases/Failures:* Invalid phone lengths or missing country codes trigger a `skipReason` mark.

  - **Deduplicate All Leads**
    - *Type and Technical Role:* `n8n-nodes-base.removeDuplicates` (Data filter node)
    - *Configuration:* Operates in mode `removeItemsSeenInPreviousExecutions` tracking the expression `={{ $json.leadKey }}`.
    - *Input/Output:* Input from `Prepare Lead Data`; output connects to `If Can Message Lead`.

---

#### 2.3 Messaging Eligibility & Welcome Processing
- **Overview:** Evaluates whether a lead has consented and holds a valid phone number, branches execution accordingly, drafts welcome messaging, and attempts delivery via SyncMate with built-in retries.
- **Nodes Involved:** `If Can Message Lead`, `Set Welcome Message`, `Send Welcome Via WhatsApp`, `Handle Welcome Sent Status`, `Handle Welcome Failed Status`, `Handle Not Messaged Status`

- **Node Details:**
  - **If Can Message Lead**
    - *Type and Technical Role:* `n8n-nodes-base.if` (Conditional routing node)
    - *Configuration:* Checks if `!$json.skipReason` is true.
    - *Input/Output:* Input from `Deduplicate All Leads`; outputs to `Set Welcome Message` (true branch) and `Handle Not Messaged Status` (false branch).

  - **Set Welcome Message**
    - *Type and Technical Role:* `n8n-nodes-base.set` (Data transformation node)
    - *Configuration:* Constructs a dynamic WhatsApp welcome template using recipient name, business metadata, and assigned representative details.
    - *Expressions/Variables:* `{{ $json.firstName }}`, `{{ $('Set Business Configuration').first().json.businessName }}`, `{{ $json.interest }}`.
    - *Input/Output:* Input from `If Can Message Lead`; output connects to `Send Welcome Via WhatsApp`.

  - **Send Welcome Via WhatsApp**
    - *Type and Technical Role:* `n8n-nodes-syncmate.whatsAuto` (Messaging integration node)
    - *Configuration:* Sends WhatsApp messages to `{{ $json.cleanPhone }}` with `retryOnFail: true`, `maxTries: 3`, `waitBetweenTries: 5000ms`, and error output enabled (`continueErrorOutput`).
    - *Input/Output:* Input from `Set Welcome Message`; outputs to `Handle Welcome Sent Status` (main success branch) and `Handle Welcome Failed Status` (error branch).
    - *Edge Cases/Failures:* API authentication failures, rate limits, or invalid numbers trigger retry logic before falling back to the error branch.
    - *Credentials:* SyncMate (Assistro) API token.

  - **Handle Welcome Sent Status**
    - *Type and Technical Role:* `n8n-nodes-base.set` (Data transformation node)
    - *Configuration:* Maps lead properties and sets `status` to `welcome sent`.
    - *Input/Output:* Input from `Send Welcome Via WhatsApp` (success); outputs to `Notify Sales Group Via WhatsApp`, `Log Lead Status`, and `If Follow-up Required`.

  - **Handle Welcome Failed Status**
    - *Type and Technical Role:* `n8n-nodes-base.set` (Data transformation node)
    - *Configuration:* Sets `status` to `welcome failed` and extracts error details.
    - *Input/Output:* Input from `Send Welcome Via WhatsApp` (error); outputs to `Notify Sales Group Via WhatsApp` and `Log Lead Status`.

  - **Handle Not Messaged Status**
    - *Type and Technical Role:* `n8n-nodes-base.set` (Data transformation node)
    - *Configuration:* Sets `status` to `not messaged` and assigns skip reasons.
    - *Input/Output:* Input from `If Can Message Lead` (false); outputs to `Notify Sales Group Via WhatsApp` and `Log Lead Status`.

---

#### 2.4 Sales Team Notification & Follow-Up Routing
- **Overview:** Escalates lead statuses and details to a designated internal WhatsApp sales group, and determines whether a delayed follow-up sequence should be initiated.
- **Nodes Involved:** `Notify Sales Group Via WhatsApp`, `If Follow-up Required`

- **Node Details:**
  - **Notify Sales Group Via WhatsApp**
    - *Type and Technical Role:* `n8n-nodes-syncmate.whatsAuto` (Messaging integration node)
    - *Configuration:* Operation set to `group` targeting `salesGroupId`. Formats a comprehensive notification template highlighting lead owner, contact information, and pipeline outcomes.
    - *Expressions/Variables:* `{{ $('Set Business Configuration').first().json.salesGroupId }}`.
    - *Input/Output:* Receives inputs from `Handle Welcome Sent Status`, `Handle Welcome Failed Status`, `Handle Not Messaged Status`, and `Handle Follow-up Failed Status`.
    - *Credentials:* SyncMate (Assistro) API token.

  - **If Follow-up Required**
    - *Type and Technical Role:* `n8n-nodes-base.if` (Conditional routing node)
    - *Configuration:* Verifies if `followUpEnabled` evaluates to true in the business configuration.
    - *Input/Output:* Input from `Handle Welcome Sent Status`; output connects to `Wait for Follow-up Time`.

---

#### 2.5 Follow-Up Execution & Logging
- **Overview:** Pauses execution until the scheduled follow-up timestamp, sends a secondary engagement message via SyncMate, maps final workflow states, and appends a row of data to Google Sheets.
- **Nodes Involved:** `Wait for Follow-up Time`, `Set Follow-up Message`, `Send Follow-up Via WhatsApp`, `Handle Follow-up Sent Status`, `Handle Follow-up Failed Status`, `Log Lead Status`, `Append Log to Sheet`

- **Node Details:**
  - **Wait for Follow-up Time**
    - *Type and Technical Role:* `n8n-nodes-base.wait` (Timer node)
    - *Configuration:* Resumes at a specific time based on the expression `={{ $json.followUpAt }}`.
    - *Input/Output:* Input from `If Follow-up Required`; output connects to `Set Follow-up Message`.

  - **Set Follow-up Message**
    - *Type and Technical Role:* `n8n-nodes-base.set` (Data transformation node)
    - *Configuration:* Composes the follow-up text referencing the lead's first name, business name, and booking link.
    - *Input/Output:* Input from `Wait for Follow-up Time`; output connects to `Send Follow-up Via WhatsApp`.

  - **Send Follow-up Via WhatsApp**
    - *Type and Technical Role:* `n8n-nodes-syncmate.whatsAuto` (Messaging integration node)
    - *Configuration:* Dispatches the follow-up message with up to 3 retries and a 5-second interval between attempts.
    - *Input/Output:* Input from `Set Follow-up Message`; outputs to `Handle Follow-up Sent Status` (success) and `Handle Follow-up Failed Status` (error).
    - *Credentials:* SyncMate (Assistro) API token.

  - **Handle Follow-up Sent Status**
    - *Type and Technical Role:* `n8n-nodes-base.set` (Data transformation node)
    - *Configuration:* Sets `status` to `follow-up sent` and clears error details.
    - *Input/Output:* Input from `Send Follow-up Via WhatsApp` (success); output connects to `Log Lead Status`.

  - **Handle Follow-up Failed Status**
    - *Type and Technical Role:* `n8n-nodes-base.set` (Data transformation node)
    - *Configuration:* Sets `status` to `follow-up failed` and maps exception payloads.
    - *Input/Output:* Input from `Send Follow-up Via WhatsApp` (error); outputs to `Log Lead Status` and `Notify Sales Group Via WhatsApp`.

  - **Log Lead Status**
    - *Type and Technical Role:* `n8n-nodes-base.set` (Data transformation node)
    - *Configuration:* Formats the final record schema including timestamp, name, phone, email, interest, assigned representative, status, and detail properties.
    - *Input/Output:* Inputs from `Handle Not Messaged Status`, `Handle Welcome Sent Status`, `Handle Welcome Failed Status`, `Handle Follow-up Sent Status`, and `Handle Follow-up Failed Status`. Output connects to `Append Log to Sheet`.

  - **Append Log to Sheet**
    - *Type and Technical Role:* `n8n-nodes-base.googleSheets` (Spreadsheet integration node)
    - *Configuration:* Appends row data using auto-mapped input properties (`Time`, `Name`, `Phone`, `Email`, `Interest`, `Assigned To`, `Status`, `Detail`).
    - *Input/Output:* Input from `Log Lead Status`.
    - *Credentials:* Google Sheets OAuth2 / Service Account.

---

### 3. Summary Table

| Node Name | Node Type | Functional Role | Input Node(s) | Output Node(s) | Sticky Note |
| :--- | :--- | :--- | :--- | :--- | :--- |
| When Lead Form Submitted | `n8n-nodes-base.formTrigger` | Triggers workflow on new web form submission | None | Set Business Configuration | Capture lead details |
| Set Business Configuration | `n8n-nodes-base.set` | Injects global operational variables and settings | When Lead Form Submitted | Prepare Lead Data | Capture lead details |
| Prepare Lead Data | `n8n-nodes-base.code` | Normalizes phone data, assigns round-robin reps, calculates follow-up time | Set Business Configuration | Deduplicate All Leads | Prepare unique lead |
| Deduplicate All Leads | `n8n-nodes-base.removeDuplicates` | Filters out repeated lead submissions | Prepare Lead Data | If Can Message Lead | Prepare unique lead |
| If Can Message Lead | `n8n-nodes-base.if` | Branches execution based on messaging eligibility | Deduplicate All Leads | Set Welcome Message, Handle Not Messaged Status | Check messaging eligibility |
| Set Welcome Message | `n8n-nodes-base.set` | Builds the localized welcome template | If Can Message Lead | Send Welcome Via WhatsApp | Send welcome message |
| Send Welcome Via WhatsApp | `n8n-nodes-syncmate.whatsAuto` | Sends initial WhatsApp welcome message via SyncMate | Set Welcome Message | Handle Welcome Sent Status, Handle Welcome Failed Status | Send welcome message |
| Handle Welcome Sent Status | `n8n-nodes-base.set` | Records successful welcome delivery | Send Welcome Via WhatsApp | Notify Sales Group Via WhatsApp, Log Lead Status, If Follow-up Required | Route welcome outcome |
| Handle Welcome Failed Status | `n8n-nodes-base.set` | Captures welcome message delivery failure | Send Welcome Via WhatsApp | Notify Sales Group Via WhatsApp, Log Lead Status | Route welcome outcome |
| Handle Not Messaged Status | `n8n-nodes-base.set` | Records reasons for skipped messages | If Can Message Lead | Notify Sales Group Via WhatsApp, Log Lead Status | Check messaging eligibility |
| Notify Sales Group Via WhatsApp | `n8n-nodes-syncmate.whatsAuto` | Sends lead escalation details to the sales group | Handle Welcome Sent Status, Handle Welcome Failed Status, Handle Not Messaged Status, Handle Follow-up Failed Status | None | Route welcome outcome |
| If Follow-up Required | `n8n-nodes-base.if` | Checks if follow-up sequence is enabled | Handle Welcome Sent Status | Wait for Follow-up Time | Route welcome outcome |
| Wait for Follow-up Time | `n8n-nodes-base.wait` | Delays execution until scheduled follow-up timestamp | If Follow-up Required | Set Follow-up Message | Schedule follow-up content |
| Set Follow-up Message | `n8n-nodes-base.set` | Formats secondary follow-up text | Wait for Follow-up Time | Send Follow-up Via WhatsApp | Schedule follow-up content |
| Send Follow-up Via WhatsApp | `n8n-nodes-syncmate.whatsAuto` | Dispatches delayed follow-up via SyncMate | Set Follow-up Message | Handle Follow-up Sent Status, Handle Follow-up Failed Status | Send follow-up message |
| Handle Follow-up Sent Status | `n8n-nodes-base.set` | Records successful follow-up delivery | Send Follow-up Via WhatsApp | Log Lead Status | Send follow-up message |
| Handle Follow-up Failed Status | `n8n-nodes-base.set` | Captures follow-up delivery failure | Send Follow-up Via WhatsApp | Log Lead Status, Notify Sales Group Via WhatsApp | Send follow-up message |
| Log Lead Status | `n8n-nodes-base.set` | Formats final row object for logging | Handle Not Messaged Status, Handle Welcome Sent Status, Handle Welcome Failed Status, Handle Follow-up Sent Status, Handle Follow-up Failed Status | Append Log to Sheet | Log lead outcome |
| Append Log to Sheet | `n8n-nodes-base.googleSheets` | Appends lead interaction logs to Google Sheets | Log Lead Status | None | Log lead outcome |

---

### 4. Reproducing the Workflow from Scratch

1. **Create the Entry Point:**
   - Add a **When Lead Form Submitted** (`n8n-nodes-base.formTrigger`) node.
   - Configure form title as `Get in touch` and add form fields: *Full Name* (required), *WhatsApp Number* (required), *Email* (email type), *Interested In* (dropdown with options: Pricing, A demo, Partnership, Something else; required), *Message* (textarea), and *Contact Preference* (dropdown with options: Yes, message me on WhatsApp / No, email me instead; required).
   - Set the form success message text.

2. **Add Business Configuration:**
   - Create a **Set Business Configuration** (`n8n-nodes-base.set`) node. Connect it to the form trigger output.
   - Assign string/boolean/number parameters: `businessName` ("Your Business"), `bookingLink` ("https://cal.com/your-link"), `salesGroupId` ("YOUR_SALES_GROUP_ID"), `defaultCountryCode` ("91"), `salesReps` ("Priya, Rahul, Ana"), `followUpEnabled` (true), `followUpDelayHours` (24), `quietHoursStart` (21), and `quietHoursEnd` (9).

3. **Prepare and Clean Lead Data:**
   - Add a **Prepare Lead Data** (`n8n-nodes-base.code`) node. Connect it after configuration.
   - Insert JavaScript to normalize phone digits, configure round-robin assignment using `$getWorkflowStaticData('global')`, calculate follow-up timings avoiding quiet hours, and construct the `leadKey` string.

4. **Deduplicate Submissions:**
   - Add a **Deduplicate All Leads** (`n8n-nodes-base.removeDuplicates`) node. Set mode to `removeItemsSeenInPreviousExecutions` using deduplication value `={{ $json.leadKey }}`.

5. **Evaluate Eligibility:**
   - Add an **If Can Message Lead** (`n8n-nodes-base.if`) node. Set condition to check `={{ !$json.skipReason }}`.
   - Route true branch to welcome message generation; route false branch to **Handle Not Messaged Status**.

6. **Build Welcome Sequence:**
   - Add **Set Welcome Message** (`n8n-nodes-base.set`) to format the welcome text with expressions referencing lead name, interest, and booking link.
   - Add **Send Welcome Via WhatsApp** (`n8n-nodes-syncmate.whatsAuto`) configured with target phone number and message expressions. Enable `retryOnFail`, set max tries to 3 with a 5000ms wait interval, and enable error output routing (`continueErrorOutput`).
   - Connect success output to **Handle Welcome Sent Status** and error output to **Handle Welcome Failed Status**.

7. **Configure Notifications & Follow-Up Routing:**
   - Add **Notify Sales Group Via WhatsApp** (`n8n-nodes-syncmate.whatsAuto`) configured with operation type `group` targeting `salesGroupId` from configuration. Link incoming states from sent, failed, and not-messaged handlers.
   - Add **If Follow-up Required** (`n8n-nodes-base.if`) verifying `={{ $('Set Business Configuration').first().json.followUpEnabled }}` linked from **Handle Welcome Sent Status**.

8. **Schedule and Execute Follow-Up:**
   - Add **Wait for Follow-up Time** (`n8n-nodes-base.wait`) set to resume at `={{ $json.followUpAt }}`.
   - Add **Set Follow-up Message** (`n8n-nodes-base.set`) to prepare reminder text.
   - Add **Send Follow-up Via WhatsApp** (`n8n-nodes-syncmate.whatsAuto`) with retry logic enabled (3 tries, 5000ms delay).
   - Route success to **Handle Follow-up Sent Status** and failure to **Handle Follow-up Failed Status**.

9. **Logging Setup:**
   - Route all status handler nodes into **Log Lead Status** (`n8n-nodes-base.set`) to map columns: `Time`, `Name`, `Phone`, `Email`, `Interest`, `Assigned To`, `Status`, and `Detail`.
   - Connect **Log Lead Status** to **Append Log to Sheet** (`n8n-nodes-base.googleSheets`). Configure operation as `append` with auto-mapped input mapping schema.

---

### 5. General Notes & Resources

| Note Content | Context or Link |
| :--- | :--- |
| More about SyncMate for n8n | [https://www.assistro.co/integrations/n8n/](https://www.assistro.co/integrations/n8n/) |