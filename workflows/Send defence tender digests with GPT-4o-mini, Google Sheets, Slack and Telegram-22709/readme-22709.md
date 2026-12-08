Send defence tender digests with GPT-4o-mini, Google Sheets, Slack and Telegram

https://n8nworkflows.xyz/workflows/send-defence-tender-digests-with-gpt-4o-mini--google-sheets--slack-and-telegram-22709


# Send defence tender digests with GPT-4o-mini, Google Sheets, Slack and Telegram

### 1. Workflow Overview

This workflow automates the daily discovery, evaluation, notification, and logging of defense and public sector undertaking (DPSU) tenders. It is designed for small manufacturers, engineering firms, and MSMEs that supply defense shipyards, ordnance units, and procurement boards. 

The process runs daily at 9:00 AM, scrapes listings from target portals, deduplicates records against historical logs, evaluates relevance using custom keyword matching and OpenAI (GPT-4o-mini) fit scoring, and distributes a ranked digest via Telegram, Slack, and Gmail. It also features deadline-change detection, closing-soon reminders, and portal health monitoring.

The system's logic is divided into the following functional blocks:
- **1.1 Input Reception & Configuration:** Triggers daily and initializes global configuration variables.
- **1.2 Portal Scraping & Parsing:** Fetches and parses HTML listing pages from Mazagon Dock and the Defence Procurement portal.
- **1.3 Data Combination, Deduplication & Logging Check:** Merges sources, removes run-level duplicates, and reads historical log data from Google Sheets.
- **1.4 Portal Health Check:** Evaluates scraper stability and issues alerts if page structures fail.
- **1.5 Filtering, Scoring & AI Processing:** Filters out closed/already processed tenders, handles deadline extensions, scores keyword matches, and calls OpenAI to summarize and grade each tender.
- **1.6 Digest Compilation & Multi-Channel Delivery:** Formats the final output into character-limited chunks and a structured HTML email, then dispatches them to Telegram, Slack, and Gmail.
- **1.7 Record Persistence (Logging):** Updates Google Sheets with new or updated tender records.
- **1.8 Closing-Soon Reminders:** Queries historical logs for impending deadlines, sends alerts, and marks items as reminded.

---

### 2. Block-by-Block Analysis

#### 2.1 Input Reception & Configuration
- **Overview:** Initiates the automation on a fixed daily schedule and defines a centralized configuration object containing portal URLs, notification targets, and business evaluation criteria.
- **Nodes Involved:** `Daily Trigger - 9 AM1`, `Config1`
- **Node Details:**
  - **Daily Trigger - 9 AM1**
    - *Type:* `n8n-nodes-base.scheduleTrigger`
    - *Role:* Cron-based workflow entry point.
    - *Configuration:* Runs daily at `0 9 * * *`.
    - *Outputs:* Triggers `Config1`.
  - **Config1**
    - *Type:* `n8n-nodes-base.code`
    - *Role:* Central configuration repository.
    - *Configuration:* Custom JavaScript object returning portals, notification IDs (`telegramChatId`, `slackChannelId`, `emailTo`), thresholds (`maxPerPortal`, `maxInDigest`, `reminderHours`), keywords, exclusions, and the `businessProfile`.
    - *Outputs:* Feeds portal fetch nodes and the reminder log reader.

