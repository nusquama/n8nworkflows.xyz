Publish a self-learning daily news site with OpenAI, Jev and Cloudflare

https://n8nworkflows.xyz/workflows/publish-a-self-learning-daily-news-site-with-openai--jev-and-cloudflare-22836


# Publish a self-learning daily news site with OpenAI, Jev and Cloudflare

### 1. Workflow Overview

This workflow automates the collection, processing, AI-driven scoring, deduplication, and publishing of a personalized daily news site from RSS feeds. It incorporates a self-learning loop based on reader feedback (thumbs up/down votes) stored in an n8n Data Table to adjust future content curation. The final output is packaged into a structured JSON issue, committed to a GitHub repository to trigger a Cloudflare Pages deployment, and distributed to Telegram via an interactive widget card or text notification. 

The system logic is divided into nine functional blocks:
- **1.1 Input Reception & Configuration:** Initializes execution on a daily schedule, establishes configuration parameters (sources, layout, learning rules), and sets up internal storage tables.
- **1.2 Historical Feedback Processing:** Loads reader votes from the past $N$ days to compute dynamic source/section weights and refines the editorial taste profile.
- **1.3 Feed Ingestion & Health Tracking:** Fetches RSS/Atom feeds via HTTP requests, monitors feed health (stale or failing status), and flags problematic sources.
- **1.4 Story Normalization & Deduplication:** Parses raw XML into clean article items, removes duplicate links/titles, and filters out stories older than the allowed time window.
- **1.5 AI Content Scoring:** Routes stories through either TypeSafe Jev or OpenAI to evaluate fit, importance, promotional nature, and topic scope compliance.
- **1.6 Event Grouping & Section Curation:** Applies learned weights, filters out off-topic items, groups stories covering the same real-world event, and ranks top candidates per section.
- **1.7 Issue Compilation & Deployment:** Rewrites selected stories into a cohesive format, generates a daily opening brief via LLM, commits the issue JSON to GitHub, and verifies the Cloudflare Pages build status.
- **1.8 Feedback Collection (Webhook):** Handles incoming HTTP GET requests from reader vote links embedded in published issues, validates parameters, and upserts votes into the database.
- **1.9 Error Handling & Alerting:** Catches workflow exceptions globally, formats diagnostic information, and delivers actionable failure alerts via Telegram.

---

### 2. Block-by-Block Analysis

#### 2.1 Input Reception & Configuration
- **Overview:** Triggers daily at 7 AM, initializes global configuration variables (feeds, sections, weights, API endpoints), and ensures that required n8n Data Tables for voting and feed health exist.
- **Nodes Involved:** `Every day at 7 AM`, `Config: sources, taste, layout, learning`, `Ensure votes table`, `Ensure feed health table`.
- **Node Details:**
  - **Every day at 7 AM**
    - *Type and Technical Role:* `n8n-nodes-base.scheduleTrigger` (Triggers execution based on a time interval).
    - *Configuration:* Set to fire daily at hour 7.
    - *Inputs:* None. *Outputs:* `Ensure votes table`.
    - *Edge Cases:* Timezone configuration mismatches.
  - **Config: sources, taste, layout, learning**
    - *Type and Technical Role:* `n8n-nodes-base.set` (Injects configuration parameters into the execution payload).
    - *Configuration:* Assigns parameters including `paperName`, `siteUrl`, `githubOwner`, `githubRepo`, `githubBranch`, `issuePath`, `timezone`, `targetLanguage`, `editorialTaste`, `feedsJson`, `sectionsJson`, `useJev`, scoring thresholds, learning rates, and API limits.
    - *Inputs:* `Every day at 7 AM`. *Outputs:* `Ensure votes table`.
    - *Edge Cases:* Malformed JSON in `feedsJson` or `sectionsJson`.
  - **Ensure votes table**
    - *Type and Technical Role:* `n8n-nodes-base.dataTable` (Verifies or creates a database table).
    - *Configuration:* Resource `table`, operation `create`, table name `daily_paper_votes`, schema defined with columns (`itemId`, `vote`, `source`, `section`, `tags`, `issueDate`, `votedAt`). Configured with `createIfNotExists: true`.
    - *Inputs:* `Config: sources, taste, layout, learning`. *Outputs:* `Ensure feed health table`.
    - *Edge Cases:* Insufficient database permissions or table lock issues.
  - **Ensure feed health table**
    - *Type and Technical Role:* `n8n-nodes-base.dataTable` (Verifies or creates a database table).
    - *Configuration:* Resource `table`, operation `create`, table name `daily_paper_feed_health`, schema defined with columns (`url`, `name`, `section`, `status`, `failStreak`, `items`, `newestAt`, `lastCheckedAt`, `note`). Configured with `createIfNotExists: true`.
    - *Inputs:* `Ensure votes table`. *Outputs:* `Load reader votes`.
    - *Edge Cases:* Insufficient database permissions.

#### 2.2 Historical Feedback Processing
- **Overview:** Queries the database for recent reader votes, calculates performance-based weights for sources and sections, and appends preference adjustments to the editorial taste profile.
- **Nodes Involved:** `Load reader votes`, `Turn votes into weights`.
- **Node Details:**
  - **Load reader votes**
    - *Type and Technical Role:* `n8n-nodes-base.dataTable` (Retrieves rows from a Data Table).
    - *Configuration:* Resource `row`, operation `get`, return all `true`, data table `daily_paper_votes`. Error handling set to `continueRegularOutput` with `alwaysOutputData: true`.
    - *Inputs:* `Ensure feed health table`. *Outputs:* `Turn votes into weights`.
    - *Edge Cases:* Empty datasets return empty arrays cleanly due to error configuration.
  - **Turn votes into weights**
    - *Type and Technical Role:* `n8n-nodes-base.code` (Custom JavaScript data aggregation).
    - *Configuration:* Filters votes within the configured `feedbackDays` window, aggregates up/down votes per source and tag, applies learning formulas, and formats taste modifier strings.
    - *Inputs:* `Load reader votes`. *Outputs:* `Load feed health`.
    - *Edge Cases:* Division by zero handled in weighting formula.

