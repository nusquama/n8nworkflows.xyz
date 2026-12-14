Alert on missed or zero-row nightly imports with Doyouok

https://n8nworkflows.xyz/workflows/alert-on-missed-or-zero-row-nightly-imports-with-doyouok-23516


# Alert on missed or zero-row nightly imports with Doyouok

### 1. Workflow Overview

This workflow automates a nightly synchronization of product data from an external API (DummyJSON) into Google Sheets, incorporating comprehensive error tracking and silent-failure monitoring via the Doyouok integration. Its primary goal is to ensure data pipeline reliability by catching not only explicit runtime exceptions but also silent failures, such as zero-row returns, invalid data thresholds being breached, or completely missed execution schedules.

The logic is grouped into five functional blocks:
- **1.1 Schedule & Ingestion:** Triggers the pipeline every night at 02:00 and fetches product data from the target API, routing connection failures directly to incident reporting.
- **1.2 Data Validation & Filtering:** Evaluates the structure and content of the payload to ensure valid records exist before expanding the dataset, filtering out malformed or incomplete entries.
- **1.3 Transformation & Persistence:** Normalizes data columns, appends timestamps, and performs an upsert operation into Google Sheets matched on the unique product identifier (`id`).
- **1.4 Monitoring & Summarization:** Aggregates execution metrics (fetched, written, and invalid row counts) and evaluates success criteria using conditional logic.
- **1.5 Alerting & Incident Management:** Reports outcomes (success, no data, or API/sheet errors) to Doyouok, which handles secondary alerting channels (email, Telegram, Slack, Discord) and monitors for missed executions.

---

### 2. Block-by-Block Analysis

#### 2.1 Schedule & Ingestion
- **Overview:** Initiates the synchronization sequence on a cron-like schedule and performs the initial HTTP GET request to retrieve source data, capturing any transport or protocol errors.
- **Nodes Involved:** 
  - `Every night at 02:00`
  - `Fetch products`
