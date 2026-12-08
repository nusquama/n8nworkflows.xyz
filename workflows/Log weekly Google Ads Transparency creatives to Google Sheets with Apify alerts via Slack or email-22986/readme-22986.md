Log weekly Google Ads Transparency creatives to Google Sheets with Apify alerts via Slack or email

https://n8nworkflows.xyz/workflows/log-weekly-google-ads-transparency-creatives-to-google-sheets-with-apify-alerts-via-slack-or-email-22986


# Log weekly Google Ads Transparency creatives to Google Sheets with Apify alerts via Slack or email

### 1. Workflow Overview

This workflow automates the weekly monitoring of competitor advertisements using the Google Ads Transparency Center via an Apify actor. It periodically queries specified advertiser names or domains, compares the fetched ads against an existing Google Sheets log to identify new creative assets, logs newly discovered items, and dispatches a notification digest via Slack or email when updates occur (skipping alerts on the initial baseline run).

The logic is organized into the following functional blocks:
- **1.1 Trigger & Configuration:** Initiates the workflow either manually or via a weekly schedule, setting up targets, parameters, and notification preferences.
- **1.2 Apify Execution:** Transforms configuration values into actor parameters, invokes the Apify Google Ads Transparency Scraper, and filters out non-ad datasets.
- **1.3 Sheet Comparison & Data Appending:** Reads historical logs from Google Sheets, compares current execution data against historical records, and appends unique new creatives.
- **1.4 Notification Routing:** Evaluates whether alerts should be sent and routes messages to either Slack or an SMTP email service based on configuration settings.

---

### 2. Block-by-Block Analysis

---

#### Block 1.1: Trigger & Configuration
- **Overview:** Sets the execution cadence (weekly on Mondays or manual runs) and establishes core parameters such as target queries, region filters, format options, and notification channels.
- **Nodes Involved:** `Weekly schedule`, `Manual trigger`, `Configure weekly check`.
- **Node Details:**
  - **Weekly schedule**
    - *Type and technical role:* Trigger node (`n8n-nodes-base.scheduleTrigger`) executing every Monday at 09:00 UTC.
    - *Configuration choices:* Interval configured for 1 week, executing on day 1 at hour 9.
    - *Input/Output connections:* Input: None; Output: `Configure weekly check`.
    - *Edge cases/Potential failures:* None.
  - **Manual trigger**
    - *Type and technical role:* Trigger node (`n8n-nodes-base.manualTrigger`) allowing on-demand execution.
    - *Configuration choices:* Default settings.
    - *Input/Output connections:* Input: None; Output: `Configure weekly check`.
    - *Edge cases/Potential failures:* None.
  - **Configure weekly check**
    - *Type and technical role:* Set node (`n8n-nodes-base.set`) acting as a centralized parameter store.
    - *Configuration choices:* Defines variables: `queries`, `region` ("anywhere"), `format` ("ALL"), `maxAdsPerAdvertiser` (50), `notifyVia` ("slack"), `slackChannel`, `emailTo`, `emailFrom`, `googleSheetId`, and `sheetName` ("Ad creatives").
    - *Key expressions or variables:* Hardcoded string blocks defining competitor inputs and destination sheets.
    - *Input/Output connections:* Input: `Weekly schedule` or `Manual trigger`; Output: `Build Actor input`.
    - *Edge cases/Potential failures:* Leaving placeholder queries like "YourCompetitor" will trigger validation stops in downstream code nodes.

---