#### 2.3 Feed Ingestion & Health Tracking
- **Overview:** Expands configured RSS sources, fetches feed contents via HTTP, evaluates health status (detecting stale or failing feeds), and persists metrics.
- **Nodes Involved:** `Load feed health`, `Expand RSS sources`, `Read RSS`, `Check feed health`, `Save feed health`.
- **Node Details:**
  - **Load feed health**
    - *Type and Technical Role:* `n8n-nodes-base.dataTable` (Retrieves historical feed health records).
    - *Configuration:* Resource `row`, operation `get`, return all `true`, data table `daily_paper_feed_health`. Error handling set to `continueRegularOutput`.
    - *Inputs:* `Turn votes into weights`. *Outputs:* `Expand RSS sources`.
  - **Expand RSS sources**
    - *Type and Technical Role:* `n8n-nodes-base.code` (Transforms JSON configuration into discrete items).
    - *Configuration:* Parses `feedsJson` from the config node and outputs one item per feed URL.
    - *Inputs:* `Load feed health`. *Outputs:* `Read RSS`.
  - **Read RSS**
    - *Type and Technical Role:* `n8n-nodes-base.httpRequest` (Fetches remote RSS/Atom feeds).
    - *Configuration:* Dynamic URL assignment (`{{ $json.url }}`), timeout 20,000ms, batching enabled (size 8, interval 200ms), response format text output to `xml`. Custom User-Agent and Accept headers provided.
    - *Inputs:* `Expand RSS sources`. *Outputs:* `Check feed health`, `Normalize, dedupe, keep last 24h`.
    - *Edge Cases:* Network timeouts, DNS failures, HTTP 404/500 errors (mitigated via `neverError: true` and retries).
  - **Check feed health**
    - *Type and Technical Role:* `n8n-nodes-base.code` (Analyzes XML payload for parsing success and content freshness).
    - *Configuration:* Inspects publication dates of feed items against `staleFeedDays` and tracks consecutive failure streaks.
    - *Inputs:* `Read RSS`. *Outputs:* `Save feed health`.
  - **Save feed health**
    - *Type and Technical Role:* `n8n-nodes-base.dataTable` (Upserts feed status).
    - *Configuration:* Resource `row`, operation `upsert`, match condition `url`, table `daily_paper_feed_health`.
    - *Inputs:* `Check feed health`. *Outputs:* None (terminal branch for health tracking).

#### 2.4 Story Normalization & Deduplication
- **Overview:** Parses raw RSS/Atom/RDF XML strings using regex, strips UTM tracking parameters, discards duplicates, and filters out articles outside the 24-hour window.
- **Nodes Involved:** `Normalize, dedupe, keep last 24h`.
- **Node Details:**
  - **Normalize, dedupe, keep last 24h**
    - *Type and Technical Role:* `n8n-nodes-base.code` (Custom parsing and filtering logic).
    - *Configuration:* Decodes HTML entities, extracts titles, links, snippets, and timestamps. Enforces max items per feed and throws a fatal error if zero stories remain across all sources.
    - *Inputs:* `Read RSS`. *Outputs:* `Score with Jev?`.
    - *Edge Cases:* Malformed XML structures, completely empty feeds (throws runtime exception if output length is 0).

#### 2.5 AI Content Scoring
- **Overview:** Determines whether to score stories using TypeSafe Jev or OpenAI based on the `useJev` configuration flag, executing the selected evaluation pipeline.
- **Nodes Involved:** `Score with Jev?`, `Build Jev scoring request`, `Jev scores relevance and importance`, `Read Jev scores`, `Build OpenAI scoring batches`, `OpenAI scores relevance and importance`, `Read OpenAI scores`.
- **Node Details:**
  - **Score with Jev?**
    - *Type and Technical Role:* `n8n-nodes-base.if` (Conditional branching).
    - *Configuration:* Evaluates `{{ $('Config: sources, taste, layout, learning').first().json.useJev }}`.
    - *Inputs:* `Normalize, dedupe, keep last 24h`. *Outputs:* True branch (`Build Jev scoring request`), False branch (`Build OpenAI scoring batches`).
  - **Build Jev scoring request**
    - *Type and Technical Role:* `n8n-nodes-base.code` (Constructs API payloads for TypeSafe Jev).
    - *Configuration:* Formats story metadata and evaluation questions (`fit`, `importance`, `promo`, and conditional `about`).
    - *Inputs:* `Score with Jev?` (True). *Outputs:* `Jev scores relevance and importance`.
  - **Jev scores relevance and importance**
    - *Type and Technical Role:* `n8n-nodes-base.httpRequest` (API call to TypeSafe Jev endpoint).
    - *Configuration:* POST request to `https://api.typesafe.ai/v1/systemone`, HTTP Bearer authentication, batch size 10.
    - *Inputs:* `Build Jev scoring request`. *Outputs:* `Read Jev scores`.
    - *Edge Cases:* API authentication failures, rate limits, credit exhaustion.
  - **Read Jev scores**
    - *Type and Technical Role:* `n8n-nodes-base.code` (Parses and validates Jev responses).
    - *Configuration:* Extracts scores and throws an error if failure rate exceeds 50%.
    - *Inputs:* `Jev scores relevance and importance`. *Outputs:* `Apply learned weights and rank`.
  - **Build OpenAI scoring batches**
    - *Type and Technical Role:* `n8n-nodes-base.code` (Prepares batched JSON schema requests for OpenAI).
    - *Configuration:* Groups stories by section, builds system prompts incorporating editorial taste, and constructs structured output schemas.
    - *Inputs:* `Score with Jev?` (False). *Outputs:* `OpenAI scores relevance and importance`.
  - **OpenAI scores relevance and importance**
    - *Type and Technical Role:* `n8n-nodes-base.httpRequest` (API call to OpenAI Chat Completions).
    - *Configuration:* POST request to `https://api.openai.com/v1/chat/completions`, OpenAI API credential, timeout 120,000ms.
    - *Inputs:* `Build OpenAI scoring batches`. *Outputs:* `Read OpenAI scores`.
    - *Edge Cases:* API rate limits, context window overflow, JSON schema violations.
  - **Read OpenAI scores**
    - *Type and Technical Role:* `n8n-nodes-base.code` (Parses OpenAI response payloads).
    - *Configuration:* Validates JSON structures, clamps numerical scores between 0 and 1, and tracks token usage.
    - *Inputs:* `OpenAI scores relevance and importance`. *Outputs:* `Apply learned weights and rank`.

