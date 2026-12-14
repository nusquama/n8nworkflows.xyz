Send Shopify WhatsApp order updates and feedback polls with Supergreen

https://n8nworkflows.xyz/workflows/send-shopify-whatsapp-order-updates-and-feedback-polls-with-supergreen-23403


# Send Shopify WhatsApp order updates and feedback polls with Supergreen

### 1. Workflow Overview

This workflow automates end-to-end communication and tracking for Shopify e-commerce orders using WhatsApp via Supergreen, logs state changes in Google Sheets, and provides team escalation through Slack. 

The integration logic is divided into the following functional blocks:
- **1.1 Order Creation & Confirmation:** Listens for new Shopify orders, parses customer phone numbers into E.164 format, sends an instant order confirmation via WhatsApp, logs the entry into Google Sheets, and alerts staff via Slack if the order meets VIP criteria.
- **1.2 Fulfillment & Tracking:** Handles order fulfillment webhooks, extracts carrier details and calculates a delivery feedback poll schedule, sends tracking links via WhatsApp, and updates Google Sheets.
- **1.3 Order Cancellation:** Intercepts cancellation events, extracts cancellation reasons, notifies the customer via WhatsApp, and updates the order record.
- **1.4 Daily Delivery Feedback Poll Sweep:** Executes a daily cron job to scan Google Sheets for shipped orders whose 72-hour delivery window has elapsed, deploying an interactive 3-option WhatsApp poll.
- **1.5 Poll Vote Processing & Routing:** Listens for incoming customer votes on delivery feedback polls, validates choices against open orders, and routes execution to handle happy reviews, support issues, or carrier delays accordingly.
- **1.6 Error Handling:** Captures unhandled workflow exceptions and posts diagnostic error details to an operations Slack channel.

---

### 2. Block-by-Block Analysis

#### 2.1 Order Creation & Confirmation
- **Overview:** Captures incoming Shopify order creation events, eliminates duplicate executions, sets regional configuration values, and normalizes contact numbers before dispatching an automated confirmation message and logging the record.
- **Nodes Involved:** 
  - `Workflow Overview` (Sticky Note)
  - `Sticky Note 1` (Sticky Note)
  - `Sticky Note 2` (Sticky Note)
  - `Sticky Note 3` (Sticky Note)
  - `On Shopify Order Created`
  - `Deduplicate Order Events`
  - `Store Configuration`
  - `Normalize Order and Phone`
  - `Send Order Confirmation on WhatsApp`
  - `Upsert New Order in Sheet`
  - `Is High-Value VIP Order?`
  - `Alert Fulfillment on VIP Order`
- **Node Details:**
  - **On Shopify Order Created**
    - *Type & Role:* `n8n-nodes-base.shopifyTrigger` (Webhook entry point for `orders/create`).
    - *Configuration:* Uses Shopify Access Token authentication.
    - *Connections:* Input: None; Output: `Deduplicate Order Events`.
    - *Edge Cases:* Webhook delivery retries from Shopify could trigger duplicate runs if deduplication fails.
  - **Deduplicate Order Events**
    - *Type & Role:* `n8n-nodes-base.removeDuplicates` (Filters out repeated webhook payloads).
    - *Configuration:* Scope set to node history, using expression `={{ String($json.id) + '-create' }}`.
    - *Connections:* Input: `On Shopify Order Created`; Output: `Store Configuration`.
    - *Edge Cases:* History size limit (5000) could drop deduplication tracking under extremely high event volume.
  - **Store Configuration**
    - *Type & Role:* `n8n-nodes-base.set` (Injects static configuration constants).
    - *Configuration:* Sets store name, VIP threshold (`250`), spreadsheet ID, Slack channel ID, and review URL.
    - *Connections:* Input: `Deduplicate Order Events`; Output: `Normalize Order and Phone`.
  - **Normalize Order and Phone**
    - *Type & Role:* `n8n-nodes-base.code` (JavaScript data transformation).
    - *Configuration:* Extracts and sanitizes phone numbers, formats order totals and line items. Drops items if phone numbers are under 8 digits.
    - *Connections:* Input: `Store Configuration`; Output: `Send Order Confirmation on WhatsApp`.
    - *Edge Cases:* Missing phone numbers in Shopify customer profiles will cause the item to be filtered out silently.
  - **Send Order Confirmation on WhatsApp**
    - *Type & Role:* `n8n-nodes-supergreen.supergreen` (WhatsApp message dispatch).
    - *Configuration:* Sends direct message via Supergreen API using recipient number from normalization step.
    - *Connections:* Input: `Normalize Order and Phone`; Output: `Upsert New Order in Sheet`.
    - *Credentials:* `Supergreen API`.
    - *Edge Cases:* Invalid phone number formats or API downtime will throw an exception.
  - **Upsert New Order in Sheet**
    - *Type & Role:* `n8n-nodes-base.googleSheets` (Database logging).
    - *Configuration:* Appends or updates row in `Orders` sheet matching on `orderId`.
    - *Connections:* Input: `Send Order Confirmation on WhatsApp`; Output: `Is High-Value VIP Order?`.
    - *Credentials:* `Google Sheets OAuth2`.
  - **Is High-Value VIP Order?**
    - *Type & Role:* `n8n-nodes-base.if` (Conditional router).
    - *Configuration:* Evaluates boolean expression `={{ $('Normalize Order and Phone').item.json.isVipOrder }}` equals `true`.
    - *Connections:* Input: `Upsert New Order in Sheet`; Output (True): `Alert Fulfillment on VIP Order`; Output (False): None.
  - **Alert Fulfillment on VIP Order**
    - *Type & Role:* `n8n-nodes-base.slack` (Team notification).
    - *Configuration:* Posts formatted high-value order summary to target Slack channel ID.
    - *Connections:* Input: `Is High-Value VIP Order?` (True); Output: None.
    - *Credentials:* `Slack OAuth2`.

