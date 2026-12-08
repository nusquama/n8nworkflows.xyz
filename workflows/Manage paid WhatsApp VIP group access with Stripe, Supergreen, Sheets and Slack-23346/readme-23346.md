Manage paid WhatsApp VIP group access with Stripe, Supergreen, Sheets and Slack

https://n8nworkflows.xyz/workflows/manage-paid-whatsapp-vip-group-access-with-stripe--supergreen--sheets-and-slack-23346


# Manage paid WhatsApp VIP group access with Stripe, Supergreen, Sheets and Slack

### 1. Workflow Overview

This workflow automates the management of a paid WhatsApp VIP community. It listens to Stripe subscription lifecycle events, handles membership provision via Supergreen, tracks user states in Google Sheets, enforces security against invite-link leaks, reconciles rosters daily, and posts operational alerts to Slack. 

The logic is grouped into the following functional blocks:
- **1.1 Webhook Reception & Normalization:** Listens to Stripe events, deduplicates webhooks, assigns static configuration variables, fetches full customer details, and normalizes user phone numbers and subscription states.
- **1.2 Subscription Lifecycle Routing:** Evaluates normalized status and routes payloads to grant access, issue grace-period warnings, or revoke access.
- **1.3 Provisioning & Invite Fallback:** Attempts direct WhatsApp group addition, triggers onboarding messages, logs activity in Google Sheets, or falls back to a private invite link if privacy settings block direct inclusion.
- **1.4 Past-Due & Churn Management:** Generates Stripe Billing Portal sessions for past-due accounts, handles automated evictions for canceled or unpaid accounts, and alerts admins in Slack.
- **1.5 Real-Time Join Moderation:** Listens to Supergreen participant-join events, filters out admin numbers, verifies joiners against the Google Sheets ledger, welcomes legitimate members, and evicts unauthorized users.
- **1.6 Daily Roster Audit:** Runs daily at 08:00 to query the live WhatsApp group members, compares them against the database ledger, evicts expired or unlisted accounts, and reports status digests to Slack.
- **1.7 Error Handling:** Captures unhandled workflow failures and routes diagnostic information to a designated Slack ops channel.

---

### 2. Block-by-Block Analysis

#### 1.1 Webhook Reception & Normalization
- **Overview:** Receives Stripe subscription webhooks, cleans execution noise using duplicate filtering, loads global workspace variables, queries Stripe for full customer profiles, and parses user metadata into a normalized object structure.
- **Nodes Involved:** `On Stripe Subscription Event`, `Deduplicate Stripe Events`, `Community Configuration`, `Fetch Stripe Customer`, `Normalize Member and Subscription`
- **Node Details:**
  - **On Stripe Subscription Event**
    - Type: `n8n-nodes-base.stripeTrigger`
    - Role: Webhook trigger listening for `customer.subscription.created`, `customer.subscription.updated`, and `customer.subscription.deleted`.
    - Key Config: Uses Stripe API credentials.
    - Connections: Outputs to `Deduplicate Stripe Events`.
    - Failure Types: Webhook signature validation errors, Stripe API outages.
  - **Deduplicate Stripe Events**
    - Type: `n8n-nodes-base.removeDuplicates`
    - Role: Discards duplicate webhook retries based on event IDs.
    - Key Config: Scope set to node with history size 5000; deduplicates on `={{ $json.id }}`.
    - Connections: Input from `On Stripe Subscription Event`; output to `Community Configuration`.
  - **Community Configuration**
    - Type: `n8n-nodes-base.set`
    - Role: Injects global configuration variables (group IDs, sheet IDs, Slack channels, URLs, grace hours).
    - Key Config: Manual assignment mode.
    - Connections: Input from `Deduplicate Stripe Events`; output to `Fetch Stripe Customer`.
  - **Fetch Stripe Customer**
    - Type: `n8n-nodes-base.stripe`
    - Role: Retrieves customer details associated with the triggering subscription.
    - Key Config: Resource `customer`, operation `get`, customer ID set to `={{ $('On Stripe Subscription Event').item.json.data.object.customer }}`.
    - Connections: Input from `Community Configuration`; output to `Normalize Member and Subscription`.
    - Failure Types: Invalid customer ID, API rate limits.
  - **Normalize Member and Subscription**
    - Type: `n8n-nodes-base.code`
    - Role: Parses raw event and customer payloads, extracts and cleans phone numbers to E.164 format, and classifies lifecycle actions.
    - Key Config: JavaScript execution mapping status flags to `grant_access`, `grace_warning`, `revoke_access`, or `ignore`.
    - Connections: Input from `Fetch Stripe Customer`; output to `Route Subscription Lifecycle`.

---

#### 1.2 Subscription Lifecycle Routing
- **Overview:** Evaluates the classified lifecycle action from the normalization step and routes execution paths accordingly.
- **Nodes Involved:** `Route Subscription Lifecycle`
- **Node Details:**
  - **Route Subscription Lifecycle**
    - Type: `n8n-nodes-base.switch`
    - Role: Branches workflow execution based on the `lifecycleAction` property.
    - Key Config: Rules evaluate string equality for `grant_access`, `grace_warning`, and `revoke_access`.
    - Connections: Input from `Normalize Member and Subscription`; outputs to `Add Member to VIP Group`, `Create Billing Portal Session`, and `Remove Churned Member from Group`.

---

