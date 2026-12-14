Send weekly SEO performance digests from Google Search Console to Slack

https://n8nworkflows.xyz/workflows/send-weekly-seo-performance-digests-from-google-search-console-to-slack-23469


# Send weekly SEO performance digests from Google Search Console to Slack

### 1. Workflow Overview

This workflow automates the weekly extraction, analysis, and delivery of Google Search Console (GSC) SEO performance insights. Executed on a fixed schedule, it fetches key metrics, identifies underperforming pages, evaluates high-potential keyword opportunities, compiles the insights, and delivers a formatted Markdown summary directly to a Slack channel.

The logic is categorized into four distinct functional blocks:
- **1.1 Trigger and Configuration**: Initiates the workflow on a weekly schedule and declares global properties (`siteUrl` and item limits) to be referenced downstream.
- **1.2 Data Collection**: Sequentially queries the GSC Wizard API to retrieve overall performance summaries, pages experiencing traffic decay, and high-upside keyword opportunities.
- **1.3 Data Processing**: Aggregates disparate report objects via custom JavaScript logic into a single cohesive Slack-compatible text payload.
- **1.4 Notification Delivery**: Posts the finalized performance digest to the designated Slack channel.

---

### 2. Block-by-Block Analysis

#### 2.1 Trigger and Configuration
- **Overview:** Initializes the execution timeline and defines core parameters (Target Search Console domain and row limitations) required by downstream extraction tasks.
- **Nodes Involved:** 
  - `Every Monday at 08:00`
  - `Settings`

- **Node Details:**
  - **Every Monday at 08:00**
    - *Type and Technical Role:* `n8n-nodes-base.scheduleTrigger` (Trigger Node)
    - *Configuration:* Configured to trigger weekly on Mondays at 08:00 AM (`weeks` interval).
    - *Key Expressions/Variables:* None.
    - *Connections:* Input: None | Output: `Settings`.
    - *Edge Cases/Failures:* Missed triggers due to system downtime during the exact execution window; n8n handles missed executions based on instance settings.
  - **Settings**
    - *Type and Technical Role:* `n8n-nodes-base.set` (Data Transformation / Initialization Node)
    - *Configuration:* Sets fixed assignments for variables `siteUrl` (string, e.g., `sc-domain:example.com`) and `rows` (number, e.g., `10`).
    - *Key Expressions/Variables:* None.
    - *Connections:* Input: `Every Monday at 08:00` | Output: `Get performance summary`.
    - *Edge Cases/Failures:* Invalid domain format or unverified property strings causing downstream API rejections.

---

#### 2.2 Data Collection
- **Overview:** Queries the GSC Wizard API across three separate operations to retrieve aggregate metrics, decaying content lists, and optimization opportunities. Each node retries up to three times on rate-limit failures.
- **Nodes Involved:** 
  - `Get performance summary`
  - `Find decaying pages`
  - `Score query opportunities`

- **Node Details:**
  - **Get performance summary**
    - *Type and Technical Role:* `n8n-nodes-gsc-wizard.gscWizard` (API Integration Node)
    - *Configuration:* Resource: `property`, Operation: `getSummary`. Retries 3 times on failure with a 5000ms pause between attempts.
    - *Key Expressions/Variables:* `={{ $('Settings').first().json.siteUrl }}`
    - *Connections:* Input: `Settings` | Output: `Find decaying pages`.
    - *Edge Cases/Failures:* Authentication failure (invalid API key), network timeout, or incorrect property URL format.
  - **Find decaying pages**
    - *Type and Technical Role:* `n8n-nodes-gsc-wizard.gscWizard` (API Integration Node)
    - *Configuration:* Resource: `insight`, Operation: `findDecayingContent`. Sorted by `clicksLost`, limited dynamically. Set to execute once and always output data even if empty. Retries enabled.
    - *Key Expressions/Variables:* `limit`: `={{ $('Settings').first().json.rows }}`, `siteUrl`: `={{ $('Settings').first().json.siteUrl }}`
    - *Connections:* Input: `Get performance summary` | Output: `Score query opportunities`.
    - *Edge Cases/Failures:* Empty result sets requiring downstream empty-check logic.
  - **Score query opportunities**
    - *Type and Technical Role:* `n8n-nodes-gsc-wizard.gscWizard` (API Integration Node)
    - *Configuration:* Resource: `insight`, Operation: `scoreOpportunities`. Limited dynamically. Set to execute once and always output data. Retries enabled.
    - *Key Expressions/Variables:* `limit`: `={{ $('Settings').first().json.rows }}`, `siteUrl`: `={{ $('Settings').first().json.siteUrl }}`
    - *Connections:* Input: `Find decaying pages` | Output: `Build Slack message`.
    - *Edge Cases/Failures:* Rate-limiting on GSC API or unhandled empty datasets.