#### Block 1.2: Apify Execution
- **Overview:** Prepares the structured input payload for Apify, executes the Google Ads Transparency Scraper actor, and cleans the output dataset by isolating raw creative records.
- **Nodes Involved:** `Build Actor input`, `Run Google Ads Transparency Scraper`, `Keep ad creatives`.
- **Node Details:**
  - **Build Actor input**
    - *Type and technical role:* Code node (`n8n-nodes-base.code`) running JavaScript to format raw multiline queries into an array.
    - *Configuration choices:* Splits queries by line break, trims whitespace, validates against placeholder values, and builds the `actorInput` object.
    - *Key expressions/variables:* Accesses `$input.first().json`. Throws an error if queries are empty or contain placeholder text.
    - *Input/Output connections:* Input: `Configure weekly check`; Output: `Run Google Ads Transparency Scraper`.
    - *Edge cases/Potential failures:* Fails if the query list contains only placeholder values.
  - **Run Google Ads Transparency Scraper**
    - *Type and technical role:* Apify community node (`@apify/n8n-nodes-apify.apify`) executing Actor `hJdbKhZZVFoce0iuq`.
    - *Configuration choices:* Memory set to 1024MB, timeout set to 600 seconds, operating mode set to run actor and get dataset using JSON input, with a hard cost ceiling (`maxTotalChargeUsd`) of 0.50.
    - *Key expressions/variables:* `={{ JSON.stringify($json.actorInput) }}`
    - *Input/Output connections:* Input: `Build Actor input`; Output: `Keep ad creatives`.
    - *Credentials required:* Apify API credential.
    - *Edge cases/Potential failures:* API timeout, invalid API token, or exceeding the `maxTotalChargeUsd` limit.
  - **Keep ad creatives**
    - *Type and technical role:* Code node (`n8n-nodes-base.code`) filtering dataset elements.
    - *Configuration choices:* Filters out non-ad items, retaining only objects where `type === 'ad'` and `creativeId` is populated.
    - *Input/Output connections:* Input: `Run Google Ads Transparency Scraper`; Output: `Read existing sheet rows`.
    - *Edge cases/Potential failures:* Returns an empty state object (`_noAds: true`) if the Apify run yields no matching advertisements.

---

#### Block 1.3: Sheet Comparison & Data Appending
- **Overview:** Interrogates Google Sheets to retrieve historical entries, contrasts them against current actor results to isolate unprecedented creative IDs, and appends new records.
- **Nodes Involved:** `Read existing sheet rows`, `Find new creatives`, `Has rows to append?`, `Append new ads to sheet`, `Prepare alert`.
- **Node Details:**
  - **Read existing sheet rows**
    - *Type and technical role:* Google Sheets node (`n8n-nodes-base.googleSheets`) reading sheet contents.
    - *Configuration choices:* Resource set to Sheet, operation set to Read.
    - *Key expressions/variables:* Document ID and Sheet Name dynamically evaluated from `$('Configure weekly check').item.json`.
    - *Input/Output connections:* Input: `Keep ad creatives`; Output: `Find new creatives`.
    - *Credentials required:* Google Sheets OAuth2 API.
    - *Edge cases/Potential failures:* Authentication expiry or mismatched sheet names.
  - **Find new creatives**
    - *Type and technical role:* Code node (`n8n-nodes-base.code`) performing diff analysis.
    - *Configuration choices:* Constructs a `Set` of existing creative IDs from the sheet and filters out ads already logged. Generates digest metadata and determines whether a run constitutes a baseline population.
    - *Input/Output connections:* Input: `Read existing sheet rows`; Output: `Has rows to append?`.
    - *Edge cases/Potential failures:* Schema header mismatches if column names deviate from expected defaults.
  - **Has rows to append?**
    - *Type and technical role:* If condition node (`n8n-nodes-base.if`) branching workflow logic.
    - *Configuration choices:* Evaluates whether `$json.skipAppend` evaluates to `true`.
    - *Input/Output connections:* Input: `Find new creatives`; True Output: `Append new ads to sheet`; False Output: `Prepare alert`.
    - *Edge cases/Potential failures:* None.
  - **Append new ads to sheet**
    - *Type and technical role:* Google Sheets node (`n8n-nodes-base.googleSheets`) writing rows.
    - *Configuration choices:* Operation set to Append with explicit column-to-property mapping (`creativeId`, `advertiserName`, `format`, `adUrl`, etc.).
    - *Key expressions/variables:* Maps incoming JSON properties directly to sheet schema fields.
    - *Input/Output connections:* Input: `Has rows to append?` (True branch); Output: `Prepare alert`.
    - *Credentials required:* Google Sheets OAuth2 API.
    - *Edge cases/Potential failures:* API rate limits or permission issues on the target spreadsheet.
  - **Prepare alert**
    - *Type and technical role:* Code node (`n8n-nodes-base.code`) normalizing payloads after append operations or empty checks.
    - *Configuration choices:* Consolidates digest properties, alert flags, and recipient configurations into a unified output object.
    - *Input/Output connections:* Input: `Append new ads to sheet` or `Has rows to append?` (False branch); Output: `Should send alert?`.
    - *Edge cases/Potential failures:* None.