---

#### 2.2 Fulfillment & Tracking
- **Overview:** Captures shipment fulfillment updates from Shopify, extracts tracking details, schedules a delivery feedback poll window, sends tracking links via WhatsApp, and updates order status.
- **Nodes Involved:**
  - `Sticky Note 4` (Sticky Note)
  - `Sticky Note 5` (Sticky Note)
  - `On Shopify Order Fulfilled`
  - `Deduplicate Fulfillment Events`
  - `Fulfillment Configuration`
  - `Extract Tracking and Poll Schedule`
  - `Send Tracking Link on WhatsApp`
  - `Mark Order Shipped in Sheet`
- **Node Details:**
  - **On Shopify Order Fulfilled**
    - *Type & Role:* `n8n-nodes-base.shopifyTrigger` (Webhook entry point for `orders/fulfilled`).
    - *Configuration:* Uses Shopify Access Token authentication.
    - *Connections:* Input: None; Output: `Deduplicate Fulfillment Events`.
  - **Deduplicate Fulfillment Events**
    - *Type & Role:* `n8n-nodes-base.removeDuplicates` (Prevents duplicate processing of fulfillment webhooks).
    - *Configuration:* Uses expression `={{ String($json.id) + '-fulfilled' }}`.
    - *Connections:* Input: `On Shopify Order Fulfilled`; Output: `Fulfillment Configuration`.
  - **Fulfillment Configuration**
    - *Type & Role:* `n8n-nodes-base.set` (Injects fulfillment variables).
    - *Configuration:* Sets store name, spreadsheet ID, and `deliveryPollDelayHours` (`72`).
    - *Connections:* Input: `Deduplicate Fulfillment Events`; Output: `Extract Tracking and Poll Schedule`.
  - **Extract Tracking and Poll Schedule**
    - *Type & Role:* `n8n-nodes-base.code` (JavaScript transformation).
    - *Configuration:* Extracts the latest fulfillment object, tracking number, carrier name, URL, and calculates future timestamp (`deliveryPollDueAt`).
    - *Connections:* Input: `Fulfillment Configuration`; Output: `Send Tracking Link on WhatsApp`.
  - **Send Tracking Link on WhatsApp**
    - *Type & Role:* `n8n-nodes-supergreen.supergreen` (WhatsApp message dispatch).
    - *Configuration:* Sends shipment notification with link preview enabled.
    - *Connections:* Input: `Extract Tracking and Poll Schedule`; Output: `Mark Order Shipped in Sheet`.
    - *Credentials:* `Supergreen API`.
  - **Mark Order Shipped in Sheet**
    - *Type & Role:* `n8n-nodes-base.googleSheets` (Database update).
    - *Configuration:* Updates existing order row to status `Shipped`, adding tracking URL and poll schedule timestamp.
    - *Connections:* Input: `Send Tracking Link on WhatsApp`; Output: None.
    - *Credentials:* `Google Sheets OAuth2`.

---

#### 2.3 Order Cancellation
- **Overview:** Receives order cancellation events from Shopify, normalizes the cancellation reason and customer details, notifies the customer via WhatsApp, and updates the Google Sheet ledger.
- **Nodes Involved:**
  - `Sticky Note 6` (Sticky Note)
  - `Sticky Note 7` (Sticky Note)
  - `On Shopify Order Cancelled`
  - `Cancellation Configuration`
  - `Normalize Cancelled Order`
  - `Send Cancellation Notice on WhatsApp`
  - `Mark Order Cancelled in Sheet`
- **Node Details:**
  - **On Shopify Order Cancelled**
    - *Type & Role:* `n8n-nodes-base.shopifyTrigger` (Webhook for `orders/cancelled`).
    - *Configuration:* Uses Shopify Access Token.
    - *Connections:* Input: None; Output: `Cancellation Configuration`.
  - **Cancellation Configuration**
    - *Type & Role:* `n8n-nodes-base.set` (Injects cancellation constants).
    - *Configuration:* Defines store name and spreadsheet ID.
    - *Connections:* Input: `On Shopify Order Cancelled`; Output: `Normalize Cancelled Order`.
  - **Normalize Cancelled Order**
    - *Type & Role:* `n8n-nodes-base.code` (Data normalization).
    - *Configuration:* Sanitizes customer phone number and retrieves cancellation reason.
    - *Connections:* Input: `Cancellation Configuration`; Output: `Send Cancellation Notice on WhatsApp`.
  - **Send Cancellation Notice on WhatsApp**
    - *Type & Role:* `n8n-nodes-supergreen.supergreen` (WhatsApp message dispatch).
    - *Configuration:* Sends cancellation and refund timeline notice to customer phone.
    - *Connections:* Input: `Normalize Cancelled Order`; Output: `Mark Order Cancelled in Sheet`.
    - *Credentials:* `Supergreen API`.
  - **Mark Order Cancelled in Sheet**
    - *Type & Role:* `n8n-nodes-base.googleSheets` (Database update).
    - *Configuration:* Updates order row status to `Cancelled`.
    - *Connections:* Input: `Send Cancellation Notice on WhatsApp`; Output: None.
    - *Credentials:* `Google Sheets OAuth2`.