---

#### 2.3 Data Processing
- **Overview:** Transforms the raw JSON responses from the preceding API nodes into a unified, Slack-formatted string structure containing metric comparisons, decaying URL paths, and query optimization ideas.
- **Nodes Involved:** 
  - `Build Slack message`

- **Node Details:**
  - **Build Slack message**
    - *Type and Technical Role:* `n8n-nodes-base.code` (JavaScript Data Transformation Node)
    - *Configuration:* Custom ES6 JavaScript execution block mapping data across execution contexts.
    - *Key Expressions/Variables:* References upstream nodes via `$('Settings')`, `$('Get performance summary')`, `$('Find decaying pages')`, and `$('Score query opportunities')`.
    - *Connections:* Input: `Score query opportunities` | Output: `Post digest to Slack`.
    - *Edge Cases/Failures:* JavaScript runtime errors if expected nested objects (e.g., `summary.current`, `summary.previous`) return `undefined`. Mitigated in code using safe navigation operators (`??`).

---

#### 2.4 Notification Delivery
- **Overview:** Receives the finalized text payload and broadcasts the formatted SEO digest to the configured Slack destination.
- **Nodes Involved:** 
  - `Post digest to Slack`

- **Node Details:**
  - **Post digest to Slack**
    - *Type and Technical Role:* `n8n-nodes-base.slack` (Messaging Integration Node)
    - *Configuration:* Action: Post message, Select method: `channel`. Disables workflow links in message options.
    - *Key Expressions/Variables:* `={{ $json.text }}`
    - *Connections:* Input: `Build Slack message` | Output: None.
    - *Edge Cases/Failures:* Slack OAuth token expiration, insufficient bot scopes (`chat:write`), or invalid channel selection.

---

### 3. Summary Table

| Node Name | Node Type | Functional Role | Input Node(s) | Output Node(s) | Sticky Note |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `Overview` | `n8n-nodes-base.stickyNote` | Workflow documentation and usage guidelines. | None | None | ## Weekly SEO digest from Search Console to Slack<br><br>### How it works<br>Every Monday at 08:00 this workflow reads one Google Search Console property through GSC Wizard and posts a short digest to a Slack channel. It collects the clicks, impressions, CTR and average position of the last 28 days with settled data, compared with the 28 days before; the pages that lost the most clicks; and the search queries where a better position or CTR could bring the most extra clicks. A Code node turns the three reports into one Slack message.<br><br>It suits SEO teams and agencies who want a weekly check-in without opening a dashboard. Search Console data runs two to three days behind, so the period ends a few days before the run.<br><br>### Setup<br>1. Self-hosted n8n: install the community node **n8n-nodes-gsc-wizard** (tested with 0.1.3 on n8n 2.46) under Settings > Community Nodes. See docs.n8n.io/integrations/community-nodes/installation<br>2. In GSC Wizard (gscwizard.com, free trial), create an API key under Account > MCP API keys and add it as a **GSC Wizard API** credential on the three GSC Wizard nodes.<br>3. Connect a **Slack** credential and pick the channel in **Post digest to Slack**.<br>4. In **Settings**, set `siteUrl` to your property, for example `sc-domain:example.com`.<br><br>### Customization<br>Change `rows` in **Settings** for longer lists, the schedule in the trigger, or the message layout in **Build Slack message**. |
| `Schedule and settings` | `n8n-nodes-base.stickyNote` | Visual grouping for trigger and configuration variables. | None | None | ## Schedule and settings<br>Runs weekly. Settings holds the property and the number of rows per list. |
| `Collect Search Console data` | `n8n-nodes-base.stickyNote` | Visual grouping for GSC Wizard data collection operations. | None | None | ## Collect Search Console data<br>Three GSC Wizard reports for the same property. Each retries three times on rate limits. |
| `Build and send the digest` | `n8n-nodes-base.stickyNote` | Visual grouping for message compilation and Slack transmission. | None | None | ## Build and send the digest<br>Turns the reports into one message and posts it to your Slack channel. |
| `Every Monday at 08:00` | `n8n-nodes-base.scheduleTrigger` | Triggers the workflow execution weekly on Mondays. | None | `Settings` | ## Schedule and settings<br>Runs weekly. Settings holds the property and the number of rows per list. |
| `Settings` | `n8n-nodes-base.set` | Declares site URL and row limits. | `Every Monday at 08:00` | `Get performance summary` | ## Schedule and settings<br>Runs weekly. Settings holds the property and the number of rows per list. |
| `Get performance summary` | `n8n-nodes-gsc-wizard.gscWizard` | Fetches 28-day performance summary metrics. | `Settings` | `Find decaying pages` | ## Collect Search Console data<br>Three GSC Wizard reports for the same property. Each retries three times on rate limits. |
| `Find decaying pages` | `n8n-nodes-gsc-wizard.gscWizard` | Retrieves pages experiencing significant click loss. | `Get performance summary` | `Score query opportunities` | ## Collect Search Console data<br>Three GSC Wizard reports for the same property. Each retries three times on rate limits. |
| `Score query opportunities` | `n8n-nodes-gsc-wizard.gscWizard` | Identifies search queries with high traffic potential. | `Find decaying pages` | `Build Slack message` | ## Collect Search Console data<br>Three GSC Wizard reports for the same property. Each retries three times on rate limits. |
| `Build Slack message` | `n8n-nodes-base.code` | Compiles GSC reports into a single Slack-formatted text message. | `Score query opportunities` | `Post digest to Slack` | ## Build and send the digest<br>Turns the reports into one message and posts it to your Slack channel. |
| `Post digest to Slack` | `n8n-nodes-base.slack` | Broadcasts the final SEO digest to Slack. | `Build Slack message` | None | ## Build and send the digest<br>Turns the reports into one message and posts it to your Slack channel. |

