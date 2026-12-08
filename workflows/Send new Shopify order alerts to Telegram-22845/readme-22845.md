Send new Shopify order alerts to Telegram

https://n8nworkflows.xyz/workflows/send-new-shopify-order-alerts-to-telegram-22845


# Send new Shopify order alerts to Telegram

### 1. Workflow Overview

This workflow automates the process of tracking Shopify orders, logging them into an n8n Data Table, sending customized real-time notifications to Telegram based on order value thresholds, and delivering an automated daily evening sales summary. 

The architecture is divided into two primary logical blocks:

- **1.1 Real-Time Order Processing:** Receives incoming order webhooks from Shopify, responds instantly to prevent timeout errors, parses raw payload data into a readable format, logs the details into a Data Table, evaluates whether the order exceeds a configured value threshold, and routes the alert to Telegram with either standard or high-value priority formatting.
- **1.2 Daily Evening Sales Summary:** Executes on a scheduled cron trigger every evening, queries all records logged in the data table for the current day, aggregates performance metrics (total orders, units sold, revenue, top countries) while filtering out test payloads, and delivers a consolidated report to Telegram.

---

### 2. Block-by-Block Analysis

#### Block 1.1: Real-Time Order Processing

- **Overview:** Listens for HTTP POST webhook requests from Shopify upon order creation, quickly returns an HTTP 200 status code, parses customer and line-item details into HTML-formatted strings, persists the transaction data in an n8n Data Table, and dispatches a prioritized notification to Telegram.
- **Nodes Involved:** 
  - `New Shopify order`
  - `Reply 200 to Shopify`
  - `Parse order`
  - `Log order`
  - `Big order?`
  - `Alert big order`
  - `Alert new order`

- **Node Details:**
  - **New Shopify order**
    - *Type & Technical Role:* `n8n-nodes-base.webhook` (Webhook trigger node). Captures incoming HTTP POST requests from Shopify.
    - *Configuration:* Configured with path `shopify-new-order`, method `POST`, and `responseMode: responseNode`.
    - *Key Expressions:* None (relies on incoming webhook body).
    - *Input/Output:* No inputs; outputs to `Reply 200 to Shopify`.
    - *Edge Cases/Failures:* Incorrect webhook URL configuration in Shopify or missing TLS/SSL certificate on the n8n instance.
  
  - **Reply 200 to Shopify**
    - *Type & Technical Role:* `n8n-nodes-base.respondToWebhook` (Response node). Immediately responds to Shopify to prevent delivery timeouts.
    - *Configuration:* HTTP Response Code set to `200`, responding with `noData`.
    - *Key Expressions:* None.
    - *Input/Output:* Input from `New Shopify order`; outputs to `Parse order`.
    - *Edge Cases/Failures:* Failure to respond quickly can cause Shopify to flag the webhook endpoint as failing.

  - **Parse order**
    - *Type & Technical Role:* `n8n-nodes-base.code` (JavaScript execution node). Transforms raw Shopify JSON payloads into standardized objects containing formatted HTML text, flags, and table-ready attributes.
    - *Configuration:* Runs once for all items. Contains custom logic evaluating `STORE_HANDLE` and `BIG_ORDER` thresholds.
    - *Key Expressions/Variables:* `STORE_HANDLE`, `BIG_ORDER = 50`, `$input.all()`.
    - *Input/Output:* Input from `Reply 200 to Shopify`; outputs to `Log order`.
    - *Edge Cases/Failures:* Payload schema changes from Shopify can cause JavaScript runtime errors if expected properties (`line_items`, `total_price`) are missing.

  - **Log order**
    - *Type & Technical Role:* `n8n-nodes-base.dataTable` (n8n Data Table node). Inserts row data into a designated internal data table.
    - *Configuration:* Resource: `row`, Operation: `insert`. Mapped fields: `items`, `total`, `country`, `currency`, `customer`, `big_order`, `order_name`, `ordered_at`.
    - *Key Expressions:* `={{ $json.items }}`, `={{ $json.total }}`, `={{ $json.country }}`, `={{ $json.currency }}`, `={{ $json.customer }}`, `={{ $json.big }}`, `={{ $json.order_name }}`, `={{ $json.ordered_at }}`.
    - *Input/Output:* Input from `Parse order`; outputs to `Big order?`.
    - *Edge Cases/Failures:* Target Data Table not created or column schema mismatch.

  - **Big order?**
    - *Type & Technical Role:* `n8n-nodes-base.if` (Conditional branching node). Evaluates whether the parsed order is flagged as a high-value order.
    - *Configuration:* Loose type validation; checks if the boolean property is true.
    - *Key Expressions:* `={{ $('Parse order').item.json.big }}` equals `true`.
    - *Input/Output:* Input from `Log order`; true output goes to `Alert big order`, false output goes to `Alert new order`.
    - *Edge Cases/Failures:* Expression resolution errors if upstream node references fail.

  - **Alert big order**
    - *Type & Technical Role:* `n8n-nodes-base.telegram` (Messaging node). Sends a high-priority notification via Telegram.
    - *Configuration:* Resource: `message`, Operation: `sendMessage`. Additional fields: Parse Mode `HTML`, disable web page preview enabled.
    - *Key Expressions:* `={{ $('Parse order').item.json.text }}`.
    - *Input/Output:* Input from the `true` branch of `Big order?`.
    - *Credentials Required:* Telegram Bot API credential.
    - *Edge Cases/Failures:* Invalid Telegram chat ID or revoked bot token.

  - **Alert new order**
    - *Type & Technical Role:* `n8n-nodes-base.telegram` (Messaging node). Sends a standard-priority notification via Telegram.
    - *Configuration:* Resource: `message`, Operation: `sendMessage`. Additional fields: Parse Mode `HTML`, disable web page preview enabled.
    - *Key Expressions:* `={{ $('Parse order').item.json.text }}`.
    - *Input/Output:* Input from the `false` branch of `Big order?`.
    - *Credentials Required:* Telegram Bot API credential.
    - *Edge Cases/Failures:* Invalid Telegram chat ID or revoked bot token.