#### 2.2 Portal Scraping & Parsing
- **Overview:** Fetches HTML content from two defense procurement websites, extracts tender metadata (title, reference number, closing date, link), and limits the volume of items per run.
- **Nodes Involved:** `Fetch Mazagon Dock Portal1`, `Parse Mazagon Dock Tenders1`, `Limit Mazagon Tenders1`, `Fetch Defence Procurement Portal1`, `Parse Defence Procurement Tenders1`, `Limit Defence Portal Tenders1`
- **Node Details:**
  - **Fetch Mazagon Dock Portal1** / **Fetch Defence Procurement Portal1**
    - *Type:* `n8n-nodes-base.httpRequest`
    - *Role:* Downloads raw HTML markup from target URLs.
    - *Configuration:* Uses dynamic URLs from `Config1`. Configured with a 30-second timeout, 3 retries with 5s backoff, User-Agent header override, and `continueOnFail: true` to prevent workflow crashes on network drops.
    - *Outputs:* Passes raw body text to parsing nodes.
  - **Parse Mazagon Dock Tenders1** / **Parse Defence Procurement Tenders1**
    - *Type:* `n8n-nodes-base.code`
    - *Role:* Extracts table rows (`<tr>`) corresponding to latest tenders using regular expressions and string manipulation, normalizing relative links against the base URL origin.
    - *Configuration:* Custom JavaScript regex parser. Throws descriptive errors if the heading `Latest Tenders` is missing or yields zero rows (`continueRegularOutput` enabled).
    - *Outputs:* Outputs structured tender objects to corresponding limit nodes.
  - **Limit Mazagon Tenders1** / **Limit Defence Portal Tenders1**
    - *Type:* `n8n-nodes-base.limit`
    - *Role:* Restricts the number of processed tenders per portal based on the `maxPerPortal` configuration.
    - *Configuration:* Max items set to `={{ $('Config1').first().json.maxPerPortal }}`.
    - *Outputs:* Feeds into `Combine Sources1`.

#### 2.3 Data Combination, Deduplication & Logging Check
- **Overview:** Merges listings from both portals, eliminates duplicates within the current execution batch, and loads historical records from Google Sheets.
- **Nodes Involved:** `Combine Sources1`, `Dedupe This Run1`, `Read Tender Log1`
- **Node Details:**
  - **Combine Sources1**
    - *Type:* `n8n-nodes-base.merge`
    - *Role:* Merges multi-source inputs into a single stream.
    - *Configuration:* Mode set to combine inputs from Mazagon and Defence portals.
    - *Outputs:* Passes combined array to `Dedupe This Run1` and `Check Source Health1`.
  - **Dedupe This Run1**
    - *Type:* `n8n-nodes-base.code`
    - *Role:* Ensures each distinct tender reference number and title combination appears only once per execution run.
    - *Configuration:* Custom JavaScript Set-based filter.
    - *Outputs:* Passes unique items to `Read Tender Log1`.
  - **Read Tender Log1**
    - *Type:* `n8n-nodes-base.googleSheets`
    - *Role:* Retrieves existing records from the tracking spreadsheet to check against historical entries.
    - *Configuration:* Operation: `get` (or read all rows), target document ID placeholder (`REPLACE_WITH_GOOGLE_SHEET_ID`), sheet name `Defence Tenders Log`, executed once with `alwaysOutputData: true`.
    - *Outputs:* Passes historical rows to `Filter & Score1`.

#### 2.4 Portal Health Check
- **Overview:** Evaluates whether downstream parsing nodes encountered errors, posting warnings to Slack if any parser fails or experiences layout disruption.
- **Nodes Involved:** `Check Source Health1`, `Slack - Source Warning1`
- **Node Details:**
  - **Check Source Health1**
    - *Type:* `n8n-nodes-base.code`
    - *Role:* Inspects execution states of `Parse Mazagon Dock Tenders1` and `Parse Defence Procurement Tenders1` for errors.
    - *Configuration:* JavaScript error catcher checking `.json.error` properties.
    - *Outputs:* Triggers `Slack - Source Warning1` if scraping failures are detected.
  - **Slack - Source Warning1**
    - *Type:* `n8n-nodes-base.slack`
    - *Role:* Sends a warning alert to the designated Slack channel.
    - *Configuration:* Channel ID from `Config1`, text populated by the health check output.