#### 1.3 Provisioning & Invite Fallback
- **Overview:** Attempts to add the active member directly to the WhatsApp group, updates sheets, dispatches onboarding greetings, or provides an invite link fallback if privacy rules block direct entry.
- **Nodes Involved:** `Add Member to VIP Group`, `Was Direct Add Successful?`, `Send Welcome DM to Member`, `Upsert Active Member in Sheet`, `Fetch Private Group Invite Link`, `Send Invite Link Fallback DM`, `Upsert Invited Member in Sheet`, `Log New Member in Slack`
- **Node Details:**
  - **Add Member to VIP Group**
    - Type: `n8n-nodes-supergreen.supergreen`
    - Role: Adds participant phone to the WhatsApp group.
    - Key Config: Resource `group`, operation `addParticipant`, groupId `={{ $json.vipGroupId }}`, participantPhone `={{ $json.cleanPhone }}`. Error handling set to `continueRegularOutput`.
    - Connections: Input from `Route Subscription Lifecycle`; output to `Was Direct Add Successful?`.
    - Failure Types: WhatsApp privacy blocks, Supergreen API downtime.
  - **Was Direct Add Successful?**
    - Type: `n8n-nodes-base.if`
    - Role: Checks if the direct addition returned an error or failed status.
    - Key Config: Condition checks `={{ !$json.error && $json.success !== false }}`.
    - Connections: Input from `Add Member to VIP Group`; True branch to `Send Welcome DM to Member`, False branch to `Fetch Private Group Invite Link`.
  - **Send Welcome DM to Member**
    - Type: `n8n-nodes-supergreen.supergreen`
    - Role: Sends an onboarding welcome direct message to the user.
    - Key Config: Resource `message`, operation `send`.
    - Connections: Input from `Was Direct Add Successful?` (True); output to `Upsert Active Member in Sheet`.
  - **Upsert Active Member in Sheet**
    - Type: `n8n-nodes-base.googleSheets`
    - Role: Creates or updates member record as Active in Google Sheets.
    - Key Config: Operation `appendOrUpdate`, matching on `customerId`.
    - Connections: Input from `Send Welcome DM to Member`; output to `Log New Member in Slack`.
  - **Fetch Private Group Invite Link**
    - Type: `n8n-nodes-supergreen.supergreen`
    - Role: Fetches the invite link when direct addition is blocked.
    - Key Config: Resource `group`, operation `getInviteLink`.
    - Connections: Input from `Was Direct Add Successful?` (False); output to `Send Invite Link Fallback DM`.
  - **Send Invite Link Fallback DM**
    - Type: `n8n-nodes-supergreen.supergreen`
    - Role: DMs the invite link to the subscriber.
    - Key Config: Resource `message`, operation `send`, additional fields enable link preview.
    - Connections: Input from `Fetch Private Group Invite Link`; output to `Upsert Invited Member in Sheet`.
  - **Upsert Invited Member in Sheet**
    - Type: `n8n-nodes-base.googleSheets`
    - Role: Records member status as Active with a Pending group presence state.
    - Key Config: Operation `appendOrUpdate`, matching on `customerId`.
    - Connections: Input from `Send Invite Link Fallback DM`; output to `Log New Member in Slack`.
  - **Log New Member in Slack**
    - Type: `n8n-nodes-base.slack`
    - Role: Posts provisioning logs to the operations channel.
    - Key Config: Resource `channel`, posts formatted text summary.
    - Connections: Input from `Upsert Active Member in Sheet` and `Upsert Invited Member in Sheet`.

---

#### 1.4 Past-Due & Churn Management
- **Overview:** Handles failed payments by generating Stripe Billing Portal sessions and issuing grace warnings, or revokes access for canceled subscriptions.
- **Nodes Involved:** `Create Billing Portal Session`, `Send 48h Grace Warning DM`, `Mark Member Past Due in Sheet`, `Remove Churned Member from Group`, `Send Exit and Win-Back DM`, `Mark Member Removed in Sheet`, `Notify Churn Removal in Slack`
- **Node Details:**
  - **Create Billing Portal Session**
    - Type: `n8n-nodes-base.httpRequest`
    - Role: Calls Stripe API to generate a customer portal login link.
    - Key Config: POST request to `https://api.stripe.com/v1/billing_portal/sessions` using form-urlencoded body parameters (`customer`, `return_url`).
    - Connections: Input from `Route Subscription Lifecycle`; output to `Send 48h Grace Warning DM`.
    - Failure Types: Invalid customer object, API auth failures.
  - **Send 48h Grace Warning DM**
    - Type: `n8n-nodes-supergreen.supergreen`
    - Role: Sends payment update warnings via WhatsApp.
    - Key Config: Resource `message`, operation `send`.
    - Connections: Input from `Create Billing Portal Session`; output to `Mark Member Past Due in Sheet`.
  - **Mark Member Past Due in Sheet**
    - Type: `n8n-nodes-base.googleSheets`
    - Role: Updates user record to Past Due and sets the grace expiry timestamp.
    - Key Config: Operation `appendOrUpdate`, matching on `customerId`.
    - Connections: Input from `Send 48h Grace Warning DM`.
  - **Remove Churned Member from Group**
    - Type: `n8n-nodes-supergreen.supergreen`
    - Role: Removes churned users from the WhatsApp VIP group.
    - Key Config: Resource `group`, operation `removeParticipant`. Error handling set to `continueRegularOutput`.
    - Connections: Input from `Route Subscription Lifecycle`; output to `Send Exit and Win-Back DM`.
  - **Send Exit and Win-Back DM**
    - Type: `n8n-nodes-supergreen.supergreen`
    - Role: Sends exit notification and checkout renewal links.
    - Key Config: Resource `message`, operation `send`.
    - Connections: Input from `Remove Churned Member from Group`; output to `Mark Member Removed in Sheet`.
  - **Mark Member Removed in Sheet**
    - Type: `n8n-nodes-base.googleSheets`
    - Role: Sets user status to Removed in Google Sheets.
    - Key Config: Operation `appendOrUpdate`, matching on `customerId`.
    - Connections: Input from `Send Exit and Win-Back DM`; output to `Notify Churn Removal in Slack`.
  - **Notify Churn Removal in Slack**
    - Type: `n8n-nodes-base.slack`
    - Role: Posts removal notifications to the ops channel.
    - Key Config: Resource `channel`.
    - Connections: Input from `Mark Member Removed in Sheet`.

