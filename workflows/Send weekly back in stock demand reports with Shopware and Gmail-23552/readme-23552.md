Send weekly back in stock demand reports with Shopware and Gmail

https://n8nworkflows.xyz/workflows/send-weekly-back-in-stock-demand-reports-with-shopware-and-gmail-23552


# Send weekly back in stock demand reports with Shopware and Gmail

### 1. Workflow Overview

This workflow automates a weekly reporting and error-recovery process for a Shopware e-commerce store utilizing the "Novastrix Back in Stock" plugin. Operating on a weekly schedule, it aggregates critical inventory demand figures, tracks revenue generated from restock notifications, audits failed notification attempts, dispatches a formatted HTML executive summary via Gmail, and optionally triggers retries for failed email alerts.

The workflow logic is categorized into five distinct functional blocks:
- **1.1 Schedule & Configuration:** Triggers every Monday morning and initializes report parameters (recipient, top product limit, retry toggle).
- **1.2 Data Collection:** Sequentially queries the Shopware Admin API to fetch waiting demand, recovered revenue metrics, and failed notification logs.
- **1.3 Report Generation:** Processes and formats the collected metrics into a clean HTML summary payload.
- **1.4 Report Delivery:** Sends the generated HTML report via Gmail to the designated recipient.
- **1.5 Failure Recovery (Optional):** Evaluates whether failed notifications should be re-attempted and dispatches retry commands back to Shopware if enabled.

---

### 2. Block-by-Block Analysis

#### 2.1 Schedule & Configuration
**Overview:** Initiates the workflow processing pipeline on a fixed weekly cadence and declares operational variables utilized across downstream nodes.
- **Nodes Involved:** `Every Monday Morning`, `Configuration`

##### Node Details:
- **Every Monday Morning**
  - **Type & Technical Role:** `n8n-nodes-base.scheduleTrigger` (v1.2) - Initiates workflow execution.
  - **Configuration:** Configured to trigger weekly on Mondays at 08:00 AM.
  - **Expressions/Variables:** None.
  - **Connections:** Output connects to `Configuration`.
  - **Failure Modes:** None standard; relies on the n8n execution scheduler.

- **Configuration**
  - **Type & Technical Role:** `n8n-nodes-base.set` (v3.4) - Sets static variables for downstream filtering and routing.
  - **Configuration:** Defines parameters `reportRecipient` (string), `topProducts` (number, default: 10), and `retryFailedNotifications` (boolean, default: `false`).
  - **Expressions/Variables:** Sets placeholder `YOUR_EMAIL_ADDRESS` which must be updated manually.
  - **Connections:** Input from `Every Monday Morning`; output connects to `Get Waiting Demand`.
  - **Failure Modes:** Invalid data types assigned to configuration variables will cause downstream expression errors.

---

#### 2.2 Data Collection
**Overview:** Pulls raw operational data from the Shopware store via the Novastrix Back in Stock API endpoints in a sequential chain.
- **Nodes Involved:** `Get Waiting Demand`, `Get Recovered Revenue`, `Get Failed Notifications`

##### Node Details:
- **Get Waiting Demand**
  - **Type & Technical Role:** `n8n-nodes-novastrix-shopware.shopware` (v1) - Community node fetching customer waiting demand per product variant.
  - **Configuration:** Resource: `backInStock`, Operation: `getDemand`. Setting `alwaysOutputData: true` ensures execution proceeds even if empty.
  - **Credentials:** Requires `shopwareAdminApi` credentials.
  - **Connections:** Input from `Configuration`; output connects to `Get Recovered Revenue`.
  - **Failure Modes:** API timeouts, invalid Shopware Admin API credentials, or missing community node dependencies.

- **Get Recovered Revenue**
  - **Type & Technical Role:** `n8n-nodes-novastrix-shopware.shopware` (v1) - Fetches accumulated financial recovery metrics.
  - **Configuration:** Resource: `backInStock`, Operation: `getRevenue`. Configured with `executeOnce: true`.
  - **Credentials:** Requires `shopwareAdminApi` credentials.
  - **Connections:** Input from `Get Waiting Demand`; output connects to `Get Failed Notifications`.
  - **Failure Modes:** Network failure or insufficient API permissions on the Shopware integration account.