#### 2.5 Filtering, Scoring & AI Processing
- **Overview:** Filters out closed tenders and already-processed items (unless deadline dates changed), scores remaining items against target keywords, and calls OpenAI to summarize and assess business fit.
- **Nodes Involved:** `Filter & Score1`, `Summarize Tender1`, `OpenAI Chat Model1`, `Parse AI Result1`
- **Node Details:**
  - **Filter & Score1**
    - *Type:* `n8n-nodes-base.code`
    - *Role:* Business logic filter handling chronological expiration, historical deduplication, deadline extension identification, and preliminary keyword scoring.
    - *Configuration:* JavaScript evaluation block. Calculates time deltas, checks `excludeKeywords`, matches whole-word `keywords`, assigns initial scores, and sorts by score and closing time.
    - *Outputs:* Passes filtered/scored items to `Summarize Tender1`.
  - **Summarize Tender1**
    - *Type:* `@n8n/n8n-nodes-langchain.chainLlm`
    - *Role:* AI-driven summarization and classification node using LangChain.
    - *Configuration:* System and user prompts supplied with tender JSON and business profile parameters. Enforces strict JSON output containing `summary`, `category`, `fit` (1-5), `action` (bid/watch/skip), and `reason`. Temperature set to `0.3`.
    - *Outputs:* Passes raw text output to `Parse AI Result1`.
  - **OpenAI Chat Model1**
    - *Type:* `@n8n/n8n-nodes-langchain.lmChatOpenAi`
    - *Role:* Language model provider integration.
    - *Configuration:* Model set to `gpt-4o-mini`. Connected via AI language model wire to `Summarize Tender1`.
  - **Parse AI Result1**
    - *Type:* `n8n-nodes-base.code`
    - *Role:* Parses JSON responses from the LLM, validates categorical values, computes final combined ranking scores, and sorts items.
    - *Configuration:* JavaScript parser with try-catch block to handle malformed LLM outputs safely.
    - *Outputs:* Feeds `Build Digest Message1` and `Build Log Rows1`.

#### 2.6 Digest Compilation & Multi-Channel Delivery
- **Overview:** Compiles ranked tenders into formatted text blocks, splits them into platform-specific length constraints, generates an HTML email version, and dispatches them across communication channels.
- **Nodes Involved:** `Build Digest Message1`, `Split Digest Chunks1`, `Telegram - Send Alert1`, `Slack - Send Alert1`, `Build Email HTML1`, `Email Digest1`
- **Node Details:**
  - **Build Digest Message1**
    - *Type:* `n8n-nodes-base.code`
    - *Role:* Assembles aggregate digest metadata, summary lines, status indicators, and chunk arrays.
    - *Configuration:* JavaScript builder enforcing maximum character length constraints for messenger splitting.
    - *Outputs:* Splits into `Split Digest Chunks1` and `Build Email HTML1`.
  - **Split Digest Chunks1**
    - *Type:* `n8n-nodes-base.splitOut`
    - *Role:* Separates long message arrays into individual item chunks for reliable messaging delivery.
    - *Configuration:* Destination field name set to `chunk`.
    - *Outputs:* Feeds `Telegram - Send Alert1` and `Slack - Send Alert1`.
  - **Telegram - Send Alert1** / **Slack - Send Alert1**
    - *Type:* `n8n-nodes-base.telegram` / `n8n-nodes-base.slack`
    - *Role:* Delivers digest chunks to messaging endpoints.
    - *Configuration:* Chat/Channel IDs referenced dynamically from `Config1`. Telegram uses credentials `Saurabh Telegram account 2`.
  - **Build Email HTML1**
    - *Type:* `n8n-nodes-base.code`
    - *Role:* Constructs a responsive HTML email card layout with color-coded badges (bid/watch) and action buttons.
    - *Configuration:* JavaScript string template generator escaping unsafe characters.
    - *Outputs:* Feeds `Email Digest1`.
  - **Email Digest1**
    - *Type:* `n8n-nodes-base.gmail`
    - *Role:* Dispatches the formatted HTML digest via Gmail.
    - *Configuration:* Recipient configured from `Config1` (`emailTo`), dynamic subject line incorporating date and new item counts.

#### 2.7 Record Persistence (Logging)
- **Overview:** Appends or updates tender entries in Google Sheets to support future deduplication and deadline change tracking.
- **Nodes Involved:** `Build Log Rows1`, `Log Tenders1`
- **Node Details:**
  - **Build Log Rows1**
    - *Type:* `n8n-nodes-base.code`
    - *Role:* Formats processed tender items into tabular row structures matching spreadsheet schema requirements.
    - *Configuration:* Sets execution constraint to run once (`executeOnce: true`), mapping properties like `key`, `source`, `referenceNo`, `closingDate`, `fit`, `action`, and `dateAdded`.
    - *Outputs:* Feeds `Log Tenders1`.
  - **Log Tenders1**
    - *Type:* `n8n-nodes-base.googleSheets`
    - *Role:* Saves or updates tender records in the tracking sheet.
    - *Configuration:* Operation: `appendOrUpdate`, document ID placeholder (`REPLACE_WITH_GOOGLE_SHEET_ID`), sheet name `Defence Tenders Log`, matching column set to `key`.