---

#### Block 1.4: Notification Routing
- **Overview:** Evaluates alert criteria and routes the consolidated text digest to either a Slack channel or an email recipient.
- **Nodes Involved:** `Should send alert?`, `Route alert`, `Send Slack alert`, `Send email alert`.
- **Node Details:**
  - **Should send alert?**
    - *Type and technical role:* If condition node (`n8n-nodes-base.if`) filtering alerts based on operational flags.
    - *Configuration choices:* Checks if `$json.shouldAlert` is `true` (preventing baseline run alerts).
    - *Input/Output connections:* Input: `Prepare alert`; True Output: `Route alert`; False Output: None.
    - *Edge cases/Potential failures:* None.
  - **Route alert**
    - *Type and technical role:* Switch node (`n8n-nodes-base.switch`) routing messages based on delivery preference.
    - *Configuration choices:* Evaluates `$json.notifyVia` against conditions `slack` and `email`.
    - *Input/Output connections:* Input: `Should send alert?` (True branch); Outputs: `Send Slack alert` (Output 0), `Send email alert` (Output 1).
    - *Edge cases/Potential failures:* Unrecognized routing strings fall back to none.
  - **Send Slack alert**
    - *Type and technical role:* Slack node (`n8n-nodes-base.slack`) posting messages.
    - *Configuration choices:* Operation set to send text messages to a designated channel.
    - *Key expressions/variables:* `={{ $json.digestText }}`, `={{ $json.slackChannel }}`.
    - *Input/Output connections:* Input: `Route alert` (Slack branch); Output: None.
    - *Credentials required:* Slack API.
    - *Edge cases/Potential failures:* Invalid channel identifier or insufficient bot scopes.
  - **Send email alert**
    - *Type and technical role:* Email send node (`n8n-nodes-base.emailSend`) dispatching outbound emails via SMTP.
    - *Configuration choices:* Format set to plain text, pulling subject, sender, and recipient addresses from workflow state.
    - *Key expressions/variables:* `={{ $json.digestText }}`, `={{ $json.emailSubject }}`, `={{ $json.emailTo }}`, `={{ $json.emailFrom }}`.
    - *Input/Output connections:* Input: `Route alert` (Email branch); Output: None.
    - *Credentials required:* SMTP account.
    - *Edge cases/Potential failures:* SMTP connection failures, invalid authentication credentials, or rejected sender addresses.

---

### 3. Summary Table

