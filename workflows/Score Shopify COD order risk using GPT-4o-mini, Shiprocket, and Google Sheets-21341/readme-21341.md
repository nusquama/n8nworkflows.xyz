Score Shopify COD order risk using GPT-4o-mini, Shiprocket, and Google Sheets

https://n8nworkflows.xyz/workflows/score-shopify-cod-order-risk-using-gpt-4o-mini--shiprocket--and-google-sheets-21341


# Score Shopify COD order risk using GPT-4o-mini, Shiprocket, and Google Sheets

### 1. Workflow Overview

This workflow automates the pre-shipment risk assessment of Shopify orders, specifically targeting Cash on Delivery (COD) orders prone to Return to Origin (RTO) or fraud in the Indian e-commerce market. The primary objective is to intercept high-risk orders before they reach warehouse fulfillment, minimizing unnecessary logistics costs.

The processing logic is divided into the following functional blocks:
- **1.1 Order Intake & Normalization:** Receives incoming Shopify order creation events, cleans and normalizes core order/customer attributes, and generates secure, one-time decision tokens.
- **1.2 Historical & Geographical Lookup:** Queries Google Sheets to fetch customer order history (returns, RTOs) and regional pincode risk metrics.
- **1.3 Courier & Address Validation:** Checks logistics serviceability via Shiprocket and validates delivery pincodes against external postal data (India Post).
- **1.4 Risk Scoring & AI Review:** Computes a rule-based risk score, invokes OpenAI (`gpt-4o-mini`) for an AI-driven risk perspective and address-fix recommendation, and blends both metrics into a final risk tier (Low, Medium, High).
- **1.5 Logging & Tier Routing:** Records the complete assessment in Google Sheets and directs orders down specific processing paths based on their assigned risk tier.
- **1.6 Fulfillment Management & Notifications:** Handles low-risk order releases in Shopify, applies holds and tags to medium/high-risk orders, and dispatches confirmation requests (WhatsApp/Email) or manual review cards (Slack).
- **1.7 Interactive Decision Handling:** Processes incoming webhook clicks from decision links (confirm, cancel, release, prepay), verifies validity against one-time tokens, executes Shopify mutations, updates records, and notifies stakeholders.
- **1.8 SLA Monitoring & Escalation:** Runs hourly checks on orders awaiting customer confirmation, issuing automated reminders after 4 hours and Slack escalations after 24 hours.

---

### 2. Block-by-Block Analysis

---

#### Block 1.1: Order Intake & Normalization
**Overview:** This block acts as the entry point for all new Shopify orders, standardizing raw webhook payloads into a uniform data model and generating a cryptographic one-time token for secure verification workflows.

**Nodes Involved:**
- `On New Shopify Order`
- `Risk Config & Normalize`

**Node Details:**

1. **On New Shopify Order**
   - **Type & Technical Role:** `n8n-nodes-base.shopifyTrigger` — Triggers automatically when a new order is created (`orders/create`).
   - **Configuration:** Uses Shopify Access Token authentication.
   - **Inputs/Outputs:** Input: None (Trigger). Output: Raw Shopify order JSON payload.
   - **Edge Cases / Failures:** Webhook delivery failures due to network issues or invalid API credentials.

2. **Risk Config & Normalize**
   - **Type & Technical Role:** `n8n-nodes-base.code` — JavaScript code node used to clean strings, isolate 10-digit phone numbers, format delivery addresses, evaluate payment types (COD vs. Prepaid), and generate a 24-character hex decision token.
   - **Key Expressions / Variables:** Uses regex extraction (`\D`) for phone/pincode cleansing and generates dynamic URLs.
   - **Inputs/Outputs:** Input: `On New Shopify Order`. Output: Normalized order object containing configuration parameters, customer data, items array, and decision tokens.
   - **Edge Cases / Failures:** Script execution failures if mandatory address objects are missing from the Shopify payload.

---

#### Block 1.2: Historical & Geographical Lookup
**Overview:** Queries external databases (Google Sheets) to retrieve customer transaction history and regional RTO risk percentages associated with the destination postal code.

**Nodes Involved:**
- `Read Customer History`
- `Read Pincode Risk`

**Node Details:**

1. **Read Customer History**
   - **Type & Technical Role:** `n8n-nodes-base.googleSheets` — Performs a lookup in the “Customer History” sheet matched against the customer's normalized phone number.
   - **Configuration:** Operation: `Lookup`, Sheet: `Customer History`, Document ID parameter set. Enabled `alwaysOutputData` to ensure downstream nodes proceed if the customer is new.
   - **Inputs/Outputs:** Input: `Risk Config & Normalize`. Output: Matching row data from Google Sheets or empty structure.
   - **Edge Cases / Failures:** Google Sheets API rate limits, invalid Document ID, or authentication expiry.

2. **Read Pincode Risk**
   - **Type & Technical Role:** `n8n-nodes-base.googleSheets` — Queries the “Pincode Risk” sheet using the destination pincode extracted in the normalization step.
   - **Configuration:** Operation: `Lookup`, Sheet: `Pincode Risk`. `executeOnce` set to true for performance optimization.
   - **Inputs/Outputs:** Input: `Read Customer History`. Output: Regional risk metrics (RTO rate percentage, risk zone).
   - **Edge Cases / Failures:** Missing pincode entries resulting in default fallback values in subsequent rule evaluations.

---

#### Block 1.3: Courier & Address Checks
**Overview:** Validates logistics feasibility via Shiprocket API calls and performs structural postal verification against India Post data. Both nodes are configured to continue execution even if external API failures occur.

**Nodes Involved:**
- `Get Shiprocket Auth Token`
- `Check Courier Serviceability`
- `Look Up Pincode (India Post)`

**Node Details:**

1. **Get Shiprocket Auth Token**
   - **Type & Technical Role:** `n8n-nodes-base.httpRequest` — Authenticates against the Shiprocket API using custom body credentials to retrieve an active bearer token.
   - **Configuration:** POST method to `https://apiv2.shiprocket.in/v1/external/auth/login` using generic custom authentication. Error handling set to `continueRegularOutput`.
   - **Inputs/Outputs:** Input: `Read Pincode Risk`. Output: JSON containing the Bearer authorization token.
   - **Edge Cases / Failures:** Authentication failure due to incorrect API credentials or API downtime.

2. **Check Courier Serviceability**
   - **Type & Technical Role:** `n8n-nodes-base.httpRequest` — Queries Shiprocket's serviceability engine using warehouse pincode, delivery pincode, package weight (0.5kg), and payment mode.
   - **Configuration:** GET method to Shiprocket serviceability endpoint with Authorization header injected via expression (`=Bearer {{ $json.token }}`). Never-error response handling configured.
   - **Inputs/Outputs:** Input: `Get Shiprocket Auth Token`. Output: Array of available courier companies and estimated delivery days.
   - **Edge Cases / Failures:** Non-serviceable pincodes or API timeouts; handled gracefully via error fallback settings.