- **Get Failed Notifications**
  - **Type & Technical Role:** `n8n-nodes-novastrix-shopware.shopware` (v1) - Retrieves logs of undelivered notifications.
  - **Configuration:** Resource: `backInStock`, Operation: `getFailed`. Configured with `executeOnce: true` and `alwaysOutputData: true`.
  - **Credentials:** Requires `shopwareAdminApi` credentials.
  - **Connections:** Input from `Get Recovered Revenue`; outputs split to both `Build Report` and `Should Retry?`.
  - **Failure Modes:** API errors returning malformed JSON or empty log payloads.

---

#### 2.3 Report Generation
**Overview:** Transforms raw JSON arrays and objects from the collection nodes into a single structured HTML document and calculates aggregate statistics.
- **Nodes Involved:** `Build Report`

##### Node Details:
- **Build Report**
  - **Type & Technical Role:** `n8n-nodes-base.code` (v2) - JavaScript execution node parsing upstream metrics.
  - **Configuration:** Executes custom JavaScript to compute total waiting customers, slice top-requested variants based on the `topProducts` configuration, format currency rows for recovered revenue, count failed notifications, and build an inline-styled HTML report.
  - **Expressions/Variables:** Accesses node data via `$('Configuration').first().json`, `$('Get Waiting Demand').all()`, `$('Get Recovered Revenue').first().json`, and `$('Get Failed Notifications').all()`.
  - **Connections:** Input from `Get Failed Notifications`; output connects to `Email Report`.
  - **Failure Modes:** JavaScript runtime errors caused by unexpected null structures or missing keys in upstream API responses.

---

#### 2.4 Report Delivery
**Overview:** Dispatches the final HTML digest email to the designated administrative recipient.
- **Nodes Involved:** `Email Report`

##### Node Details:
- **Email Report**
  - **Type & Technical Role:** `n8n-nodes-base.gmail` (v2.1) - Sends emails via Google Workspace/Gmail API.
  - **Configuration:** Sends message content using HTML mode with n8n attribution disabled.
  - **Credentials:** Requires `gmailOAuth2` credentials.
  - **Expressions/Variables:** 
    - Recipient: `={{ $('Configuration').first().json.reportRecipient }}`
    - Subject: `={{ $json.subject }}`
    - Message Body: `={{ $json.html }}`
  - **Connections:** Input from `Build Report`.
  - **Failure Modes:** OAuth2 token expiration, exceeding Gmail sending rate limits, or invalid recipient email strings.

---

#### 2.5 Failure Recovery (Optional)
**Overview:** Evaluates system configuration and logs to determine whether failed customer notifications should be automatically re-triggered.
- **Nodes Involved:** `Should Retry?`, `Retry Failed Notification`

##### Node Details:
- **Should Retry?**
  - **Type & Technical Role:** `n8n-nodes-base.if` (v2.2) - Conditional router.
  - **Configuration:** Evaluates whether `retryFailedNotifications` evaluates to `true` **and** whether the incoming row contains a non-empty `subscriptionId`.
  - **Expressions/Variables:** 
    - Left Value 1: `={{ $('Configuration').first().json.retryFailedNotifications }}` (Condition: True)
    - Left Value 2: `={{ $json.subscriptionId }}` (Condition: Not Empty)
  - **Connections:** Input from `Get Failed Notifications`; true branch connects to `Retry Failed Notification`.
  - **Failure Modes:** Type mismatch on boolean evaluation if configuration variable is altered incorrectly.

- **Retry Failed Notification**
  - **Type & Technical Role:** `n8n-nodes-novastrix-shopware.shopware` (v1) - Triggers a resend mechanism for individual failed notifications.
  - **Configuration:** Resource: `backInStock`, Operation: `retryFailed`. Configured with `onError: continueRegularOutput` to prevent single-item failures from halting the entire loop.
  - **Credentials:** Requires `shopwareAdminApi` credentials.
  - **Expressions/Variables:** 
    - Subscription ID: `={{ $json.subscriptionId }}`
    - Retry Fields: Mapping `logId` (`={{ $json.logId ?? '' }}`) and `messengerId` (`={{ $json.messengerId ?? 0 }}`).
  - **Connections:** Input from `Should Retry?`.
  - **Failure Modes:** API rate-limiting by Shopware, or attempting to retry expired/deleted subscriptions resulting in 4xx/5xx HTTP errors.

