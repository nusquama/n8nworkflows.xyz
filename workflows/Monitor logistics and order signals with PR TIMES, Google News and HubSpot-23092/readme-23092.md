Monitor logistics and order signals with PR TIMES, Google News and HubSpot

https://n8nworkflows.xyz/workflows/monitor-logistics-and-order-signals-with-pr-times--google-news-and-hubspot-23092


# Monitor logistics and order signals with PR TIMES, Google News and HubSpot

### 1. Workflow Overview

This workflow automates the detection and validation of B2B buying signals from Japanese press releases (via the PR TIMES RSS feed), cross-references them against internal target accounts stored in n8n Data Tables, alerts account owners when a match occurs, and logs all processed signals. Additionally, it features a scheduled daily digest run at 17:30 on weekdays to compile and email a summary of all signals detected during the day.

The logical execution paths are divided into the following blocks:
- **1.1 Sample Account Initialization:** Manually seeds testing accounts into the target database.
- **1.2 Entry Points & Global Configuration:** Handles the dual execution routes (RSS polling every 30 minutes or daily schedule at 17:30) and centralizes execution settings.
- **1.3 AI Screening & Batching:** Collects raw RSS items, formats them into a compact payload, and uses OpenAI to screen for high-potential buying signals.
- **1.4 AI Verification & Source Validation:** Splits the screening results, attaches the original text, and passes each candidate through a strict secondary AI verification pass combined with code-level quote verification.
- **1.5 CRM Matching, Alerting & Logging:** Matches verified signals against target accounts, emails alerts for existing accounts, and commits all event records to a persistent log table.
- **1.6 Daily Summary Digest:** Retrieves daily logs on a schedule, categorizes existing accounts versus new leads, and compiles an HTML email digest.

---

### 2. Block-by-Block Analysis

#### 1.1 Sample Account Initialization
- **Overview:** Initializes fictional records inside the target accounts data table to allow developers to test account matching logic.
- **Nodes Involved:** 
  - `Load Sample Accounts (Run Once)` (`n8n-nodes-base.manualTrigger`)
  - `Build Sample Target Accounts` (`n8n-nodes-base.code`)
  - `Insert Sample Target Accounts` (`n8n-nodes-base.dataTable`)
- **Node Details:**
  - `Load Sample Accounts (Run Once)`
    - *Type & Role:* Manual trigger node used exclusively to execute the initialization script on demand.
    - *Input/Output:* Output connects to `Build Sample Target Accounts`.
  - `Build Sample Target Accounts`
    - *Type & Role:* Code node (JavaScript, `runOnceForAllItems`) generating an array of mock company objects with properties `company_name`, `match_name`, `owner_email`, and `segment`.
    - *Input/Output:* Input from manual trigger; output to `Insert Sample Target Accounts`.
  - `Insert Sample Target Accounts`
    - *Type & Role:* Data Table node configured to insert rows into the `target_accounts` table using automatic field mapping.
    - *Input/Output:* Input from code block; terminates this initialization branch.

---

#### 1.2 Entry Points & Global Configuration
- **Overview:** Manages workflow entry points (RSS feed trigger or daily schedule trigger), applies global operational parameters, and branches execution flow based on the active trigger.
- **Nodes Involved:**
  - `New Press Releases (RSS)` (`n8n-nodes-base.rssFeedReadTrigger`)
  - `Daily Digest at 17:30` (`n8n-nodes-base.scheduleTrigger`)
  - `Workflow Settings` (`n8n-nodes-base.set`)
  - `Is Digest Run?` (`n8n-nodes-base.if`)
- **Node Details:**
  - `New Press Releases (RSS)`
    - *Type & Role:* RSS feed read trigger polling `https://prtimes.jp/index.rdf` every 30 minutes.
    - *Input/Output:* Connects downstream to `Workflow Settings`.
  - `Daily Digest at 17:30`
    - *Type & Role:* Schedule trigger operating via cron expression `30 17 * * 1-5` (weekdays at 17:30 JST).
    - *Input/Output:* Connects downstream to `Workflow Settings`.
  - `Workflow Settings`
    - *Type & Role:* Set node defining global workflow variables such as `targetOffering`, `outputLanguage`, `testMode`, `minFitScore`, `maxSignalsPerRun`, and timezone configurations.
    - *Input/Output:* Input from either trigger node; output routes to `Is Digest Run?`.
  - `Is Digest Run?`
    - *Type & Role:* IF condition evaluating whether the execution originated from the `Daily Digest at 17:30` trigger (`={{ $('Daily Digest at 17:30').isExecuted }}`).
    - *Input/Output:* Routes `true` branch to `Get Signal Log` and `false` branch to `Prepare Release Records`.

