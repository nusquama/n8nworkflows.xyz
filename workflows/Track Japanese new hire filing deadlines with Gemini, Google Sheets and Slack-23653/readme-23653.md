Track Japanese new hire filing deadlines with Gemini, Google Sheets and Slack

https://n8nworkflows.xyz/workflows/track-japanese-new-hire-filing-deadlines-with-gemini--google-sheets-and-slack-23653


# Track Japanese new hire filing deadlines with Gemini, Google Sheets and Slack

### 1. Workflow Overview

This workflow automates the calculation, tracking, and notification of Japanese statutory employment and social insurance filing deadlines for newly hired personnel. It processes input received via an internal intake form or runs automatically on a daily schedule to alert HR teams of upcoming or overdue filing tasks.

The system logic is divided into the following functional blocks:
- **1.1 Trigger and Configuration:** Ingests form submissions or daily schedule execution markers, setting global environment variables and routing execution paths.
- **1.2 Submission Validation:** Normalizes input data, enforces business rules, and rejects malformed records or stale hire dates with Slack alerts.
- **1.3 Statutory Deadline Computation:** Queries existing filing data to prevent duplicates, applies Japanese labour and social insurance rules, and calculates business-day-adjusted deadlines.
- **1.4 AI-Powered Checklist Generation:** Leverages Google Gemini to produce localized human-readable checklists, featuring a robust code-based fallback mechanism.
- **1.5 Data Persistence and Notification:** Appends tasks to Google Sheets and dispatches formatted summaries to designated Slack channels.
- **1.6 Deadline Monitoring & Reminders:** Executes daily sweeps for pending tasks, filters them by urgency windows, and posts consolidated digests to Slack while logging reminder timestamps.
- **1.7 Error Handling:** Captures propagation errors across database interactions and formats actionable alerts for operational visibility.

---

### 2. Block-by-Block Analysis

---

#### Block 1.1: Trigger and Configuration
- **Overview:** Initializes workflow execution from either an HR submission form or a daily recurring schedule. It normalizes parameters into a centralized configuration object and routes the execution flow based on the active trigger source.
- **Nodes Involved:**
  - `Submit new hire details`
  - `Run daily deadline check`
  - `Set configuration`
  - `Route by trigger source`

##### Node Details:
- **Submit new hire details**
  - *Type & Role:* `n8n-nodes-base.formTrigger` — Entry point for HR intake.
  - *Configuration:* Collects employee demographics, contract parameters, wage, student status, dependents, and tax status.
  - *Expressions:* None (Form interface).
  - *Connections:* Input: None; Output: `Set configuration`.
  - *Edge Cases / Failure Types:* Form validation errors if users submit missing mandatory fields.

- **Run daily deadline check**
  - *Type & Role:* `n8n-nodes-base.scheduleTrigger` — Periodic cron trigger.
  - *Configuration:* Configured to trigger daily at hour 09:00 JST.
  - *Expressions:* None.
  - *Connections:* Input: None; Output: `Set configuration`.
  - *Edge Cases / Failure Types:* Timezone misalignment if the n8n container lacks proper `Asia/Tokyo` configuration.

- **Set configuration**
  - *Type & Role:* `n8n-nodes-base.set` — Data normalizer and parameter holder.
  - *Configuration:* Establishes spreadsheet IDs, task sheet GIDs, Slack channel IDs, reminder windows (`reminderDays`), employer size flags (`largeEmployer`), holiday calendars, output language preferences, and run modes.
  - *Expressions:* `={{ $('Run daily deadline check').isExecuted ? 'daily' : 'intake' }}` (Determines workflow path based on execution ancestry).
  - *Connections:* Input: Form or Schedule Trigger; Output: `Route by trigger source`.
  - *Edge Cases / Failure Types:* Missing global variables lead to downstream routing faults.

- **Route by trigger source**
  - *Type & Role:* `n8n-nodes-base.switch` — Conditional router.
  - *Configuration:* Evaluates the `runMode` variable to separate execution streams into "New hire intake" or "Daily check".
  - *Expressions:* Evaluates `={{ $json.runMode }}` against strings `intake` and `daily`.
  - *Connections:* Input: `Set configuration`; Output: `Validate new hire submission` (Intake) or `Read open filing tasks` (Daily check).
  - *Edge Cases / Failure Types:* Unmatched `runMode` values cause stalled executions.

---