#### 2.8 Closing-Soon Reminders
- **Overview:** Scans historical logs for active tenders nearing their closing windows, transmits reminder alerts via messaging channels, and updates reminder flags.
- **Nodes Involved:** `Read Tender Log (Reminders)1`, `Find Closing Soon1`, `Build Reminder Message1`, `Telegram - Closing Reminder1`, `Slack - Closing Reminder1`, `Build Reminded Rows1`, `Mark Reminded1`
- **Node Details:**
  - **Read Tender Log (Reminders)1**
    - *Type:* `n8n-nodes-base.googleSheets`
    - *Role:* Reads log data independently to check for pending reminders.
    - *Configuration:* Spreadsheet ID placeholder (`REPLACE_WITH_GOOGLE_SHEET_ID`), sheet name `Defence Tenders Log`.
    - *Outputs:* Feeds `Find Closing Soon1`.
  - **Find Closing Soon1**
    - *Type:* `n8n-nodes-base.code`
    - *Role:* Filters logged items whose deadlines fall within the reminder window (`reminderHours`) and have not been previously reminded.
    - *Configuration:* JavaScript filter processing closing timestamp comparisons.
    - *Outputs:* Feeds `Build Reminder Message1`.
  - **Build Reminder Message1**
    - *Type:* `n8n-nodes-base.code`
    - *Role:* Generates formatted reminder texts for pending tenders.
    - *Configuration:* JavaScript string template builder.
    - *Outputs:* Feeds Telegram and Slack reminder nodes.
  - **Telegram - Closing Reminder1** / **Slack - Closing Reminder1**
    - *Type:* `n8n-nodes-base.telegram` / `n8n-nodes-base.slack`
    - *Role:* Dispatches closing reminder alerts.
    - *Configuration:* Target chats/channels pulled from `Config1`.
  - **Build Reminded Rows1**
    - *Type:* `n8n-nodes-base.code`
    - *Role:* Prepares row update payloads marking reminded tenders with current datestamps.
    - *Configuration:* JavaScript builder executed once (`executeOnce: true`).
    - *Outputs:* Feeds `Mark Reminded1`.
  - **Mark Reminded1**
    - *Type:* `n8n-nodes-base.googleSheets`
    - *Role:* Updates tracking records in Google Sheets to indicate reminders have been sent.
    - *Configuration:* Operation: `update`, sheet name `Defence Tenders Log`, matching columns set to `key`.

---

### 3. Summary Table