#### 2.6 Event Grouping & Section Curation
- **Overview:** Applies source weights, filters out off-topic stories based on scope rules, detects stories covering the same real-world event via LLM and string similarity, and selects top candidates per section.
- **Nodes Involved:** `Apply learned weights and rank`, `Build same-event check`, `LLM groups same events`, `Merge same-event stories`.
- **Node Details:**
  - **Apply learned weights and rank**
    - *Type and Technical Role:* `n8n-nodes-base.code` (Scoring calculation and ranking algorithm).
    - *Configuration:* Computes composite scores, drops items below `minScore` or scope minimums, enforces minimum section quotas, and slices candidates to `candidatesPerSection`.
    - *Inputs:* `Read Jev scores` or `Read OpenAI scores`. *Outputs:* `Build same-event check`.
    - *Edge Cases:* Empty candidate pools resulting from overly aggressive filters.
  - **Build same-event check**
    - *Type and Technical Role:* `n8n-nodes-base.code` (Prepares cross-section event grouping payload).
    - *Configuration:* Compiles all candidate titles and snippets into an indexed list for LLM analysis.
    - *Inputs:* `Apply learned weights and rank`. *Outputs:* `LLM groups same events`.
  - **LLM groups same events**
    - *Type and Technical Role:* `n8n-nodes-base.httpRequest` (OpenAI Chat Completions request for deduplication).
    - *Configuration:* Structured JSON output enforcing `same_events` schema.
    - *Inputs:* `Build same-event check`. *Outputs:* `Merge same-event stories`.
    - *Edge Cases:* LLM formatting failures (gracefully falls back to title similarity matching).
  - **Merge same-event stories**
    - *Type and Technical Role:* `n8n-nodes-base.code` (Merges duplicate event groups).
    - *Configuration:* Combines LLM groupings with character bigram similarity matching (`titleSimilarity`), selects the best representative story per event, and calculates section limits.
    - *Inputs:* `LLM groups same events`. *Outputs:* `Build LLM editor request per section`.