---

#### 1.3 AI Screening & Batching
- **Overview:** Gathers raw incoming RSS records, normalizes their structure, aggregates them into a single payload, and passes them to an LLM to extract high-value business signals.
- **Nodes Involved:**
  - `Prepare Release Records` (`n8n-nodes-base.code`)
  - `Combine New Releases` (`n8n-nodes-base.aggregate`)
  - `Screen Releases for Buying Signals` (`@n8n/n8n-nodes-langchain.openAi`)
- **Node Details:**
  - `Prepare Release Records`
    - *Type & Role:* Code node processing raw RSS items, extracting publishers via title regex patterns, stripping metadata tags, and truncating text descriptions to 600 characters.
    - *Input/Output:* Input from `Is Digest Run?` (`false` branch); output connects to `Combine New Releases`.
  - `Combine New Releases`
    - *Type & Role:* Aggregate node combining all processed release items into a single array under the `releases` destination field.
    - *Input/Output:* Input from `Prepare Release Records`; output connects to `Screen Releases for Buying Signals`.
  - `Screen Releases for Buying Signals`
    - *Type & Role:* OpenAI language model node using `gpt-4o-mini` with structured JSON output enabled. Evaluates the batch against target offerings and signals categories (`new_logistics_site`, `b2b_or_wholesale_launch`, etc.).
    - *Configuration:* Temperature set to `0.2`; references variables from `Workflow Settings` (e.g., `targetOffering`, `outputLanguage`, `maxSignalsPerRun`).
    - *Input/Output:* Input from `Combine New Releases`; output connects to `Split Candidate Signals`.
    - *Potential Failures:* OpenAI rate limits, token length limits on large RSS batches, or malformed JSON output.

---

#### 1.4 AI Verification & Source Validation
- **Overview:** Deconstructs the AI's aggregated signal output, maps each candidate back to its original source record, performs strict contextual validation, and verifies verbatim quote presence via code logic.
- **Nodes Involved:**
  - `Split Candidate Signals` (`n8n-nodes-base.splitOut`)
  - `Attach Source Text` (`n8n-nodes-base.code`)
  - `Verify Signal Against Release` (`@n8n/n8n-nodes-langchain.openAi`)
  - `Keep Verified Signals` (`n8n-nodes-base.code`)
- **Node Details:**
  - `Split Candidate Signals`
    - *Type & Role:* Split Out node breaking down the array returned by OpenAI (`message.content.signals`) into individual items.
    - *Input/Output:* Input from OpenAI screening node; output connects to `Attach Source Text`.
  - `Attach Source Text`
    - *Type & Role:* Code node mapping each individual candidate signal back to its raw release counterpart by matching IDs against the aggregated release store.
    - *Input/Output:* Input from `Split Candidate Signals`; output connects to `Verify Signal Against Release`.
  - `Verify Signal Against Release`
    - *Type & Role:* OpenAI language model node (`gpt-4o-mini`) acting as a strict secondary reviewer to confirm publisher accuracy, verify signal classification, and check relevance scores.
    - *Input/Output:* Input from `Attach Source Text`; output connects to `Keep Verified Signals`.
  - `Keep Verified Signals`
    - *Type & Role:* Code node executing normalization (`NFKC` Unicode normalization, whitespace stripping) to verify that `evidence_quote` exists word-for-word in the original text and filters out items falling below `minFitScore`.
    - *Input/Output:* Input from verification AI; output connects to `Get Target Accounts`.

---

#### 1.5 CRM Matching, Alerting & Logging
- **Overview:** Retrieves target enterprise accounts from internal tables, matches detected signals using fuzzy short-name logic, triggers email notifications for existing accounts, and commits every signal event to the audit log.
- **Nodes Involved:**
  - `Get Target Accounts` (`n8n-nodes-base.dataTable`)
  - `Match Account` (`n8n-nodes-base.code`)
  - `Existing Target Account?` (`n8n-nodes-base.if`)
  - `Alert Account Owner` (`n8n-nodes-base.gmail`)
  - `Build Signal Log Row` (`n8n-nodes-base.set`)
  - `Save Signal to Log` (`n8n-nodes-base.dataTable`)