#### Block 1.2: Submission Validation
- **Overview:** Validates input parameters, checks formatting constraints on IDs, dates, and wages, rejects historical entries older than sixty days, and handles invalid payload rejections.
- **Nodes Involved:**
  - `Validate new hire submission`
  - `Is submission valid?`
  - `Alert HR about invalid submission`
  - `Stop on invalid submission`

##### Node Details:
- **Validate new hire submission**
  - *Type & Role:* `n8n-nodes-base.code` — JavaScript data validator.
  - *Configuration:* Enforces string trimming, regex checks on IDs, date patterns (`YYYY-MM-DD`), wage limits, dependent thresholds, and date age deltas.
  - *Expressions:* Pulls form data using `$('Submit new hire details').first().json`.
  - *Connections:* Input: `Route by trigger source`; Output: `Is submission valid?`.
  - *Edge Cases / Failure Types:* Malformed dates throw parsing exceptions if inputs omit string boundaries.

- **Is submission valid?**
  - *Type & Role:* `n8n-nodes-base.if` — Gatekeeper logic branch.
  - *Configuration:* Validates boolean outcome of validation array length.
  - *Expressions:* `={{ $json.isValid }}`
  - *Connections:* Input: `Validate new hire submission`; Output (True): `Read existing task rows`, Output (False): `Alert HR about invalid submission`.
  - *Edge Cases / Failure Types:* None.

- **Alert HR about invalid submission**
  - *Type & Role:* `n8n-nodes-base.slack` — Notification dispatcher.
  - *Configuration:* Formats array of validation errors into bulleted text blocks for Slack delivery.
  - *Expressions:* `={{ $('Set configuration').first().json.slackChannelId }}` and iterates through `$json.errors`.
  - *Connections:* Input: `Is submission valid?` (False branch); Output: `Stop on invalid submission`.
  - *Edge Cases / Failure Types:* Slack API rate-limits or invalid token permissions.

- **Stop on invalid submission**
  - *Type & Role:* `n8n-nodes-base.stopAndError` — Execution interrupter.
  - *Configuration:* Halts processing pipeline and returns descriptive error arrays.
  - *Expressions:* `=Invalid new hire submission: {{ $('Validate new hire submission').first().json.errors.join('; ') }}`
  - *Connections:* Input: `Alert HR about invalid submission`; Output: None.
  - *Edge Cases / Failure Types:* Intentional termination point.

---

#### Block 1.3: Statutory Deadline Computation
- **Overview:** Queries existing tasks to prevent duplicate inserts, applies Japanese labour law calculation rules (social insurance, employment insurance, resident tax), adjusts deadlines to business days, and filters out already registered filing requirements.
- **Nodes Involved:**
  - `Read existing task rows`
  - `Build statutory filing tasks`
  - `Has new tasks?`
  - `Notify HR about duplicate submission`

##### Node Details:
- **Read existing task rows**
  - *Type & Role:* `n8n-nodes-base.googleSheets` — Database reader.
  - *Configuration:* Reads entire Google Sheet database tab containing active tasks.
  - *Expressions:* Document ID and Sheet GID derived from `Set configuration`.
  - *Connections:* Input: `Is submission valid?` (True branch); Output: `Build statutory filing tasks`.
  - *Edge Cases / Failure Types:* API timeouts or permission failures trigger error outputs routed to Block 1.7.

- **Build statutory filing tasks**
  - *Type & Role:* `n8n-nodes-base.code` — Business logic engine.
  - *Configuration:* Computes UTC-safe calendar dates, handles short-time worker rules (20-30 hours/week, wage thresholds), applies employment duration thresholds, calculates standard filing dates, skips holidays, and filters out pre-existing composite task keys.
  - *Expressions:* Aggregates config, employee form data, and existing sheet row parameters.
  - *Connections:* Input: `Read existing task rows`; Output: `Has new tasks?`.
  - *Edge Cases / Failure Types:* Malformed holiday date strings break business-day loop increments.

- **Has new tasks?**
  - *Type & Role:* `n8n-nodes-base.if` — Duplicate check gate.
  - *Configuration:* Checks if newly computed tasks array contains items to process.
  - *Expressions:* `={{ $json.hasNewTasks }}`
  - *Connections:* Input: `Build statutory filing tasks`; Output (True): `Write HR checklist with Gemini`, Output (False): `Notify HR about duplicate submission`.
  - *Edge Cases / Failure Types:* None.