#### 2.7 Issue Compilation & Deployment
- **Overview:** Rewrites stories into section formats, generates a daily opening brief, constructs the complete issue JSON, commits it to GitHub, monitors Cloudflare build checks, and notifies Telegram.
- **Nodes Involved:** `Build LLM editor request per section`, `LLM rewrites into one format (target language)`, `Collect all sections`, `Build brief request`, `LLM writes the daily brief`, `List published issues`, `Build the issue JSON`, `Commit to GitHub`, `Wait for deploy to start`, `Check Cloudflare build result`, `Evaluate deploy result`, `Deploy finished?`, `Wait 30 more seconds`, `Deploy succeeded?`, `Telegram: build widget card`, `Telegram: send widget`, `Widget sent?`, `Telegram: send issue URL`, `Telegram: deploy failed`.
- **Node Details:**
  - **Build LLM editor request per section**
    - *Type and Technical Role:* `n8n-nodes-base.code` (Prepares section rewriting prompts).
    - *Configuration:* Generates structured output schemas and instructions for editorial tone, translation, summary length, and tag generation.
    - *Inputs:* `Merge same-event stories`. *Outputs:* `LLM rewrites into one format (target language)`.
  - **LLM rewrites into one format (target language)**
    - *Type and Technical Role:* `n8n-nodes-base.httpRequest` (OpenAI API call).
    - *Configuration:* POST request to OpenAI chat completions, strict JSON schema validation.
    - *Inputs:* `Build LLM editor request per section`. *Outputs:* `Collect all sections`.
  - **Collect all sections**
    - *Type and Technical Role:* `n8n-nodes-base.code` (Aggregates rewritten section outputs).
    - *Configuration:* Maps LLM items back to original feed metadata, validates item counts, and sorts sections according to configuration.
    - *Inputs:* `LLM rewrites into one format (target language)`. *Outputs:* `Build brief request`.
  - **Build brief request**
    - *Type and Technical Role:* `n8n-nodes-base.code` (Prepares daily brief prompt).
    - *Configuration:* Selects top-scoring stories and formats prompt for a 3-sentence opening brief.
    - *Inputs:* `Collect all sections`. *Outputs:* `LLM writes the daily brief`.
  - **LLM writes the daily brief**
    - *Type and Technical Role:* `n8n-nodes-base.httpRequest` (OpenAI API call).
    - *Configuration:* Requests plain-text brief generation.
    - *Inputs:* `Build brief request`. *Outputs:* `List published issues`.
  - **List published issues**
    - *Type and Technical Role:* `n8n-nodes-base.httpRequest` (GitHub API call).
    - *Configuration:* GET request to repository contents path to check existing issues and retrieve file SHAs for updates.
    - *Inputs:* `LLM writes the daily brief`. *Outputs:* `Build the issue JSON`.
    - *Edge Cases:* GitHub API rate limits, invalid repository credentials.
  - **Build the issue JSON**
    - *Type and Technical Role:* `n8n-nodes-base.code` (Constructs final publication payload).
    - *Configuration:* Generates vote tracking links with cryptographic hashes, formats statistics, and encodes issue content in Base64.
    - *Inputs:* `List published issues`. *Outputs:* `Commit to GitHub`.
  - **Commit to GitHub**
    - *Type and Technical Role:* `n8n-nodes-base.httpRequest` (GitHub API commit operation).
    - *Configuration:* PUT request to repository file path with Base64-encoded content and commit message.
    - *Inputs:* `Build the issue JSON`. *Outputs:* `Wait for deploy to start`.
    - *Edge Cases:* Git conflicts, invalid SHA on update.
  - **Wait for deploy to start**
    - *Type and Technical Role:* `n8n-nodes-base.wait` (Pause execution).
    - *Configuration:* Amount set to 45 seconds to allow Cloudflare Pages to pick up the commit.
    - *Inputs:* `Commit to GitHub`. *Outputs:* `Check Cloudflare build result`.
  - **Check Cloudflare build result**
    - *Type and Technical Role:* `n8n-nodes-base.httpRequest` (GitHub Check Runs API call).
    - *Configuration:* GET request to commit check-runs endpoint.
    - *Inputs:* `Wait for deploy to start`, `Wait 30 more seconds`. *Outputs:* `Evaluate deploy result`.
  - **Evaluate deploy result**
    - *Type and Technical Role:* `n8n-nodes-base.code` (Evaluates build check status).
    - *Configuration:* Checks if check runs are completed and successful, enforcing `deployTimeoutMinutes`.
    - *Inputs:* `Check Cloudflare build result`. *Outputs:* `Deploy finished?`.
  - **Deploy finished?**
    - *Type and Technical Role:* `n8n-nodes-base.if` (Conditional branching).
    - *Configuration:* Evaluates `{{ $json.done }}`.
    - *Inputs:* `Evaluate deploy result`. *Outputs:* True (`Deploy succeeded?`), False (`Wait 30 more seconds`).
  - **Wait 30 more seconds**
    - *Type and Technical Role:* `n8n-nodes-base.wait` (Polling pause).
    - *Configuration:* Amount set to 30 seconds.
    - *Inputs:* `Deploy finished?` (False). *Outputs:* `Check Cloudflare build result`.
  - **Deploy succeeded?**
    - *Type and Technical Role:* `n8n-nodes-base.if` (Conditional branching).
    - *Configuration:* Evaluates `{{ $json.ok }}`.
    - *Inputs:* `Deploy finished?` (True). *Outputs:* True (`Telegram: build widget card`), False (`Telegram: deploy failed`).
  - **Telegram: build widget card**
    - *Type and Technical Role:* `n8n-nodes-base.code` (Generates Telegram interactive widget HTML).
    - *Configuration:* Constructs Telegram Bot API 10.4 sendWidget payload with HTML markup and inline keyboards.
    - *Inputs:* `Deploy succeeded?` (True). *Outputs:* `Telegram: send widget`.
  - **Telegram: send widget**
    - *Type and Technical Role:* `n8n-nodes-base.httpRequest` (Telegram API call).
    - *Configuration:* POST request to `https://api.telegram.org/bot{token}/sendWidget`.
    - *Inputs:* `Telegram: build widget card`. *Outputs:* `Widget sent?`.
    - *Edge Cases:* Bot token missing or invalid API response.
  - **Widget sent?**
    - *Type and Technical Role:* `n8n-nodes-base.if` (Conditional branch).
    - *Configuration:* Evaluates `{{ $json.ok === true }}`.
    - *Inputs:* `Telegram: send widget`. *Outputs:* True (terminal), False (`Telegram: send issue URL`).
  - **Telegram: send issue URL**
    - *Type and Technical Role:* `n8n-nodes-base.telegram` (Fallback messaging node).
    - *Configuration:* Sends plain HTML message with issue link if widget delivery fails.
    - *Inputs:* `Widget sent?` (False). *Outputs:* Terminal.
  - **Telegram: deploy failed**
    - *Type and Technical Role:* `n8n-nodes-base.telegram` (Failure notification).
    - *Configuration:* Sends alert containing build error logs and commit reference.
    - *Inputs:* `Deploy succeeded?` (False). *Outputs:* Terminal.