- **Node Details:**
  - `Get Target Accounts`
    - *Type & Role:* Data Table node configured to fetch all rows from the `target_accounts` table (`executeOnce: true`).
    - *Input/Output:* Input from `Keep Verified Signals`; output connects to `Match Account`.
  - `Match Account`
    - *Type & Role:* Code node performing normalized fuzzy string matching between signal `match_name` values and internal target records, setting account statuses (`existing_account` vs `new_lead`) and resolving alert recipients based on `testMode`.
    - *Input/Output:* Input combines data streams from `Get Target Accounts` and `Keep Verified Signals`; output connects to `Existing Target Account?`.
  - `Existing Target Account?`
    - *Type & Role:* IF condition node evaluating whether `account_status === 'existing_account'`.
    - *Input/Output:* 
      - True branch connects to `Alert Account Owner`.
      - False branch bypasses the email notification and connects directly to `Build Signal Log Row`.
  - `Alert Account Owner`
    - *Type & Role:* Gmail integration node sending an HTML-formatted notification email containing signal details, evidence quotes, and source links to the designated account owner or test recipient.
    - *Input/Output:* Input from `Existing Target Account?` (true branch); output connects to `Build Signal Log Row`.
  - `Build Signal Log Row`
    - *Type & Role:* Set node organizing properties (`detected_at`, `company_name`, `signal_type`, `fit_score`, `title`, `url`, `evidence_quote`, `reason`, `account_status`, `owner_email`) for persistence.
    - *Input/Output:* Inputs received from either `Alert Account Owner` or directly from the false branch of `Existing Target Account?`; output connects to `Save to Signal Log`.
  - `Save to Signal Log`
    - *Type & Role:* Data Table node performing a row insert operation into the `signal_log` table.
    - *Input/Output:* Input from `Build Signal Log Row`; terminates this execution branch.

---

#### 1.6 Daily Summary Digest
- **Overview:** Executes during weekday evening runs to compile all signals logged during the current day, categorizes them into existing accounts versus new leads, and dispatches a comprehensive HTML summary email.
- **Nodes Involved:**
  - `Get Signal Log` (`n8n-nodes-base.dataTable`)
  - `Build Daily Digest` (`n8n-nodes-base.code`)
  - `Send Daily Digest` (`n8n-nodes-base.gmail`)
- **Node Details:**
  - `Get Signal Log`
    - *Type & Role:* Data Table node retrieving all records from the `signal_log` table (`executeOnce: true`).
    - *Input/Output:* Input from `Is Digest Run?` (true branch); output connects to `Build Daily Digest`.
  - `Build Daily Digest`
    - *Type & Role:* Code node filtering log items matching the current date using configured timezone offsets, sorting by fit score, escaping HTML special characters, and formatting categorized HTML tables.
    - *Input/Output:* Input from `Get Signal Log`; output connects to `Send Daily Digest`.
  - `Send Daily Digest`
    - *Type & Role:* Gmail integration node dispatching the compiled HTML summary email to the designated recipient or test address.
    - *Input/Output:* Input from `Build Daily Digest`; terminates the daily digest execution flow.

---

### 3. Summary Table