---

#### 1.5 Real-Time Join Moderation
- **Overview:** Intercepts real-time group join events, screens out admin numbers, cross-references database ledgers, welcomes authorized users, and evicts unauthorized entries.
- **Nodes Involved:** `When Someone Joins VIP Group`, `Guard Configuration`, `Filter Target VIP Group Join`, `Lookup Joiner in Member Sheet`, `Verify Paid Membership Status`, `Is Joiner an Active Member?`, `Welcome Member in VIP Group`, `Mark Joined Timestamp in Sheet`, `Evict Unauthorized Joiner`, `Send Checkout Link to Evicted User`, `Alert Admins of Leaked Link in Slack`
- **Node Details:**
  - **When Someone Joins VIP Group**
    - Type: `n8n-nodes-supergreen.supergreenTrigger`
    - Role: Webhook trigger listening for `participant_joined` events.
    - Key Config: Network set to `whatsapp`.
    - Connections: Output to `Guard Configuration`.
  - **Guard Configuration**
    - Type: `n8n-nodes-base.set`
    - Role: Sets operational guard variables and admin phone lists.
    - Key Config: Manual assignments for community settings and admin CSV list.
    - Connections: Input from trigger; output to `Filter Target VIP Group Join`.
  - **Filter Target VIP Group Join**
    - Type: `n8n-nodes-base.code`
    - Role: Validates chat IDs and filters out administrative numbers from join payloads.
    - Key Config: JavaScript array filter and transformation.
    - Connections: Input from `Guard Configuration`; output to `Lookup Joiner in Member Sheet`.
  - **Lookup Joiner in Member Sheet**
    - Type: `n8n-nodes-base.googleSheets`
    - Role: Searches for joining phone numbers in the Google Sheets database.
    - Key Config: Operation `read`, lookup column `phone`. `alwaysOutputData` enabled.
    - Connections: Input from `Filter Target VIP Group Join`; output to `Verify Paid Membership Status`.
  - **Verify Paid Membership Status**
    - Type: `n8n-nodes-base.code`
    - Role: Verifies if the joining phone number corresponds to an Active or Past Due subscription record.
    - Key Config: JavaScript mapping to boolean `isAuthorized` flag.
    - Connections: Input from `Lookup Joiner in Member Sheet`; output to `Is Joiner an Active Member?`.
  - **Is Joiner an Active Member?**
    - Type: `n8n-nodes-base.if`
    - Role: Splits execution flow based on membership authorization.
    - Key Config: Evaluates `={{ $json.isAuthorized }}` as true.
    - Connections: Input from `Verify Paid Membership Status`; True branch to `Welcome Member in VIP Group`, False branch to `Evict Unauthorized Joiner`.
  - **Welcome Member in VIP Group**
    - Type: `n8n-nodes-supergreen.supergreen`
    - Role: Posts public group welcome messages for authorized joiners.
    - Key Config: Resource `message`, operation `send`, target `vipGroupId`.
    - Connections: Input from `Is Joiner an Active Member?` (True); output to `Mark Joined Timestamp in Sheet`.
  - **Mark Joined Timestamp in Sheet**
    - Type: `n8n-nodes-base.googleSheets`
    - Role: Updates member's join timestamp and group status.
    - Key Config: Operation `update`, matching on `customerId`.
    - Connections: Input from `Welcome Member in VIP Group`.
  - **Evict Unauthorized Joiner**
    - Type: `n8n-nodes-supergreen.supergreen`
    - Role: Removes unauthorized participants from the VIP group.
    - Key Config: Resource `group`, operation `removeParticipant`. Error handling set to `continueRegularOutput`.
    - Connections: Input from `Is Joiner an Active Member?` (False); output to `Send Checkout Link to Evicted User`.
  - **Send Checkout Link to Evicted User**
    - Type: `n8n-nodes-supergreen.supergreen`
    - Role: DMs checkout links to evicted users.
    - Key Config: Resource `message`, operation `send`.
    - Connections: Input from `Evict Unauthorized Joiner`; output to `Alert Admins of Leaked Link in Slack`.
  - **Alert Admins of Leaked Link in Slack**
    - Type: `n8n-nodes-base.slack`
    - Role: Posts anti-leak warnings to the ops channel.
    - Key Config: Resource `channel`.
    - Connections: Input from `Send Checkout Link to Evicted User`.

---