#### 2.8 Feedback Collection (Webhook)
- **Overview:** Receives vote interactions from readers clicking thumbs up/down links, validates parameters, and upserts votes into the database.
- **Nodes Involved:** `Reader clicks 👍 or 👎`, `Check the vote link`, `Valid vote?`, `Save the reader vote`, `Reply: vote saved`, `Reply: invalid link`.
- **Node Details:**
  - **Reader clicks 👍 or 👎**
    - *Type and Technical Role:* `n8n-nodes-base.webhook` (Webhook trigger).
    - *Configuration:* Path `daily-paper-vote`, HTTP GET method, response mode set to `responseNode`.
    - *Inputs:* External HTTP request. *Outputs:* `Check the vote link`.
  - **Check the vote link**
    - *Type and Technical Role:* `n8n-nodes-base.code` (Query parameter validation).
    - *Configuration:* Validates vote type (`up`/`down`), story hash format, date format, and section identifier. Constructs compound `itemId`.
    - *Inputs:* `Reader clicks 👍 or 👎`. *Outputs:* `Valid vote?`.
  - **Valid vote?**
    - *Type and Technical Role:* `n8n-nodes-base.if` (Conditional branching).
    - *Configuration:* Evaluates `{{ $json.itemId !== '' }}`.
    - *Inputs:* `Check the vote link`. *Outputs:* True (`Save the reader vote`), False (`Reply: invalid link`).
  - **Save the reader vote**
    - *Type and Technical Role:* `n8n-nodes-base.dataTable` (Upsert vote row).
    - *Configuration:* Resource `row`, operation `upsert`, match condition `itemId`, table `daily_paper_votes`.
    - *Inputs:* `Valid vote?` (True). *Outputs:* `Reply: vote saved`.
  - **Reply: vote saved**
    - *Type and Technical Role:* `n8n-nodes-base.respondToWebhook` (HTTP response).
    - *Configuration:* Response code 200, Content-Type `text/html; charset=utf-8`, HTML confirmation body.
    - *Inputs:* `Save the reader vote`. *Outputs:* Terminal.
  - **Reply: invalid link**
    - *Type and Technical Role:* `n8n-nodes-base.respondToWebhook` (HTTP error response).
    - *Configuration:* Response code 400, Content-Type `text/html; charset=utf-8`, invalid link error body.
    - *Inputs:* `Valid vote?` (False). *Outputs:* Terminal.

#### 2.9 Error Handling & Alerting
- **Overview:** Captures global workflow failures, analyzes error contexts, matches common failure signatures with corrective hints, and dispatches formatted alerts via Telegram.
- **Nodes Involved:** `On workflow error`, `Error alert settings`, `Explain the failure`, `Telegram: workflow failed`.
- **Node Details:**
  - **On workflow error**
    - *Type and Technical Role:* `n8n-nodes-base.errorTrigger` (Global error trigger).
    - *Configuration:* Triggers automatically when any node in the workflow throws an unhandled exception.
    - *Inputs:* Workflow exception event. *Outputs:* `Error alert settings`.
  - **Error alert settings**
    - *Type and Technical Role:* `n8n-nodes-base.set` (Injects alert configuration).
    - *Configuration:* Assigns `alertChatId`.
    - *Inputs:* `On workflow error`. *Outputs:* `Explain the failure`.
  - **Explain the failure**
    - *Type and Technical Role:* `n8n-nodes-base.code` (Diagnostic parsing).
    - *Configuration:* Examines failing node name and error message, matches regex patterns for authentication, rate limits, timeouts, or JSON errors, and generates an actionable remediation hint.
    - *Inputs:* `Error alert settings`. *Outputs:* `Telegram: workflow failed`.
  - **Telegram: workflow failed**
    - *Type and Technical Role:* `n8n-nodes-base.telegram` (Alert dispatch).
    - *Configuration:* Sends HTML-formatted alert message containing the failing node, error summary, remediation hint, and execution URL.
    - *Inputs:* `Explain the failure`. *Outputs:* Terminal.

---

### 3. Summary Table

