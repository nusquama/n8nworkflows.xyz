Send daily RSS job digests to Slack with GPT-4o-mini summaries

https://n8nworkflows.xyz/workflows/send-daily-rss-job-digests-to-slack-with-gpt-4o-mini-summaries-23239


# Send daily RSS job digests to Slack with GPT-4o-mini summaries

### 1. Workflow Overview

This workflow automates the collection, filtering, AI summarization, and distribution of daily job postings from multiple RSS feeds directly to a designated Slack channel. It runs on a scheduled basis, processes raw RSS data to remove duplicates and irrelevant entries, generates an insightful briefing via an OpenAI-compatible language model, and posts a clean, formatted digest. If no new matching items are found, the workflow gracefully terminates without generating empty notifications.

The logic is organized into three functional blocks:
- **1.1 Trigger & Configuration:** Initializes the workflow on a daily schedule and defines global parameters (feed URLs, keywords, lookback window, item caps, and Slack destination).
- **1.2 Data Collection & Normalization:** Expands the feed configuration, reads multiple RSS feeds in parallel, filters items based on publication recency and keyword relevance, and deduplicates links using workflow static data.
- **1.3 AI Summarization & Delivery:** Evaluates whether new items exist, requests an AI-generated summary from an OpenAI-compatible endpoint, formats the final message payload, and posts the digest to Slack.

---

### 2. Block-by-Block Analysis

#### 2.1 Trigger & Configuration
This block initiates the workflow daily and establishes the operational parameters used across subsequent data processing and filtering steps.

- **Nodes Involved:** 
  - `Every morning at 08:00`
  - `Config`

- **Node Details:**
  - **Every morning at 08:00**
    - *Type and Technical Role:* `n8n-nodes-base.scheduleTrigger` (Schedule Trigger)
    - *Configuration Choices:* Triggers execution every day at hour 8 and minute 0.
    - *Key Expressions:* None.
    - *Input/Output Connections:* Output connects to `Config`.
    - *Edge Cases/Failures:* Missed executions if n8n is offline at 08:00 depend on server uptime and catch-up configurations.
  - **Config**
    - *Type and Technical Role:* `n8n-nodes-base.set` (Edit Fields)
    - *Configuration Choices:* Sets static operational variables: `SLACK_CHANNEL_ID`, `FEED_URLS`, `INCLUDE_KEYWORDS`, `LOOKBACK_HOURS` (26), and `MAX_ITEMS` (8).
    - *Key Expressions:* Static string and number assignments.
    - *Input/Output Connections:* Input from `Every morning at 08:00`; output connects to `Expand feed list`.
    - *Edge Cases/Failures:* Invalid data types or malformed channel IDs will cause downstream integration errors.

---

#### 2.2 Data Collection & Normalization
This block splits feed URLs, reads RSS items concurrently, filters out stale or irrelevant entries, and tracks sent links to prevent duplicate notifications.

- **Nodes Involved:**
  - `Expand feed list`
  - `Read job feeds`
  - `Normalize new postings`

- **Node Details:**
  - **Expand feed list**
    - *Type and Technical Role:* `n8n-nodes-base.code` (Code Node)
    - *Configuration Choices:* Splits the comma-separated `FEED_URLS` string from the Config node into individual item objects.
    - *Key expressions or variables used:* `$('Config').first().json.FEED_URLS`
    - *Input/Output Connections:* Input from `Config`; output connects to `Read job feeds`.
    - *Edge Cases/Failures:* Throws an error if no valid URLs starting with `http` are provided.
  - **Read job feeds**
    - *Type and Technical Role:* `n8n-nodes-base.rssFeedRead` (RSS Feed Read)
    - *Configuration Choices:* Reads RSS feed items dynamically from the incoming `feedUrl`. Configured with `onError: continueRegularOutput` so a failing feed does not block others.
    - *Key expressions or variables used:* `={{ $json.feedUrl }}`
    - *Input/Output Connections:* Input from `Expand feed list`; output connects to `Normalize new postings`.
    - *Edge Cases/Failures:* Network timeouts or malformed XML in third-party feeds; handled by continuing regular output.
  - **Normalize new postings**
    - *Type and Technical Role:* `n8n-nodes-base.code` (Code Node)
    - *Configuration Choices:* Filters postings by lookback window, checks keyword inclusion, cleans tracking parameters from URLs, checks against workflow static memory for duplicates, caps items at `MAX_ITEMS`, and prunes memory past 1,500 entries.
    - *Key expressions or variables used:* `$('Config').first().json`, `$getWorkflowStaticData('global')`, `$input.all()`
    - *Input/Output Connections:* Input from `Read job feeds`; output connects to `Any new postings?`.
    - *Edge Cases/Failures:* Missing publication dates default to exclusion; regex failures on malformed URLs fall back to raw links.