- **Notify HR about duplicate submission**
  - *Type & Role:* `n8n-nodes-base.slack` — Notification dispatcher.
  - *Configuration:* Alerts HR channel regarding duplicate record submission attempts.
  - *Expressions:* Pulls employee metadata and skipped task counts.
  - *Connections:* Input: `Has new tasks?` (False branch); Output: None.
  - *Edge Cases / Failure Types:* Slack destination channel errors.

---

#### Block 1.4: AI-Powered Checklist Generation
- **Overview:** Formats structural task outputs into human-friendly operational checklists using Google Gemini, falling back to a deterministic string generator if API communication fails.
- **Nodes Involved:**
  - `Write HR checklist with Gemini`
  - `Gemini 2.5 Flash`
  - `Parse checklist JSON`
  - `Build fallback checklist`

##### Node Details:
- **Write HR checklist with Gemini**
  - *Type & Role:* `@n8n/n8n-nodes-langchain.chainLlm` — AI processing chain.
  - *Configuration:* System prompt configured to generate strict structured responses in target output languages without inventing external laws or dates.
  - *Expressions:* Injects dynamic employee data and serialized task JSON arrays.
  - *Connections:* Input: `Has new tasks?` (True branch); Output (Success): `Prepare task rows`, Output (Error): `Build fallback checklist`.
  - *Edge Cases / Failure Types:* AI hallucinates fields or breaks output schema constraints.

- **Gemini 2.5 Flash**
  - *Type & Role:* `@n8n/n8n-nodes-langchain.lmChatGoogleGemini` — LLM Model Provider.
  - *Configuration:* Temperature set to `0` for deterministic outputs using `models/gemini-2.5-flash`.
  - *Expressions:* None.
  - *Connections:* Input: Connected to `Write HR checklist with Gemini` via model link; Output: None.
  - *Edge Cases / Failure Types:* API key revocation, rate limits, or regional quota blockages.

- **Parse checklist JSON**
  - *Type & Role:* `@n8n/n8n-nodes-langchain.outputParserStructured` — Schema validator.
  - *Configuration:* Enforces strict JSON schema validation containing summary strings, item arrays, and caution warnings.
  - *Expressions:* None.
  - *Connections:* Input: Connected to LLM Chain; Output: Schema parser connection.
  - *Edge Cases / Failure Types:* Malformed model markdown wrappers cause parse exceptions.

- **Build fallback checklist**
  - *Type & Role:* `n8n-nodes-base.code` — Fallback error recovery node.
  - *Configuration:* Generates a safe fallback plain-text checklist array if the Gemini model invocation throws an error.
  - *Expressions:* Reads failure messages and basic task configurations.
  - *Connections:* Input: `Write HR checklist with Gemini` (Error output); Output: `Prepare task rows`.
  - *Edge Cases / Failure Types:* None.

---

#### Block 1.5: Data Persistence and Notification
- **Overview:** Aggregates AI checklist metadata with calculated filing tasks, appends rows to Google Sheets, and publishes formatted summaries to Slack.
- **Nodes Involved:**
  - `Prepare task rows`
  - `Append filing task rows`
  - `Post checklist to Slack`

##### Node Details:
- **Prepare task rows**
  - *Type & Role:* `n8n-nodes-base.code` — Data transformer.
  - *Configuration:* Merges checklist outputs with underlying task records, sets timestamps in JST format, and builds the master Slack message markdown payload.
  - *Expressions:* Combines data from `Build statutory filing tasks` and AI or fallback output nodes.
  - *Connections:* Input: `Write HR checklist with Gemini` or `Build fallback checklist`; Output: `Append filing task rows`.
  - *Edge Cases / Failure Types:* Missing AI summary keys result in undefined concatenation bugs.

- **Append filing task rows**
  - *Type & Role:* `n8n-nodes-base.googleSheets` — Database writer.
  - *Configuration:* Appends items row-by-row into the target sheet using explicit column mappings (`task_key`, `employee_id`, `due_date`, `status`, etc.).
  - *Expressions:* Maps field values from input items.
  - *Connections:* Input: `Prepare task rows`; Output (Success): `Post checklist to Slack`, Output (Error): `Format error message`.
  - *Edge Cases / Failure Types:* Schema mismatches or write permission errors.