| Node Name | Node Type | Functional Role | Input Node(s) | Output Node(s) | Sticky Note |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Every day at 7 AM | scheduleTrigger | Triggers execution daily at 7 AM | None | Config: sources, taste, layout, learning | Self-learning daily newspaper |
| Config: sources, taste, layout, learning | set | Sets global configuration variables | Every day at 7 AM | Ensure votes table | Self-learning daily newspaper |
| Ensure votes table | dataTable | Creates or verifies votes Data Table | Config: sources, taste, layout, learning | Ensure feed health table | Self-learning daily newspaper |
| Ensure feed health table | dataTable | Creates or verifies feed health table | Ensure votes table | Load reader votes | Self-learning daily newspaper |
| Load reader votes | dataTable | Retrieves historical reader votes | Ensure feed health table | Turn votes into weights | ② Reader votes become weights and taste |
| Turn votes into weights | code | Calculates source/section weights and taste notes | Load reader votes | Load feed health | ② Reader votes become weights and taste |
| Load feed health | dataTable | Retrieves feed health metrics | Turn votes into weights | Expand RSS sources | ③ Collect stories, check each feed's health |
| Expand RSS sources | code | Expands feed configuration into items | Load feed health | Read RSS | ③ Collect stories, check each feed's health |
| Read RSS | httpRequest | Fetches RSS/Atom feed content over HTTP | Expand RSS sources | Check feed health, Normalize, dedupe, keep last 24h | ③ Collect stories, check each feed's health |
| Check feed health | code | Evaluates feed freshness and failure streaks | Read RSS | Save feed health | ③ Collect stories, check each feed's health |
| Save feed health | dataTable | Upserts feed health status | Check feed health | None | ③ Collect stories, check each feed's health |
| Normalize, dedupe, keep last 24h | code | Parses XML, removes duplicates, filters by age | Read RSS | Score with Jev? | ③ Collect stories, check each feed's health |
| Score with Jev? | if | Determines whether to score with Jev or OpenAI | Normalize, dedupe, keep last 24h | Build Jev scoring request, Build OpenAI scoring batches | ④ Score with Jev or OpenAI |
| Build Jev scoring request | code | Builds Jev scoring payloads | Score with Jev? | Jev scores relevance and importance | ④ Score with Jev or OpenAI |
| Jev scores relevance and importance | httpRequest | Calls TypeSafe Jev API for scoring | Build Jev scoring request | Read Jev scores | ④ Score with Jev or OpenAI |
| Read Jev scores | code | Parses Jev scoring results | Jev scores relevance and importance | Apply learned weights and rank | ④ Score with Jev or OpenAI |
| Build OpenAI scoring batches | code | Prepares batched OpenAI scoring requests | Score with Jev? | OpenAI scores relevance and importance | ④ Score with Jev or OpenAI |
| OpenAI scores relevance and importance | httpRequest | Calls OpenAI API for story scoring | Build OpenAI scoring batches | Read OpenAI scores | ④ Score with Jev or OpenAI |
| Read OpenAI scores | code | Parses OpenAI scoring responses | OpenAI scores relevance and importance | Apply learned weights and rank | ④ Score with Jev or OpenAI |
| Apply learned weights and rank | code | Applies weights, filters scope, ranks candidates | Read Jev scores, Read OpenAI scores | Build same-event check | ⑤ Rank, scope sections, merge same events |
| Build same-event check | code | Formats stories for cross-section event grouping | Apply learned weights and rank | LLM groups same events | ⑤ Rank, scope sections, merge same events |
| LLM groups same events | httpRequest | Calls OpenAI to group identical real-world events | Build same-event check | Merge same-event stories | ⑤ Rank, scope sections, merge same events |
| Merge same-event stories | code | Merges duplicate events and selects winners | LLM groups same events | Build LLM editor request per section | ⑤ Rank, scope sections, merge same events |
| Build LLM editor request per section | code | Prepares section rewriting and formatting prompts | Merge same-event stories | LLM rewrites into one format (target language) | ⑥ Rewrite each section and the brief |
| LLM rewrites into one format (target language) | httpRequest | Calls OpenAI to rewrite stories per section | Build LLM editor request per section | Collect all sections | ⑥ Rewrite each section and the brief |
| Collect all sections | code | Joins rewritten items back to original feed metadata | LLM rewrites into one format (target language) | Build brief request | ⑥ Rewrite each section and the brief |
| Build brief request | code | Prepares prompt for daily opening brief | Collect all sections | LLM writes the daily brief | ⑥ Rewrite each section and the brief |
| LLM writes the daily brief | httpRequest | Calls OpenAI to generate daily brief | Build brief request | List published issues | ⑥ Rewrite each section and the brief |
| List published issues | httpRequest | Fetches existing issue files from GitHub | LLM writes the daily brief | Build the issue JSON | ⑦ Publish, verify deploy, notify |
| Build the issue JSON | code | Assembles issue JSON, vote links, and stats | List published issues | Commit to GitHub | ⑦ Publish, verify deploy, notify |
| Commit to GitHub | httpRequest | Commits issue JSON to GitHub repository | Build the issue JSON | Wait for deploy to start | ⑦ Publish, verify deploy, notify |
| Wait for deploy to start | wait | Pauses execution for Cloudflare build pickup | Commit to GitHub | Check Cloudflare build result | ⑦ Publish, verify deploy, notify |
| Check Cloudflare build result | httpRequest | Queries GitHub check runs for commit status | Wait for deploy to start, Wait 30 more seconds | Evaluate deploy result | ⑦ Publish, verify deploy, notify |
| Evaluate deploy result | code | Evaluates build status and timeout constraints | Check Cloudflare build result | Deploy finished? | ⑦ Publish, verify deploy, notify |
| Deploy finished? | if | Checks if deployment check run has finished | Evaluate deploy result | Deploy succeeded?, Wait 30 more seconds | ⑦ Publish, verify deploy, notify |
| Wait 30 more seconds | wait | Polls deployment status after interval | Deploy finished? | Check Cloudflare build result | ⑦ Publish, verify deploy, notify |
| Deploy succeeded? | if | Checks if build concluded successfully | Deploy finished? | Telegram: build widget card, Telegram: deploy failed | ⑦ Publish, verify deploy, notify |
| Telegram: build widget card | code | Generates Telegram widget HTML and caption | Deploy succeeded? | Telegram: send widget | ⑦ Publish, verify deploy, notify |
| Telegram: send widget | httpRequest | Sends Telegram interactive widget | Telegram: build widget card | Widget sent? | ⑦ Publish, verify deploy, notify |
| Widget sent? | if | Verifies if widget delivery succeeded | Telegram: send widget | None, Telegram: send issue URL | ⑦ Publish, verify deploy, notify |
| Telegram: send issue URL | constructor / telegram | Sends fallback message with issue URL | Widget sent? | None | ⑦ Publish, verify deploy, notify |
| Telegram: deploy failed | telegram | Sends deployment failure alert | Deploy succeeded? | None | ⑦ Publish, verify deploy, notify |
| Reader clicks 👍 or 👎 | webhook | Receives reader vote webhooks | None | Check the vote link | ⑧ Reader 👍/👎 votes saved to a Data table |
| Check the vote link | code | Validates vote webhook query parameters | Reader clicks 👍 or 👎 | Valid vote? | ⑧ Reader 👍/👎 votes saved to a Data table |
| Valid vote? | if | Validates vote item ID presence | Check the vote link | Save the reader vote, Reply: invalid link | ⑧ Reader 👍/👎 votes saved to a Data table |
| Save the reader vote | dataTable | Upserts reader vote into Data Table | Valid vote? | Reply: vote saved | ⑧ Reader 👍/👎 votes saved to a Data table |
| Reply: vote saved | respondToWebhook | Responds with HTML confirmation | Save the reader vote | None | ⑧ Reader 👍/👎 votes saved to a Data table |
| Reply: invalid link | respondToWebhook | Responds with HTTP 400 invalid link error | Valid vote? | None | ⑧ Reader 👍/👎 votes saved to a Data table |
| On workflow error | errorTrigger | Catches unhandled workflow exceptions | None | Error alert settings | ⑨ Any failure: alert with a fix hint |
| Error alert settings | set | Assigns alert chat ID | On workflow error | Explain the failure | ⑨ Any failure: alert with a fix hint |
| Explain the failure | code | Analyzes error and generates remediation hint | Error alert settings | Telegram: workflow failed | ⑨ Any failure: alert with a fix hint |
| Telegram: workflow failed | telegram | Sends error alert notification | Explain the failure | None | ⑨ Any failure: alert with a fix hint |