#### 1.6 Daily Roster Audit
- **Overview:** Executes a daily cron schedule to fetch live group participants, compares them with database ledgers, evicts expired or unlisted accounts, and reports status audits to Slack.
- **Nodes Involved:** `Daily 8am Roster Audit`, `Audit Configuration`, `Fetch Live WhatsApp Group Members`, `Extract Live Non-Admin Phones`, `Read Full Member Ledger`, `Compare Live Group vs Paid Ledger`, `Has Unauthorized or Expired Members?`, `Evict Expired or Unlisted Member`, `Notify Evicted Member on WhatsApp`, `Sync Eviction Status in Sheet`, `Post Audit Eviction to Slack`, `Post Clean Audit Digest to Slack`
- **Node Details:**
  - **Daily 8am Roster Audit**
    - Type: `n8n-nodes-base.scheduleTrigger`
    - Role: Cron schedule trigger executing daily at 08:00.
    - Key Config: Cron expression `0 8 * * *`.
    - Connections: Output to `Audit Configuration`.
  - **Audit Configuration**
    - Type: `n8n-nodes-base.set`
    - Role: Sets configuration variables for audit runs.
    - Key Config: Manual assignments.
    - Connections: Input from trigger; output to `Fetch Live WhatsApp Group Members`.
  - **Fetch Live WhatsApp Group Members**
    - Type: `n8n-nodes-supergreen.supergreen`
    - Role: Queries the current WhatsApp group membership list.
    - Key Config: Resource `group`, operation `getMembers`.
    - Connections: Input from `Audit Configuration`; output to `Extract Live Non-Admin Phones`.
  - **Extract Live Non-Admin Phones**
    - Type: `n8n-nodes-base.code`
    - Role: Extracts and normalizes phone numbers from participant objects while ignoring admin and LID accounts.
    - Key Config: JavaScript parser.
    - Connections: Input from `Fetch Live WhatsApp Group Members`; output to `Read Full Member Ledger`.
  - **Read Full Member Ledger**
    - Type: `n8n-nodes-base.googleSheets`
    - Role: Reads all database entries from the Members sheet.
    - Key Config: Operation `read`. `alwaysOutputData` enabled.
    - Connections: Input from `Extract Live Non-Admin Phones`; output to `Compare Live Group vs Paid Ledger`.
  - **Compare Live Group vs Paid Ledger**
    - Type: `n8n-nodes-base.code`
    - Role: Cross-references live participant phones with ledger statuses and grace period expirations.
    - Key Config: JavaScript audit logic generating eviction actions or clean summaries.
    - Connections: Input from `Read Full Member Ledger`; output to `Has Unauthorized or Expired Members?`.
  - **Has Unauthorized or Expired Members?**
    - Type: `n8n-nodes-base.if`
    - Role: Evaluates whether any evictions are required.
    - Key Config: Evaluates `={{ $json.action }}` equals `evict`.
    - Connections: Input from `Compare Live Group vs Paid Ledger`; True branch to `Evict Expired or Unlisted Member`, False branch to `Post Clean Audit Digest to Slack`.
  - **Evict Expired or Unlisted Member**
    - Type: `n8n-nodes-supergreen.supergreen`
    - Role: Removes out-of-sync members from the group.
    - Key Config: Resource `group`, operation `removeParticipant`. Error handling set to `continueRegularOutput`.
    - Connections: Input from `Has Unauthorized or Expired Members?` (True); output to `Notify Evicted Member on WhatsApp`.
  - **Notify Evicted Member on WhatsApp**
    - Type: `n8n-nodes-supergreen.supergreen`
    - Role: Sends automated eviction notifications and renewal links.
    - Key Config: Resource `message`, operation `send`.
    - Connections: Input from `Evict Expired or Unlisted Member`; output to `Sync Eviction Status in Sheet`.
  - **Sync Eviction Status in Sheet**
    - Type: `n8n-nodes-base.googleSheets`
    - Role: Updates database status to Removed for evicted accounts.
    - Key Config: Operation `appendOrUpdate`, matching on `phone`.
    - Connections: Input from `Notify Evicted Member on WhatsApp`; output to `Post Audit Eviction to Slack`.
  - **Post Audit Eviction to Slack**
    - Type: `n8n-nodes-base.slack`
    - Role: Posts audit eviction logs to the operations channel.
    - Key Config: Resource `channel`.
    - Connections: Input from `Sync Eviction Status in Sheet`.
  - **Post Clean Audit Digest to Slack**
    - Type: `n8n-nodes-base.slack`
    - Role: Posts summary digests when audit checks pass without violations.
    - Key Config: Resource `channel`.
    - Connections: Input from `Has Unauthorized or Expired Members?` (False).

---

#### 1.7 Error Handling
- **Overview:** Captures unhandled workflow exceptions and posts debugging context to Slack.
- **Nodes Involved:** `On Community Workflow Error`, `Alert Ops on Error in Slack`
- **Node Details:**
  - **On Community Workflow Error**
    - Type: `n8n-nodes-base.errorTrigger`
    - Role: Global error handling trigger.
    - Key Config: Default error trigger configuration.
    - Connections: Output to `Alert Ops on Error in Slack`.
  - **Alert Ops on Error in Slack**
    - Type: `n8n-nodes-base.slack`
    - Role: Posts failing workflow name, node details, and error messages to the ops channel.
    - Key Config: Resource `channel`, channel ID set to `SET_SLACK_CHANNEL_ID`.
    - Connections: Input from `On Community Workflow Error`.

---

### 3. Summary Table