---

#### 2.3 AI Summarization & Delivery
This block inspects the item count, queries an OpenAI-compatible API for an executive summary, builds a structured Slack message (with a fallback if the API fails), and sends the notification.

- **Nodes Involved:**
  - `Any new postings?`
  - `Summarize new postings`
  - `Format Slack digest`
  - `Post digest to Slack`
  - `Nothing new — stay quiet`

- **Node Details:**
  - **Any new postings?**
    - *Type and Technical Role:* `n8n-nodes-base.if` (If Node)
    - *Configuration Choices:* Evaluates whether the job count is greater than zero.
    - *Key expressions or variables used:* `={{ $json.count }}`
    - *Input/Output Connections:* Input from `Normalize new postings`; True branch connects to `Summarize new postings`, False branch connects to `Nothing new — stay quiet`.
    - *Edge Cases/Failures:* Type validation issues if count is undefined.
  - **Summarize new postings**
    - *Type and Technical Role:* `n8n-nodes-base.httpRequest` (HTTP Request)
    - *Configuration Choices:* Sends a POST request to an OpenAI-compatible endpoint with a 60-second timeout, utilizing generic header authentication (`Authorization: Bearer <API_KEY>`). Configured with `onError: continueRegularOutput`.
    - *Key expressions or variables used:* `={{ JSON.stringify(...) }}` incorporating `$json.jobs`
    - *Input/Output Connections:* Input from `Any new postings?` (True); output connects to `Format Slack digest`.
    - *Edge Cases/Failures:* API rate limits, authentication failures, or invalid model parameters; handled by `continueRegularOutput` to allow downstream fallback formatting.
  - **Format Slack digest**
    - *Type and Technical Role:* `n8n-nodes-base.code` (Code Node)
    - *Configuration Choices:* Parses the LLM response. If the AI summary is present, includes it; otherwise, appends a fallback notice. Generates a markdown-formatted linked list.
    - *Key expressions or variables used:* `$('Normalize new postings').first().json`, `$input.first().json`
    - *Input/Output Connections:* Input from `Summarize new postings`; output connects to `Post digest to Slack`.
    - *Edge Cases/Failures:* Unexpected JSON structures from the LLM endpoint default safely to empty string summaries.
  - **Post digest to Slack**
    - *Type and Technical Role:* `n8n-nodes-base.slack` (Slack Node)
    - *Configuration Choices:* Posts a message to a specific channel using a Slack credential and dynamic channel ID.
    - *Key expressions or variables used:* `={{ $json.text }}`, `={{ $('Config').first().json.SLACK_CHANNEL_ID }}`
    - *Input/Output Connections:* Input from `Format Slack digest`; terminal node.
    - *Edge Cases/Failures:* Missing Slack app permissions in the target channel or invalid channel IDs.
  - **Nothing new — stay quiet**
    - *Type and Technical Role:* `n8n-nodes-base.noOp` (No Operation)
    - *Configuration Choices:* Serves as a terminal node for empty result sets to terminate execution cleanly without sending messages.
    - *Key expressions or variables used:* None.
    - *Input/Output Connections:* Input from `Any new postings?` (False); terminal node.
    - *Edge Cases/Failures:* None.

---

### 3. Summary Table