---

### 4. Reproducing the Workflow from Scratch

To recreate this workflow manually in n8n, perform the following steps in sequence:

1. **Trigger Node:**
   - Create a **Schedule Trigger** (`n8n-nodes-base.scheduleTrigger`) named `Every day at 7 AM`. Set interval to daily at hour `7`.

2. **Configuration Node:**
   - Create a **Set** node (`n8n-nodes-base.set`) named `Config: sources, taste, layout, learning`. Populate assignments with parameters including `paperName`, `siteUrl`, `githubOwner`, `githubRepo`, `githubBranch`, `issuePath`, `timezone`, `targetLanguage`, `editorialTaste`, `feedsJson`, `sectionsJson`, `useJev`, and scoring limits.
   - Connect `Every day at 7 AM` to `Config: sources, taste, layout, learning`.

3. **Database Setup:**
   - Create a **Data Table** node (`n8n-nodes-base.dataTable`) named `Ensure votes table`. Configure resource as `table`, operation as `create`, table name `daily_paper_votes`, and define columns (`itemId`, `vote`, `source`, `section`, `tags`, `issueDate`, `votedAt`). Enable `createIfNotExists`. Connect `Config: sources, taste, layout, learning` here.
   - Create a second **Data Table** node named `Ensure feed health table`. Configure resource as `table`, operation as `create`, table name `daily_paper_feed_health`, and define columns (`url`, `name`, `section`, `status`, `failStreak`, `items`, `newestAt`, `lastCheckedAt`, `note`). Enable `createIfNotExists`. Connect `Ensure votes table` here.

4. **Feedback Processing:**
   - Create a **Data Table** node named `Load reader votes`. Set resource to `row`, operation to `get`, return all `true`, data table `daily_paper_votes`. Set `OnError` to `continueRegularOutput` with `alwaysOutputData: true`. Connect `Ensure feed health table` here.
   - Create a **Code** node named `Turn votes into weights`. Insert the JavaScript aggregation logic to compute source/section weights and taste modifier notes based on past votes. Connect `Load reader votes` here.

5. **Feed Ingestion & Health:**
   - Create a **Data Table** node named `Load feed health`. Set resource to `row`, operation to `get`, return all `true`, data table `daily_paper_feed_health`. Set `OnError` to `continueRegularOutput` with `alwaysOutputData: true`. Connect `Turn votes into weights` here.
   - Create a **Code** node named `Expand RSS sources` to parse `feedsJson` into individual feed items. Connect `Load feed health` here.
   - Create an **HTTP Request** node named `Read RSS`. Set URL to `={{ $json.url }}`, method GET, timeout 20,000ms, batching enabled, and response format text output to `xml`. Add User-Agent and Accept headers. Connect `Expand RSS sources` here.
   - Create a **Code** node named `Check feed health` to analyze feed freshness and failure streaks. Connect `Read RSS` here.
   - Create a **Data Table** node named `Save feed health`. Set resource to `row`, operation `upsert`, match condition `url`, table `daily_paper_feed_health`. Connect `Check feed health` here.
   - Create a **Code** node named `Normalize, dedupe, keep last 24h` to parse RSS/Atom XML, strip UTM parameters, and drop duplicates. Connect `Read RSS` here.

6. **Scoring Pipeline:**
   - Create an **If** node named `Score with Jev?`. Condition evaluates `{{ $('Config: sources, taste, layout, learning').first().json.useJev }}`. Connect `Normalize, dedupe, keep last 24h` here.
   - *Jev Branch:*
     - Create a **Code** node named `Build Jev scoring request`. Connect to True branch of `Score with Jev?`.
     - Create an **HTTP Request** node named `Jev scores relevance and importance`. POST to `https://api.typesafe.ai/v1/systemone` using HTTP Bearer authentication. Connect `Build Jev scoring request` here.
     - Create a **Code** node named `Read Jev scores`. Connect `Jev scores relevance and importance` here.
   - *OpenAI Branch:*
     - Create a **Code** node named `Build OpenAI scoring batches`. Connect to False branch of `Score with Jev?`.
     - Create an **HTTP Request** node named `OpenAI scores relevance and importance`. POST to `https://api.openai.com/v1/chat/completions` using OpenAI API credentials. Connect `Build OpenAI scoring batches` here.
     - Create a **Code** node named `Read OpenAI scores`. Connect `OpenAI scores relevance and importance` here.

