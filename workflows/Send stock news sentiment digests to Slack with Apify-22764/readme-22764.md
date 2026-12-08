Send stock news sentiment digests to Slack with Apify

https://n8nworkflows.xyz/workflows/send-stock-news-sentiment-digests-to-slack-with-apify-22764


# Send stock news sentiment digests to Slack with Apify

### 1. Workflow Overview

This workflow automates the retrieval, analysis, and distribution of financial news sentiment digests directly to a Slack channel. Its primary purpose is to save traders and analysts time by filtering out market noise and delivering only high-impact, newly published news articles related to a specified stock watchlist. The workflow evaluates articles using a sentiment scoring system ranging from -1 (bearish) to +1 (bullish), groups strong signals by ticker, and compiles them into a structured report.

The workflow logic is divided into four functional blocks:
- **1.1 Schedule and Watchlist Initialization:** Triggers execution on a recurring weekday schedule and defines parameters such as target tickers, watchlist identifiers, sentiment thresholds, and display limits.
- **1.2 Data Retrieval and Execution:** Calls an external Apify Actor synchronously to fetch only new news items and composite sentiment scores for the designated tickers.
- **1.3 Filtering, Formatting, and Delivery:** Filters out articles failing to meet the absolute sentiment threshold, aggregates them by ticker with score indicators and hyperlinks, and posts the final digest to Slack.
- **1.4 Error Handling:** Captures runtime failures from the Apify data retrieval block and routes alert messages to Slack.

---

### 2. Block-by-Block Analysis

#### Block 1.1: Schedule and Watchlist Initialization
- **Overview:** This block establishes the timing cadence for the automation and injects the baseline configuration parameters required by downstream processing nodes.
- **Nodes Involved:** 
  - `Every weekday 07:30`
  - `Set watchlist`
- **Node Details:**
  - **Every weekday 07:30**
    - *Type and Technical Role:* Schedule Trigger node executing the workflow based on a cron expression.
    - *Configuration Choices:* Configured to run at 07:30 UTC, Monday through Friday (`30 7 * * 1-5`).
    - *Key Expressions or Variables:* Cron expression parameter.
    - *Input and Output Connections:* Input: None (Trigger); Output: Connects to `Set watchlist`.
    - *Version-Specific Requirements:* TypeVersion 1.2.
    - *Edge Cases or Potential Failure Types:* None.
  - **Set watchlist**
    - *Type and Technical Role:* Set (Edit Fields) node used to declare static variables and configuration profiles.
    - *Configuration Choices:* Initializes `tickers` (`AAPL, NVDA, TSLA`), `watchlistId` (`n8n-slack-digest`), `minScore` (`0.3`), `articlesPerTicker` (`10`), and `maxHeadlinesPerTicker` (`5`).
    - *Key Expressions or Variables:* Static string and numeric parameter assignments.
    - *Input and Output Connections:* Input: `Every weekday 07:30`; Output: Connects to `Run sentiment Actor`.
    - *Version-Specific Requirements:* TypeVersion 3.4.
    - *Edge Cases or Potential Failure Types:* Invalid data types if modified manually.
    - *Sub-Workflow Reference:* None.

---

#### Block 1.2: Data Retrieval and Execution
- **Overview:** This block interacts with the Apify platform to fetch processed news articles and sentiment metrics synchronously for the defined ticker watchlist.
- **Nodes Involved:**
  - `Run sentiment Actor`
- **Node Details:**
  - **Run sentiment Actor**
    - *Type and Technical Role:* HTTP Request node communicating with the Apify REST API.
    - *Configuration Choices:* Sends a POST request to the Apify Financial News Sentiment Actor (`scionic_dev~financial-news-sentiment/run-sync-get-dataset-items`). Configured with a 300-second timeout and generic Header Authentication (`Authorization: Bearer <TOKEN>`). It utilizes `onError: continueErrorOutput` to route errors to the error-handling branch.
    - *Key Expressions or Variables:* Dynamically constructs the JSON payload using JavaScript:
      ```javascript
      ={{ JSON.stringify({ tickers: $json.tickers.split(',').map(t => t.trim().toUpperCase()).filter(Boolean), maxArticles: Math.min(200, $json.articlesPerTicker * $json.tickers.split(',').filter(t => t.trim()).length), onlyNewArticles: true, watchlistId: $json.watchlistId, includeRawText: false, enrichWithMarketData: false }) }}
      ```
    - *Input and Output Connections:* Input: `Set watchlist`; Output (Main): Connects to `Keep strong signals`; Output (Error): Connects to `Alert on failed run`.
    - *Version-Specific Requirements:* TypeVersion 4.2.
    - *Edge Cases or Potential Failure Types:* Authentication failures (bad API token), timeout exceptions (>300s), insufficient Apify credits, or invalid JSON payload formatting.
    - *Sub-Workflow Reference:* None.

---