---

### 4. Reproducing the Workflow from Scratch

1. **Install Community Node:** Ensure `n8n-nodes-gsc-wizard` is installed on your self-hosted n8n instance via **Settings > Community Nodes**.
2. **Create Schedule Trigger:**
   - Add a **Schedule Trigger** node named `Every Monday at 08:00`.
   - Set the trigger interval to **Weeks**, triggered on Monday at hour `8`.
3. **Configure Settings Node:**
   - Add an **Edit Fields (Set)** node named `Settings`.
   - Add a string assignment: Name: `siteUrl`, Value: `sc-domain:example.com` (replace with your domain).
   - Add a number assignment: Name: `rows`, Value: `10`.
4. **Configure Performance Summary Node:**
   - Add a **GSC Wizard** node named `Get performance summary`.
   - Set Resource to `Property` and Operation to `Get Summary`.
   - Set Site URL to expression: `={{ $('Settings').first().json.siteUrl }}`.
   - Enable **Retry On Fail** (3 max tries, wait 5000ms).
   - Configure credentials for **GSC Wizard API**.
5. **Configure Decaying Pages Node:**
   - Add a **GSC Wizard** node named `Find decaying pages`.
   - Set Resource to `Insight`, Operation to `Find Decaying Content`, and Sort By to `Clicks Lost`.
   - Set Limit to expression: `={{ $('Settings').first().json.rows }}`.
   - Set Site URL to expression: `={{ $('Settings').first().json.siteUrl }}`.
   - Enable **Always Output Data**, **Execute Once**, and **Retry On Fail**.
6. **Configure Query Opportunities Node:**
   - Add a **GSC Wizard** node named `Score query opportunities`.
   - Set Resource to `Insight` and Operation to `Score Opportunities`.
   - Set Limit to expression: `={{ $('Settings').first().json.rows }}`.
   - Set Site URL to expression: `={{ $('Settings').first().json.siteUrl }}`.
   - Enable **Always Output Data**, **Execute Once**, and **Retry On Fail**.
7. **Configure Data Compilation Code Node:**
   - Add a **Code** node named `Build Slack message`.
   - Paste the ES6 JavaScript aggregation logic provided in the reference configuration to process data arrays from `Settings`, `Get performance summary`, `Find decaying pages`, and `Score query opportunities`.
8. **Configure Slack Notification Node:**
   - Add a **Slack** node named `Post digest to Slack`.
   - Set Resource to `Message` and Operation to `Post`.
   - Set Text expression to: `={{ $json.text }}`.
   - Select your target Slack Channel ID via the resource selector.
   - Configure credentials for **Slack OAuth2 API**.
9. **Establish Connections:**
   - `Every Monday at 08:00` $\rightarrow$ `Settings`
   - `Settings` $\rightarrow$ `Get performance summary`
   - `Get performance summary` $\rightarrow$ `Find decaying pages`
   - `Find decaying pages` $\rightarrow$ `Score query opportunities`
   - `Score query opportunities` $\rightarrow$ `Build Slack message`
   - `Build Slack message` $\rightarrow$ `Post digest to Slack`

---

### 5. General Notes & Resources

| Note Content | Context or Link |
| :--- | :--- |
| Community Node Installation Documentation | [n8n Community Nodes Installation Guide](https://docs.n8n.io/integrations/community-nodes/installation) |
| GSC Wizard Platform & Free Trial | [GSC Wizard Official Website](https://gscwizard.com) |
| Tested Environment Specifications | Tested with `n8n-nodes-gsc-wizard` version `0.1.3` on n8n version `2.46.4` |
| Data Latency Constraints | Google Search Console data operates on a 2-to-3 day delay; reports reflect periods ending prior to execution date. |