| Node Name | Node Type | Functional Role | Input Node(s) | Output Node(s) | Sticky Note |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Overview | `n8n-nodes-base.stickyNote` | Documentation placeholder | None | None | Detect buying signals in press releases with AI screening and AI verification... |
| Sticky Note 1 | `n8n-nodes-base.stickyNote` | Section instruction note | None | None | ## 1. Load sample target accounts (optional)... |
| Sticky Note 2 | `n8n-nodes-base.stickyNote` | Section instruction note | None | None | ## 2. Start... |
| Sticky Note 3 | `n8n-nodes-base.stickyNote` | Section instruction note | None | None | ## 3. Screen all new releases at once... |
| Sticky Note 4 | `n8n-nodes-base.stickyNote` | Section instruction note | None | None | ## 4. Verify each signal against the source... |
| Sticky Note 5 | `n8n-nodes-base.stickyNote` | Section instruction note | None | None | ## 5. Match, alert and log... |
| Sticky Note 6 | `n8n-nodes-base.stickyNote` | Section instruction note | None | None | ## 6. Daily digest... |
| Load Sample Accounts (Run Once) | `n8n-nodes-base.manualTrigger` | Manual test trigger | None | Build Sample Target Accounts | ## 1. Load sample target accounts (optional)... |
| Build Sample Target Accounts | `n8n-nodes-base.code` | Generates mock target accounts | Load Sample Accounts (Run Once) | Insert Sample Target Accounts | ## 1. Load sample target accounts (optional)... |
| Insert Sample Target Accounts | `n8n-nodes-base.dataTable` | Populates mock target accounts table | Build Sample Target Accounts | None | ## 1. Load sample target accounts (optional)... |
| New Press Releases (RSS) | `n8n-nodes-base.rssFeedReadTrigger` | Polls press release RSS feed | None | Workflow Settings | ## 2. Start... |
| Daily Digest at 17:30 | `n8n-nodes-base.scheduleTrigger` | Cron schedule trigger for digests | None | Workflow Settings | ## 2. Start... |
| Workflow Settings | `n8n-nodes-base.set` | Centralizes workflow configuration | New Press Releases (RSS), Daily Digest at 17:30 | Is Digest Run? | ## 2. Start... |
| Is Digest Run? | `n8n-nodes-base.if` | Routes execution based on trigger | Workflow Settings | Get Signal Log, Prepare Release Records | ## 2. Start... |
| Prepare Release Records | `n8n-nodes-base.code` | Formats and cleans raw RSS items | Is Digest Run? | Combine New Releases | ## 3. Screen all new releases at once... |
| Combine New Releases | `n8n-nodes-base.aggregate` | Bundles releases into single array | Prepare Release Records | Screen Releases for Buying Signals | ## 3. Screen all new releases at once... |
| Screen Releases for Buying Signals | `@n8n/n8n-nodes-langchain.openAi` | LLM screening pass for signals | Combine New Releases | Split Candidate Signals | ## 3. Screen all new releases at once... |
| Split Candidate Signals | `n8n-nodes-base.splitOut` | Flattens AI signal list | Screen Releases for Buying Signals | Attach Source Text | ## 4. Verify each signal against the source... |
| Attach Source Text | `n8n-nodes-base.code` | Merges candidate signals with raw items | Split Candidate Signals | Verify Signal Against Release | ## 4. Verify each signal against the source... |
| Verify Signal Against Release | `@n8n/n8n-nodes-langchain.openAi` | Strict LLM verification pass | Attach Source Text | Keep Verified Signals | ## 4. Verify each signal against the source... |
| Keep Verified Signals | `n8n-nodes-base.code` | Verifies exact quotes and score filters | Verify Signal Against Release | Get Target Accounts | ## 4. Verify each signal against the source... |
| Get Target Accounts | `n8n-nodes-base.dataTable` | Fetches target account records | Keep Verified Signals | Match Account | ## 5. Match, alert and log... |
| Match Account | `n8n-nodes-base.code` | Performs fuzzy matching against accounts | Get Target Accounts | Existing Target Account? | ## 5. Match, alert and log... |
| Existing Target Account? | `n8n-nodes-base.if` | Checks if match is existing account | Match Account | Alert Account Owner, Build Signal Log Row | ## 5. Match, alert and log... |
| Alert Account Owner | `n8n-nodes-base.gmail` | Sends email alert for matched accounts | Existing Target Account? | Build Signal Log Row | ## 5. Match, alert and log... |
| Build Signal Log Row | `n8n-nodes-base.set` | Structures record for audit logging | Existing Target Account?, Alert Account Owner | Save to Signal Log | ## 5. Match, alert and log... |
| Save to Signal Log | `n8n-nodes-base.dataTable` | Saves signal record to audit table | Build Signal Log Row | None | ## 5. Match, alert and log... |
| Get Signal Log | `n8n-nodes-base.dataTable` | Retrieves audit log records | Is Digest Run? | Build Daily Digest | ## 6. Daily digest... |
| Build Daily Digest | `n8n-nodes-base.code` | Formats daily HTML digest email | Get Signal Log | Send Daily Digest | ## 6. Daily digest... |
| Send Daily Digest | `n8n-nodes-base.gmail` | Sends daily summary email | Build Daily Digest | None | ## 6. Daily digest... |