#### Block 1.3: Filtering, Formatting, and Delivery
- **Overview:** This block processes the raw Apify output, drops irrelevant articles based on sentiment strength, formats the remaining data into a structured message layout, and transmits the final digest to a Slack channel.
- **Nodes Involved:**
  - `Keep strong signals`
  - `Build digest per ticker`
  - `Post digest to Slack`
- **Node Details:**
  - **Keep strong signals**
    - *Type and Technical Role:* Filter node used to isolate articles with significant market sentiment.
    - *Configuration Choices:* Evaluates incoming data using loose type validation and an absolute value comparison against the configured threshold.
    - *Key Expressions or Variables:* 
      - Left Value: `={{ Math.abs($json.composite_score ?? 0) }}`
      - Right Value: `={{ $('Set watchlist').first().json.minScore }}`
      - Operator: Greater than or equal (`gte`)
    - *Input and Output Connections:* Input: `Run sentiment Actor` (Main); Output: Connects to `Build digest per ticker`.
    - *Version-Specific Requirements:* TypeVersion 2.2.
    - *Edge Cases or Potential Failure Types:* Missing `composite_score` properties resulting in fallback evaluation to `0`.
  - **Build digest per ticker**
    - *Type and Technical Role:* Code node executing custom JavaScript to aggregate, sort, and format news items into a Slack-compatible message structure.
    - *Configuration Choices:* Iterates through filtered items, groups them by stock ticker, calculates score averages, applies visual emoji indicators (`:large_green_circle:` or `:red_circle:`), and truncates lists based on the `maxHeadlinesPerTicker` limit.
    - *Key Expressions or Variables:* Internal custom JS mapping functions reading upstream configurations from the `Set watchlist` node.
    - *Input and Output Connections:* Input: `Keep strong signals`; Output: Connects to `Post digest to Slack`.
    - *Version-Specific Requirements:* TypeVersion 2.3.
    - *Edge Cases or Potential Failure Types:* Returns an empty array if no articles pass the initial filter, halting downstream execution.
  - **Post digest to Slack**
    - *Type and Technical Role:* Slack node for dispatching rich notifications.
    - *Configuration Choices:* Posts text messages to a selected channel with link unfurling disabled (`unfurl_links: false`, `unfurl_media: false`).
    - *Key Expressions or Variables:* `={{ $json.text }}`
    - *Input and Output Connections:* Input: `Build digest per ticker`; Output: None (Terminal node).
    - *Version-Specific Requirements:* TypeVersion 2.3.
    - *Edge Cases or Potential Failure Types:* Slack OAuth token expiration, invalid channel ID configuration, or exceeding Slack message size limitations.

---

#### Block 1.4: Error Alert
- **Overview:** This block intercepts execution failures from the data retrieval step and notifies the designated monitoring channel.
- **Nodes Involved:**
  - `Alert on failed run`
- **Node Details:**
  - **Alert on failed run**
    - *Type and Technical Role:* Slack node dedicated to operational error reporting.
    - *Configuration Choices:* Sends a warning alert message containing sanitized error payloads to the configured Slack channel.
    - *Key Expressions or Variables:* 
      ```javascript
      =:warning: News sentiment run failed: {{ $json.error?.message || JSON.stringify($json.error || $json).slice(0, 300) }}
      ```
    - *Input and Output Connections:* Input: `Run sentiment Actor` (Error Output); Output: None (Terminal node).
    - *Version-Specific Requirements:* TypeVersion 2.3.
    - *Edge Cases or Potential Failure Types:* Slack credential misconfiguration preventing alert delivery.

---

### 3. Summary Table

| Node Name | Node Type | Functional Role | Input Node(s) | Output Node(s) | Sticky Note |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Overview** | `stickyNote` | Documentation placeholder detailing high-level logic, setup guidelines, costs, and customization options. | None | None | ## Stock news sentiment digest to Slack<br><br>### How it works... |
| **Section: watchlist** | `stickyNote` | Visual grouping note for schedule and watchlist configuration. | None | None | ## 1. Schedule and watchlist<br>Weekdays at 07:30 UTC... |
| **Section: fetch** | `stickyNote` | Visual grouping note for Apify data retrieval. | None | None | ## 2. Fetch and score news<br>One Apify call returns only articles... |
| **Section: digest** | `stickyNote` | Visual grouping note for data filtering, formatting, and posting. | None | None | ## 3. Keep strong signals and post<br>Drops weak scores, groups by ticker... |
| **Section: errors** | `stickyNote` | Visual grouping note for error handling and alerting. | None | None | ## Error alert<br>Runs when the Apify call fails... |
| **Every weekday 07:30** | `scheduleTrigger` | Triggers the workflow execution on a scheduled cron basis. | None | Set watchlist | ## 1. Schedule and watchlist<br>Weekdays at 07:30 UTC... |
| **Set watchlist** | `set` | Defines core watchlist parameters, ticker symbols, and thresholds. | Every weekday 07:30 | Run sentiment Actor | ## 1. Schedule and watchlist<br>Weekdays at 07:30 UTC... |
| **Run sentiment Actor** | `httpRequest` | Executes the Apify Financial News Sentiment Actor via API request. | Set watchlist | Keep strong signals, Alert on failed run | ## 2. Fetch and score news<br>One Apify call returns only articles... |
| **Keep strong signals** | `filter` | Retains articles meeting or exceeding the absolute composite sentiment score. | Run sentiment Actor | Build digest per ticker | ## 3. Keep strong signals and post<br>Drops weak scores, groups by ticker... |
| **Build digest per ticker** | `code` | Aggregates, sorts, and formats filtered articles into a Slack-ready digest. | Keep strong signals | Post digest to Slack | ## 3. Keep strong signals and post<br>Drops weak scores, groups by ticker... |
| **Post digest to Slack** | `slack` | Transmits the final formatted stock sentiment report to Slack. | Build digest per ticker | None | ## 3. Keep strong signals and post<br>Drops weak scores, groups by ticker... |
| **Alert on failed run** | `slack` | Sends an operational error message to Slack if the Apify request fails. | Run sentiment Actor | None | ## Error alert<br>Runs when the Apify call fails... |