3. **Look Up Pincode (India Post)**
   - **Type & Technical Role:** `n8n-nodes-base.httpRequest` — Queries the public postal API (`https://api.postalpincode.in/pincode/...`) to verify district, state, and pincode integrity.
   - **Configuration:** GET method using dynamic pincode interpolation. Never-error response handling enabled.
   - **Inputs/Outputs:** Input: `Check Courier Serviceability`. Output: Postal office verification details, districts, and states.
   - **Edge Cases / Failures:** External API unavailability; handled gracefully by continuing execution with default assumptions.

---

#### Block 1.4: Risk Scoring & AI Review
**Overview:** Aggregates rules-based address metrics, historical stats, and courier data into a preliminary score, submits order vectors to OpenAI (`gpt-4o-mini`) for secondary evaluation, and blends both metrics into a final decision tier.

**Nodes Involved:**
- `Address Quality & Rule Score`
- `AI Review Order Risk`
- `Blend Score & Decide`

**Node Details:**

1. **Address Quality & Rule Score**
   - **Type & Technical Role:** `n8n-nodes-base.code` — JavaScript evaluation script calculating address quality, hard safety flags, postal mismatches, and a rule-based risk score (0–100).
   - **Inputs/Outputs:** Input: `Look Up Pincode (India Post)`. Output: Enriched object containing `rule_score`, `rule_reasons`, `hard_flags`, and `address_quality`.
   - **Edge Cases / Failures:** Type conversion errors if upstream API inputs return unexpected null structures.

2. **AI Review Order Risk**
   - **Type & Technical Role:** `@n8n/n8n-nodes-langchain.openAi` — Invokes the `gpt-4o-mini` model with structured system prompts to assess RTO/fraud probability and suggest address corrections.
   - **Configuration:** Model: `gpt-4o-mini`, Temperature: `0.1`, JSON output enforcement enabled. Error handling set to `continueRegularOutput`.
   - **Inputs/Outputs:** Input: `Address Quality & Rule Score`. Output: JSON object containing `ai_score`, `top_reasons`, `address_fix_suggestion`, and `recommended_action`.
   - **Edge Cases / Failures:** API rate limits or malformed JSON generation; handled via error routing.

3. **Blend Score & Decide**
   - **Type & Technical Role:** `n8n-nodes-base.code` — Merges rule scores and AI scores using configured weights, checks for hard flags to force high-risk tiers, and generates secure decision webhook URLs (`confirm_url`, `cancel_url`, `release_url`, `ops_cancel_url`, `prepaid_url`).
   - **Inputs/Outputs:** Input: `AI Review Order Risk`. Output: Final risk score, assigned tier (`low`, `medium`, `high`), operational status, and signed webhook links.
   - **Edge Cases / Failures:** Missing AI response properties handled via safe logical fallback operators.

---

#### Block 1.5: Logging & Tier Routing
**Overview:** Persists the complete order risk assessment to a Google Sheets tracking log and splits workflow execution paths based on the assigned risk tier.

**Nodes Involved:**
- `Log Risk Assessment`
- `Route by Risk Tier`

**Node Details:**

1. **Log Risk Assessment**
   - **Type & Technical Role:** `n8n-nodes-base.googleSheets` — Appends or updates assessment metrics within the “Order Risk Log” sheet using `risk_id` as the matching key.
   - **Configuration:** Operation: `appendOrUpdate`, Matching Column: `risk_id`. Maps all scoring reasons, scores, customer metadata, and tokens.
   - **Inputs/Outputs:** Input: `Blend Score & Decide`. Output: Confirmation of spreadsheet write operation.
   - **Edge Cases / Failures:** Spreadsheet schema mismatches or API rate limits.

2. **Route by Risk Tier**
   - **Type & Technical Role:** `n8n-nodes-base.switch` — Evaluates the `tier` parameter (`low`, `medium`, `high`) to direct the order payload to its corresponding fulfillment path.
   - **Inputs/Outputs:** Input: `Log Risk Assessment`. Output: Three distinct routing branches (Low, Medium, High).
   - **Edge Cases / Failures:** Unexpected tier string values resulting in unrouted execution.

---

#### Block 1.6: Fulfillment Management & Notifications
**Overview:** Executes Shopify GraphQL mutations to tag low-risk orders or apply fulfillment holds to medium/high-risk orders, subsequently triggering customer communications or operations Slack alerts.

**Nodes Involved:**
- `Tag Low-Risk Order in Shopify`
- `Get Shopify Fulfillment Orders`
- `Build Hold Mutation`
- `Hold & Tag Order in Shopify`
- `Save Held Fulfillment Orders`
- `Medium or High?`
- `Ask Customer to Confirm (WhatsApp)`
- `Ask Customer to Confirm (Email)`
- `Post Risk Review Card to Slack`
- `Send Verification Notice`

**Node Details:**

1. **Tag Low-Risk Order in Shopify**
   - **Type & Technical Role:** `n8n-nodes-base.httpRequest` — Executes a Shopify GraphQL mutation (`tagsAdd`) to tag low-risk orders with risk scores.
   - **Configuration:** POST method to Shopify Admin API GraphQL endpoint using Header Auth (`httpHeaderAuth`).
   - **Inputs/Outputs:** Input: `Route by Risk Tier` (Low branch). Output: Mutation response containing user errors if any.

2. **Get Shopify Fulfillment Orders**
   - **Type & Technical Role:** `n8n-nodes-base.httpRequest` — Queries open fulfillment order IDs required before applying administrative shipment holds.
   - **Configuration:** Shopify GraphQL query targeting order fulfillment orders.
   - **Inputs/Outputs:** Input: `Route by Risk Tier` (Medium/High branches). Output: List of open fulfillment order GIDs.

3. **Build Hold Mutation**
   - **Type & Technical Role:** `n8n-nodes-base.code` — Constructs a dynamic GraphQL mutation string combining tag updates and individual fulfillment order hold requests (`fulfillmentOrderHold`).
   - **Inputs/Outputs:** Input: `Get Shopify Fulfillment Orders`. Output: Payload containing combined GID arrays and compiled GraphQL query string.

4. **Hold & Tag Order in Shopify**
   - **Type & Technical Role:** `n8n-nodes-base.httpRequest` — Submits the compiled hold mutation to Shopify.
   - **Configuration:** POST request using Shopify Header Auth credentials.
   - **Inputs/Outputs:** Input: `Build Hold Mutation`. Output: Execution response confirming hold status.