| Node Name | Node Type | Functional Role | Input Node(s) | Output Node(s) | Sticky Note |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Workflow Overview | n8n-nodes-base.stickyNote | Documentation and setup instructions | — | — | Manage paid WhatsApp VIP group access with Stripe, Supergreen, Sheets and Slack |
| Sticky Note 1 | n8n-nodes-base.stickyNote | Section documentation | — | — | ## 1. Receive and deduplicate Stripe webhooks |
| Sticky Note 2 | n8n-nodes-base.stickyNote | Section documentation | — | — | ## 2. Fetch customer and route lifecycle |
| Sticky Note 3 | n8n-nodes-base.stickyNote | Section documentation | — | — | ## 3. Add paying member to VIP group |
| Sticky Note 4 | n8n-nodes-base.stickyNote | Section documentation | — | — | ## 4. Confirm direct add and update ledger |
| Sticky Note 5 | n8n-nodes-base.stickyNote | Section documentation | — | — | ## 5. Send private invite link fallback |
| Sticky Note 6 | n8n-nodes-base.stickyNote | Section documentation | — | — | ## 6. Log new member in Slack |
| Sticky Note 7 | n8n-nodes-base.stickyNote | Section documentation | — | — | ## 7. Send 48h past-due grace warning |
| Sticky Note 8 | n8n-nodes-base.stickyNote | Section documentation | — | — | ## 8. Remove churned member and notify |
| Sticky Note 9 | n8n-nodes-base.stickyNote | Section documentation | — | — | ## 9. Monitor real-time VIP group joins |
| Sticky Note 10 | n8n-nodes-base.stickyNote | Section documentation | — | — | ## 10. Verify joiner against paid ledger |
| Sticky Note 11 | n8n-nodes-base.stickyNote | Section documentation | — | — | ## 11. Welcome verified paid member |
| Sticky Note 12 | n8n-nodes-base.stickyNote | Section documentation | — | — | ## 12. Evict leaked-link joiner and alert |
| Sticky Note 13 | n8n-nodes-base.stickyNote | Section documentation | — | — | ## 13. Fetch live WhatsApp group roster |
| Sticky Note 14 | n8n-nodes-base.stickyNote | Section documentation | — | — | ## 14. Reconcile live group with ledger |
| Sticky Note 15 | n8n-nodes-base.stickyNote | Section documentation | — | — | ## 15. Evict expired or unlisted members |
| Sticky Note 16 | n8n-nodes-base.stickyNote | Section documentation | — | — | ## 16. Post clean daily audit summary |
| Sticky Note 17 | n8n-nodes-base.stickyNote | Section documentation | — | — | ## 17. Alert Slack on workflow errors |
| On Stripe Subscription Event | n8n-nodes-base.stripeTrigger | Webhook trigger for Stripe subscriptions | — | Deduplicate Stripe Events | ## 1. Receive and deduplicate Stripe webhooks |
| Deduplicate Stripe Events | n8n-nodes-base.removeDuplicates | Deduplicates webhook retries | On Stripe Subscription Event | Community Configuration | ## 1. Receive and deduplicate Stripe webhooks |
| Community Configuration | n8n-nodes-base.set | Assigns workspace configuration variables | Deduplicate Stripe Events | Fetch Stripe Customer | ## 1. Receive and deduplicate Stripe webhooks |
| Fetch Stripe Customer | n8n-nodes-base.stripe | Retrieves Stripe customer details | Community Configuration | Normalize Member and Subscription | ## 2. Fetch customer and route lifecycle |
| Normalize Member and Subscription | n8n-nodes-base.code | Normalizes phone numbers and classifies status | Fetch Stripe Customer | Route Subscription Lifecycle | ## 2. Fetch customer and route lifecycle |
| Route Subscription Lifecycle | n8n-nodes-base.switch | Routes execution by subscription lifecycle action | Normalize Member and Subscription | Add Member to VIP Group, Create Billing Portal Session, Remove Churned Member from Group | ## 2. Fetch customer and route lifecycle |
| Add Member to VIP Group | n8n-nodes-supergreen.supergreen | Adds participant to WhatsApp group | Route Subscription Lifecycle | Was Direct Add Successful? | ## 3. Add paying member to VIP group |
| Was Direct Add Successful? | n8n-nodes-base.if | Evaluates direct group addition success | Add Member to VIP Group | Send Welcome DM to Member, Fetch Private Group Invite Link | ## 3. Add paying member to VIP group |
| Send Welcome DM to Member | n8n-nodes-supergreen.supergreen | Sends onboarding welcome DM | Was Direct Add Successful? (True) | Upsert Active Member in Sheet | ## 4. Confirm direct add and update ledger |
| Upsert Active Member in Sheet | n8n-nodes-base.googleSheets | Upserts active member in database sheet | Send Welcome DM to Member | Log New Member in Slack | ## 4. Confirm direct add and update ledger |
| Fetch Private Group Invite Link | n8n-nodes-supergreen.supergreen | Retrieves private group invite link | Was Direct Add Successful? (False) | Send Invite Link Fallback DM | ## 5. Send private invite link fallback |
| Send Invite Link Fallback DM | n8n-nodes-supergreen.supergreen | DMs invite link fallback | Fetch Private Group Invite Link | Upsert Invited Member in Sheet | ## 5. Send private invite link fallback |
| Upsert Invited Member in Sheet | n8n-nodes-base.googleSheets | Records pending invited member in sheet | Send Invite Link Fallback DM | Log New Member in Slack | ## 5. Send private invite link fallback |
| Log New Member in Slack | n8n-nodes-base.slack | Posts provisioning confirmation to Slack | Upsert Active Member in Sheet, Upsert Invited Member in Sheet | — | ## 6. Log new member in Slack |
| Create Billing Portal Session | n8n-nodes-base.httpRequest | Generates Stripe Billing Portal URL | Route Subscription Lifecycle | Send 48h Grace Warning DM | ## 7. Send 48h past-due grace warning |
| Send 48h Grace Warning DM | n8n-nodes-supergreen.supergreen | Sends past-due warning DM | Create Billing Portal Session | Mark Member Past Due in Sheet | ## 7. Send 48h past-due grace warning |
| Mark Member Past Due in Sheet | n8n-nodes-base.googleSheets | Updates member record to Past Due | Send 48h Grace Warning DM | — | ## 7. Send 48h past-due grace warning |
| Remove Churned Member from Group | n8n-nodes-supergreen.supergreen | Removes churned member from WhatsApp group | Route Subscription Lifecycle | Send Exit and Win-Back DM | ## 8. Remove churned member and notify |
| Send Exit and Win-Back DM | n8n-nodes-supergreen.supergreen | Sends exit and win-back DM | Remove Churned Member from Group | Mark Member Removed in Sheet | ## 8. Remove churned member and notify |
| Mark Member Removed in Sheet | n8n-nodes-base.googleSheets | Updates member record to Removed | Send Exit and Win-Back DM | Notify Churn Removal in Slack | ## 8. Remove churned member and notify |
| Notify Churn Removal in Slack | n8n-nodes-base.slack | Posts churn alert to Slack | Mark Member Removed in Sheet | — | ## 8. Remove churned member and notify |
| When Someone Joins VIP Group | n8n-nodes-supergreen.supergreenTrigger | Trigger for participant join events | — | Guard Configuration | ## 9. Monitor real-time VIP group joins |
| Guard Configuration | n8n-nodes-base.set | Sets guard variables and admin phone list | When Someone Joins VIP Group | Filter Target VIP Group Join | ## 9. Monitor real-time VIP group joins |
| Filter Target VIP Group Join | n8n-nodes-base.code | Filters group joins and excludes admins | Guard Configuration | Lookup Joiner in Member Sheet | ## 9. Monitor real-time VIP group joins |
| Lookup Joiner in Member Sheet | n8n-nodes-base.googleSheets | Searches member sheet for joiner phone | Filter Target VIP Group Join | Verify Paid Membership Status | ## 10. Verify joiner against paid ledger |
| Verify Paid Membership Status | n8n-nodes-base.code | Verifies paid membership authorization | Lookup Joiner in Member Sheet | Is Joiner an Active Member? | ## 10. Verify joiner against paid ledger |
| Is Joiner an Active Member? | n8n-nodes-base.if | Splits flow based on authorization status | Verify Paid Membership Status | Welcome Member in VIP Group, Evict Unauthorized Joiner | ## 10. Verify joiner against paid ledger |
| Welcome Member in VIP Group | n8n-nodes-supergreen.supergreen | Posts public welcome message in group | Is Joiner an Active Member? (True) | Mark Joined Timestamp in Sheet | ## 11. Welcome verified paid member |
| Mark Joined Timestamp in Sheet | n8n-nodes-base.googleSheets | Updates join timestamp in sheet | Welcome Member in VIP Group | — | ## 11. Welcome verified paid member |
| Evict Unauthorized Joiner | n8n-nodes-supergreen.supergreen | Evicts unauthorized joiner from group | Is Joiner an Active Member? (False) | Send Checkout Link to Evicted User | ## 12. Evict leaked-link joiner and alert |
| Send Checkout Link to Evicted User | n8n-nodes-supergreen.supergreen | DMs checkout link to evicted user | Evict Unauthorized Joiner | Alert Admins of Leaked Link in Slack | ## 12. Evict leaked-link joiner and alert |
| Alert Admins of Leaked Link in Slack | n8n-nodes-base.slack | Posts anti-leak alert to Slack | Send Checkout Link to Evicted User | — | ## 12. Evict leaked-link joiner and alert |
| Daily 8am Roster Audit | n8n-nodes-base.scheduleTrigger | Daily schedule trigger at 08:00 | — | Audit Configuration | ## 13. Fetch live WhatsApp group roster |
| Audit Configuration | n8n-nodes-base.set | Sets audit configuration variables | Daily 8am Roster Audit | Fetch Live WhatsApp Group Members | ## 13. Fetch live WhatsApp group roster |
| Fetch Live WhatsApp Group Members | n8n-nodes-supergreen.supergreen | Pulls live group participants | Audit Configuration | Extract Live Non-Admin Phones | ## 13. Fetch live WhatsApp group roster |
| Extract Live Non-Admin Phones | n8n-nodes-base.code | Extracts non-admin phone numbers | Fetch Live WhatsApp Group Members | Read Full Member Ledger | ## 13. Fetch live WhatsApp group roster |
| Read Full Member Ledger | n8n-nodes-base.googleSheets | Reads full member database sheet | Extract Live Non-Admin Phones | Compare Live Group vs Paid Ledger | ## 14. Reconcile live group with ledger |
| Compare Live Group vs Paid Ledger | n8n-nodes-base.code | Compares live roster against ledger status | Read Full Member Ledger | Has Unauthorized or Expired Members? | ## 14. Reconcile live group with ledger |
| Has Unauthorized or Expired Members? | n8n-nodes-base.if | Checks if evictions are required | Compare Live Group vs Paid Ledger | Evict Expired or Unlisted Member, Post Clean Audit Digest to Slack | ## 14. Reconcile live group with ledger |
| Evict Expired or Unlisted Member | n8n-nodes-supergreen.supergreen | Removes out-of-sync member from group | Has Unauthorized or Expired Members? (True) | Notify Evicted Member on WhatsApp | ## 15. Evict expired or unlisted members |
| Notify Evicted Member on WhatsApp | n8n-nodes-supergreen.supergreen | DMs eviction reason and checkout link | Evict Expired or Unlisted Member | Sync Eviction Status in Sheet | ## 15. Evict expired or unlisted members |
| Sync Eviction Status in Sheet | n8n-nodes-base.googleSheets | Updates database sheet status to Removed | Notify Evicted Member on WhatsApp | Post Audit Eviction to Slack | ## 15. Evict expired or unlisted members |
| Post Audit Eviction to Slack | n8n-nodes-base.slack | Posts audit eviction logs to Slack | Sync Eviction Status in Sheet | — | ## 15. Evict expired or unlisted members |
| Post Clean Audit Digest to Slack | n8n-nodes-base.slack | Posts clean audit digest to Slack | Has Unauthorized or Expired Members? (False) | — | ## 16. Post clean daily audit summary |
| On Community Workflow Error | n8n-nodes-base.errorTrigger | Captures workflow execution errors | — | Alert Ops on Error in Slack | ## 17. Alert Slack on workflow errors |
| Alert Ops on Error in Slack | n8n-nodes-base.slack | Posts error details to Slack ops channel | On Community Workflow Error | — | ## 17. Alert Slack on workflow errors |