---

#### Block 1.2: Daily Evening Sales Summary

- **Overview:** Triggers every evening via a cron schedule, retrieves all stored rows from the order log data table, processes daily aggregates in a JavaScript execution block while ignoring test transactions, and sends a compiled statistical report to Telegram.
- **Nodes Involved:**
  - `Every evening`
  - `Get logged orders`
  - `Build daily summary`
  - `Send daily summary`

- **Node Details:**
  - **Every evening**
    - *Type & Technical Role:* `n8n-nodes-base.scheduleTrigger` (Schedule trigger node). Fires the execution daily based on a cron expression.
    - *Configuration:* Cron expression: `0 21 * * *` (Runs every day at 21:00 / 9 PM).
    - *Key Expressions:* None.
    - *Input/Output:* No inputs; outputs to `Get logged orders`.
    - *Edge Cases/Failures:* Workflow timezone misconfigured in workflow settings, causing the summary to run at an unexpected local time.

  - **Get logged orders**
    - *Type & Technical Role:* `n8n-nodes-base.dataTable` (n8n Data Table node). Fetches all records stored in the log table.
    - *Configuration:* Resource: `row`, Operation: `get`, `returnAll: true`, `alwaysOutputData: true`.
    - *Key Expressions:* None.
    - *Input/Output:* Input from `Every evening`; outputs to `Build daily summary`.
    - *Edge Cases/Failures:* Missing target Data Table ID configuration.

  - **Build daily summary**
    - *Type & Technical Role:* `n8n-nodes-base.code` (JavaScript execution node). Filters today's orders (ignoring Shopify test order `#9999`), calculates revenue, item counts, and ranks top purchasing countries.
    - *Configuration:* Runs once for all items (`executeOnce: true`). Uses Luxon datetime formatting against the workflow timezone.
    - *Key Expressions/Variables:* `$now`, `$input.all()`.
    - *Input/Output:* Input from `Get logged orders`; outputs to `Send daily summary`.
    - *Edge Cases/Failures:* Timezone discrepancies between stored UTC timestamps and local workflow timezone evaluations.

  - **Send daily summary**
    - *Type & Technical Role:* `n8n-nodes-base.telegram` (Messaging node). Delivers the compiled daily statistics report to Telegram.
    - *Configuration:* Resource: `message`, Operation: `sendMessage`. Additional fields: Parse Mode `HTML`, disable notification enabled (`true`), disable web page preview enabled.
    - *Key Expressions:* `={{ $json.text }}`.
    - *Input/Output:* Input from `Build daily summary`.
    - *Credentials Required:* Telegram Bot API credential.
    - *Edge Cases/Failures:* Network timeouts or invalid Telegram credentials.