| Node Name | Node Type | Functional Role | Input Node(s) | Output Node(s) | Sticky Note |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Sticky Note – Overview1** | `stickyNote` | Documentation placeholder outlining overall workflow architecture. | None | None | # Get a daily defence tender digest with deadline-change alerts and AI fit scores... |
| **Sticky Note – 1 Trigger & config1** | `stickyNote` | Section documentation block for trigger and configuration setup. | None | None | ## 1 · Trigger & config Runs every day at 9 AM IST... |
| **Sticky Note – 2 Mazagon Dock portal1** | `stickyNote` | Section documentation block for Mazagon Dock portal scraping. | None | None | ## 2 · Mazagon Dock portal Reads the latest tenders... |
| **Sticky Note – 3 Defence Procurement portal1** | `stickyNote` | Section documentation block for Defence Procurement portal scraping. | None | None | ## 3 · Defence Procurement portal Reads the latest tenders... |
| **Sticky Note – 4 Combine & dedupe1** | `stickyNote` | Section documentation block for combining and deduplicating data. | None | None | ## 4 · Combine & dedupe Merges both portals... |
| **Sticky Note – 5 Portal health check1** | `stickyNote` | Section documentation block for portal scraper monitoring. | None | None | ## 5 · Portal health check Posts a Slack warning if a portal failed... |
| **Sticky Note – 6 Score & AI fit1** | `stickyNote` | Section documentation block for filtering, scoring, and AI evaluation. | None | None | ## 6 · Score & AI fit Drops tenders already sent or closed... |
| **Sticky Note – 7 Build the digest1** | `stickyNote` | Section documentation block for digest assembly. | None | None | ## 7 · Build the digest Builds one digest with the best tenders first... |
| **Sticky Note – 8 Send the digest1** | `stickyNote` | Section documentation block for multi-channel message delivery. | None | None | ## 8 · Send the digest Sends the digest to Telegram, Slack and email. |
| **Sticky Note – 9 Log the tenders1** | `stickyNote` | Section documentation block for tender activity logging. | None | None | ## 9 · Log the tenders Logs each tender with its closing date... |
| **Sticky Note – 10 Find closing-soon tenders1** | `stickyNote` | Section documentation block for identifying approaching deadlines. | None | None | ## 10 · Find closing-soon tenders Reads the log for tenders that close within the reminder window... |
| **Sticky Note – 11 Send reminders & mark them1** | `stickyNote` | Section documentation block for reminder dispatches and log updates. | None | None | ## 11 · Send reminders & mark them Sends a closing reminder to Telegram and Slack... |
| **Sticky Note – Credentials & Security1** | `stickyNote` | Security and credential configuration instructions. | None | None | ## Credentials & Security Google, Slack, Telegram, Gmail and OpenAI logins live in n8n credentials... |
| **Daily Trigger - 9 AM1** | `scheduleTrigger` | Cron-based daily workflow initiator. | None | Config1 | |
| **Config1** | `code` | Global workflow configuration and parameters. | Daily Trigger - 9 AM1 | Read Tender Log (Reminders)1, Fetch Mazagon Dock Portal1, Fetch Defence Procurement Portal1 | |
| **Fetch Mazagon Dock Portal1** | `httpRequest` | Fetches homepage HTML from Mazagon Dock portal. | Config1 | Parse Mazagon Dock Tenders1 | |
| **Parse Mazagon Dock Tenders1** | `code` | Parses HTML table rows for Mazagon Dock tenders. | Fetch Mazagon Dock Portal1 | Limit Mazagon Tenders1 | |
| **Fetch Defence Procurement Portal1** | `httpRequest` | Fetches homepage HTML from Defence Procurement portal. | Config1 | Parse Defence Procurement Tenders1 | |
| **Parse Defence Procurement Tenders1** | `code` | Parses HTML table rows for Defence Procurement tenders. | Fetch Defence Procurement Portal1 | Limit Defence Portal Tenders1 | |
| **Limit Mazagon Tenders1** | `limit` | Limits Mazagon tender count per run. | Parse Mazagon Dock Tenders1 | Combine Sources1 | |
| **Limit Defence Portal Tenders1** | `limit` | Limits Defence tender count per run. | Parse Defence Procurement Tenders1 | Combine Sources1 | |
| **Combine Sources1** | `merge` | Merges tender items from both portal streams. | Limit Mazagon Tenders1, Limit Defence Portal Tenders1 | Dedupe This Run1, Check Source Health1 | |
| **Dedupe This Run1** | `code` | Removes duplicate tender items within the current run. | Combine Sources1 | Read Tender Log1 | |
| **Read Tender Log1** | `googleSheets` | Reads historical tender log data. | Dedupe This Run1 | Filter & Score1 | |
| **Filter & Score1** | `code` | Filters expired items, handles changes, and scores keywords. | Read Tender Log1 | Summarize Tender1 | |
| **Summarize Tender1** | `chainLlm` | LangChain LLM execution block for tender summarization. | Filter & Score1 | Parse AI Result1 | |
| **OpenAI Chat Model1** | `lmChatOpenAi` | GPT-4o-mini chat model provider integration. | None | Summarize Tender1 | |
| **Parse AI Result1** | `code` | Parses AI JSON responses and calculates final ranking. | Summarize Tender1 | Build Digest Message1 | |
| **Build Digest Message1** | `code` | Assembles final text digest blocks and chunks. | Parse AI Result1 | Split Digest Chunks1, Build Email HTML1 | |
| **Split Digest Chunks1** | `splitOut` | Splits long digest messages into smaller chunks. | Build Digest Message1 | Telegram - Send Alert1, Slack - Send Alert1 | |
| **Telegram - Send Alert1** | `telegram` | Sends digest messages via Telegram. | Split Digest Chunks1 | None | |
| **Slack - Send Alert1** | `slack` | Sends digest messages via Slack. | Split Digest Chunks1, Slack - Send Alert1 (Warning) | Build Log Rows1 | |
| **Email Digest1** | `gmail` | Sends styled HTML email digests via Gmail. | Build Email HTML1 | None | |
| **Build Log Rows1** | `code` | Formats tender items for persistence logging. | Slack - Send Alert1 | Log Tenders1 | |
| **Log Tenders1** | `googleSheets` | Appends or updates tender records in Google Sheets. | Build Log Rows1 | None | |
| **Check Source Health1** | `code` | Verifies parser execution states for scraping failures. | Combine Sources1 | Slack - Source Warning1 | |
| **Slack - Source Warning1** | `slack` | Sends source parser warning alerts to Slack. | Check Source Health1 | None | |
| **Build Email HTML1** | `code` | Generates responsive HTML email templates. | Build Digest Message1 | Email Digest1 | |
| **Read Tender Log (Reminders)1** | `googleSheets` | Reads tracking log for reminder evaluations. | Config1 | Find Closing Soon1 | |
| **Find Closing Soon1** | `code` | Identifies active tenders approaching closing deadlines. | Read Tender Log (Reminders)1 | Build Reminder Message1 | |
| **Build Reminder Message1** | `code` | Formats closing reminder text payloads. | Find Closing Soon1 | Telegram - Closing Reminder1, Slack - Closing Reminder1 | |
| **Telegram - Closing Reminder1** | `telegram` | Sends closing reminders via Telegram. | Build Reminder Message1 | None | |
| **Slack - Closing Reminder1** | `slack` | Sends closing reminders via Slack. | Build Reminder Message1 | Build Reminded Rows1 | |
| **Build Reminded Rows1** | `code` | Prepares update payloads for reminded items. | Slack - Closing Reminder1 | Mark Reminded1 | |
| **Mark Reminded1** | `googleSheets` | Updates reminder status flags in Google Sheets. | Build Reminded Rows1 | None | |