---

#### 2.4 Daily Delivery Feedback Poll Sweep
- **Overview:** Runs on a daily cron schedule at 10:00 AM, reads all records from the Google Sheet orders ledger, filters for shipped orders that have passed their 72-hour delivery threshold without a poll sent, and dispatches an interactive WhatsApp poll.
- **Nodes Involved:**
  - `Sticky Note 8` (Sticky Note)
  - `Sticky Note 9` (Sticky Note)
  - `Daily 10am Delivery Poll Sweep`
  - `Poll Sweep Configuration`
  - `Read Orders Ledger`
  - `Filter Orders Due for Delivery Poll`
  - `Send Delivery Feedback Poll`
  - `Save Poll Message ID in Sheet`
- **Node Details:**
  - **Daily 10am Delivery Poll Sweep**
    - *Type & Role:* `n8n-nodes-base.scheduleTrigger` (Cron timer).
    - *Configuration:* Cron expression `0 10 * * *`.
    - *Connections:* Input: None; Output: `Poll Sweep Configuration`.
  - **Poll Sweep Configuration**
    - *Type & Role:* `n8n-nodes-base.set` (Injects configuration parameters).
    - *Configuration:* Defines store name and spreadsheet ID.
    - *Connections:* Input: `Daily 10am Delivery Poll Sweep`; Output: `Read Orders Ledger`.
  - **Read Orders Ledger**
    - *Type & Role:* `n8n-nodes-base.googleSheets` (Database read operation).
    - *Configuration:* Reads all rows from the `Orders` worksheet.
    - *Connections:* Input: `Poll Sweep Configuration`; Output: `Filter Orders Due for Delivery Poll`.
    - *Credentials:* `Google Sheets OAuth2`.
  - **Filter Orders Due for Delivery Poll**
    - *Type & Role:* `n8n-nodes-base.code` (Filtering logic).
    - *Configuration:* Evaluates each row: checks if status is `Shipped`, `pollSent` is not `'Yes'`, and current time is past `deliveryPollDueAt`.
    - *Connections:* Input: `Read Orders Ledger`; Output: `Send Delivery Feedback Poll`.
  - **Send Delivery Feedback Poll**
    - *Type & Role:* `n8n-nodes-supergreen.supergreen` (Interactive WhatsApp poll dispatch).
    - *Configuration:* Sends poll with 3 options: `Delivered - loved it!`, `Delivered - had an issue`, `Still waiting for package`.
    - *Connections:* Input: `Filter Orders Due for Delivery Poll`; Output: `Save Poll Message ID in Sheet`.
    - *Credentials:* `Supergreen API`.
  - **Save Poll Message ID in Sheet**
    - *Type & Role:* `n8n-nodes-base.googleSheets` (Database update).
    - *Configuration:* Updates order row setting `pollSent` to `'Yes'` and saves the returned `messageId`.
    - *Connections:* Input: `Send Delivery Feedback Poll`; Output: None.
    - *Credentials:* `Google Sheets OAuth2`.

---

#### 2.5 Poll Vote Processing & Routing
- **Overview:** Listens for incoming customer responses on Supergreen WhatsApp polls, queries Google Sheets to locate the matching order by poll message ID, validates the vote index, and routes execution to handle positive reviews, customer support issues, or carrier delays.
- **Nodes Involved:**
  - `Sticky Note 10` (Sticky Note)
  - `Sticky Note 11` (Sticky Note)
  - `Sticky Note 12` (Sticky Note)
  - `Sticky Note 13` (Sticky Note)
  - `Sticky Note 14` (Sticky Note)
  - `When Customer Votes on Delivery Poll`
  - `Vote Handler Configuration`
  - `Lookup Order by Poll Message ID`
  - `Validate Poll Choice and Order`
  - `Route Delivery Poll Outcome`
  - `Mark Order Satisfied in Sheet`
  - `Send Review Link on WhatsApp`
  - `Mark Order Issue in Sheet`
  - `Alert Support Team in Slack`
  - `Confirm Support Follow-Up on WhatsApp`
  - `Mark Shipment Delayed in Sheet`
  - `Send Tracking Reminder on WhatsApp`
  - `Alert Fulfillment of Delay in Slack`