| Node Name | Node Type | Functional Role | Input Node(s) | Output Node(s) | Sticky Note |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Overview | `n8n-nodes-base.stickyNote` | Documentation and setup instructions | None | None | ### How it works<br>This workflow is for marketers and agencies who want a weekly watch of competitor ads in the Google Ads Transparency Center. A Monday schedule (and a manual trigger for tests) reads advertiser names or domains from one configuration node, then runs the Google Ads Transparency Scraper Actor on Apify. It keeps rows with type `ad`, compares creativeId values with your Google Sheet, appends only new creatives, and sends a Slack or email alert when something new appears after the first run. The first run only fills the sheet; alerts start later.<br><br>### Setup<br>Install the verified community node `@apify/n8n-nodes-apify` (n8n 1.57.0 or later; on Cloud, the instance owner may need to allow verified community nodes). Connect an Apify API credential, Google Sheets, and Slack or SMTP. In Configure weekly check, set queries (one advertiser name or domain per line), region, format, maxAdsPerAdvertiser, notifyVia, and the sheet ID. Create a Google Sheet with this header row: creativeId, advertiserName, advertiserId, format, firstShown, lastShown, daysShown, adUrl, query, region, imageUrl, previewUrl, scrapedAt, loggedAt. Run once with the manual trigger to build the baseline, then enable the schedule.<br><br>List price is $0.0015 per ad saved on the Apify Free plan; paid plans are slightly lower. The Actor also writes one advertiser summary per advertiser; confirm that event on the Store Pricing tab (listed at $0.01 in the Actor's event pricing). This template does not set previousRunDatasetId, so it does not incur change-alert charges. A default of 3 advertisers × 50 ads is up to about $0.23 in ad charges, plus any summary charges. maxTotalChargeUsd is a hard cap.<br><br>### Customization<br>Lower maxAdsPerAdvertiser for cheaper tests. Filter by region or format in the configuration node. Leave extractAdText off. |
| Section: Configure | `n8n-nodes-base.stickyNote` | Block documentation | None | None | ## Configure the weekly check<br>Edit this node only. Put advertiser names or domains in queries, one per line. The workflow sends those as Actor `queries`, not as website visits. Raise maxAdsPerAdvertiser only after you accept the per-ad cost. |
| Section: Run scraper | `n8n-nodes-base.stickyNote` | Block documentation | None | None | ## Run the scraper<br>Runs `crunchy_galaxy_qcr/google-ads-transparency-scraper` and returns dataset rows. Only type `ad` is logged. Use the Apify credential; do not paste tokens here. maxTotalChargeUsd aborts the run at the cap. |
| Section: Compare and append | `n8n-nodes-base.stickyNote` | Block documentation | None | None | ## Compare with the sheet and append<br>New creatives are those whose creativeId is not already in the sheet. The first run is a baseline and only fills the sheet. Later runs append and can alert. |
| Section: Alerts | `n8n-nodes-base.stickyNote` | Block documentation | None | None | ## Alert on new creatives<br>Alerts fire only when new creatives appear after the baseline run. Set notifyVia to slack or email and connect the matching credential before the first real alert. |
| Cost warning | `n8n-nodes-base.stickyNote` | Financial usage warning | None | None | **Spends Apify credits.** Default input can cost about $0.23 in ad charges (3 × 50 × $0.0015), plus any advertiser-summary charges. Lower maxAdsPerAdvertiser for a cheaper first test. |
| Manual trigger | `n8n-nodes-base.manualTrigger` | Manual test entry point | None | Configure weekly check | |
| Weekly schedule | `n8n-nodes-base.scheduleTrigger` | Automated execution timer | None | Configure weekly check | |
| Configure weekly check | `n8n-nodes-base.set` | Stores global workflow variables | Manual trigger, Weekly schedule | Build Actor input | |
| Build Actor input | `n8n-nodes-base.code` | Parses and validates queries | Configure weekly check | Run Google Ads Transparency Scraper | |
| Run Google Ads Transparency Scraper | `@apify/n8n-nodes-apify.apify` | Executes Apify actor to fetch ads | Build Actor input | Keep ad creatives | |
| Keep ad creatives | `n8n-nodes-base.code` | Filters items for type 'ad' | Run Google Ads Transparency Scraper | Read existing sheet rows | |
| Read existing sheet rows | `n8n-nodes-base.googleSheets` | Fetches historical log entries | Keep ad creatives | Find new creatives | |
| Find new creatives | `n8n-nodes-base.code` | Compares dataset against sheet history | Read existing sheet rows | Has rows to append? | |
| Has rows to append? | `n8n-nodes-base.if` | Evaluates if new records exist | Find new creatives | Append new ads to sheet, Prepare alert | |
| Append new ads to sheet | `n8n-nodes-base.googleSheets` | Writes new creatives to sheet | Has rows to append? | Prepare alert | |
| Prepare alert | `n8n-nodes-base.code` | Formats final notification payload | Append new ads to sheet, Has rows to append? | Should send alert? | |
| Should send alert? | `n8n-nodes-base.if` | Gates alerts post-baseline | Prepare alert | Route alert | |
| Route alert | `n8n-nodes-base.switch` | Routes digest based on notifyVia | Should send alert? | Send Slack alert, Send email alert | |
| Send Slack alert | `n8n-nodes-base.slack` | Posts digest to Slack channel | Route alert | None | |
| Send email alert | `n8n-nodes-base.emailSend` | Sends digest via SMTP email | Route alert | None | |

---

### 4. Reproducing the Workflow from Scratch