- **Post checklist to Slack**
  - *Type & Role:* `n8n-nodes-base.slack` — Notification dispatcher.
  - *Configuration:* Publishes checklist content to the primary HR operations channel.
  - *Expressions:* `={{ $('Prepare task rows').first().json.slack_text }}`
  - *Connections:* Input: `Append filing task rows`; Output: None.
  - *Edge Cases / Failure Types:* Channel visibility restrictions.

---

#### Block 1.6: Deadline Monitoring & Reminders
- **Overview:** Executes daily sweeps across open tasks, classifies items by urgency relative to configured reminder windows, groups digest alerts, posts them to Slack, and updates reminder tracking dates.
- **Nodes Involved:**
  - `Read open filing tasks`
  - `Classify task urgency`
  - `Any urgent tasks?`
  - `No deadlines today`
  - `Group urgent tasks`
  - `Build reminder digest`
  - `Post deadline reminders`
  - `List reminded tasks`
  - `Record reminder date`

##### Node Details:
- **Read open filing tasks**
  - *Type & Role:* `n8n-nodes-base.googleSheets` — Database reader.
  - *Configuration:* Filters rows where status equals `Open`.
  - *Expressions:* Sheet IDs retrieved dynamically from configuration step.
  - *Connections:* Input: `Route by trigger source` (Daily check); Output (Success): `Classify task urgency`, Output (Error): `Format error message`.
  - *Edge Cases / Failure Types:* Read timeouts or network connection drops.

- **Classify task urgency**
  - *Type & Role:* `n8n-nodes-base.code` — Data classifier.
  - *Configuration:* Calculates date differences against today's JST date, drops already-reminded tasks for the current day, and flags items as `overdue`, `due_today`, or `due_soon`.
  - *Expressions:* Reads configuration `reminderDays` limits.
  - *Connections:* Input: `Read open filing tasks`; Output: `Any urgent tasks?`.
  - *Edge Cases / Failure Types:* Date parsing failures due to non-standard cell formatting.

- **Any urgent tasks?**
  - *Type & Role:* `n8n-nodes-base.if` — Conditional branch.
  - *Configuration:* Validates whether actionable tasks are present in the classified output array.
  - *Expressions:* `={{ !$json.noUrgentTasks }}`
  - *Connections:* Input: `Classify task urgency`; Output (True): `Group urgent tasks`, Output (False): `No deadlines today`.
  - *Edge Cases / Failure Types:* None.

- **No deadlines today**
  - *Type & Role:* `n8n-nodes-base.noOp` — Placeholder node.
  - *Configuration:* Terminates daily non-urgent flows cleanly without actions.
  - *Expressions:* None.
  - *Connections:* Input: `Any urgent tasks?` (False branch); Output: None.
  - *Edge Cases / Failure Types:* None.

- **Group urgent tasks**
  - *Type & Role:* `n8n-nodes-base.aggregate` — Data aggregator.
  - *Configuration:* Combines all items into a single array for digest compilation.
  - *Expressions:* None.
  - *Connections:* Input: `Any urgent tasks?` (True branch); Output: `Build reminder digest`.
  - *Edge Cases / Failure Types:* Large memory footprints if task counts grow exceptionally high.

- **Build reminder digest**
  - *Type & Role:* `n8n-nodes-base.code` — Markdown formatter.
  - *Configuration:* Structures grouped task lists into categorized emoji-prefixed markdown text blocks.
  - *Expressions:* Formats arrays into unified Slack text messages.
  - *Connections:* Input: `Group urgent tasks`; Output: `Post deadline reminders`.
  - *Edge Cases / Failure Types:* Empty task arrays if aggregation filters mismatch.

- **Post deadline reminders**
  - *Type & Role:* `n8n-nodes-base.slack` — Notification dispatcher.
  - *Configuration:* Sends the aggregated daily reminder digest to the Slack channel.
  - *Expressions:* `={{ $json.text }}`
  - *Connections:* Input: `Build reminder digest`; Output: `List reminded tasks`.
  - *Edge Cases / Failure Types:* Webhook payload limits or API timeouts.

- **List reminded tasks**
  - *Type & Role:* `n8n-nodes-base.code` — Array mapper.
  - *Configuration:* Restructures items to prepare individual update payloads containing current reminder dates.
  - *Expressions:* Pulls tasks from `Classify task urgency`.
  - *Connections:* Input: `Post deadline reminders`; Output: `Record reminder date`.
  - *Edge Cases / Failure Types:* None.