---

### 4. Reproducing the Workflow from Scratch

#### Step 1: Stripe Subscription Webhook Trigger & Deduplication
1. Create a **Stripe Trigger** node (`On Stripe Subscription Event`). Configure events: `customer.subscription.created`, `customer.subscription.updated`, `customer.subscription.deleted`. Connect Stripe API credentials.
2. Create a **Remove Duplicates** node (`Deduplicate Stripe Events`). Set scope to `node`, history size to `5000`, and deduplicate value to `={{ $json.id }}`. Connect input from the Stripe trigger.
3. Create a **Set** node (`Community Configuration`). Configure manual assignments:
   - `communityName` (String): `Founders Circle VIP`
   - `vipGroupId` (String): `SET_WHATSAPP_GROUP_ID`
   - `spreadsheetId` (String): `SET_GOOGLE_SHEET_ID`
   - `slackOpsChannelId` (String): `SET_SLACK_CHANNEL_ID`
   - `checkoutUrl` (String): `https://example.com/join`
   - `portalReturnUrl` (String): `https://example.com/billing`
   - `graceHours` (Number): `48`
   Connect input from deduplication.

#### Step 2: Customer Retrieval & Normalization
4. Create a **Stripe** node (`Fetch Stripe Customer`). Set resource to `customer`, operation to `get`, and customer ID to `={{ $('On Stripe Subscription Event').item.json.data.object.customer }}` using Stripe API credentials. Connect input from configuration.
5. Create a **Code** node (`Normalize Member and Subscription`). Paste JavaScript code to extract customer phone numbers, normalize digits, check subscription statuses (`active`, `trialing`, `past_due`, `canceled`), and output normalized variables. Connect input from Stripe customer fetch.