- **Node Details:**
  - **When Customer Votes on Delivery Poll**
    - *Type & Role:* `n8n-nodes-supergreen.supergreenTrigger` (Webhook for incoming WhatsApp votes).
    - *Configuration:* Listens for `vote` events on WhatsApp network.
    - *Connections:* Input: None; Output: `Vote Handler Configuration`.
    - *Credentials:* `Supergreen API`.
  - **Vote Handler Configuration**
    - *Type & Role:* `n8n-nodes-base.set` (Injects configuration constants).
    - *Configuration:* Sets store name, spreadsheet ID, Slack channel ID, and review URL.
    - *Connections:* Input: `When Customer Votes on Delivery Poll`; Output: `Lookup Order by Poll Message ID`.
  - **Lookup Order by Poll Message ID**
    - *Type & Role:* `n8n-nodes-base.googleSheets` (Database lookup).
    - *Configuration:* Filters rows where `pollMessageId` matches incoming poll message ID.
    - *Connections:* Input: `Vote Handler Configuration`; Output: `Validate Poll Choice and Order`.
    - *Credentials:* `Google Sheets OAuth2`.
  - **Validate Poll Choice and Order**
    - *Type & Role:* `n8n-nodes-base.code` (Validation and outcome mapping).
    - *Configuration:* Validates order existence, checks status is `Shipped`, and maps selected option index (`0`, `1`, `2`) to outcome strings (`loved_it`, `delivery_issue`, `still_waiting`).
    - *Connections:* Input: `Lookup Order by Poll Message ID`; Output: `Route Delivery Poll Outcome`.
  - **Route Delivery Poll Outcome**
    - *Type & Role:* `n8n-nodes-base.switch` (Multi-way branch router).
    - *Configuration:* Evaluates `$json.outcome` into three outputs: `Loved It`, `Had Issue`, `Still Waiting`.
    - *Connections:* 
      - Input: `Validate Poll Choice and Order`
      - Output 0 (`Loved It`): `Mark Order Satisfied in Sheet`
      - Output 1 (`Had Issue`): `Mark Order Issue in Sheet`
      - Output 2 (`Still Waiting`): `Mark Shipment Delayed in Sheet`
  - **Mark Order Satisfied in Sheet**
    - *Type & Role:* `n8n-nodes-base.googleSheets` (Database update).
    - *Configuration:* Updates order status to `Delivered - Happy`.
    - *Connections:* Input: `Route Delivery Poll Outcome` (Loved It); Output: `Send Review Link on WhatsApp`.
    - *Credentials:* `Google Sheets OAuth2`.
  - **Send Review Link on WhatsApp**
    - *Type & Role:* `n8n-nodes-supergreen.supergreen` (WhatsApp message dispatch).
    - *Configuration:* Sends thank-you message containing the external review URL with link preview enabled.
    - *Connections:* Input: `Mark Order Satisfied in Sheet`; Output: None.
    - *Credentials:* `Supergreen API`.
  - **Mark Order Issue in Sheet**
    - *Type & Role:* `n8n-nodes-base.googleSheets` (Database update).
    - *Configuration:* Updates order status to `Issue Reported`.
    - *Connections:* Input: `Route Delivery Poll Outcome` (Had Issue); Output: `Alert Support Team in Slack`.
    - *Credentials:* `Google Sheets OAuth2`.
  - **Alert Support Team in Slack**
    - *Type & Role:* `n8n-nodes-base.slack` (Team notification).
    - *Configuration:* Posts delivery issue alert to operations Slack channel.
    - *Connections:* Input: `Mark Order Issue in Sheet`; Output: `Confirm Support Follow-Up on WhatsApp`.
    - *Credentials:* `Slack OAuth2`.
  - **Confirm Support Follow-Up on WhatsApp**
    - *Type & Role:* `n8n-nodes-supergreen.supergreen` (WhatsApp message dispatch).
    - *Configuration:* Assures customer that support has been alerted.
    - *Connections:* Input: `Alert Support Team in Slack`; Output: None.
    - *Credentials:* `Supergreen API`.
  - **Mark Shipment Delayed in Sheet**
    - *Type & Role:* `n8n-nodes-base.googleSheets` (Database update).
    - *Configuration:* Updates order status to `Delayed`.
    - *Connections:* Input: `Route Delivery Poll Outcome` (Still Waiting); Output: `Send Tracking Reminder on WhatsApp`.
    - *Credentials:* `Google Sheets OAuth2`.
  - **Send Tracking Reminder on WhatsApp**
    - *Type & Role:* `n8n-nodes-supergreen.supergreen` (WhatsApp message dispatch).
    - *Configuration:* Resends tracking link and notes escalation to fulfillment.
    - *Connections:* Input: `Mark Shipment Delayed in Sheet`; Output: `Alert Fulfillment of Delay in Slack`.
    - *Credentials:* `Supergreen API`.
  - **Alert Fulfillment of Delay in Slack**
    - *Type & Role:* `n8n-nodes-base.slack` (Team notification).
    - *Configuration:* Alerts fulfillment team regarding delayed shipment in Slack channel.
    - *Connections:* Input: `Send Tracking Reminder on WhatsApp`; Output: None.
    - *Credentials:* `Slack OAuth2`.

---

#### 2.6 Error Handling
- **Overview:** Captures any unhandled workflow runtime exceptions and alerts operations staff via Slack.
- **Nodes Involved:**
  - `Sticky Note 15` (Sticky Note)
  - `On Shopify Workflow Error`
  - `Alert Ops on Error in Slack`
- **Node Details:**
  - **On Shopify Workflow Error**
    - *Type & Role:* `n8n-nodes-base.errorTrigger` (Global error handler).
    - *Configuration:* Triggers on execution failure anywhere in the workflow.
    - *Connections:* Input: None; Output: `Alert Ops on Error in Slack`.
  - **Alert Ops on Error in Slack**
    - *Type & Role:* `n8n-nodes-base.slack` (Team notification).
    - *Configuration:* Posts workflow name, failing node name, and error message to Slack channel (`SET_SLACK_CHANNEL_ID`).
    - *Connections:* Input: `On Shopify Workflow Error`; Output: None.
    - *Credentials:* `Slack OAuth2`.