- **Record reminder date**
  - *Type & Role:* `n8n-nodes-base.googleSheets` — Database updater.
  - *Configuration:* Updates the `last_reminded` column matching rows by `task_key`.
  - *Expressions:* Matches task keys using explicit column definitions.
  - *Connections:* Input: `List reminded tasks`; Output (Success): None, Output (Error): `Format error message`.
  - *Edge Cases / Failure Types:* Row match failures if composite keys change format.

---

#### Block 1.7: Error Handling
- **Overview:** Intercepts runtime errors across data persistence steps, formats error summaries, and sends notifications to the designated operational Slack channel.
- **Nodes Involved:**
  - `Format error message`
  - `Alert HR about workflow error`

##### Node Details:
- **Format error message**
  - *Type & Role:* `n8n-nodes-base.code` — Error message normalizer.
  - *Configuration:* Parses upstream error payloads, extracts message properties, and compiles summary text blocks.
  - *Expressions:* Evaluates `$input.first().json.error` parameters.
  - *Connections:* Input Connected from Error Outputs of: `Read existing task rows`, `Append filing task rows`, `Read open filing tasks`, and `Record reminder date`; Output: `Alert HR about workflow error`.
  - *Edge Cases / Failure Types:* Unstructured error objects resulting in `[object Object]` strings.

- **Alert HR about workflow error**
  - *Type & Role:* `n8n-nodes-base.slack` — Alert dispatcher.
  - *Configuration:* Posts formatted error messages to the configured Slack notification channel.
  - *Expressions:* `={{ $json.text }}`
  - *Connections:* Input: `Format error message`; Output: None.
  - *Edge Cases / Failure Types:* Slack connectivity failures during incident alerts.

---

### 3. Summary Table