---

### 3. Summary Table

| Node Name | Node Type | Functional Role | Input Node(s) | Output Node(s) | Sticky Note |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **New Shopify order** | `n8n-nodes-base.webhook` | Captures incoming Shopify order webhooks | None | Reply 200 to Shopify | ## Shopify order alerts + daily sales summary on Telegram<br><br>**Who is it for:** Shopify store owners (dropshipping, small brands) who want to know about every sale instantly and get a short sales report every evening — without installing a Shopify app.<br><br>### How it works<br>1. Shopify sends an **Order creation** webhook to n8n.<br>2. n8n answers Shopify right away (200), then turns the order into a readable message: number, customer, items with SKU, total, discount, country and a link to the order.<br>3. Every order is **logged in an n8n Data Table**.<br>4. Orders above a threshold get a 🔥 **Big order** alert, the rest a normal 🛒 alert.<br>5. Every evening a schedule reads today's rows from the table and sends a **sales summary**: orders, items, revenue and top countries.<br><br>### Setup (≈10 minutes)<br>1. Create a Data Table (e.g. `Shopify orders log`) with columns: `order_name` (string), `customer` (string), `country` (string), `items` (number), `total` (number), `currency` (string), `big_order` (boolean), `ordered_at` (date). Select it in **Log order** and **Get logged orders**.<br>2. Create a Telegram bot with @BotFather, add the credential to the 3 Telegram nodes and set your `chat_id` (send your bot a message, then open `https://api.telegram.org/bot<TOKEN>/getUpdates`).<br>3. In **Parse order** set `STORE_HANDLE` and `BIG_ORDER`.<br>4. Activate the workflow, copy the **Production URL** of the Webhook node. In Shopify admin: **Settings → Notifications → Webhooks → Create webhook** → Event *Order creation*, Format *JSON*, URL = production URL.<br>5. Click **Send test** in Shopify and check Telegram.<br><br>### Customize<br>- Change the summary time in **Every evening**, and the timezone in Workflow settings.<br>- Send alerts to a team group instead of a private chat. |
| **Reply 200 to Shopify** | `n8n-nodes-base.respondToWebhook` | Sends an immediate HTTP 200 confirmation to Shopify | New Shopify order | Parse order | [Same as above] |
| **Parse order** | `n8n-nodes-base.code` | Parses raw webhook payload into formatted HTML text and structured row attributes | Reply 200 to Shopify | Log order | ### 1. Instant order alerts<br>Shopify webhook → quick 200 reply → parse → log → 🔥 or 🛒 alert. Edit the message text and `BIG_ORDER` threshold in **Parse order**. |
| **Log order** | `n8n-nodes-base.dataTable` | Inserts order data row into an n8n Data Table | Parse order | Big order? | [Same as above] |
| **Big order?** | `n8n-nodes-base.if` | Evaluates if order total meets or exceeds the big order threshold | Log order | Alert big order, Alert new order | [Same as above] |
| **Alert big order** | `n8n-nodes-base.telegram` | Sends high-priority big order alert to Telegram | Big order? (True) | None | [Same as above] |
| **Alert new order** | `n8n-nodes-base.telegram` | Sends standard order notification to Telegram | Big order? (False) | None | [Same as above] |
| **Every evening** | `n8n-nodes-base.scheduleTrigger` | Triggers workflow execution daily at 9:00 PM | None | Get logged orders | ### 2. Daily sales summary<br>Runs every evening, reads today's orders from the Data Table and sends one short report. Shopify's test order (#9999) is ignored. |
| **Get logged orders** | `n8n-nodes-base.dataTable` | Retrieves all rows from the order logging Data Table | Every evening | Build daily summary | [Same as above] |
| **Build daily summary** | `n8n-nodes-base.code` | Aggregates daily statistics and formats sales report text | Get logged orders | Send daily summary | [Same as above] |
| **Send daily summary** | `n8n-nodes-base.telegram` | Delivers the evening sales report via Telegram | Build daily summary | None | [Same as above] |