#### Step 3: Lifecycle Routing & Access Provisioning
6. Create a **Switch** node (`Route Subscription Lifecycle`). Configure rules to evaluate `={{ $json.lifecycleAction }}` for `grant_access`, `grace_warning`, and `revoke_access`.
7. Create a **Supergreen** node (`Add Member to VIP Group`). Set resource to `group`, operation to `addParticipant`, group ID to `={{ $json.vipGroupId }}`, and participant phone to `={{ $json.cleanPhone }}` using Supergreen API credentials. Enable `continueRegularOutput` error handling. Connect output 1 from the switch.
8. Create an **If** node (`Was Direct Add Successful?`). Set condition to `={{ !$json.error && $json.success !== false }}`. Connect input from group addition.
9. Create a **Supergreen** node (`Send Welcome DM to Member`). Set resource to `message`, operation to `send`, recipient to `={{ $('Normalize Member and Subscription').item.json.cleanPhone }}`, and configure welcome message copy. Connect True branch from the If node.
10. Create a **Google Sheets** node (`Upsert Active Member in Sheet`). Set operation to `appendOrUpdate`, sheet name to `Members`, matching columns to `customerId`, and map fields (`customerId`, `subscriptionId`, `phone`, `memberName`, `email`, `planName`, `status` = `Active`, `inGroup` = `Yes`, `accessMethod` = `direct_add`, timestamps) using Google Sheets OAuth2 credentials. Connect input from welcome DM.
11. Create a **Supergreen** node (`Fetch Private Group Invite Link`). Set resource to `group`, operation to `getInviteLink`, and group ID to `={{ $('Normalize Member and Subscription').item.json.vipGroupId }}`. Connect False branch from `Was Direct Add Successful?`.
12. Create a **Supergreen** node (`Send Invite Link Fallback DM`). Set resource to `message`, operation to `send`, recipient to `={{ $('Normalize Member and Subscription').item.json.cleanPhone }}`, and enable link previews. Connect input from invite link fetch.
13. Create a **Google Sheets** node (`Upsert Invited Member in Sheet`). Set operation to `appendOrUpdate`, matching columns to `customerId`, and map fields with `status` = `Active`, `inGroup` = `Pending`, and `accessMethod` = `invite_link`. Connect input from fallback DM.
14. Create a **Slack** node (`Log New Member in Slack`). Set resource to `channel`, channel ID to `={{ $('Normalize Member and Subscription').item.json.slackOpsChannelId }}`, and map text summary. Connect inputs from both active and invited sheet upserts.

#### Step 4: Past-Due and Churn Management
15. Create an **HTTP Request** node (`Create Billing Portal Session`). Set method to `POST`, URL to `https://api.stripe.com/v1/billing_portal/sessions`, content type to `form-urlencoded`, authenticate with Stripe API credentials, and add body parameters `customer` and `return_url`. Connect output 2 from `Route Subscription Lifecycle`.
16. Create a **Supergreen** node (`Send 48h Grace Warning DM`). Set resource to `message`, operation to `send`, and recipient to `={{ $('Normalize Member and Subscription').item.json.cleanPhone }}` with link previews enabled. Connect input from HTTP request.
17. Create a **Google Sheets** node (`Mark Member Past Due in Sheet`). Set operation to `appendOrUpdate`, matching columns to `customerId`, setting `status` = `Past Due` and `graceExpiresAt`. Connect input from grace warning DM.
18. Create a **Supergreen** node (`Remove Churned Member from Group`). Set resource to `group`, operation to `removeParticipant`, group ID to `={{ $json.vipGroupId }}`, and participant phone to `={{ $json.cleanPhone }}`. Enable `continueRegularOutput`. Connect output 3 from `Route Subscription Lifecycle`.
19. Create a **Supergreen** node (`Send Exit and Win-Back DM`). Set resource to `message`, operation to `send`, and recipient to `={{ $('Normalize Member and Subscription').item.json.cleanPhone }}`. Connect input from group removal.
20. Create a **Google Sheets** node (`Mark Member Removed in Sheet`). Set operation to `appendOrUpdate`, matching columns to `customerId`, setting `status` = `Removed` and `inGroup` = `No`. Connect input from win-back DM.
21. Create a **Slack** node (`Notify Churn Removal in Slack`). Set resource to `channel`, channel ID to `={{ $('Normalize Member and Subscription').item.json.slackOpsChannelId }}`, and map churn text alert. Connect input from sheet update.