| Node Name | Node Type | Functional Role | Input Node(s) | Output Node(s) | Sticky Note |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Overview note** | `n8n-nodes-base.stickyNote` | Documentation placeholder | None | None | ## Track Japanese new hire insurance filing deadlines with Gemini, Google Sheets and Slack... |
| **Section 1 note** | `n8n-nodes-base.stickyNote` | Documentation placeholder | None | None | ## 1. Trigger and configure<br>A form submission or the 09:00 JST schedule starts the run... |
| **Section 2 note** | `n8n-nodes-base.stickyNote` | Documentation placeholder | None | None | ## 2. Validate the submission<br>Checks IDs, the hire date, hours, months, wage... |
| **Section 3 note** | `n8n-nodes-base.stickyNote` | Documentation placeholder | None | None | ## 3. Compute statutory deadlines<br>Applies the 5-day social insurance... |
| **Section 4 note** | `n8n-nodes-base.stickyNote` | Documentation placeholder | None | None | ## 4. Write the checklist with Gemini<br>Gemini turns the computed tasks into a friendly checklist... |
| **Section 5 note** | `n8n-nodes-base.stickyNote` | Documentation placeholder | None | None | ## 5. Save tasks and notify HR<br>One row per filing is appended to Google Sheets... |
| **Section 6 note** | `n8n-nodes-base.stickyNote` | Documentation placeholder | None | None | ## 6. Find due and overdue tasks<br>Reads open tasks and keeps those overdue... |
| **Section 7 note** | `n8n-nodes-base.stickyNote` | Documentation placeholder | None | None | ## 7. Remind HR and record it<br>Posts one grouped Slack digest, then writes today's date... |
| **Section 8 note** | `n8n-nodes-base.stickyNote` | Documentation placeholder | None | None | ## 8. Handle errors<br>Google Sheets failures from any branch are summarised and sent to Slack. |
| **Submit new hire details** | `n8n-nodes-base.formTrigger` | Intake form trigger | None | `Set configuration` | |
| **Run daily deadline check** | `n8n-nodes-base.scheduleTrigger` | Cron trigger | None | `Set configuration` | |
| **Set configuration** | `n8n-nodes-base.set` | Variable normalizer | `Submit new hire details`, `Run daily deadline check` | `Route by trigger source` | |
| **Route by trigger source** | `n8n-nodes-base.switch` | Conditional dispatcher | `Set configuration` | `Validate new hire submission`, `Read open filing tasks` | |
| **Validate new hire submission** | `n8n-nodes-base.code` | Input validation engine | `Route by trigger source` | `Is submission valid?` | |
| **Is submission valid?** | `n8n-nodes-base.if` | Validation router | `Validate new hire submission` | `Read existing task rows`, `Alert HR about invalid submission` | |
| **Alert HR about invalid submission** | `n8n-nodes-base.slack` | Slack notification | `Is submission valid?` | `Stop on invalid submission` | |
| **Stop on invalid submission** | `n8n-nodes-base.stopAndError` | Workflow termination | `Alert HR about invalid submission` | None | |
| **Read existing task rows** | `n8n-nodes-base.googleSheets` | Database reader | `Is submission valid?` | `Build statutory filing tasks`, `Format error message` | |
| **Build statutory filing tasks** | `n8n-nodes-base.code` | Business logic compiler | `Read existing task rows` | `Has new tasks?` | |
| **Has new tasks?** | `n8n-nodes-base.if` | Duplicate check router | `Build statutory filing tasks` | `Write HR checklist with Gemini`, `Notify HR about duplicate submission` | |
| **Notify HR about duplicate submission** | `n8n-nodes-base.slack` | Slack notification | `Has new tasks?` | None | |
| **Write HR checklist with Gemini** | `@n8n/n8n-nodes-langchain.chainLlm` | LLM text generator | `Has new tasks?` | `Prepare task rows`, `Build fallback checklist` | |
| **Gemini 2.5 Flash** | `@n8n/n8n-nodes-langchain.lmChatGoogleGemini` | Language model binding | Connected via AI Model Link | None | |
| **Parse checklist JSON** | `@n8n/n8n-nodes-langchain.outputParserStructured` | Output schema parser | Connected via AI Parser Link | None | |
| **Build fallback checklist** | `n8n-nodes-base.code` | Fallback generator | `Write HR checklist with Gemini` | `Prepare task rows` | |
| **Prepare task rows** | `n8n-nodes-base.code` | Data aggregator | `Write HR checklist with Gemini`, `Build fallback checklist` | `Append filing task rows` | |
| **Append filing task rows** | `n8n-nodes-base.googleSheets` | Database writer | `Prepare task rows` | `Post checklist to Slack`, `Format error message` | |
| **Post checklist to Slack** | `n8n-nodes-base.slack` | Slack notification | `Append filing task rows` | None | |
| **Read open filing tasks** | `n8n-nodes-base.googleSheets` | Database reader | `Route by trigger source` | `Classify task urgency`, `Format error message` | |
| **Classify task urgency** | `n8n-nodes-base.code` | Date classifier | `Read open filing tasks` | `Any urgent tasks?` | |
| **Any urgent tasks?** | `n8n-nodes-base.if` | Urgency router | `Classify task urgency` | `Group urgent tasks`, `No deadlines today` | |
| **No deadlines today** | `n8n-nodes-base.noOp` | No-op terminator | `Any urgent tasks?` | None | |
| **Group urgent tasks** | `n8n-nodes-base.aggregate` | Data aggregator | `Any urgent tasks?` | `Build reminder digest` | |
| **Build reminder digest** | `n8n-nodes-base.code` | Markdown formatting | `Group urgent tasks` | `Post deadline reminders` | |
| **Post deadline reminders** | `n8n-nodes-base.slack` | Slack notification | `Build reminder digest` | `List reminded tasks` | |
| **List reminded tasks** | `n8n-nodes-base.code` | Array mapper | `Post deadline reminders` | `Record reminder date` | |
| **Record reminder date** | `n8n-nodes-base.googleSheets` | Database updater | `List reminded tasks` | None, `Format error message` | |
| **Format error message** | `n8n-nodes-base.code` | Error normalizer | `Read existing task rows`, `Append filing task rows`, `Read open filing tasks`, `Record reminder date` | `Alert HR about workflow error` | |
| **Alert HR about workflow error** | `n8n-nodes-base.slack` | Slack notification | `Format error message` | None | |

---

### 4. Reproducing the Workflow from Scratch

Follow these sequential instructions to reconstruct the workflow manually:

1. **Create Entry Points:**
   - Add a `Form Trigger` (`Submit new hire details`) configured with fields for employee name, ID, hire date, employment type, weekly scheduled hours, expected months, contract renewal status, monthly wage, student status, dependents, and resident tax status.
   - Add a `Schedule Trigger` (`Run daily deadline check`) configured with an interval at hour `9` (JST).