5. **Save Held Fulfillment Orders**
   - **Type & Technical Role:** `n8n-nodes-base.googleSheets` — Updates the “Order Risk Log” with captured fulfillment order IDs (`fo_ids`) and hold statuses.
   - **Configuration:** Operation: `update`, Matching Column: `risk_id`.
   - **Inputs/Outputs:** Input: `Hold & Tag Order in Shopify`. Output: Spreadsheet update confirmation.

6. **Medium or High?**
   - **Type & Technical Role:** `n8n-nodes-base.switch` — Splits execution between medium-risk customer confirmation flows and high-risk operations review flows.
   - **Inputs/Outputs:** Input: `Save Held Fulfillment Orders`. Output: Two routing branches (Medium vs. High).

7. **Ask Customer to Confirm (WhatsApp)**
   - **Type & Technical Role:** `n8n-nodes-base.whatsApp` — Sends an interactive confirmation message containing secure decision links and address fix options.
   - **Configuration:** Operation: `send`, Phone Number ID configured via credentials. Error handling set to `continueRegularOutput`.
   - **Inputs/Outputs:** Input: `Medium or High?` (Medium branch). Output: WhatsApp API message dispatch receipt.

8. **Ask Customer to Confirm (Email)**
   - **Type & Technical Role:** `n8n-nodes-base.gmail` — Dispatches a confirmation email containing HTML-formatted confirmation and cancellation links.
   - **Configuration:** Standard Gmail node configured with custom subject and HTML body. Error handling set to `continueRegularOutput`.
   - **Inputs/Outputs:** Input: `Ask Customer to Confirm (WhatsApp)`. Output: Email dispatch confirmation.

9. **Post Risk Review Card to Slack**
   - **Type & Technical Role:** `n8n-nodes-base.slack` — Posts an interactive Block Kit message to Slack containing order metrics, risk scores, reasons, and operational action buttons.
   - **Configuration:** Message Type: `block`, Target Channel ID configured.
   - **Inputs/Outputs:** Input: `Medium or High?` (High branch). Output: Slack message timestamp and channel reference.

10. **Send Verification Notice**
    - **Type & Technical Role:** `n8n-nodes-base.whatsApp` — Sends an informational WhatsApp notification to high-risk customers stating that their order is undergoing manual verification.
    - **Configuration:** WhatsApp Cloud API send operation. Error handling set to `continueRegularOutput`.
    - **Inputs/Outputs:** Input: `Post Risk Review Card to Slack`. Output: WhatsApp message dispatch receipt.

---

#### Block 1.7: Interactive Decision Handling
**Overview:** Listens for inbound webhooks triggered when customers or operators click decision links (Confirm, Cancel, Release, Prepay). Validates cryptographic tokens, executes Shopify inventory/fulfillment mutations, logs results, and responds with HTML confirmation pages.

**Nodes Involved:**
- `On Decision Link Click`
- `Look Up Risk Entry`
- `Validate Decision`
- `Valid Link?`
- `Route by Decision`
- `Show Invalid Link Page`
- `Release Hold in Shopify`
- `Cancel Order in Shopify`
- `Send Prepay Request`
- `Update Risk Decision`
- `Show Decision Page`
- `Post Decision to Slack`

**Node Details:**

1. **On Decision Link Click**
   - **Type & Technical Role:** `n8n-nodes-base.webhook` — Webhook endpoint (`order-risk-decision`) capturing incoming query parameters (`id`, `t`, `a`).
   - **Configuration:** Response Mode set to `responseNode` to allow customized HTML responses downstream.
   - **Inputs/Outputs:** Input: External HTTP request (Click). Output: Webhook query parameter object.

2. **Look Up Risk Entry**
   - **Type & Technical Role:** `n8n-nodes-base.googleSheets` — Queries the “Order Risk Log” sheet matching the incoming `id` parameter against `risk_id`.
   - **Configuration:** Operation: `Lookup`, Matching Column: `risk_id`. `alwaysOutputData` enabled.
   - **Inputs/Outputs:** Input: `On Decision Link Click`. Output: Stored order risk record including tokens and status.

3. **Validate Decision**
   - **Type & Technical Role:** `n8n-nodes-base.code` — Validates one-time token matches, checks if the link was previously used, ensures valid action strings, and constructs Shopify GraphQL mutations for release or cancellation.
   - **Inputs/Outputs:** Input: `Look Up Risk Entry`. Output: Validated decision payload with execution routes (`release`, `cancel`, `prepaid`) and compiled GraphQL mutation bodies.

4. **Valid Link?**
   - **Type & Technical Role:** `n8n-nodes-base.if` — Evaluates the boolean `valid` property produced during validation.
   - **Inputs/Outputs:** Input: `Validate Decision`. Output: True branch (proceed to routing) or False branch (invalid link error page).

5. **Route by Decision**
   - **Type & Technical Role:** `n8n-nodes-base.switch` — Routes valid requests based on the resolved route (`release`, `cancel`, `prepaid`).
   - **Inputs/Outputs:** Input: `Valid Link?` (True). Output: Three distinct execution paths.

6. **Show Invalid Link Page**
   - **Type & Technical Role:** `n8n-nodes-base.respondToWebhook` — Returns an HTTP 409 Conflict response containing an HTML error message when a decision link is invalid or expired.
   - **Configuration:** Response Code: `409`, Content-Type: `text/html`.
   - **Inputs/Outputs:** Input: `Valid Link?` (False). Output: HTTP response to client browser.

7. **Release Hold in Shopify**
   - **Type & Technical Role:** `n8n-nodes-base.httpRequest` — Submits a GraphQL mutation to release fulfillment holds and add clearance tags in Shopify.
   - **Configuration:** POST request using Shopify Header Auth credentials.
   - **Inputs/Outputs:** Input: `Route by Decision` (Release). Output: Shopify API mutation response.

8. **Cancel Order in Shopify**
   - **Type & Technical Role:** `n8n-nodes-base.httpRequest` — Submits a GraphQL mutation (`orderCancel`) to cancel the order, restock items, issue refunds, and notify the customer.
   - **Configuration:** POST request using Shopify Header Auth credentials.
   - **Inputs/Outputs:** Input: `Route by Decision` (Cancel). Output: Shopify API cancellation response.

9. **Send Prepay Request**
   - **Type & Technical Role:** `n8n-nodes-base.whatsApp` — Sends a WhatsApp message prompting the customer to convert their COD order to a prepaid order via a payment link.
   - **Configuration:** WhatsApp Cloud API send operation. Error handling set to `continueRegularOutput`.
   - **Inputs/Outputs:** Input: `Route by Decision` (Prepaid). Output: WhatsApp message dispatch receipt.

10. **Update Risk Decision**
    - **Type & Technical Role:** `n8n-nodes-base.googleSheets` — Updates the “Order Risk Log” sheet with new statuses (`released`, `cancelled`, `awaiting_prepaid`), timestamps, and actor details.
    - **Configuration:** Operation: `update`, Matching Column: `risk_id`.
    - **Inputs/Outputs:** Input: Merge point from Shopify release/cancel and WhatsApp prepay nodes. Output: Spreadsheet update confirmation.