1. **Install Prerequisites:** Ensure the verified community node `@apify/n8n-nodes-apify` is installed on your n8n instance (v1.57.0 or later).
2. **Create Entry Nodes:**
   - Add a **Schedule Trigger** (`Weekly schedule`) and configure it to run weekly on Mondays at 09:00.
   - Add a **Manual Trigger** (`Manual trigger`) for testing.
3. **Configure Settings:**
   - Create a **Set** node (`Configure weekly check`).
   - Add string/number assignments: `queries` (multiline, e.g., target domains/names), `region` ("anywhere"), `format` ("ALL"), `maxAdsPerAdvertiser` (50), `notifyVia` ("slack"), `slackChannel` ("#your-channel"), `emailTo` (recipient email), `emailFrom` (sender email), `googleSheetId` (target spreadsheet ID), and `sheetName` ("Ad creatives").
   - Connect both triggers to this node.
4. **Build Actor Payload:**
   - Add a **Code** node (`Build Actor input`) set to run once for all items.
   - Paste JavaScript logic to split the multiline queries into an array and validate against placeholder text. Connect input from `Configure weekly check`.
5. **Execute Apify Actor:**
   - Add an **Apify** node (`Run Google Ads Transparency Scraper`) using resource `Actors`, operation `Run actor and get dataset`.
   - Set Actor ID to `hJdbKhZZVFoce0iuq`, memory to `1024`, timeout to `600`, and `maxTotalChargeUsd` to `0.5`.
   - Set custom body mode to JSON using `={{ JSON.stringify($json.actorInput) }}`.
   - Configure an **Apify API** credential. Connect input from `Build Actor input`.
6. **Filter Ad Creatives:**
   - Add a **Code** node (`Keep ad creatives`) to filter items where `row.type === 'ad'` and `row.creativeId` is present. Connect input from `Run Google Ads Transparency Scraper`.
7. **Read Google Sheet History:**
   - Add a **Google Sheets** node (`Read existing sheet rows`) with resource `sheet` and operation `read`.
   - Map Document ID and Sheet Name dynamically from the `Configure weekly check` node. Configure a **Google Sheets OAuth2** credential. Connect input from `Keep ad creatives`.
8. **Perform Diff Analysis:**
   - Add a **Code** node (`Find new creatives`) to compare dataset entries against existing sheet rows, isolating new creative IDs and generating digest messages. Connect input from `Read existing sheet rows`.
9. **Evaluate Append Action:**
   - Add an **If** node (`Has rows to append?`) checking that `$json.skipAppend` is `false`. Connect input from `Find new creatives`.
10. **Append New Records:**
    - Add a **Google Sheets** node (`Append new ads to sheet`) with resource `sheet` and operation `append`.
    - Map columns explicitly to corresponding fields (`creativeId`, `advertiserName`, `format`, `adUrl`, etc.). Configure the **Google Sheets OAuth2** credential. Connect input to the `true` branch of `Has rows to append?`.
11. **Prepare Notification Payload:**
    - Add a **Code** node (`Prepare alert`) to structure notification metrics. Connect input from `Append new ads to sheet` and the `false` branch of `Has rows to append?`.
12. **Gate and Route Alerts:**
    - Add an **If** node (`Should send alert?`) checking that `$json.shouldAlert` is `true`. Connect input from `Prepare alert`.
    - Add a **Switch** node (`Route alert`) routing by `notifyVia` matching strings `slack` and `email`. Connect input from the `true` branch of `Should send alert?`.
13. **Dispatch Notifications:**
    - Add a **Slack** node (`Send Slack alert`) configured to post text digests to `$json.slackChannel` using a **Slack API** credential. Connect input from the `slack` branch of `Route alert`.
    - Add an **Email Send** node (`Send email alert`) configured with SMTP credentials, mapping subject, recipient, sender, and body text. Connect input from the `email` branch of `Route alert`.

---

### 5. General Notes & Resources

| Note Content | Context or Link |
| :--- | :--- |
| Apify n8n Integration Docs | [Apify n8n Documentation](https://docs.apify.com/integrations/n8n) |
| Google Ads Transparency Scraper Actor | [Apify Actor Store Listing](https://apify.com/crunchy_galaxy_qcr/google-ads-transparency-scraper) |