2. **Add Configuration Node:**
   - Create a `Set` node (`Set configuration`). Define string assignments for `sheetId`, `tasksSheetGid`, `slackChannelId`, `holidays`, `outputLanguage` (`English`), and `runMode` (`={{ $('Run daily deadline check').isExecuted ? 'daily' : 'intake' }}`). Add numeric `reminderDays` (`2`) and boolean `largeEmployer` (`true`).
   - Connect both triggers to `Set configuration`.

3. **Configure Trigger Router:**
   - Add a `Switch` node (`Route by trigger source`) linked from `Set configuration`. Create two rules evaluating `={{ $json.runMode }}` against strings `intake` and `daily`.

4. **Build Submission Validation Branch:**
   - Add a `Code` node (`Validate new hire submission`) connected to output 0 of the switch. Populate it with validation and normalization logic checking ID formats, date patterns, and range limits.
   - Add an `If` node (`Is submission valid?`) checking `={{ $json.isValid }}`.
   - Add a `Slack` node (`Alert HR about invalid submission`) connected to the `false` branch to post error lists. Connect it to a `Stop and Error` node (`Stop on invalid submission`).

5. **Build Statutory Computation Branch:**
   - Add a `Google Sheets` node (`Read existing task rows`) connected to the `true` branch of `Is submission valid?`, configured to read from the target spreadsheet tab. Set the error route to connect to `Format error message`.
   - Add a `Code` node (`Build statutory filing tasks`) to compute due dates, evaluate Japanese labour compliance rules, and filter out existing task keys.
   - Add an `If` node (`Has new tasks?`) checking `={{ $json.hasNewTasks }}`.
   - Add a `Slack` node (`Notify HR about duplicate submission`) to the `false` branch.

6. **Implement AI Checklist Generation:**
   - Add an OpenAI/Google LangChain LLM Chain node (`Write HR checklist with Gemini`) connected to the `true` branch of `Has new tasks?`.
   - Bind a `Google Gemini Chat Model` (`Gemini 2.5 Flash`) configured to use `models/gemini-2.5-flash` with a temperature of `0`.
   - Bind a `Structured Output Parser` (`Parse checklist JSON`) configured with a JSON schema defining `summary`, `checklist` array (`task_type`, `line`), and `caution` properties.
   - Add a `Code` node (`Build fallback checklist`) linked from the error output of `Write HR checklist with Gemini`.

7. **Add Persistence and Notification Steps:**
   - Add a `Code` node (`Prepare task rows`) fed by both `Write HR checklist with Gemini` and `Build fallback checklist` to assemble the payload data.
   - Add a `Google Sheets` node (`Append filing task rows`) configured to append rows using explicit column mappings. Route errors to `Format error message`.
   - Add a `Slack` node (`Post checklist to Slack`) connected to output the compiled checklist text.

8. **Build Deadline Monitoring Branch (Daily Routine):**
   - Add a `Google Sheets` node (`Read open filing tasks`) connected to output 1 of `Route by trigger source`, filtering rows where `status` equals `Open`. Route errors to `Format error message`.
   - Add a `Code` node (`Classify task urgency`) to evaluate due intervals.
   - Add an `If` node (`Any urgent tasks?`) checking `={{ !$json.noUrgentTasks }}`. Route the `false` branch to a `No Operation` node (`No deadlines today`).
   - Add an `Aggregate` node (`Group urgent tasks`) connected to the `true` branch.
   - Add a `Code` node (`Build reminder digest`) to format markdown alert digests.
   - Add a `Slack` node (`Post deadline reminders`) to post the digest.
   - Add a `Code` node (`List reminded tasks`) and a `Google Sheets` node (`Record reminder date`) configured to update `last_reminded` matching on `task_key`. Route database errors to `Format error message`.

9. **Construct Error Handler:**
   - Add a `Code` node (`Format error message`) collecting error branches from all Google Sheets interactions.
   - Add a `Slack` node (`Alert HR about workflow error`) to deliver operations alerts.

10. **Credentials Setup:**
    - Configure valid credentials for **Google Sheets OAuth2 / Service Account**, **Slack Bot API**, and **Google Gemini API Key**.

---

### 5. General Notes & Resources

| Note Content | Context or Link |
| :--- | :--- |
| **Legal Disclaimer** | Not legal advice; confirm statutory filing practices with your labour and social security attorney (*sharoushi*). |
| **Target Audience** | HR and payroll teams at Japanese companies onboarding staff without dedicated enterprise labour-filing integrations. |