11. **Show Decision Page**
    - **Type & Technical Role:** `n8n-nodes-base.respondToWebhook` — Returns a customized HTML success page confirming the action taken (order confirmed, cancelled, or prepay requested).
    - **Configuration:** Content-Type: `text/html`.
    - **Inputs/Outputs:** Input: `Update Risk Decision`. Output: HTTP response to client browser.

12. **Post Decision to Slack**
    - **Type & Technical Role:** `n8n-nodes-base.slack` — Posts an operational update to Slack notifying the team of the decision executed by the customer or operator.
    - **Configuration:** Target Channel ID configured via credentials.
    - **Inputs/Outputs:** Input: `Show Decision Page`. Output: Slack message confirmation.

---

#### Block 1.8: SLA Monitoring & Escalation
**Overview:** Periodically inspects orders awaiting customer confirmation, issuing automated reminders after 4 hours and escalating unconfirmed orders to Slack after 24 hours.

**Nodes Involved:**
- `Every Hour (Confirmation SLA)`
- `Read Awaiting Confirmations`
- `Check Confirmation SLA`
- `Remind or Escalate`
- `Send Confirmation Reminder`
- `Alert Slack: Unconfirmed 24h`
- `Mark Reminded`
- `Mark Escalated`

**Node Details:**

1. **Every Hour (Confirmation SLA)**
   - **Type & Technical Role:** `n8n-nodes-base.scheduleTrigger` — Triggers execution on an hourly interval (`hours`).
   - **Inputs/Outputs:** Input: None (Trigger). Output: Timestamp execution event.

2. **Read Awaiting Confirmations**
   - **Type & Technical Role:** `n8n-nodes-base.googleSheets` — Queries the “Order Risk Log” sheet for rows where the `status` equals `awaiting_customer`.
   - **Configuration:** Operation: `Lookup`, Filters: `status` = `awaiting_customer`. `alwaysOutputData` enabled.
   - **Inputs/Outputs:** Input: `Every Hour (Confirmation SLA)`. Output: Array of matching order risk log rows.

3. **Check Confirmation SLA**
   - **Type & Technical Role:** `n8n-nodes-base.code` — Calculates the time elapsed since assessment (`assessed_at`) and classifies orders into `remind` (≥ 4 hours) or `escalate` (≥ 24 hours) categories.
   - **Inputs/Outputs:** Input: `Read Awaiting Confirmations`. Output: Filtered array of orders requiring SLA actions.

4. **Remind or Escalate**
   - **Type & Technical Role:** `n8n-nodes-base.switch` — Splits execution paths based on the `sla` classification (`remind` vs. `escalate`).
   - **Inputs/Outputs:** Input: `Check Confirmation SLA`. Output: Two routing branches.

5. **Send Confirmation Reminder**
   - **Type & Technical Role:** `n8n-nodes-base.whatsApp` — Sends an automated WhatsApp reminder to customers who have not responded within 4 hours.
   - **Configuration:** WhatsApp send operation with embedded decision webhook URL. Error handling set to `continueRegularOutput`.
   - **Inputs/Outputs:** Input: `Remind or Escalate` (Remind). Output: WhatsApp message dispatch receipt.

6. **Alert Slack: Unconfirmed 24h**
   - **Type & Technical Role:** `n8n-nodes-base.slack` — Posts an escalation alert to Slack for orders unconfirmed after 24 hours, including direct release and cancel action links.
   - **Configuration:** Slack channel ID configured via credentials.
   - **Inputs/Outputs:** Input: `Remind or Escalate` (Escalate). Output: Slack notification confirmation.

7. **Mark Reminded**
   - **Type & Technical Role:** `n8n-nodes-base.googleSheets` — Updates the order log with the `reminded_at` timestamp to prevent duplicate reminder dispatches.
   - **Configuration:** Operation: `update`, Matching Column: `risk_id`.
   - **Inputs/Outputs:** Input: `Send Confirmation Reminder`. Output: Spreadsheet update confirmation.

8. **Mark Escalated**
   - **Type & Technical Role:** `n8n-nodes-base.googleSheets` — Updates the order log status to `held_review` and logs the escalation timestamp.
   - **Configuration:** Operation: `update`, Matching Column: `risk_id`.
   - **Inputs/Outputs:** Input: `Alert Slack: Unconfirmed 24h`. Output: Spreadsheet update confirmation.

---

### 3. Summary Table