---

### 3. Summary Table

| Node Name | Node Type | Functional Role | Input Node(s) | Output Node(s) | Sticky Note |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Workflow Overview | n8n-nodes-base.stickyNote | Documentation note | None | None | ## Automate Shopify order updates, tracking links, and WhatsApp delivery feedback polls... |
| Sticky Note 1 | n8n-nodes-base.stickyNote | Documentation note | None | None | ## 1. Receive and normalize new orders<br>Captures Shopify orders/create webhooks, deduplicates retries, loads store settings, and extracts E.164 customer phone and VIP status. |
| Sticky Note 2 | n8n-nodes-base.stickyNote | Documentation note | None | None | ## 2. Confirm order and check VIP threshold<br>Sends an instant WhatsApp confirmation via Supergreen, logs the order in Google Sheets, and checks whether total exceeds the VIP threshold. |
| Sticky Note 3 | n8n-nodes-base.stickyNote | Documentation note | None | None | ## 3. Alert fulfillment on VIP orders<br>Posts a priority notification in Slack whenever a high-value order is placed. |
| Sticky Note 4 | n8n-nodes-base.stickyNote | Documentation note | None | None | ## 4. Receive fulfillment and extract tracking<br>Captures Shopify orders/fulfilled events, deduplicates retries, and extracts carrier tracking details plus the 72h delivery poll due date. |
| Sticky Note 5 | n8n-nodes-base.stickyNote | Documentation note | None | None | ## 5. Send tracking update and log shipment<br>Sends the live carrier tracking link on WhatsApp and updates the order row to Shipped in Google Sheets. |
| Sticky Note 6 | n8n-nodes-base.stickyNote | Documentation note | None | None | ## 6. Receive and normalize cancelled orders<br>Captures Shopify orders/cancelled events and resolves the customer phone number and cancellation reason. |
| Sticky Note 7 | n8n-nodes-base.stickyNote | Documentation note | None | None | ## 7. Notify customer of cancellation<br>Sends a cancellation and refund timeline message on WhatsApp and marks the order Cancelled in Google Sheets. |
| Sticky Note 8 | n8n-nodes-base.stickyNote | Documentation note | None | None | ## 8. Find shipped orders due for check-in<br>Runs daily at 10:00, reads the Orders sheet, and selects shipped orders past their 72-hour delivery poll window. |
| Sticky Note 9 | n8n-nodes-base.stickyNote | Documentation note | None | None | ## 9. Send WhatsApp delivery feedback poll<br>Sends an interactive 3-option WhatsApp poll via Supergreen and saves the pollMessageId for vote matching. |
| Sticky Note 10 | n8n-nodes-base.stickyNote | Documentation note | None | None | ## 10. Match poll vote to Shopify order<br>Triggers on Supergreen vote events and retrieves the matching order row from Google Sheets by pollMessageId. |
| Sticky Note 11 | n8n-nodes-base.stickyNote | Documentation note | None | None | ## 11. Validate choice and route outcome<br>Guards against empty unvotes or duplicate votes on already-resolved orders and routes by the customer's selected poll option. |
| Sticky Note 12 | n8n-nodes-base.stickyNote | Documentation note | None | None | ## 12. Collect review from happy customer<br>Marks the order as Delivered - Happy in Sheets and sends a thank-you WhatsApp message with your review link. |
| Sticky Note 13 | n8n-nodes-base.stickyNote | Documentation note | None | None | ## 13. Escalate delivery issue to support<br>Marks Issue Reported in Sheets, alerts your support team in Slack with order details, and reassures the customer on WhatsApp. |
| Sticky Note 14 | n8n-nodes-base.stickyNote | Documentation note | None | None | ## 14. Follow up on delayed shipment<br>Marks the order Delayed in Sheets, resends the live tracking link on WhatsApp, and alerts fulfillment in Slack. |
| Sticky Note 15 | n8n-nodes-base.stickyNote | Documentation note | None | None | ## 15. Alert Slack on workflow errors<br>Captures unhandled errors via Error Trigger and posts the failing node and error message to Slack. |
| On Shopify Order Created | n8n-nodes-base.shopifyTrigger | Webhook trigger | None | Deduplicate Order Events | |
| Deduplicate Order Events | n8n-nodes-base.removeDuplicates | Event deduplication | On Shopify Order Created | Store Configuration | |
| Store Configuration | n8n-nodes-base.set | Constant injection | Deduplicate Order Events | Normalize Order and Phone | |
| Normalize Order and Phone | n8n-nodes-base.code | Data formatting | Store Configuration | Send Order Confirmation on WhatsApp | |
| Send Order Confirmation on WhatsApp | n8n-nodes-supergreen.supergreen | WhatsApp message | Normalize Order and Phone | Upsert New Order in Sheet | |
| Upsert New Order in Sheet | n8n-nodes-base.googleSheets | Database write | Send Order Confirmation on WhatsApp | Is High-Value VIP Order? | |
| Is High-Value VIP Order? | n8n-nodes-base.if | Conditional router | Upsert New Order in Sheet | Alert Fulfillment on VIP Order | |
| Alert Fulfillment on VIP Order | n8n-nodes-base.slack | Slack notification | Is High-Value VIP Order? | None | |
| On Shopify Order Fulfilled | n8n-nodes-base.shopifyTrigger | Webhook trigger | None | Deduplicate Fulfillment Events | |
| Deduplicate Fulfillment Events | n8n-nodes-base.removeDuplicates | Event deduplication | On Shopify Order Fulfilled | Fulfillment Configuration | |
| Fulfillment Configuration | n8n-nodes-base.set | Constant injection | Deduplicate Fulfillment Events | Extract Tracking and Poll Schedule | |
| Extract Tracking and Poll Schedule | n8n-nodes-base.code | Data formatting | Fulfillment Configuration | Send Tracking Link on WhatsApp | |
| Send Tracking Link on WhatsApp | n8n-nodes-supergreen.supergreen | WhatsApp message | Extract Tracking and Poll Schedule | Mark Order Shipped in Sheet | |
| Mark Order Shipped in Sheet | n8n-nodes-base.googleSheets | Database write | Send Tracking Link on WhatsApp | None | |
| On Shopify Order Cancelled | n8n-nodes-base.shopifyTrigger | Webhook trigger | None | Cancellation Configuration | |
| Cancellation Configuration | n8n-nodes-base.set | Constant injection | On Shopify Order Cancelled | Normalize Cancelled Order | |
| Normalize Cancelled Order | n8n-nodes-base.code | Data formatting | Cancellation Configuration | Send Cancellation Notice on WhatsApp | |
| Send Cancellation Notice on WhatsApp | n8n-nodes-supergreen.supergreen | WhatsApp message | Normalize Cancelled Order | Mark Order Cancelled in Sheet | |
| Mark Order Cancelled in Sheet | n8n-nodes-base.googleSheets | Database write | Send Cancellation Notice on WhatsApp | None | |
| Daily 10am Delivery Poll Sweep | n8n-nodes-base.scheduleTrigger | Cron trigger | None | Poll Sweep Configuration | |
| Poll Sweep Configuration | n8n-nodes-base.set | Constant injection | Daily 10am Delivery Poll Sweep | Read Orders Ledger | |
| Read Orders Ledger | n8n-nodes-base.googleSheets | Database read | Poll Sweep Configuration | Filter Orders Due for Delivery Poll | |
| Filter Orders Due for Delivery Poll | n8n-nodes-base.code | Row filtering | Read Orders Ledger | Send Delivery Feedback Poll | |
| Send Delivery Feedback Poll | n8n-nodes-supergreen.supergreen | WhatsApp poll dispatch | Filter Orders Due for Delivery Poll | Save Poll Message ID in Sheet | |
| Save Poll Message ID in Sheet | n8n-nodes-base.googleSheets | Database update | Send Delivery Feedback Poll | None | |
| When Customer Votes on Delivery Poll | n8n-nodes-supergreen.supergreenTrigger | Webhook trigger | None | Vote Handler Configuration | |
| Vote Handler Configuration | n8n-nodes-base.set | Constant injection | When Customer Votes on Delivery Poll | Lookup Order by Poll Message ID | |
| Lookup Order by Poll Message ID | n8n-nodes-base.googleSheets | Database lookup | Vote Handler Configuration | Validate Poll Choice and Order | |
| Validate Poll Choice and Order | n8n-nodes-base.code | Validation & mapping | Lookup Order by Poll Message ID | Route Delivery Poll Outcome | |
| Route Delivery Poll Outcome | n8n-nodes-base.switch | Multi-way router | Validate Poll Choice and Order | Mark Order Satisfied in Sheet,<br>Mark Order Issue in Sheet,<br>Mark Shipment Delayed in Sheet | |
| Mark Order Satisfied in Sheet | n8n-nodes-base.googleSheets | Database update | Route Delivery Poll Outcome | Send Review Link on WhatsApp | |
| Send Review Link on WhatsApp | n8n-nodes-supergreen.supergreen | WhatsApp message | Mark Order Satisfied in Sheet | None | |
| Mark Order Issue in Sheet | n8n-nodes-base.googleSheets | Database update | Route Delivery Poll Outcome | Alert Support Team in Slack | |
| Alert Support Team in Slack | n8n-nodes-base.slack | Slack notification | Mark Order Issue in Sheet | Confirm Support Follow-Up on WhatsApp | |
| Confirm Support Follow-Up on WhatsApp | n8n-nodes-supergreen.supergreen | WhatsApp message | Alert Support Team in Slack | None | |
| Mark Shipment Delayed in Sheet | n8n-nodes-base.googleSheets | Database update | Route Delivery Poll Outcome | Send Tracking Reminder on WhatsApp | |
| Send Tracking Reminder on WhatsApp | n8n-nodes-supergreen.supergreen | WhatsApp message | Mark Shipment Delayed in Sheet | Alert Fulfillment of Delay in Slack | |
| Alert Fulfillment of Delay in Slack | n8n-nodes-base.slack | Slack notification | Send Tracking Reminder on WhatsApp | None | |
| On Shopify Workflow Error | n8n-nodes-base.errorTrigger | Error trigger | None | Alert Ops on Error in Slack | |
| Alert Ops on Error in Slack | n8n-nodes-base.slack | Slack notification | On Shopify Workflow Error | None | |