- **Node Details:**
  - **Every night at 02:00**
    - *Type and Technical Role:* `n8n-nodes-base.scheduleTrigger` (Trigger)
    - *Configuration Choices:* Configured to trigger daily at hour 2 (02:00 AM).
    - *Key Expressions or Variables:* None.
    - *Input and Output Connections:* Output connects to `Fetch products`.
    - *Version-specific Requirements:* Version 1.2.
    - *Edge Cases or Potential Failure Types:* Failure of the n8n scheduler or server downtime (mitigated by Doyouok's missed-run detection).
  - **Fetch products**
    - *Type and Technical Role:* `n8n-nodes-base.httpRequest` (Action)
    - *Configuration Choices:* GET request to `https://dummyjson.com/products` with query parameters `limit=30` and `select=title,price,stock,category`. Error handling is set to `continueErrorOutput` to route failures.
    - *Key Expressions or Variables:* None.
    - *Input and Output Connections:* Input from `Every night at 02:00`. Main output connects to `Any valid rows?`; error output connects to `Report error to Doyouok`.
    - *Version-specific Requirements:* Version 4.2.
    - *Edge Cases or Potential Failure Types:* HTTP 4xx/5xx errors, network timeouts, or schema changes from the API provider.

#### 2.2 Data Validation & Filtering
- **Overview:** Inspects the raw API response to confirm that usable data exists, flattens the array into individual items, and filters out items lacking essential attributes like a title or a positive price.
- **Nodes Involved:**
  - `Any valid rows?`
  - `Split into rows`
  - `Keep valid rows`
- **Node Details:**
  - **Any valid rows?**
    - *Type and Technical Role:* `n8n-nodes-base.if` (Flow Control)
    - *Configuration Choices:* Evaluates whether the array filter yields a length greater than zero.
    - *Key Expressions or Variables:* `={{ ($json.products || []).filter(p => p.title && p.price > 0).length }}`
    - *Input and Output Connections:* Input from `Fetch products`. True branch connects to `Split into rows`; false branch connects to `Report no data to Doyouok`.
    - *Version-specific Requirements:* Version 2.2.
    - *Edge Cases or Potential Failure Types:* Unexpected JSON response structures where the `products` property is missing or null.
  - **Split into rows**
    - *Type and Technical Role:* `n8n-nodes-base.splitOut` (Data Transformation)
    - *Configuration Choices:* Splits items based on the field `products`.
    - *Key Expressions or Variables:* Field to split: `products`.
    - *Input and Output Connections:* Input from `Any valid rows?` (True branch). Output connects to `Keep valid rows`.
    - *Version-specific Requirements:* Version 1.
    - *Edge Cases or Potential Failure Types:* Empty arrays passing validation unexpectedly.
  - **Keep valid rows**
    - *Type and Technical Role:* `n8n-nodes-base.filter` (Flow Control)
    - *Configuration Choices:* Ensures `title` is not empty and `price` is greater than 0.
    - *Key Expressions or Variables:* `={{ $json.title }}` (not empty), `={{ $json.price }}` (> 0).
    - *Input and Output Connections:* Input from `Split into rows`. Output connects to `Pick columns`.
    - *Version-specific Requirements:* Version 2.2.
    - *Edge Cases or Potential Failure Types:* Data type mismatches (e.g., string prices instead of numbers).

#### 2.3 Transformation & Persistence
- **Overview:** Normalizes and maps specific data fields, appends an ISO timestamp, and upserts the records into a Google Sheet matched by the unique product ID.
- **Nodes Involved:**
  - `Pick columns`
  - `Upsert to sheet`
- **Node Details:**
  - **Pick columns**
    - *Type and Technical Role:* `n8n-nodes-base.set` (Data Transformation)
    - *Configuration Choices:* Explicitly assigns properties: `id` (number), `title` (string), `price` (number), `stock` (number), `category` (string), and `synced_at` (string).
    - *Key Expressions or Variables:* 
      - `id`: `={{ $json.id }}`
      - `title`: `={{ $json.title }}`
      - `price`: `={{ $json.price }}`
      - `stock`: `={{ $json.stock }}`
      - `category`: `={{ $json.category }}`
      - `synced_at`: `={{ $now.toISO() }}`
    - *Input and Output Connections:* Input from `Keep valid rows`. Output connects to `Upsert to sheet`.
    - *Version-specific Requirements:* Version 3.4.
    - *Edge Cases or Potential Failure Types:* Missing fields in the source item causing assignment errors.
  - **Upsert to sheet**
    - *Type and Technical Role:* `n8n-nodes-base.googleSheets` (Action)
    - *Configuration Choices:* Operation set to `appendOrUpdate`. Matching columns set to `id`. Error handling set to `continueErrorOutput`.
    - *Key Expressions or Variables:* Dynamic document and sheet selection bindings.
    - *Input and Output Connections:* Input from `Pick columns`. Main output connects to `Build run summary`; error output connects to `Report error to Doyouok`.
    - *Version-specific Requirements:* Version 4.5.
    - *Edge Cases or Potential Failure Types:* Google API rate limits, authentication token expiration, or schema mismatches in the target spreadsheet.

#### 2.4 Monitoring & Summarization
- **Overview:** Compiles execution statistics across preceding nodes to calculate fetched, written, and invalid row counts for reporting.
- **Nodes Involved:**
  - `Build run summary`
- **Node Details:**
  - **Build run summary**
    - *Type and Technical Role:* `n8n-nodes-base.set` (Data Transformation)
    - *Configuration Choices:* Executes once (`executeOnce: true`) to aggregate metrics from earlier nodes using node reference expressions.
    - *Key Expressions or Variables:*
      - `fetched`: `={{ $('Fetch products').first().json.products.length }}`
      - `written`: `={{ $('Upsert to sheet').all().length }}`
      - `invalid`: `={{ $('Fetch products').first().json.products.length - $('Keep valid rows').all().length }}`
    - *Input and Output Connections:* Input from `Upsert to sheet`. Output connects to `Report run to Doyouok`.
    - *Version-specific Requirements:* Version 3.4.
    - *Edge Cases or Potential Failure Types:* Resolution failures if referenced nodes did not execute or returned unexpected data structures.

#### 2.5 Alerting & Incident Management
- **Overview:** Dispatches status reports to Doyouok, asserting success conditions (e.g., rows written > 0 and invalid row ratio < 10%) or logging failures for empty datasets and API/sheet errors.
- **Nodes Involved:**
  - `Report run to Doyouok`
  - `Report no data to Doyouok`
  - `Report error to Doyouok`
- **Node Details:**
  - **Report run to Doyouok**
    - *Type and Technical Role:* `n8n-nodes-doyouok.doyouok` (Action)
    - *Configuration Choices:* Result evaluated via conditions. Interval set to 1 day. Failure message template configured.
    - *Key Expressions or Variables:*
      - Failure Message: `=Wrote {{ $json.written }} of {{ $json.fetched }} rows ({{ $json.invalid }} invalid)`
      - Conditions: `written > 0` AND `(invalid / fetched) < 0.1`
    - *Input and Output Connections:* Input from `Build run summary`. No downstream connections.
    - *Version-specific Requirements:* Version 1. Requires Doyouok API credentials.
    - *Edge Cases or Potential Failure Types:* Doyouok API unavailability or invalid API tokens.
  - **Report no data to Doyouok**
    - *Type and Technical Role:* `n8n-nodes-doyouok.doyouok` (Action)
    - *Configuration Choices:* Result set to explicit `failure`. Interval set to 1 day.
    - *Key Expressions or Variables:*
      - Failure Message: `=No usable rows: the API returned {{ ($json.products || []).length }} rows, none with a title and a price`
    - *Input and Output Connections:* Input from `Any valid rows?` (False branch). No downstream connections.
    - *Version-specific Requirements:* Version 1. Requires Doyouok API credentials.
    - *Edge Cases or Potential Failure Types:* Doyouok API communication failure.
  - **Report error to Doyouok**
    - *Type and Technical Role:* `n8n-nodes-doyouok.doyouok` (Action)
    - *Configuration Choices:* Result set to explicit `failure`. Executes once (`executeOnce: true`). Interval set to 1 day.
    - *Key Expressions or Variables:*
      - Failure Message: `=Sync failed: {{ $json.error.message || $json.error }}`
    - *Input and Output Connections:* Inputs from error outputs of `Fetch products` and `Upsert to sheet`. No downstream connections.
    - *Version-specific Requirements:* Version 1. Requires Doyouok API credentials.
    - *Edge Cases or Potential Failure Types:* Unstructured error objects failing property resolution.

---

### 3. Summary Table

| Node Name | Node Type | Functional Role | Input Node(s) | Output Node(s) | Sticky Note |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Sticky Note | n8n-nodes-base.stickyNote | Documentation & Overview | None | None | ## Sync an API to Google Sheets every night, and get alerted when it silently fails... [View details on doyouok.com](https://doyouok.com) |
| Sticky Note1 | n8n-nodes-base.stickyNote | Section Header: Fetch | None | None | ### 1. Fetch<br>Gets the rows from the source API. If the request fails, the error output goes straight to **Report error to Doyouok**. |
| Sticky Note2 | n8n-nodes-base.stickyNote | Section Header: Validate | None | None | ### 2. Validate<br>Stops early when nothing is usable, then keeps only rows with a title and a price above 0. |
| Sticky Note3 | n8n-nodes-base.stickyNote | Section Header: Write | None | None | ### 3. Write<br>Picks the columns and adds or updates each row in Google Sheets, matched on `id`. |
| Sticky Note4 | n8n-nodes-base.stickyNote | Section Header: Monitor | None | None | ### 4. Monitor with Doyouok<br>One check, three reports: run result, no usable data, or an error. A missed run is detected by Doyouok itself. |
| Every night at 02:00 | n8n-nodes-base.scheduleTrigger | Trigger | None | Fetch products | ## Sync an API to Google Sheets every night... |
| Fetch products | n8n-nodes-base.httpRequest | API Ingestion | Every night at 02:00 | Any valid rows?, Report error to Doyouok | ## Sync an API to Google Sheets every night...<br>### 1. Fetch... |
| Any valid rows? | n8n-nodes-base.if | Conditional Routing | Fetch products | Split into rows, Report no data to Doyouok | ## Sync an API to Google Sheets every night...<br>### 2. Validate... |
| Split into rows | n8n-nodes-base.splitOut | Array Flattening | Any valid rows? | Keep valid rows | ## Sync an API to Google Sheets every night... |
| Keep valid rows | n8n-nodes-base.filter | Data Filtering | Split into rows | Pick columns | ## Sync an API to Google Sheets every night...<br>### 2. Validate... |
| Pick columns | n8n-nodes-base.set | Field Mapping | Keep valid rows | Upsert to sheet | ## Sync an API to Google Sheets every night... |
| Upsert to sheet | n8n-nodes-base.googleSheets | Spreadsheet Persistence | Pick columns | Build run summary, Report error to Doyouok | ## Sync an API to Google Sheets every night...<br>### 3. Write... |
| Build run summary | n8n-nodes-base.set | Metrics Aggregation | Upsert to sheet | Report run to Doyouok | ## Sync an API to Google Sheets every night... |
| Report run to Doyouok | n8n-nodes-doyouok.doyouok | Success/Threshold Reporting | Build run summary | None | ## Sync an API to Google Sheets every night...<br>### 4. Monitor with Doyouok... |
| Report no data to Doyouok | n8n-nodes-doyouok.doyouok | Empty Dataset Reporting | Any valid rows? | None | ## Sync an API to Google Sheets every night...<br>### 4. Monitor with Doyouok... |
| Report error to Doyouok | n8n-nodes-doyouok.doyouok | Error Reporting | Fetch products, Upsert to sheet | None | ## Sync an API to Google Sheets every night...<br>### 4. Monitor with Doyouok... |

---

### 4. Reproducing the Workflow from Scratch

1. **Create the Trigger Node:**
   - Add a **Schedule Trigger** node (`n8n-nodes-base.scheduleTrigger`).
   - Configure the rule to trigger daily at hour `2`.
   - Name the node: `Every night at 02:00`.

2. **Create the HTTP Request Node:**
   - Add an **HTTP Request** node (`n8n-nodes-base.httpRequest`).
   - Set URL to `https://dummyjson.com/products`.
   - Add query parameters: `limit` = `30`, `select` = `title,price,stock,category`.
   - Set **On Error** to `Crash/Continue -> Continue Using Error Output`.
   - Name the node: `Fetch products`.
   - Connect `Every night at 02:00` main output to `Fetch products`.

3. **Create the Validation IF Node:**
   - Add an **If** node (`n8n-nodes-base.if`).
   - Set condition type to expression, combining checks using Number > 0: `={{ ($json.products || []).filter(p => p.title && p.price > 0).length }}`.
   - Name the node: `Any valid rows?`.
   - Connect `Fetch products` main output to `Any valid rows?`.

4. **Create the Array Split Node:**
   - Add a **Split Out** node (`n8n-nodes-base.splitOut`).
   - Set **Field to Split Out** to `products`.
   - Name the node: `Split into rows`.
   - Connect `Any valid rows?` True branch to `Split into rows`.

5. **Create the Filter Node:**
   - Add a **Filter** node (`n8n-nodes-base.filter`).
   - Add conditions:
     - `{{ $json.title }}` is `NotEmpty`.
     - `{{ $json.price }}` is `Larger Than` `0`.
   - Name the node: `Keep valid rows`.
   - Connect `Split into rows` output to `Keep valid rows`.

6. **Create the Field Mapping Node:**
   - Add an **Edit Fields (Set)** node (`n8n-nodes-base.set`).
   - Assign assignments:
     - `id` (Number): `={{ $json.id }}`
     - `title` (String): `={{ $json.title }}`
     - `price` (Number): `={{ $json.price }}`
     - `stock` (Number): `={{ $json.stock }}`
     - `category` (String): `={{ $json.category }}`
     - `synced_at` (String): `={{ $now.toISO() }}`
   - Name the node: `Pick columns`.
   - Connect `Keep valid rows` output to `Pick columns`.

7. **Create the Google Sheets Upsert Node:**
   - Add a **Google Sheets** node (`n8n-nodes-base.googleSheets`).
   - Configure credentials (Google OAuth2).
   - Set operation to `Append or Update`.
   - Configure Document ID and Sheet Name; ensure **Mapping Column Mode** is set to `Map Automatically`.
   - Set matching column to `id`.
   - Set **On Error** to `Continue Using Error Output`.
   - Name the node: `Upsert to sheet`.
   - Connect `Pick columns` output to `Upsert to sheet`.

8. **Create the Run Summary Aggregator Node:**
   - Add an **Edit Fields (Set)** node (`n8n-nodes-base.set`).
   - Enable **Execute Once** (`executeOnce: true`).
   - Configure assignments:
     - `fetched`: `={{ $('Fetch products').first().json.products.length }}`
     - `written`: `={{ $('Upsert to sheet').all().length }}`
     - `invalid`: `={{ $('Fetch products').first().json.products.length - $('Keep valid rows').all().length }}`
   - Name the node: `Build run summary`.
   - Connect `Upsert to sheet` main output to `Build run summary`.

9. **Create Doyouok Reporting Nodes:**
   - **Report run to Doyouok:**
     - Add a Doyouok node (`n8n-nodes-doyouok.doyouok`). Configure Doyouok API credentials.
     - Set result evaluation to `Conditions`. Set interval to `1` day.
     - Configure failure message: `=Wrote {{ $json.written }} of {{ $json.fetched }} rows ({{ $json.invalid }} invalid)`
     - Add conditions: `{{ $json.written }}` > `0` AND `{{ $json.invalid / $json.fetched }}` < `0.1`.
     - Connect `Build run summary` output to this node.
   - **Report no data to Doyouok:**
     - Add a Doyouok node (`n8n-nodes-doyouok.doyouok`).
     - Set result to `Failure`. Set interval to `1` day.
     - Configure failure message: `=No usable rows: the API returned {{ ($json.products || []).length }} rows, none with a title and a price`
     - Connect `Any valid rows?` False branch to this node.
   - **Report error to Doyouok:**
     - Add a Doyouok node (`n8n-nodes-doyouok.doyouok`).
     - Set result to `Failure`. Enable **Execute Once**. Set interval to `1` day.
     - Configure failure message: `=Sync failed: {{ $json.error.message || $json.error }}`
     - Connect error outputs from `Fetch products` and `Upsert to sheet` to this node.

---

### 5. General Notes & Resources

| Note Content | Context or Link |
| :--- | :--- |
| Verified Doyouok node setup instructions and token generation | [doyouok.com Profile API tokens](https://doyouok.com) |
| Target demo API endpoint reference | [DummyJSON Products API](https://dummyjson.com) |