| Node Name | Node Type | Functional Role | Input Node(s) | Output Node(s) | Sticky Note |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Sticky Note – Overview | n8n-nodes-base.stickyNote | Workflow overview documentation | None | None | GuardOS – Pre-Shipment Risky Order Scoring<br>For Indian Shopify brands where a chunk of COD orders come back as RTO: fake addresses, serial returners, pincodes couriers struggle with. By the time anyone notices, the parcel has shipped both ways at your cost.<br><br>## How it works<br>Every new order is scored before it reaches the warehouse. Rules look at address quality, the customer's return history, your pincode RTO data, courier COD coverage and India Post pincode data. GPT-4o-mini adds a second opinion and suggests address fixes. The blended score puts the order in one of three tiers.<br><br>Low-risk orders ship as normal. Medium-risk orders are held and the customer is asked to confirm, cancel or pay online. High-risk orders are held and sent to Slack with Release, Cancel and Prepay buttons. Unconfirmed orders get a reminder after 4 hours and are escalated after 24.<br><br>## Setup steps<br>1. Connect the Shopify trigger, and add a Shopify custom-app token (`write_orders`, `write_merchant_managed_fulfillment_orders`) as Header Auth.<br>2. Add Shiprocket as Custom Auth with `{"body":{"email":"…","password":"…"}}`.<br>3. Connect OpenAI, Google Sheets, Slack, Gmail and WhatsApp Business Cloud.<br>4. Create **Customer History**, **Pincode Risk** and **Order Risk Log** tabs.<br>5. In **Risk Config & Normalize**, set your warehouse pincode, n8n domain, thresholds and pay-online link, then place a test COD order. |
| Sticky Note – Order Intake | n8n-nodes-base.stickyNote | Section documentation | None | None | ## Order Intake<br>Fires on every new Shopify order. The order is cleaned into one shape (phone, pincode, payment mode, items) and given a one-time token for the decision links. |
| Sticky Note – History & Pincode Data | n8n-nodes-base.stickyNote | Section documentation | None | None | ## History & Pincode Data<br>Looks up this customer's past orders and returns in your sheet, and the RTO rate you've seen for this pincode. |
| Sticky Note – Courier & Address Checks | n8n-nodes-base.stickyNote | Section documentation | None | None | ## Courier & Address Checks<br>Asks Shiprocket whether couriers can deliver COD to this pincode, and checks the pincode against India Post so a city or state mismatch is caught. Either call can fail without stopping the order. |
| Sticky Note – Rule & AI Scoring | n8n-nodes-base.stickyNote | Section documentation | None | None | ## Rule & AI Scoring<br>Rules score the address, history, pincode and order shape. GPT-4o-mini adds a second opinion and suggests address fixes. The two are blended, and hard red flags always mean high risk. Prepaid orders get more leeway. |
| Sticky Note – Log & Route | n8n-nodes-base.stickyNote | Section documentation | None | None | ## Log & Route<br>Every assessment is saved with its score and reasons, then the order is sent down the low, medium or high path. |
| Sticky Note – Low-Risk Release | n8n-nodes-base.stickyNote | Section documentation | None | None | ## Low-Risk Release<br>Low-risk orders just get a tag in Shopify and ship as normal. |
| Sticky Note – Fulfilment Hold | n8n-nodes-base.stickyNote | Section documentation | None | None | ## Fulfilment Hold<br>Medium and high-risk orders have their fulfilment orders put on hold and tagged, so the warehouse can't ship them yet. The held IDs are saved for release later. |
| Sticky Note – Customer Confirmation | n8n-nodes-base.stickyNote | Section documentation | None | None | ## Customer Confirmation<br>Medium-risk customers get a WhatsApp and email with Confirm and Cancel links, and a pay-online option. |
| Sticky Note – Manual Review | n8n-nodes-base.stickyNote | Section documentation | None | None | ## Manual Review<br>High-risk orders go to Slack with the score, reasons and Release, Cancel and Prepay buttons. The customer is told their order is being verified. |
| Sticky Note – Decision Link Check | n8n-nodes-base.stickyNote | Section documentation | None | None | ## Decision Link Check<br>Customer and team links arrive on one webhook. The one-time token and the order's current status are checked before anything changes. |
| Sticky Note – Release, Cancel or Prepay | n8n-nodes-base.stickyNote | Section documentation | None | None | ## Release, Cancel or Prepay<br>Releases the fulfilment hold, cancels the order in Shopify, or sends the customer a pay-online request. |
| Sticky Note – Record & Confirm | n8n-nodes-base.stickyNote | Section documentation | None | None | ## Record & Confirm<br>Saves the decision, shows a confirmation page to whoever clicked, and posts it to Slack. |
| Sticky Note – Confirmation SLA | n8n-nodes-base.stickyNote | Section documentation | None | None | ## Confirmation SLA<br>Every hour, orders still waiting on the customer are checked. |
| Sticky Note – Remind or Escalate | n8n-nodes-base.stickyNote | Section documentation | None | None | ## Remind or Escalate<br>After 4 hours with no reply the customer gets one reminder. After 24 hours the order goes to Slack so the team can call or cancel. |
| Sticky Note – Credentials & Security | n8n-nodes-base.stickyNote | Section documentation | None | None | ## Credentials & Security<br>Shopify, Shiprocket and WhatsApp keys live in n8n credentials, never in nodes. Decision links are one-time and status-checked. The risk log holds customer addresses and phone numbers, so keep the sheet private. |
| On New Shopify Order | n8n-nodes-base.shopifyTrigger | Triggers on new Shopify orders | None | Risk Config & Normalize | ## Order Intake<br>Fires on every new Shopify order. The order is cleaned into one shape (phone, pincode, payment mode, items) and given a one-time token for the decision links. |
| Risk Config & Normalize | n8n-nodes-base.code | Normalizes order payloads and generates tokens | On New Shopify Order | Read Customer History | ## Order Intake<br>Fires on every new Shopify order. The order is cleaned into one shape (phone, pincode, payment mode, items) and given a one-time token for the decision links. |
| Read Customer History | n8n-nodes-base.googleSheets | Queries customer return/order history | Risk Config & Normalize | Read Pincode Risk | ## History & Pincode Data<br>Looks up this customer's past orders and returns in your sheet, and the RTO rate you've seen for this pincode. |
| Read Pincode Risk | n8n-nodes-base.googleSheets | Queries regional pincode RTO rates | Read Customer History | Get Shiprocket Auth Token | ## History & Pincode Data<br>Looks up this customer's past orders and returns in your sheet, and the RTO rate you've seen for this pincode. |
| Get Shiprocket Auth Token | n8n-nodes-base.httpRequest | Authenticates with Shiprocket API | Read Pincode Risk | Check Courier Serviceability | ## Courier & Address Checks<br>Asks Shiprocket whether couriers can deliver COD to this pincode, and checks the pincode against India Post so a city or state mismatch is caught. Either call can fail without stopping the order. |
| Check Courier Serviceability | n8n-nodes-base.httpRequest | Checks courier COD serviceability | Get Shiprocket Auth Token | Look Up Pincode (India Post) | ## Courier & Address Checks<br>Asks Shiprocket whether couriers can deliver COD to this pincode, and checks the pincode against India Post so a city or state mismatch is caught. Either call can fail without stopping the order. |
| Look Up Pincode (India Post) | n8n-nodes-base.httpRequest | Verifies pincode with India Post API | Check Courier Serviceability | Address Quality & Rule Score | ## Courier & Address Checks<br>Asks Shiprocket whether couriers can deliver COD to this pincode, and checks the pincode against India Post so a city or state mismatch is caught. Either call can fail without stopping the order. |
| Address Quality & Rule Score | n8n-nodes-base.code | Computes rule-based risk score and flags | Look Up Pincode (India Post) | AI Review Order Risk | ## Rule & AI Scoring<br>Rules score the address, history, pincode and order shape. GPT-4o-mini adds a second opinion and suggests address fixes. The two are blended, and hard red flags always mean high risk. Prepaid orders get more leeway. |
| AI Review Order Risk | @n8n/n8n-nodes-langchain.openAi | Requests AI risk assessment from GPT-4o-mini | Address Quality & Rule Score | Blend Score & Decide | ## Rule & AI Scoring<br>Rules score the address, history, pincode and order shape. GPT-4o-mini adds a second opinion and suggests address fixes. The two are blended, and hard red flags always mean high risk. Prepaid orders get more leeway. |
| Blend Score & Decide | n8n-nodes-base.code | Blends rule and AI scores into final tier | AI Review Order Risk | Log Risk Assessment | ## Rule & AI Scoring<br>Rules score the address, history, pincode and order shape. GPT-4o-mini adds a second opinion and suggests address fixes. The two are blended, and hard red flags always mean high risk. Prepaid orders get more leeway. |
| Log Risk Assessment | n8n-nodes-base.googleSheets | Logs assessment details to Google Sheets | Blend Score & Decide | Route by Risk Tier | ## Log & Route<br>Every assessment is saved with its score and reasons, then the order is sent down the low, medium or high path. |
| Route by Risk Tier | n8n-nodes-base.switch | Routes order based on risk tier | Log Risk Assessment | Tag Low-Risk Order in Shopify, Get Shopify Fulfillment Orders | ## Log & Route<br>Every assessment is saved with its score and reasons, then the order is sent down the low, medium or high path. |
| Tag Low-Risk Order in Shopify | n8n-nodes-base.httpRequest | Tags low-risk orders in Shopify | Route by Risk Tier | None | ## Low-Risk Release<br>Low-risk orders just get a tag in Shopify and ship as normal. |
| Get Shopify Fulfillment Orders | n8n-nodes-base.httpRequest | Fetches open fulfillment orders for holds | Route by Risk Tier | Build Hold Mutation | ## Fulfilment Hold<br>Medium and high-risk orders have their fulfilment orders put on hold and tagged, so the warehouse can't ship them yet. The held IDs are saved for release later. |
| Build Hold Mutation | n8n-nodes-base.code | Constructs fulfillment hold GraphQL mutation | Get Shopify Fulfillment Orders | Hold & Tag Order in Shopify | ## Fulfilment Hold<br>Medium and high-risk orders have their fulfilment orders put on hold and tagged, so the warehouse can't ship them yet. The held IDs are saved for release later. |
| Hold & Tag Order in Shopify | n8n-nodes-base.httpRequest | Applies fulfillment hold in Shopify | Build Hold Mutation | Save Held Fulfillment Orders | ## Fulfilment Hold<br>Medium and high-risk orders have their fulfilment orders put on hold and tagged, so the warehouse can't ship them yet. The held IDs are saved for release later. |
| Save Held Fulfillment Orders | n8n-nodes-base.googleSheets | Saves held fulfillment order IDs to log | Hold & Tag Order in Shopify | Medium or High? | ## Fulfilment Hold<br>Medium and high-risk orders have their fulfilment orders put on hold and tagged, so the warehouse can't ship them yet. The held IDs are saved for release later. |
| Medium or High? | n8n-nodes-base.switch | Splits medium vs. high risk fulfillment | Save Held Fulfillment Orders | Ask Customer to Confirm (WhatsApp), Post Risk Review Card to Slack | ## Fulfilment Hold<br>Medium and high-risk orders have their fulfilment orders put on hold and tagged, so the warehouse can't ship them yet. The held IDs are saved for release later. |
| Ask Customer to Confirm (WhatsApp) | n8n-nodes-base.whatsApp | Sends WhatsApp confirmation to medium-risk customer | Medium or High? | Ask Customer to Confirm (Email) | ## Customer Confirmation<br>Medium-risk customers get a WhatsApp and email with Confirm and Cancel links, and a pay-online option. |
| Post Risk Review Card to Slack | n8n-nodes-base.slack | Posts high-risk review card to Slack | Medium or High? | Send Verification Notice | ## Manual Review<br>High-risk orders go to Slack with the score, reasons and Release, Cancel and Prepay buttons. The customer is told their order is being verified. |
| Ask Customer to Confirm (Email) | n8n-nodes-base.gmail | Sends confirmation email to medium-risk customer | Ask Customer to Confirm (WhatsApp) | None | ## Customer Confirmation<br>Medium-risk customers get a WhatsApp and email with Confirm and Cancel links, and a pay-online option. |
| Send Verification Notice | n8n-nodes-base.whatsApp | Sends verification notice to high-risk customer | Post Risk Review Card to Slack | None | ## Manual Review<br>High-risk orders go to Slack with the score, reasons and Release, Cancel and Prepay buttons. The customer is told their order is being verified. |
| On Decision Link Click | n8n-nodes-base.webhook | Receives decision webhook clicks | None | Look Up Risk Entry | ## Decision Link Check<br>Customer and team links arrive on one webhook. The one-time token and the order's current status are checked before anything changes. |
| Look Up Risk Entry | n8n-nodes-base.googleSheets | Looks up risk log entry for incoming decision | On Decision Link Click | Validate Decision | ## Decision Link Check<br>Customer and team links arrive on one webhook. The one-time token and the order's current status are checked before anything changes. |
| Validate Decision | n8n-nodes-base.code | Validates token and constructs action mutation | Look Up Risk Entry | Valid Link? | ## Decision Link Check<br>Customer and team links arrive on one webhook. The one-time token and the order's current status are checked before anything changes. |
| Valid Link? | n8n-nodes-base.if | Checks if decision token is valid | Validate Decision | Route by Decision, Show Invalid Link Page | ## Decision Link Check<br>Customer and team links arrive on one webhook. The one-time token and the order's current status are checked before anything changes. |
| Route by Decision | n8n-nodes-base.switch | Routes based on confirmed action type | Valid Link? | Release Hold in Shopify, Cancel Order in Shopify, Send Prepay Request | ## Release, Cancel or Prepay<br>Releases the fulfilment hold, cancels the order in Shopify, or sends the customer a pay-online request. |
| Show Invalid Link Page | n8n-nodes-base.respondToWebhook | Displays invalid link error page | Valid Link? | None | ## Decision Link Check<br>Customer and team links arrive on one webhook. The one-time token and the order's current status are checked before anything changes. |
| Release Hold in Shopify | n8n-nodes-base.httpRequest | Releases fulfillment hold in Shopify | Route by Decision | Update Risk Decision | ## Release, Cancel or Prepay<br>Releases the fulfilment hold, cancels the order in Shopify, or sends the customer a pay-online request. |
| Cancel Order in Shopify | n8n-nodes-base.httpRequest | Cancels order in Shopify | Route by Decision | Update Risk Decision | ## Release, Cancel or Prepay<br>Releases the fulfilment hold, cancels the order in Shopify, or sends the customer a pay-online request. |
| Send Prepay Request | n8n-nodes-base.whatsApp | Sends prepay request via WhatsApp | Route by Decision | Update Risk Decision | ## Release, Cancel or Prepay<br>Releases the fulfilment hold, cancels the order in Shopify, or sends the customer a pay-online request. |
| Update Risk Decision | n8n-nodes-base.googleSheets | Updates Google Sheets log with decision | Release Hold in Shopify, Cancel Order in Shopify, Send Prepay Request | Show Decision Page | ## Record & Confirm<br>Saves the decision, shows a confirmation page to whoever clicked, and posts it to Slack. |
| Show Decision Page | n8n-nodes-base.respondToWebhook | Displays HTML confirmation page | Update Risk Decision | Post Decision to Slack | ## Record & Confirm<br>Saves the decision, shows a confirmation page to whoever clicked, and posts it to Slack. |
| Post Decision to Slack | n8n-nodes-base.slack | Posts decision notification to Slack | Show Decision Page | None | ## Record & Confirm<br>Saves the decision, shows a confirmation page to whoever clicked, and posts it to Slack. |
| Every Hour (Confirmation SLA) | n8n-nodes-base.scheduleTrigger | Triggers hourly SLA checks | None | Read Awaiting Confirmations | ## Confirmation SLA<br>Every hour, orders still waiting on the customer are checked. |
| Read Awaiting Confirmations | n8n-nodes-base.googleSheets | Reads orders awaiting customer confirmation | Every Hour (Confirmation SLA) | Check Confirmation SLA | ## Confirmation SLA<br>Every hour, orders still waiting on the customer are checked. |
| Check Confirmation SLA | n8n-nodes-base.code | Evaluates confirmation SLA thresholds | Read Awaiting Confirmations | Remind or Escalate | ## Confirmation SLA<br>Every hour, orders still waiting on the customer are checked. |
| Remind or Escalate | n8n-nodes-base.switch | Routes orders for reminder or escalation | Check Confirmation SLA | Send Confirmation Reminder, Alert Slack: Unconfirmed 24h | ## Remind or Escalate<br>After 4 hours with no reply the customer gets one reminder. After 24 hours the order goes to Slack so the team can call or cancel. |
| Send Confirmation Reminder | n8n-nodes-base.whatsApp | Sends WhatsApp reminder for confirmation | Remind or Escalate | Mark Reminded | ## Remind or Escalate<br>After 4 hours with no reply the customer gets one reminder. After 24 hours the order goes to Slack so the team can call or cancel. |
| Alert Slack: Unconfirmed 24h | n8n-nodes-base.slack | Alerts Slack for 24h unconfirmed orders | Remind or Escalate | Mark Escalated | ## Remind or Escalate<br>After 4 hours with no reply the customer gets one reminder. After 24 hours the order goes to Slack so the team can call or cancel. |
| Mark Reminded | n8n-nodes-base.googleSheets | Marks order as reminded in log | Send Confirmation Reminder | None | ## Remind or Escalate<br>After 4 hours with no reply the customer gets one reminder. After 24 hours the order goes to Slack so the team can call or cancel. |
| Mark Escalated | n8n-nodes-base.googleSheets | Marks order as escalated in log | Alert Slack: Unconfirmed 24h | None | ## Remind or Escalate<br>After 4 hours with no reply the customer gets one reminder. After 24 hours the order goes to Slack so the team can call or cancel. |