| Node Name | Node Type | Functional Role | Input Node(s) | Output Node(s) | Sticky Note |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `Overview` | `n8n-nodes-base.stickyNote` | Documentation and setup instructions | None | None | How it works Reads your job feeds every morning at 08:00 and posts one short digest to Slack, so you can scan new openings without opening five browser tabs. Each run splits the comma-separated FEED_URLS list, reads every RSS feed, keeps postings from the last LOOKBACK_HOURS that match INCLUDE_KEYWORDS, and drops anything it has already sent by remembering links in workflow static data. Surviving postings, up to MAX_ITEMS, go to an OpenAI-compatible chat model for a three-line summary; the summary and a linked list are then posted to your channel. When nothing new arrived the run ends without a message.<br><br>Setup<br>1. Add a Slack credential, invite the app to the channel, and put the channel ID (channel name > About > Channel ID) in SLACK_CHANNEL_ID.<br>2. In Config set FEED_URLS, INCLUDE_KEYWORDS (empty means no keyword filter), LOOKBACK_HOURS and MAX_ITEMS.<br>3. Create a Header Auth credential: Name "Authorization", Value "Bearer YOUR_API_KEY", and select it in Summarize new postings. Any OpenAI-compatible /chat/completions endpoint works; change the URL for OpenRouter, Groq or a local model, and the model name in the JSON body. If a provider rejects a parameter (for example Anthropic's newer models refuse temperature), delete that parameter from the JSON body.<br>4. Run once manually, confirm the Slack message, then activate.<br><br>Customization<br>Swap in niche job boards or a company careers feed, change the 08:00 trigger, or disable Summarize new postings to post the plain list: the digest falls back to the list automatically when the model call fails. |
| `Section — collect` | `n8n-nodes-base.stickyNote` | Visual grouping for collection phase | None | None | Collect postings Reads every feed in FEED_URLS, keeps recent postings that match your keywords, and skips links it already sent. |
| `Every morning at 08:00` | `n8n-nodes-base.scheduleTrigger` | Triggers the workflow daily at 08:00 | None | `Config` | |
| `Config` | `n8n-nodes-base.set` | Sets global configuration variables | `Every morning at 08:00` | `Expand feed list` | Everything you need to change lives here. |
| `Expand feed list` | `n8n-nodes-base.code` | Splits comma-separated feed URLs into individual items | `Config` | `Read job feeds` | |
| `Read job feeds` | `n8n-nodes-base.rssFeedRead` | Reads items from dynamic RSS feed URLs | `Expand feed list` | `Normalize new postings` | A feed that is down does not stop the other feeds. |
| `Normalize new postings` | `n8n-nodes-base.code` | Filters items by recency, keywords, and deduplication | `Read job feeds` | `Any new postings?` | Recency filter, keyword filter, duplicate filter. |
| `Any new postings?` | `n8n-nodes-base.if` | Checks if new postings exist | `Normalize new postings` | `Summarize new postings`, `Nothing new — stay quiet` | |
| `Section — summarize` | `n8n-nodes-base.stickyNote` | Visual grouping for summary and posting phase | None | None | Summarize and post One optional AI summary plus the linked list. Nothing new means no message. |
| `Summarize new postings` | `n8n-nodes-base.httpRequest` | Calls OpenAI-compatible API for job summaries | `Any new postings?` (True) | `Format Slack digest` | Optional step. Any OpenAI-compatible endpoint works. |
| `Format Slack digest` | `n8n-nodes-base.code` | Formats Slack message with AI summary or fallback | `Summarize new postings` | `Post digest to Slack` | |
| `Post digest to Slack` | `n8n-nodes-base.slack` | Posts final digest message to Slack | `Format Slack digest` | None | |
| `Nothing new — stay quiet` | `n8n-nodes-base.noOp` | Terminates execution when no new items exist | `Any new postings?` (False) | None | |

---

### 4. Reproducing the Workflow from Scratch

1. **Create the Trigger Node:**
   - Add a **Schedule Trigger** node named `Every morning at 08:00`.
   - Set parameters: Interval: `Days`, Hour: `8`, Minute: `0`.
2. **Create the Configuration Node:**
   - Add an **Edit Fields (Set)** node named `Config`.
   - Add the following string/number assignments:
     - `SLACK_CHANNEL_ID` (String): `YOUR_SLACK_CHANNEL_ID`
     - `FEED_URLS` (String): `https://hnrss.org/jobs,https://weworkremotely.com/categories/remote-programming-jobs.rss`
     - `INCLUDE_KEYWORDS` (String): `engineer,developer,designer,product,intern`
     - `LOOKBACK_HOURS` (Number): `26`
     - `MAX_ITEMS` (Number): `8`
   - Connect `Every morning at 08:00` output to `Config`.
3. **Create the Feed Expansion Node:**
   - Add a **Code** node named `Expand feed list`.
   - Insert JavaScript code to split `FEED_URLS` by comma, trim whitespace, filter out non-HTTP entries, and return items with `feedUrl`.
   - Connect `Config` output to `Expand feed list`.
4. **Create the RSS Reader Node:**
   - Add an **RSS Feed Read** node named `Read job feeds`.
   - Set URL parameter to `={{ $json.feedUrl }}`.
   - Configure error handling (`On Error`) to **Continue Regular Output**.
   - Connect `Expand feed list` output to `Read job feeds`.
5. **Create the Normalization Node:**
   - Add a **Code** node named `Normalize new postings`.
   - Insert JavaScript code to parse config keywords, compute lookback timestamps, clean tracking parameters from URLs (`utm_`, `ref`, `source`, `fbclid`, `gclid`), check against workflow static data (`$getWorkflowStaticData('global')`) for duplicates, apply keyword matching, cap items at `MAX_ITEMS`, update tracked links, and prune old entries past 1,500 items.
   - Connect `Read job feeds` output to `Normalize new postings`.
6. **Create the Branching Decision Node:**
   - Add an **If** node named `Any new postings?`.
   - Set condition: Left Value `={{ $json.count }}`, Operator `Greater Than`, Right Value `0`.
   - Connect `Normalize new postings` output to `Any new postings?`.
7. **Create the AI Summary Node:**
   - Add an **HTTP Request** node named `Summarize new postings`.
   - Set Method to `POST`, URL to `https://api.openai.com/v1/chat/completions`.
   - Set Authentication to **Generic Credential Type** -> **Header Auth** (create a credential with Name: `Authorization` and Value: `Bearer <API_KEY>`).
   - Configure Request Body (JSON) with model `gpt-4o-mini`, temperature `0.3`, and prompt referencing `$json.jobs`.
   - Set timeout to `60000ms` and configure error handling to **Continue Regular Output**.
   - Connect the True branch of `Any new postings?` to `Summarize new postings`.
8. **Create the Fallback & Formatting Node:**
   - Add a **Code** node named `Format Slack digest`.
   - Insert JavaScript code to extract the LLM summary response, format individual job list entries into markdown links with sources, and build a fallback notice if the AI response fails.
   - Connect `Summarize new postings` output to `Format Slack digest`.
9. **Create the Slack Delivery Node:**
   - Add a **Slack** node named `Post digest to Slack`.
   - Set Resource to `Message`, Operation to `Post`.
   - Configure Channel mapping to **Expression** with value `={{ $('Config').first().json.SLACK_CHANNEL_ID }}` and set Text to `={{ $json.text }}`.
   - Configure with valid Slack OAuth2 credentials.
   - Connect `Format Slack digest` output to `Post digest to Slack`.
10. **Create the Terminal No-Op Node:**
    - Add a **No Operation (NoOp)** node named `Nothing new — stay quiet`.
    - Connect the False branch of `Any new postings?` to `Nothing new — stay quiet`.

---

### 5. General Notes & Resources

| Note Content | Context or Link |
| :--- | :--- |
| External RSS Feed Sources | Uses public endpoints such as Hacker News RSS (`https://hnrss.org/jobs`) and We Work Remotely (`https://weworkremotely.com/categories/remote-programming-jobs.rss`). |
| OpenAI-Compatible API Providers | Compatible with OpenAI, OpenRouter, Groq, or local inference servers by adjusting the endpoint URL and model identifier in the HTTP Request node. |