---

### 4. Reproducing the Workflow from Scratch

1. **Create the Data Table:**
   - In n8n, create a new Data Table named `Shopify orders log` with the following columns:
     - `order_name` (Type: `string`)
     - `customer` (Type: `string`)
     - `country` (Type: `string`)
     - `items` (Type: `number`)
     - `total` (Type: `number`)
     - `currency` (Type: `string`)
     - `big_order` (Type: `boolean`)
     - `ordered_at` (Type: `dateTime`)

2. **Configure Workflow Settings:**
   - Open workflow settings and configure your target **Timezone** (e.g., `UTC` or your local timezone).

3. **Build Branch 1: Real-Time Order Processing:**
   - **Node 1 (`New Shopify order`):** Create a Webhook node. Set HTTP Method to `POST`, path to `shopify-new-order`, and Response Mode to `Response Node`.
   - **Node 2 (`Reply 200 to Shopify`):** Create a Respond to Webhook node connected downstream of `New Shopify order`. Set Response Code to `200` and Respond With `No Data`.
   - **Node 3 (`Parse order`):** Create a Code node connected after `Reply 200 to Shopify`. Set Mode to `Run Once for All Items` and insert the JavaScript parsing script provided in the original workflow schema, updating `STORE_HANDLE` and `BIG_ORDER` values.
   - **Node 4 (`Log order`):** Create a Data Table node connected after `Parse order`. Select resource `Row`, operation `Insert`, choose your `Shopify orders log` Data Table, and map the expression properties (`items`, `total`, `country`, `currency`, `customer`, `big_order`, `order_name`, `ordered_at`).
   - **Node 5 (`Big order?`):** Create an IF node connected after `Log order`. Configure condition: Left Value `={{ $('Parse order').item.json.big }}` equals Boolean `true`.
   - **Node 6 (`Alert big order`):** Create a Telegram node connected to the `true` output of `Big order?`. Set resource to `Message`, operation to `SendMessage`, Text to `={{ $('Parse order').item.json.text }}`, Parse Mode to `HTML`, and disable web page preview. Configure your Telegram Bot credential and Chat ID.
   - **Node 7 (`Alert new order`):** Create a second Telegram node connected to the `false` output of `Big order?`. Configure identically to `Alert big order`.

4. **Build Branch 2: Daily Evening Sales Summary:**
   - **Node 8 (`Every evening`):** Create a Schedule Trigger node. Configure rule interval using cron expression `0 21 * * *`.
   - **Node 9 (`Get logged orders`):** Create a Data Table node connected after `Every evening`. Select resource `Row`, operation `Get`, enable `Return All`, select your `Shopify orders log` Data Table, and toggle `Always Output Data` on.
   - **Node 10 (`Build daily summary`):** Create a Code node connected after `Get logged orders`. Set Mode to `Run Once for All Items` and insert the aggregation JavaScript script provided in the original workflow schema.
   - **Node 11 (`Send daily summary`):** Create a Telegram node connected after `Build daily summary`. Set resource to `Message`, operation to `SendMessage`, Text to `={{ $json.text }}`, Parse Mode to `HTML`, enable `Disable Notification`, and disable web page preview. Use the same Telegram Bot credential and Chat ID.

5. **Final Integration:**
   - Activate the workflow.
   - Copy the Production URL from the `New Shopify order` webhook node.
   - In your Shopify admin dashboard, navigate to **Settings → Notifications → Webhooks**, create a webhook for event `Order creation`, format `JSON`, paste the production URL, and run a test transmission.

---

### 5. General Notes & Resources

| Note Content | Context or Link |
| :--- | :--- |
| Telegram Bot Setup Instructions | Create a bot via [@BotFather](https://t.me/BotFather) and retrieve your Chat ID using `https://api.telegram.org/bot<TOKEN>/getUpdates` |
| Shopify Webhook Documentation | Configure webhooks in Shopify Admin under **Settings → Notifications → Webhooks** |