---

### 4. Reproducing the Workflow from Scratch

#### Prerequisites & Initial Setup
1. **Google Sheets:** Create a Google Sheet containing three tabs:
   - `Customer History` (Columns required: `phone`, `rto`, `returns`, `delivered`, `cancelled`, `blacklisted`)
   - `Pincode Risk` (Columns required: `pincode`, `rto_rate_pct`, `risk_zone`)
   - `Order Risk Log` (Columns required: `risk_id`, `order_id`, `order_name`, `order_gid`, `created_at`, `customer_name`, `phone`, `email`, `city`, `state`, `pincode`, `payment`, `total`, `rule_score`, `ai_score`, `final_score`, `tier`, `address_quality`, `address_fix`, `status`, `token`, `hard_flags`, `reasons`, `assessed_at`, `fo_ids`, `hold_result`, `decided_at`, `decided_by`, `action_result`, `reminded_at`, `escalated_at`)
2. **Credentials Setup in n8n:**
   - **Shopify:** Create a custom app with Admin API scopes (`write_orders`, `write_merchant_managed_fulfillment_orders`) and configure an `httpHeaderAuth` credential with your access token.
   - **Shiprocket:** Configure a custom HTTP Header/Body auth credential using your Shiprocket account email and password (`{"body":{"email":"...","password":"..."}}`).
   - **OpenAI:** Add your OpenAI API key credential.
   - **Google Sheets:** Configure Google Sheets OAuth2 credentials.
   - **Slack:** Add a Slack Bot token credential.
   - **Gmail:** Add a Gmail OAuth2 credential.
   - **WhatsApp:** Add WhatsApp Business Cloud API credentials (Phone Number ID and Access Token).