---

### 4. Reproducing the Workflow from Scratch

#### Step 1: Initialize Google Sheets & Credentials Setup
1. Create a Google Sheet containing a worksheet named `Orders`.
2. Add the following column headers to row 1: `orderId`, `orderNumber`, `customerName`, `phone`, `email`, `total`, `items`, `status`, `trackingUrl`, `deliveryPollDueAt`, `pollSent`, `pollMessageId`, `updatedAt`.
3. Set up the following credentials in n8n:
   - **Shopify Access Token** (`shopifyAccessTokenApi`)
   - **Supergreen API** (`supergreenApi`)
   - **Google Sheets OAuth2** (`googleSheetsOAuth2Api`)
   - **Slack OAuth2** (`slackOAuth2Api`)

---

#### Step 2: Build Branch 1 – Order Creation & Confirmation
1. **Node:** `On Shopify Order Created` (`n8n-nodes-base.shopifyTrigger`)
   - Topic: `orders/create`
   - Authentication: Access Token
2. **Node:** `Deduplicate Order Events` (`n8n-nodes-base.removeDuplicates`)
   - Operation: `Remove Items Seen in Previous Executions`
   - Dedupe Value: `={{ String($json.id) + '-create' }}`
3. **Node:** `Store Configuration` (`n8n-nodes-base.set`)
   - Add string assignments: `storeName` (`Northwind Goods`), `spreadsheetId` (`SET_GOOGLE_SHEET_ID`), `slackOpsChannelId` (`SET_SLACK_CHANNEL_ID`), `reviewUrl` (`https://example.com/review`).
   - Add number assignment: `vipOrderThreshold` (`250`).