#### Step 5: Real-Time Join Moderation
22. Create a **Supergreen Trigger** node (`When Someone Joins VIP Group`). Set network to `whatsapp` and event to `participant_joined`.
23. Create a **Set** node (`Guard Configuration`). Set manual assignments for `communityName`, `vipGroupId`, `spreadsheetId`, `slackOpsChannelId`, `checkoutUrl`, and `adminPhonesCsv`. Connect input from trigger.
24. Create a **Code** node (`Filter Target VIP Group Join`). Filter join events matching target VIP group IDs and exclude numbers listed in `adminPhonesCsv`. Connect input from guard configuration.
25. Create a **Google Sheets** node (`Lookup Joiner in Member Sheet`). Set operation to `read`, sheet name to `Members`, filter lookup column to `phone` with value `={{ $json.joinerPhone }}`, and enable `alwaysOutputData`. Connect input from filter node.
26. Create a **Code** node (`Verify Paid Membership Status`). Map joiner rows and compute boolean `isAuthorized` if status is `Active` or `Past Due`. Connect input from sheet read.
27. Create an **If** node (`Is Joiner an Active Member?`). Set condition to evaluate `={{ $json.isAuthorized }}` equals `true`. Connect input from verification code node.
28. Create a **Supergreen** node (`Welcome Member in VIP Group`). Set resource to `message`, operation to `send`, target to `={{ $json.vipGroupId }}`, and message copy. Connect True branch from If node.
29. Create a **Google Sheets** node (`Mark Joined Timestamp in Sheet`). Set operation to `update`, matching columns to `customerId`, setting `inGroup` = `Yes` and timestamps. Connect input from welcome node.
30. Create a **Supergreen** node (`Evict Unauthorized Joiner`). Set resource to `group`, operation to `removeParticipant`, group ID to `={{ $json.vipGroupId }}`, and participant phone to `={{ $json.joinerPhone }}`. Enable `continueRegularOutput`. Connect False branch from `Is Joiner an Active Member?`.
31. Create a **Supergreen** node (`Send Checkout Link to Evicted User`). Set resource to `message`, operation to `send`, recipient to `={{ $json.joinerPhone }}`, and message copy. Connect input from eviction node.
32. Create a **Slack** node (`Alert Admins of Leaked Link in Slack`). Set resource to `channel`, channel ID to `={{ $json.slackOpsChannelId }}`, and map anti-leak alert text. Connect input from DM node.

#### Step 6: Daily Roster Audit
33. Create a **Schedule Trigger** node (`Daily 8am Roster Audit`). Configure cron expression `0 8 * * *`.
34. Create a **Set** node (`Audit Configuration`). Set manual assignments for audit parameters (`communityName`, `vipGroupId`, `spreadsheetId`, `slackOpsChannelId`, `checkoutUrl`, `adminPhonesCsv`). Connect input from schedule trigger.
35. Create a **Supergreen** node (`Fetch Live WhatsApp Group Members`). Set resource to `group`, operation to `getMembers`, and group ID to `={{ $json.vipGroupId }}`. Connect input from audit configuration.
36. Create a **Code** node (`Extract Live Non-Admin Phones`). Parse live member objects and extract normalized non-admin phone numbers. Connect input from live member fetch.
37. Create a **Google Sheets** node (`Read Full Member Ledger`). Set operation to `read`, sheet name to `Members`, and enable `alwaysOutputData`. Connect input from extraction code node.
38. Create a **Code** node (`Compare Live Group vs Paid Ledger`). Compare live phones against database records, checking for unlisted participants or expired grace periods (`48h`), and output eviction objects or clean summaries. Connect input from ledger read.
39. Create an **If** node (`Has Unauthorized or Expired Members?`). Set condition to evaluate `={{ $json.action }}` equals `evict`. Connect input from comparison node.
40. Create a **Supergreen** node (`Evict Expired or Unlisted Member`). Set resource to `group`, operation to `removeParticipant`, group ID to `={{ $json.vipGroupId }}`, and participant phone to `={{ $json.phone }}`. Enable `continueRegularOutput`. Connect True branch from If node.
41. Create a **Supergreen** node (`Notify Evicted Member on WhatsApp`). Set resource to `message`, operation to `send`, recipient to `={{ $json.phone }}`, and message copy. Connect input from eviction node.
42. Create a **Google Sheets** node (`Sync Eviction Status in Sheet`). Set operation to `appendOrUpdate`, sheet name to `Members`, matching columns to `phone`, and update status to `Removed`. Connect input from WhatsApp notification.
43. Create a **Slack** node (`Post Audit Eviction to Slack`). Set resource to `channel`, channel ID to `={{ $json.slackOpsChannelId }}`, and map audit eviction text. Connect input from sheet sync.
44. Create a **Slack** node (`Post Clean Audit Digest to Slack`). Set resource to `channel`, channel ID to `={{ $json.slackOpsChannelId }}`, and map clean audit summary text. Connect False branch from `Has Unauthorized or Expired Members?`.

#### Step 7: Error Handling
45. Create an **Error Trigger** node (`On Community Workflow Error`).
46. Create a **Slack** node (`Alert Ops on Error in Slack`). Set resource to `channel`, channel ID to `SET_SLACK_CHANNEL_ID`, and map workflow, node, and error message details. Connect input from error trigger.

---

### 5. General Notes & Resources

| Note Content | Context or Link |
| :--- | :--- |
| Supergreen API Documentation & Community Node Setup | https://supergreen.cc |