---

### 4. Reproducing the Workflow from Scratch

1. **Create the Schedule Trigger Node:**
   - Add a **Schedule Trigger** node named `Every weekday 07:30`.
   - Set the trigger interval mode to `Cron Expression`.
   - Set the expression value to `30 7 * * 1-5`.

2. **Create the Watchlist Configuration Node:**
   - Add a **Set** (Edit Fields) node named `Set watchlist`.
   - Configure the following assignments:
     - `tickers` (String): `AAPL, NVDA, TSLA`
     - `watchlistId` (String): `n8n-slack-digest`
     - `minScore` (Number): `0.3`
     - `articlesPerTicker` (Number): `10`
     - `maxHeadlinesPerTicker` (Number): `5`
   - Connect `Every weekday 07:30` to `Set watchlist`.

3. **Create the Apify Integration Node:**
   - Add an **HTTP Request** node named `Run sentiment Actor`.
   - Set the method to `POST` and URL to `https://api.apify.com/v2/acts/scionic_dev~financial-news-sentiment/run-sync-get-dataset-items`.
   - Set **Authentication** to `Generic Credential Type` -> `Header Auth`. Configure credentials with header name `Authorization` and value `Bearer YOUR_APIFY_TOKEN`.
   - Under Options, add a timeout property set to `300000` milliseconds.
   - Set **Body** type to `JSON` and insert the expression to map parameters dynamically from the `Set watchlist` node.
   - Enable `Continue On Fail` (`onError: continueErrorOutput`) on the node.
   - Connect `Set watchlist` to the main input of `Run sentiment Actor`.

4. **Create the Sentiment Filtering Node:**
   - Add a **Filter** node named `Keep strong signals`.
   - Configure a condition where the left value expression `={{ Math.abs($json.composite_score ?? 0) }}` is greater than or equal (`gte`) to the right value expression `={{ $('Set watchlist').first().json.minScore }}`.
   - Connect the main output of `Run sentiment Actor` to `Keep strong signals`.

5. **Create the Formatting Logic Node:**
   - Add a **Code** node named `Build digest per ticker`.
   - Paste the JavaScript transformation code responsible for grouping articles by ticker, evaluating sentiment direction, appending visual indicators, and assembling the final digest text string.
   - Connect `Keep strong signals` to `Build digest per ticker`.

6. **Create the Primary Slack Delivery Node:**
   - Add a **Slack** node named `Post digest to Slack`.
   - Set resource/action to send a message to a channel. Configure authentication using valid Slack OAuth2 credentials.
   - Set the message text expression to `={{ $json.text }}` and ensure link/media unfurling options are disabled.
   - Connect `Build digest per ticker` to `Post digest to Slack`.

7. **Create the Error Handling Slack Node:**
   - Add a **Slack** node named `Alert on failed run`.
   - Connect authentication using the same Slack credential.
   - Set the message text expression to handle error payloads gracefully:
     `=:warning: News sentiment run failed: {{ $json.error?.message || JSON.stringify($json.error || $json).slice(0, 300) }}`
   - Connect the error output (second output port) of `Run sentiment Actor` to `Alert on failed run`.

---

### 5. General Notes & Resources

| Note Content | Context or Link |
| :--- | :--- |
| Apify Platform Integration & Costs | The workflow depends on the Apify Financial News Sentiment Actor. It incurs usage costs ($5 per 1,000 new articles) managed via your Apify account settings. |
| Sentiment Accuracy Warning | Sentiment scoring operates at approximately 78% accuracy on news headlines and should be utilized strictly as a preliminary filter rather than a direct trading signal. |
| Operational Limits | Execution time scales with watchlist size; keeping ticker counts around 10 ensures operations stay well within Apify's 5-minute synchronous execution timeout window. |