---

#### Step-by-Step Construction Guide

1. **Order Intake Block**
   - **Node 1 (`On New Shopify Order`):** Create a Shopify Trigger node. Set topic to `orders/create` and configure Shopify Access Token authentication.
   - **Node 2 (`Risk Config & Normalize`):** Create a Code node. Paste the normalization script from the source configuration (adjusting warehouse pincode and webhook domains). Connect input from `On New Shopify Order`.

2. **History & Pincode Data Block**
   - **Node 3 (`Read Customer History`):** Create a Google Sheets node. Set operation to `Lookup`, select sheet `Customer History`, and match `phone` with `{{ $json.phone }}`. Enable `alwaysOutputData`. Connect input from `Risk Config & Normalize`.
   - **Node 4 (`Read Pincode Risk`):** Create a Google Sheets node. Set operation to `Lookup`, select sheet `Pincode Risk`, and match `pincode` with `{{ $('Risk Config & Normalize').first().json.pincode }}`. Set `executeOnce` to true. Connect input from `Read Customer History`.

3. **Courier & Address Checks Block**
   - **Node 5 (`Get Shiprocket Auth Token`):** Create an HTTP Request node. Set method to `POST`, URL to `https://apiv2.shiprocket.in/v1/external/auth/login`, and assign Shiprocket custom auth. Set error handling to `continueRegularOutput`. Connect input from `Read Pincode Risk`.
   - **Node 6 (`Check Courier Serviceability`):** Create an HTTP Request node. Set method to `GET`, URL to `https://apiv2.shiprocket.in/v1/external/courier/serviceability/`. Pass query parameters (`pickup_postcode`, `delivery_postcode`, `cod`, `weight`) and inject the Bearer token header. Enable never-error responses. Connect input from `Get Shiprocket Auth Token`.
   - **Node 7 (`Look Up Pincode (India Post)`):** Create an HTTP Request node. Set method to `GET`, URL to `=https://api.postalpincode.in/pincode/{{ $('Risk Config & Normalize').first().json.pincode || '000000' }}`. Enable never-error responses. Connect input from `Check Courier Serviceability`.

4. **Rule & AI Scoring Block**
   - **Node 8 (`Address Quality & Rule Score`):** Create a Code node. Paste the rule-scoring JavaScript logic evaluating addresses, history, and postal validation. Connect input from `Look Up Pincode (India Post)`.
   - **Node 9 (`AI Review Order Risk`):** Create an OpenAI node. Set model to `gpt-4o-mini`, temperature to `0.1`, and enforce JSON output. Pass the serialized order assessment payload in the user message. Connect input from `Address Quality & Rule Score`.
   - **Node 10 (`Blend Score & Decide`):** Create a Code node. Paste the score-blending and decision URL generation script. Connect input from `AI Review Order Risk`.