4. **Node:** `Normalize Order and Phone` (`n8n-nodes-base.code`)
   - Paste JavaScript code from JSON payload to extract customer phone, total, items summary, and determine VIP status.
5. **Node:** `Send Order Confirmation on WhatsApp` (`n8n-nodes-supergreen.supergreen`)
   - Resource: `message`, Operation: `send`
   - To Number: `={{ $json.cleanPhone }}`
   - Message: `=Hi {{ $json.customerName }}, thanks for ordering from {{ $json.storeName }}! ...`
6. **Node:** `Upsert New Order in Sheet` (`n8n-nodes-base.googleSheets`)
   - Operation: `Append or Update`, Document ID: `={{ $('Normalize Order and Phone').item.json.spreadsheetId }}`, Sheet Name: `Orders`
   - Matching Columns: `orderId`
   - Map columns: `orderId`, `orderNumber`, `customerName`, `phone`, `email`, `total`, `items`, `status` (`Confirmed`), `pollSent` (`No`), `updatedAt` (`={{ $now.toISO() }}`).
7. **Node:** `Is High-Value VIP Order?` (`n8n-nodes-base.if`)
   - Condition: `={{ $('Normalize Order and Phone').item.json.isVipOrder }}` equals `true`.
8. **Node:** `Alert Fulfillment on VIP Order` (`n8n-nodes-base.slack`)
   - Select: `channel`, Channel ID: `={{ $('Normalize Order and Phone').item.json.slackOpsChannelId }}`
   - Text: High-value order notification string.
   - Connect `Is High-Value VIP Order?` True output to this node.

---

#### Step 3: Build Branch 2 – Fulfillment & Tracking
1. **Node:** `On Shopify Order Fulfilled` (`n8n-nodes-base.shopifyTrigger`)
   - Topic: `orders/fulfilled`, Authentication: Access Token.
2. **Node:** `Deduplicate Fulfillment Events` (`n8n-nodes-base.removeDuplicates`)
   - Dedupe Value: `={{ String($json.id) + '-fulfilled' }}`.
3. **Node:** `Fulfillment Configuration` (`n8n-nodes-base.set`)
   - Assignments: `storeName` (`Northwind Goods`), `spreadsheetId` (`SET_GOOGLE_SHEET_ID`), `deliveryPollDelayHours` (`72`).
4. **Node:** `Extract Tracking and Poll Schedule` (`n8n-nodes-base.code`)
   - Paste JavaScript code to extract tracking number, carrier, tracking URL, and compute `deliveryPollDueAt`.
5. **Node:** `Send Tracking Link on WhatsApp` (`n8n-nodes-supergreen.supergreen`)
   - Resource: `message`, Operation: `send`
   - To: `={{ $json.cleanPhone }}`
   - Additional Fields: `linkPreview` enabled.
6. **Node:** `Mark Order Shipped in Sheet` (`n8n-nodes-base.googleSheets`)
   - Operation: `Append or Update`, Sheet: `Orders`, Matching Columns: `orderId`
   - Update fields: `status` (`Shipped`), `trackingUrl`, `deliveryPollDueAt`, `pollSent` (`No`), `updatedAt`.

---

#### Step 4: Build Branch 3 – Order Cancellation
1. **Node:** `On Shopify Order Cancelled` (`n8n-nodes-base.shopifyTrigger`)
   - Topic: `orders/cancelled`, Authentication: Access Token.
2. **Node:** `Cancellation Configuration` (`n8n-nodes-base.set`)
   - Assignments: `storeName` (`Northwind Goods`), `spreadsheetId` (`SET_GOOGLE_SHEET_ID`).