---

### 3. Summary Table

| Node Name | Node Type | Functional Role | Input Node(s) | Output Node(s) | Sticky Note |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Overview | `n8n-nodes-base.stickyNote` | Documentation and setup instructions | None | None | ## Weekly Back in Stock demand and revenue report for Shopware<br><br>### How it works<br>Every Monday the workflow collects the data of the **Novastrix Back in Stock** plugin: how many customers wait for which out-of-stock products, how much revenue the notifications have brought back, and which notifications failed. It emails a short HTML report so purchasing knows what to reorder first. Optionally it retries the failed notifications, so customers whose email bounced temporarily still hear about the restock.<br><br>### Setup<br>1. Self-hosted n8n only for now: install the community node **n8n-nodes-novastrix-shopware** (tested with 0.2.0, n8n 2.48 and 3.x, Shopware 6.7) via **Settings > Community nodes**. [Installation guide](https://github.com/Breadchicken/n8n-nodes-novastrix-shopware#installation)<br>2. In Shopware, create an integration under **Settings > System > Integrations** (access to the Back in Stock plugin) and add its access key ID and secret as a **Shopware Admin API** credential.<br>3. Install the [Novastrix Back in Stock](https://novastrix.com/shopware) plugin in Shopware.<br>4. Connect a **Gmail** credential.<br>5. In **Configuration**, set the report recipient, how many products to list and whether failed notifications are retried. Run the workflow once and check the email.<br><br>### Customization<br>Change the schedule, send the report to Slack instead of email, or add the stock of each product with a Shopware **Get Many Products** node. |
| Section Schedule | `n8n-nodes-base.stickyNote` | Visual grouping for schedule and settings | None | None | ## Schedule and settings<br>Runs every Monday at 8:00. Set the recipient and options in Configuration. |
| Section Collect | `n8n-nodes-base.stickyNote` | Visual grouping for data collection nodes | None | None | ## Collect the plugin data<br>Demand per product, recovered revenue and failed notifications. |
| Section Retry | `n8n-nodes-base.stickyNote` | Visual grouping for retry mechanics | None | None | ## Retry failed notifications<br>Only when enabled in Configuration. |
| Section Report | `n8n-nodes-base.stickyNote` | Visual grouping for report dispatching | None | None | ## Send the report<br>One HTML email per week. |
| Warning Retry | `n8n-nodes-base.stickyNote` | Warning note regarding retry behavior | None | None | ## Emails customers<br>Each retry sends it again. |
| Every Monday Morning | `n8n-nodes-base.scheduleTrigger` | Triggers the workflow every Monday at 8:00 AM | None | Configuration | |
| Configuration | `n8n-nodes-base.set` | Declares recipient, top product limit, and retry flags | Every Monday Morning | Get Waiting Demand | |
| Get Waiting Demand | `n8n-nodes-novastrix-shopware.shopware` | Fetches waiting demand per product variant from Shopware | Configuration | Get Recovered Revenue | |
| Get Recovered Revenue | `n8n-nodes-novastrix-shopware.shopware` | Retrieves total recovered revenue metrics | Get Waiting Demand | Get Failed Notifications | |
| Get Failed Notifications | `n8n-nodes-novastrix-shopware.shopware` | Fetches list of failed restock notification logs | Get Recovered Revenue | Build Report, Should Retry? | |
| Build Report | `n8n-nodes-base.code` | Compiles collected metrics into an HTML email template | Get Failed Notifications | Email Report | |
| Email Report | `n8n-nodes-base.gmail` | Sends the HTML summary report via Gmail | Build Report | None | |
| Should Retry? | `n8n-nodes-base.if` | Evaluates configuration toggle and checks subscription presence | Get Failed Notifications | Retry Failed Notification | |
| Retry Failed Notification | `n8n-nodes-novastrix-shopware.shopware` | Retries sending failed stock alerts back to customers | Should Retry? | None | |

---

### 4. Reproducing the Workflow from Scratch

Follow these sequential steps to rebuild the workflow manually in an n8n environment:

1. **Install Community Node:** Ensure your self-hosted n8n instance has the community node `n8n-nodes-novastrix-shopware` installed via **Settings > Community nodes** (compatible with n8n v2.48/3.x and Shopware 6.7).
2. **Create Credentials:**
   - Configure a **Shopware Admin API** credential using your Shopware integration's access key ID and secret.
   - Configure a **Gmail OAuth2** credential authorized for sending emails.
3. **Add Schedule Trigger Node:**
   - Create a `Schedule Trigger` node named `Every Monday Morning`.
   - Set interval rules to trigger weekly on Mondays at `8:00` AM.
4. **Add Configuration Node:**
   - Create a `Set (Edit Fields)` node named `Configuration`.
   - Add three assignments:
     - `reportRecipient` (String): Set to your target destination email (e.g., `admin@example.com`).
     - `topProducts` (Number): Set to `10`.
     - `retryFailedNotifications` (Boolean): Set to `false`.
   - Connect `Every Monday Morning` output to `Configuration`.
5. **Add Shopware Demand Node:**
   - Create a Shopware node named `Get Waiting Demand`.
   - Set Resource to `backInStock` and Operation to `getDemand`. Enable **Always Output Data**.
   - Attach your Shopware Admin API credentials.
   - Connect `Configuration` output to `Get Waiting Demand`.
6. **Add Shopware Revenue Node:**
   - Create a Shopware node named `Get Recovered Revenue`.
   - Set Resource to `backInStock` and Operation to `getRevenue`. Enable **Execute Once**.
   - Attach your Shopware Admin API credentials.
   - Connect `Get Waiting Demand` output to `Get Recovered Revenue`.
7. **Add Shopware Failed Notifications Node:**
   - Create a Shopware node named `Get Failed Notifications`.
   - Set Resource to `backInStock` and Operation to `getFailed`. Enable **Execute Once** and **Always Output Data**.
   - Attach your Shopware Admin API credentials.
   - Connect `Get Recovered Revenue` output to `Get Failed Notifications`.
8. **Add HTML Build Code Node:**
   - Create a `Code` node named `Build Report`.
   - Insert JavaScript code that maps inputs from `Configuration`, `Get Waiting Demand`, `Get Recovered Revenue`, and `Get Failed Notifications` to generate a compiled HTML string and summary metrics object (`subject`, `html`, `waitingTotal`, `failed`).
   - Connect the main output of `Get Failed Notifications` to `Build Report`.
9. **Add Gmail Email Node:**
   - Create a `Gmail` node named `Email Report`.
   - Set Operation to `Send`.
   - Configure parameters:
     - **Send To:** `={{ $('Configuration').first().json.reportRecipient }}`
     - **Subject:** `={{ $json.subject }}`
     - **Message:** `={{ $json.html }}`
     - **Options > Append Attribution:** `false`
   - Attach your Gmail OAuth2 credentials.
   - Connect `Build Report` output to `Email Report`.
10. **Add Conditional Retry Node:**
    - Create an `If` node named `Should Retry?`.
    - Set condition rules (v2):
      - Condition 1: Left value `={{ $('Configuration').first().json.retryFailedNotifications }}` equals boolean `true`.
      - Condition 2: Left value `={{ $json.subscriptionId }}` is **not empty**.
    - Connect the second output stream of `Get Failed Notifications` to `Should Retry?`.
11. **Add Shopware Retry Node:**
    - Create a Shopware node named `Retry Failed Notification`.
    - Set Resource to `backInStock` and Operation to `retryFailed`.
    - Configure parameters:
      - **Subscription ID:** `={{ $json.subscriptionId }}`
      - **Retry Fields > Log ID:** `={{ $json.logId ?? '' }}`
      - **Retry Fields > Messenger ID:** `={{ $json.messengerId ?? 0 }}`
    - Set node error handling to **Continue Regular Output** (`onError: continueRegularOutput`).
    - Attach your Shopware Admin API credentials.
    - Connect the `true` branch output of `Should Retry?` to `Retry Failed Notification`.

---

### 5. General Notes & Resources

| Note Content | Context or Link |
| :--- | :--- |
| Novastrix Shopware Community Node Installation Guide | [GitHub Repository Installation Guide](https://github.com/Breadchicken/n8n-nodes-novastrix-shopware#installation) |
| Novastrix Back in Stock Plugin Official Page | [Shopware Plugin Resource](https://novastrix.com/shopware) |