---

### 4. Reproducing the Workflow from Scratch

Rebuild the workflow manually in n8n by following these sequential steps:

1. **Trigger Node:**
   - Create a **Schedule Trigger** node named `Daily Trigger - 9 AM1`.
   - Set interval rule to cron expression `0 9 * * *`.

2. **Configuration Node:**
   - Create a **Code** node named `Config1`.
   - Populate the JS code snippet defining portal endpoints (`mazagon`, `defence`), `telegramChatId`, `slackChannelId`, `emailTo`, numerical limits (`maxPerPortal: 5`, `maxInDigest: 12`, `reminderHours: 48`), keyword lists, and the `businessProfile` string.

3. **Portal Ingestion Branches:**
   - **Mazagon Dock:**
     - Add an **HTTP Request** node named `Fetch Mazagon Dock Portal1`. Connect `Config1` output to it. Set URL to `={{ $('Config1').first().json.portals.mazagon }}`, timeout to 30000ms, enable retries (3 attempts, 5000ms pause), add `User-Agent` header (`Mozilla/5.0...`), and enable `continueOnFail`.
     - Add a **Code** node named `Parse Mazagon Dock Tenders1` connected to the HTTP fetcher. Implement parsing logic matching `Latest Tenders` table cells and normalizing absolute links.
     - Add a **Limit** node named `Limit Mazagon Tenders1`. Set max items to `={{ $('Config1').first().json.maxPerPortal }}`.
   - **Defence Procurement:**
     - Add an **HTTP Request** node named `Fetch Defence Procurement Portal1`. Connect `Config1` output to it. Configure URL as `={{ $('Config1').first().json.portals.defence }}`, identical timeout, retries, and headers.
     - Add a **Code** node named `Parse Defence Procurement Tenders1` to parse MoD/DRDO/OFB listing tables.
     - Add a **Limit** node named `Limit Defence Portal Tenders1` set to `={{ $('Config1').first().json.maxPerPortal }}`.