7. **Ranking & Deduplication:**
   - Create a **Code** node named `Apply learned weights and rank`. Connect both `Read Jev scores` and `Read OpenAI scores` outputs here.
   - Create a **Code** node named `Build same-event check`. Connect `Apply learned weights and rank` here.
   - Create an **HTTP Request** node named `LLM groups same events`. POST to `https://api.openai.com/v1/chat/completions` with structured JSON schema. Connect `Build same-event check` here.
   - Create a **Code** node named `Merge same-event stories`. Connect `LLM groups same events` here.

8. **Rewriting & Publishing:**
   - Create a **Code** node named `Build LLM editor request per section`. Connect `Merge same-event stories` here.
   - Create an **HTTP Request** node named `LLM rewrites into one format (target language)`. POST to `https://api.openai.com/v1/chat/completions` using OpenAI API credentials. Connect `Build LLM editor request per section` here.
   - Create a **Code** node named `Collect all sections`. Connect `LLM rewrites into one format (target language)` here.
   - Create a **Code** node named `Build brief request`. Connect `Collect all sections` here.
   - Create an **HTTP Request** node named `LLM writes the daily brief`. POST to `https://api.openai.com/v1/chat/completions`. Connect `Build brief request` here.
   - Create an **HTTP Request** node named `List published issues`. GET request to GitHub contents API for issues path using GitHub API credentials. Connect `LLM writes the daily brief` here.
   - Create a **Code** node named `Build the issue JSON`. Connect `List published issues` here.
   - Create an **HTTP Request** node named `Commit to GitHub`. PUT request to GitHub contents API with Base64 content. Connect `Build the issue JSON` here.
   - Create a **Wait** node named `Wait for deploy to start`. Set amount to 45 seconds. Connect `Commit to GitHub` here.
   - Create an **HTTP Request** node named `Check Cloudflare build result`. GET request to GitHub check-runs API. Connect `Wait for deploy to start` and `Wait 30 more seconds`. Connect here.
   - Create a **Code** node named `Evaluate deploy result`. Connect `Check Cloudflare build result` here.
   - Create an **If** node named `Deploy finished?`. Evaluates `{{ $json.done }}`. Connect `Evaluate deploy result` here.
   - Create a **Wait** node named `Wait 30 more seconds`. Set amount to 30 seconds. Connect to False branch of `Deploy finished?`, and connect its output back to `Check Cloudflare build result`.
   - Create an **If** node named `Deploy succeeded?`. Evaluates `{{ $json.ok }}`. Connect to True branch of `Deploy finished?`.
   - *Success Branch:*
     - Create a **Code** node named `Telegram: build widget card`. Connect to True branch of `Deploy succeeded?`.
     - Create an **HTTP Request** node named `Telegram: send widget`. POST to `https://api.telegram.org/bot{token}/sendWidget`. Connect `Telegram: build widget card` here.
     - Create an **If** node named `Widget sent?`. Evaluates `{{ $json.ok === true }}`. Connect `Telegram: send widget` here.
     - Create a **Telegram** node named `Telegram: send issue URL`. Connect to False branch of `Widget sent?`.
   - *Failure Branch:*
     - Create a **Telegram** node named `Telegram: deploy failed`. Connect to False branch of `Deploy succeeded?`.

9. **Feedback Webhook:**
   - Create a **Webhook** node (`n8n-nodes-base.webhook`) named `Reader clicks 👍 or 👎`. Set path to `daily-paper-vote`, method GET, response mode `responseNode`.
   - Create a **Code** node named `Check the vote link` to validate query parameters. Connect `Reader clicks 👍 or 👎` here.
   - Create an **If** node named `Valid vote?`. Evaluates `{{ $json.itemId !== '' }}`. Connect `Check the vote link` here.
   - Create a **Data Table** node named `Save the reader vote`. Resource `row`, operation `upsert`, match `itemId`, table `daily_paper_votes`. Connect to True branch of `Valid vote?`.
   - Create a **Respond to Webhook** node (`n8n-nodes-base.respondToWebhook`) named `Reply: vote saved`. Set response code 200, Content-Type `text/html; charset=utf-8`, and confirmation body. Connect `Save the reader vote` here.
   - Create a **Respond to Webhook** node named `Reply: invalid link`. Set response code 400, Content-Type `text/html; charset=utf-8`, and error body. Connect to False branch of `Valid vote?`.

10. **Error Handling Workflow:**
    - Create an **Error Trigger** node (`n8n-nodes-base.errorTrigger`) named `On workflow error`.
    - Create a **Set** node named `Error alert settings` defining `alertChatId`. Connect `On workflow error` here.
    - Create a **Code** node named `Explain the failure` to parse errors and generate remediation hints. Connect `Error alert settings` here.
    - Create a **Telegram** node named `Telegram: workflow failed`. Connect `Explain the failure` here.
    - *Note:* In workflow settings, assign this error flow as the global error handler.

---

### 5. General Notes & Resources

| Note Content | Context or Link |
| :--- | :--- |
| Live demo site showcasing published layout and interactive widgets | [Daily Paper Template Live Demo](https://daily-paper-template.pages.dev) |
| Video walkthrough detailing setup and architectural flow | [YouTube Video Walkthrough](https://www.youtube.com/watch?v=8r2Uj1l25zg) |