5. **Logging & Routing Block**
   - **Node 11 (`Log Risk Assessment`):** Create a Google Sheets node. Set operation to `appendOrUpdate`, sheet to `Order Risk Log`, and matching column to `risk_id`. Map all assessment output fields. Connect input from `Blend Score & Decide`.
   - **Node 12 (`Route by Risk Tier`):** Create a Switch node. Configure three output rules evaluating `{{ $('Blend Score & Decide').first().json.tier }}` against `low`, `medium`, and `high`. Connect input from `Log Risk Assessment`.

6. **Fulfillment & Notification Block**
   - **Node 13 (`Tag Low-Risk Order in Shopify`):** Create an HTTP Request node (POST) connected to output index 0 (`Low`) of `Route by Risk Tier`. Target the Shopify GraphQL endpoint with a `tagsAdd` mutation using Shopify Header Auth.
   - **Node 14 (`Get Shopify Fulfillment Orders`):** Create an HTTP Request node (POST) connected to outputs 1 and 2 (`Medium` / `High`) of `Route by Risk Tier`. Query fulfillment orders via Shopify GraphQL.
   - **Node 15 (`Build Hold Mutation`):** Create a Code node to compile fulfillment hold IDs and tags into a GraphQL mutation string. Connect input from `Get Shopify Fulfillment Orders`.
   - **Node 16 (`Hold & Tag Order in Shopify`):** Create an HTTP Request node (POST) submitting the hold mutation to Shopify. Connect input from `Build Hold Mutation`.
   - **Node 17 (`Save Held Fulfillment Orders`):** Create a Google Sheets node (`update` operation, matching `risk_id`) to record held fulfillment order IDs (`fo_ids`). Connect input from `Hold & Tag Order in Shopify`.
   - **Node 18 (`Medium or High?`):** Create a Switch node evaluating `tier` for `medium` vs `high`. Connect input from `Save Held Fulfillment Orders`.
   - **Node 19 (`Ask Customer to Confirm (WhatsApp)`):** Create a WhatsApp node (`send` operation) connected to the `Medium` output of `Medium or High?`.
   - **Node 20 (`Ask Customer to Confirm (Email)`):** Create a Gmail node connected to `Ask Customer to Confirm (WhatsApp)`.
   - **Node 21 (`Post Risk Review Card to Slack`):** Create a Slack node (Block Kit message) connected to the `High` output of `Medium or High?`.
   - **Node 22 (`Send Verification Notice`):** Create a WhatsApp node connected to `Post Risk Review Card to Slack` to notify high-risk customers.

7. **Interactive Decision Webhook Block**
   - **Node 23 (`On Decision Link Click`):** Create a Webhook node. Set path to `order-risk-decision` and response mode to `responseNode`.
   - **Node 24 (`Look Up Risk Entry`):** Create a Google Sheets node (`Lookup` operation) matching `risk_id` against query parameter `id`. Connect input from `On Decision Link Click`.
   - **Node 25 (`Validate Decision`):** Create a Code node to validate tokens, check expiration/status, and build Shopify release/cancel mutations. Connect input from `Look Up Risk Entry`.
   - **Node 26 (`Valid Link?`):** Create an If node evaluating `{{ $json.valid }}`. Connect input from `Validate Decision`.
   - **Node 27 (`Show Invalid Link Page`):** Create a Respond to Webhook node returning HTTP 409 and HTML error payload. Connect input to False branch of `Valid Link?`.
   - **Node 28 (`Route by Decision`):** Create a Switch node evaluating `{{ $json.route }}` (`release`, `cancel`, `prepaid`). Connect input to True branch of `Valid Link?`.
   - **Node 29 (`Release Hold in Shopify`):** Create an HTTP Request node (POST) executing the Shopify release mutation. Connect input from `Route by Decision` (`Release`).
   - **Node 30 (`Cancel Order in Shopify`):** Create an HTTP Request node (POST) executing the Shopify cancellation mutation. Connect input from `Route by Decision` (`Cancel`).
   - **Node 31 (`Send Prepay Request`):** Create a WhatsApp node sending a payment request link. Connect input from `Route by Decision` (`Prepaid`).
   - **Node 32 (`Update Risk Decision`):** Create a Google Sheets node (`update` operation, matching `risk_id`) connected to the outputs of Nodes 29, 30, and 31.
   - **Node 33 (`Show Decision Page`):** Create a Respond to Webhook node returning an HTML success message. Connect input from `Update Risk Decision`.
   - **Node 34 (`Post Decision to Slack`):** Create a Slack node notifying the channel of the executed decision. Connect input from `Show Decision Page`.

8. **SLA Monitoring & Escalation Block**
   - **Node 35 (`Every Hour (Confirmation SLA)`):** Create a Schedule Trigger node set to run every hour.
   - **Node 36 (`Read Awaiting Confirmations`):** Create a Google Sheets node (`Lookup` operation) filtering rows where `status` equals `awaiting_customer`. Connect input from `Every Hour (Confirmation SLA)`.
   - **Node 37 (`Check Confirmation SLA`):** Create a Code node calculating time elapsed (`remind` ≥ 4h, `escalate` ≥ 24h). Connect input from `Read Awaiting Confirmations`.
   - **Node 38 (`Remind or Escalate`):** Create a Switch node evaluating `{{ $json.sla }}`. Connect input from `Check Confirmation SLA`.
   - **Node 39 (`Send Confirmation Reminder`):** Create a WhatsApp node sending a reminder message. Connect input from `Remind or Escalate` (`Remind`).
   - **Node 40 (`Alert Slack: Unconfirmed 24h`):** Create a Slack node posting an escalation alert. Connect input from `Remind or Escalate` (`Escalate`).
   - **Node 41 (`Mark Reminded`):** Create a Google Sheets node (`update` operation, matching `risk_id`) recording `reminded_at`. Connect input from `Send Confirmation Reminder`.
   - **Node 42 (`Mark Escalated`):** Create a Google Sheets node (`update` operation, matching `risk_id`) recording `escalated_at` and setting status to `held_review`. Connect input from `Alert Slack: Unconfirmed 24h`.

---

### 5. General Notes & Resources

| Note Content | Context or Link |
| :--- | :--- |
| GuardOS Pre-Shipment Risky Order Scoring Architecture | Designed for Indian e-commerce fulfillment workflows managing Cash on Delivery (COD) risk, address fraud, and courier return-to-origin (RTO) reduction. |
| External APIs Utilized | - Shiprocket API: `https://apiv2.shiprocket.in`<br>- India Post Pincode API: `https://api.postalpincode.in`<br>- Shopify Admin GraphQL API (2025-01) |