---

### 4. Reproducing the Workflow from Scratch

1. **Create Data Tables:**
   - Create a Data Table named `target_accounts` with columns: `company_name`, `match_name`, `owner_email`, and `segment`.
   - Create a Data Table named `signal_log` with columns: `detected_at`, `company_name`, `signal_type`, `fit_score`, `title`, `url`, `evidence_quote`, `reason`, `account_status`, and `owner_email`.

2. **Set Up Sample Data Loader:**
   - Add a **Manual Trigger** node (`Load Sample Accounts (Run Once)`).
   - Add a **Code** node (`Build Sample Target Accounts`) and paste the array-mapping JavaScript snippet containing fictional accounts.
   - Add a **Data Table** node (`Insert Sample Target Accounts`), set resource to `row`, operation to `insert`, and target table to `target_accounts`. Connect the manual trigger through the code node into this table insertion node and execute it once.

3. **Configure Entry Triggers & Settings:**
   - Add an **RSS Feed Read Trigger** (`New Press Releases (RSS)`) with feed URL `https://prtimes.jp/index.rdf` and polling interval set to every 30 minutes.
   - Add a **Schedule Trigger** (`Daily Digest at 17:30`) configured with cron expression `30 17 * * 1-5`.
   - Add a **Set** node (`Workflow Settings`) defining global workflow parameters (`targetOffering`, `outputLanguage`, `testMode`, `minFitScore`, etc.). Connect both triggers into this node.
   - Add an **IF** node (`Is Digest Run?`) evaluating `={{ $('Daily Digest at 17:30').isExecuted }}`. Connect `Workflow Settings` into this node.

4. **Build the Screening Pipeline:**
   - Connect the `false` output of `Is Digest Run?` to a **Code** node (`Prepare Release Records`) that cleans feed descriptions and extracts publishers.
   - Connect to an **Aggregate** node (`Combine New Releases`) set to aggregate all item data into a destination field named `releases`.
   - Connect to an **OpenAI** node (`Screen Releases for Buying Signals`) using model `gpt-4o-mini`, setting temperature to `0.2`, enabling JSON output, and utilizing system instructions referencing the target offering and categories.

5. **Build the Verification Pipeline:**
   - Connect the OpenAI screener to a **Split Out** node (`Split Candidate Signals`) targeting field `message.content.signals`.
   - Connect to a **Code** node (`Attach Source Text`) to re-attach source release payloads.
   - Connect to an **OpenAI** node (`Verify Signal Against Release`) using model `gpt-4o-mini` with strict verification prompts.
   - Connect to a **Code** node (`Keep Verified Signals`) to validate exact quote inclusion and filter against `minFitScore`.

6. **Build Matching, Alerting & Logging:**
   - Add a **Data Table** node (`Get Target Accounts`) configured to fetch all rows from `target_accounts` with `executeOnce` enabled. Connect `Keep Verified Signals` into this node.
   - Add a **Code** node (`Match Account`) implementing normalized fuzzy matching against target names.
   - Add an **IF** node (`Existing Target Account?`) checking `={{ $json.account_status === 'existing_account' }}`.
   - Connect the `true` branch to a **Gmail** node (`Alert Account Owner`) configured for HTML message output.
   - Route both the email output and the `false` branch of the IF node into a **Set** node (`Build Signal Log Row`) mapping output parameters.
   - Connect to a **Data Table** node (`Save to Signal Log`) set to insert rows into `signal_log`.

7. **Build the Daily Digest Pipeline:**
   - Connect the `true` output of `Is Digest Run?` to a **Data Table** node (`Get Signal Log`) set to fetch all rows with `executeOnce` enabled.
   - Connect to a **Code** node (`Build Daily Digest`) to filter and format daily logs into HTML tables.
   - Connect to a **Gmail** node (`Send Daily Digest`) to dispatch the summary email.

---

### 5. General Notes & Resources

| Note Content | Context or Link |
| :--- | :--- |
| Target audience: B2B sales teams selling order management, warehouse, or cloud ERP software. | Functional Use Case |
| Requires active OpenAI API credentials and Gmail OAuth2/App credentials configured within n8n. | Credential Prerequisites |
| Keep `testMode` enabled in `Workflow Settings` during initial testing to redirect alerts to your test email address. | Operational Configuration |