3. **Node:** `Normalize Cancelled Order` (`n8n-nodes-base.code`)
   - Paste code to normalize phone number and extract `cancelReason`.
4. **Node:** `Send Cancellation Notice on WhatsApp` (`n8n-nodes-supergreen.supergreen`)
   - Resource: `message`, Operation: `send` to `={{ $json.cleanPhone }}`.
5. **Node:** `Mark Order Cancelled in Sheet` (`n8n-nodes-base.googleSheets`)
   - Operation: `Append or Update`, Sheet: `Orders`, Matching: `orderId`
   - Update fields: `status` (`Cancelled`), `updatedAt`.

---

#### Step 5: Build Branch 4 – Daily Delivery Feedback Poll Sweep
1. **Node:** `Daily 10am Delivery Poll Sweep` (`n8n-nodes-base.scheduleTrigger`)
   - Interval: Cron expression `0 10 * * *`.
2. **Node:** `Poll Sweep Configuration` (`n8n-nodes-base.set`)
   - Assignments: `storeName` (`Northwind Goods`), `spreadsheetId` (`SET_GOOGLE_SHEET_ID`).
3. **Node:** `Read Orders Ledger` (`n8n-nodes-base.googleSheets`)
   - Operation: `Read`, Sheet Name: `Orders`, Document ID: `={{ $json.spreadsheetId }}`, `alwaysOutputData` enabled.
4. **Node:** `Filter Orders Due for Delivery Poll` (`n8n-nodes-base.code`)
   - Paste JavaScript filtering logic to select shipped orders past their due date where `pollSent !== 'Yes'`.
5. **Node:** `Send Delivery Feedback Poll` (`n8n-nodes-supergreen.supergreen`)
   - Resource: `poll`, Operation: `sendPoll`
   - Options: `Delivered - loved it!, Delivered - had an issue, Still waiting for package`
   - To Number: `={{ $json.phone }}`.
6. **Node:** `Save Poll Message ID in Sheet` (`n8n-nodes-base.googleSheets`)
   - Operation: `Update`, Sheet: `Orders`, Matching: `orderId`
   - Update fields: `pollSent` (`Yes`), `pollMessageId` (`={{ $json.messageId || $json.id || '' }}`), `updatedAt`.

---

#### Step 6: Build Branch 5 – Poll Vote Processing & Routing
1. **Node:** `When Customer Votes on Delivery Poll` (`n8n-nodes-supergreen.supergreenTrigger`)
   - Events: `vote`, Network: `whatsapp`, `onlyIncoming`: `true`.
2. **Node:** `Vote Handler Configuration` (`n8n-nodes-base.set`)
   - Assignments: `storeName`, `spreadsheetId`, `slackOpsChannelId`, `reviewUrl`.
3. **Node:** `Lookup Order by Poll Message ID` (`n8n-nodes-base.googleSheets`)
   - Operation: `Read`, Filters: Lookup column `pollMessageId` equals `={{ $('When Customer Votes on Delivery Poll').item.json.messageId }}`.
4. **Node:** `Validate Poll Choice and Order` (`n8n-nodes-base.code`)
   - Paste validation code mapping option index to outcomes (`loved_it`, `delivery_issue`, `still_waiting`).
5. **Node:** `Route Delivery Poll Outcome` (`n8n-nodes-base.switch`)
   - Rules:
     - Output 0 (`Loved It`): `$json.outcome` equals `loved_it`
     - Output 1 (`Had Issue`): `$json.outcome` equals `delivery_issue`
     - Output 2 (`Still Waiting`): `$json.outcome` equals `still_waiting`
6. **Connect Output 0 (Loved It):**
   - `Mark Order Satisfied in Sheet` (`googleSheets`, status: `Delivered - Happy`) $\rightarrow$ `Send Review Link on WhatsApp` (`supergreen`, sends review URL).
7. **Connect Output 1 (Had Issue):**
   - `Mark Order Issue in Sheet` (`googleSheets`, status: `Issue Reported`) $\rightarrow$ `Alert Support Team in Slack` (`slack`) $\rightarrow$ `Confirm Support Follow-Up on WhatsApp` (`supergreen`).
8. **Connect Output 2 (Still Waiting):**
   - `Mark Shipment Delayed in Sheet` (`googleSheets`, status: `Delayed`) $\rightarrow$ `Send Tracking Reminder on WhatsApp` (`supergreen`) $\rightarrow$ `Alert Fulfillment of Delay in Slack` (`slack`).

---

#### Step 7: Build Branch 6 – Error Handling
1. **Node:** `On Shopify Workflow Error` (`n8n-nodes-base.errorTrigger`)
   - Captures unhandled execution errors.
2. **Node:** `Alert Ops on Error in Slack` (`n8n-nodes-base.slack`)
   - Channel ID: `SET_SLACK_CHANNEL_ID`
   - Text: Formatted error details including workflow name, last executed node, and error message.

---

### 5. General Notes & Resources

| Note Content | Context or Link |
| :--- | :--- |
| Supergreen API Documentation & Integration Guide | [https://supergreen.cc](https://supergreen.cc) |
| Required Community Node | Install `n8n-nodes-supergreen` via n8n community node manager |
| Shopify Checkout Configuration | Ensure customer phone number collection is enabled at Shopify checkout to guarantee message deliverability |