4. **Combine, Deduplicate & Health Check:**
   - Add a **Merge** node named `Combine Sources1`. Connect both limit nodes to its input ports.
   - Add a **Code** node named `Dedupe This Run1` to filter unique run-level reference numbers.
   - Add a **Google Sheets** node named `Read Tender Log1`. Configure authentication credentials, operation `get` (or read rows), document ID `REPLACE_WITH_GOOGLE_SHEET_ID`, and sheet name `Defence Tenders Log`. Set `alwaysOutputData: true` and execute once.
   - Add a **Code** node named `Check Source Health1` connected to `Combine Sources1`.
   - Add a **Slack** node named `Slack - Source Warning1` connected to health check outputs, using channel ID from configuration.

5. **Filtering, Scoring & AI Chain:**
   - Add a **Code** node named `Filter & Score1` connected after `Read Tender Log1`. Evaluates expiration dates, deadline changes, and keyword matches.
   - Add an **Advanced AI -> Chain (LLM Chain)** node named `Summarize Tender1`.
   - Add an **Advanced AI -> Chat Model (OpenAI Chat Model)** node named `OpenAI Chat Model1`. Configure model to `gpt-4o-mini` with temperature `0.3`, and wire it to the LLM chain.
   - Configure prompt settings in `Summarize Tender1` enforcing strict JSON outputs (`summary`, `category`, `fit`, `action`, `reason`).
   - Add a **Code** node named `Parse AI Result1` to parse LLM outputs and compute final rankings.

6. **Digest Building & Delivery:**
   - Add a **Code** node named `Build Digest Message1` to construct aggregate text digests and chunk arrays.
   - Add a **Split Out** node named `Split Digest Chunks1` targeting field `chunks`.
   - Add a **Telegram** node named `Telegram - Send Alert1` and a **Slack** node named `Slack - Send Alert1`, configuring message texts to `={{ $json.chunk }}` and chat/channel IDs from `Config1`.
   - Add a **Code** node named `Build Email HTML1` connected to `Build Digest Message1`.
   - Add a **Gmail** node named `Email Digest1` connected to email HTML outputs, mapping recipient `emailTo` and dynamic subject lines.

7. **Persistence Logging:**
   - Add a **Code** node named `Build Log Rows1` connected after message dispatches (`Slack - Send Alert1`), configured with `executeOnce: true`.
   - Add a **Google Sheets** node named `Log Tenders1`. Set operation to `appendOrUpdate`, sheet name `Defence Tenders Log`, spreadsheet ID placeholder `REPLACE_WITH_GOOGLE_SHEET_ID`, and matching column `key`. Map data schema fields explicitly (`fit`, `key`, `link`, `score`, `title`, `action`, `source`, `category`, `reminded`, `dateAdded`, `closingDate`, `referenceNo`, `bidOpeningDate`).

8. **Closing-Soon Reminders Branch:**
   - Add a **Google Sheets** node named `Read Tender Log (Reminders)1` connected to `Config1`. Configure document ID `REPLACE_WITH_GOOGLE_SHEET_ID`, sheet name `Defence Tenders Log`, and `alwaysOutputData: true`.
   - Add a **Code** node named `Find Closing Soon1` to filter items closing within `reminderHours`.
   - Add a **Code** node named `Build Reminder Message1` to format alert texts.
   - Add **Telegram** and **Slack** reminder nodes (`Telegram - Closing Reminder1`, `Slack - Closing Reminder1`) to deliver reminder messages.
   - Add a **Code** node named `Build Reminded Rows1` (`executeOnce: true`) and a **Google Sheets** node named `Mark Reminded1` (operation `update`, matching column `key`) to persist reminder status flags.

9. **Credentials Setup:**
   - Configure valid n8n credential objects for:
     - Google Sheets OAuth2 / Service Account
     - Slack API / Bot Token
     - Telegram API / Bot Token
     - Gmail OAuth2
     - OpenAI API

---

### 5. General Notes & Resources

| Note Content | Context or Link |
| :--- | :--- |
| Portal URLs and notification destinations are configured via the centralized Config node. | Target websites are public portals requiring no authentication cookies or API keys. |
| Google Sheets tracking requires a dedicated worksheet tab titled `Defence Tenders Log`. | Required columns: `key`, `source`, `referenceNo`, `title`, `closingDate`, `bidOpeningDate`, `link`, `score`, `category`, `fit`, `action`, `dateAdded`, `reminded`. |