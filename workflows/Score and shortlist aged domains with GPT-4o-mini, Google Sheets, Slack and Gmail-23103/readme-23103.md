Score and shortlist aged domains with GPT-4o-mini, Google Sheets, Slack and Gmail

https://n8nworkflows.xyz/workflows/score-and-shortlist-aged-domains-with-gpt-4o-mini--google-sheets--slack-and-gmail-23103


# Score and shortlist aged domains with GPT-4o-mini, Google Sheets, Slack and Gmail

### 1. Workflow Overview

This workflow automates the collection, evaluation, scoring, and shortlisting of aged domains. It operates either on demand via a manual trigger or automatically on a weekly schedule (every Monday at 9:00 AM). The pipeline collects data from either a target website inventory or a Google Sheets document, applies strict pre-filtering and rule-based metric scoring, conducts an AI-driven niche-fit and risk analysis using GPT-4o-mini, logs all results back to Google Sheets, and distributes a ranked shortlist to Slack and Gmail.

The architecture is divided into the following functional blocks:
- **1.1 Triggers & Configuration:** Initializes execution and establishes global project constraints, budgets, scoring thresholds, and delivery switches.
- **1.2 Domain Collection:** Determines the input data source and retrieves raw domain inventory either via web scraping/HTTP requests or from a Google Sheets tab.
- **1.3 Pre-filtering & Enrichment:** Cleans, filters against budget/age constraints, selects top candidates, and crawls individual domain detail pages for spam scores and backlink metrics.
- **1.4 Rule-Based Pre-Screening:** Calculates an initial 0–100 metric score based on historical and SEO signals, enforcing hard rejection rules and managing cost control limits for AI processing.
- **1.5 AI Fit Analysis:** Leverages OpenAI (`gpt-4o-mini`) with structured output parsing to evaluate domain-to-niche relevance, assign verdicts, and flag potential risks.
- **1.6 Scoring, Ranking & Persistence:** Merges rule-based and AI scores, ranks surviving domains, assigns status tiers (Shortlisted, Scored, Rejected), and writes comprehensive results to Google Sheets.
- **1.7 Reporting & Delivery:** Formats human-readable summaries and sends the final shortlisted report via Slack and/or Gmail based on user configuration.

---

### 2. Block-by-Block Analysis

#### 1.1 Triggers & Configuration
**Overview:** This block handles execution initiation (manual or scheduled) and centralizes all project variables, API limits, and delivery toggles in a single node.

**Nodes Involved:**
- Run Manually
- Weekly Schedule
- Config

**Node Details:**
- **Run Manually**
  - *Type:* `n8n-nodes-base.manualTrigger` (v1)
  - *Technical Role:* Entry point for manual executions.
  - *Configuration:* Default.
  - *Connections:* Input: None | Output: `Config`
  - *Edge Cases:* None.

- **Weekly Schedule**
  - *Type:* `n8n-nodes-base.scheduleTrigger` (v1.2)
  - *Technical Role:* Automated recurring trigger.
  - *Configuration:* Configured to run every Monday at 9:00 AM.
  - *Connections:* Input: None | Output: `Config`
  - *Edge Cases:* Server downtime during scheduled execution results in missed runs (non-queued by default).

- **Config**
  - *Type:* `n8n-nodes-base.set` (v3.4)
  - *Technical Role:* Sets global variables for data sources, URLs, API limits, project goals, and notification channels.
  - *Configuration:* Assigns string, number, and boolean variables including `dataSource`, `inventoryUrl`, `maxPages`, `aiLimit`, `sheetId`, `sheetName`, `projectGoal`, `targetNiche`, `maxPrice`, `minAge`, `maxSpam`, `topN`, `minScore`, `deliverSlack`, `slackChannelId`, `deliverEmail`, and `reportEmail`.
  - *Connections:* Input: `Run Manually`, `Weekly Schedule` | Output: `Use Website Data?`
  - *Edge Cases:* Missing placeholder values (e.g., `YOUR_GOOGLE_SHEET_ID`) will cause downstream nodes to fail.

---

#### 1.2 Domain Collection
**Overview:** Evaluates the selected data source parameter and routes the workflow either to web scraping infrastructure or a Google Sheets data reader.

**Nodes Involved:**
- Use Website Data?
- Build Page URLs
- Fetch Inventory Page
- Parse Listings
- Read Domains

**Node Details:**
- **Use Website Data?**
  - *Type:* `n8n-nodes-base.if` (v2.2)
  - *Technical Role:* Conditional router based on `dataSource` configuration value.
  - *Configuration:* Checks if `{{ $('Config').first().json.dataSource }}` equals `"website"`.
  - *Connections:* Input: `Config` | Output: True branch to `Build Page URLs`, False branch to `Read Domains`
  - *Edge Cases:* Typo in `dataSource` string routes to incorrect branch.

- **Build Page URLs**
  - *Type:* `n8n-nodes-base.code` (v2)
  - *Technical Role:* Generates an array of paginated URLs to crawl based on `maxPages` and `inventoryUrl`.
  - *Configuration:* Custom JavaScript validating URL schema and building pagination query parameters.
  - *Key Expressions:* `={{ $('Config').first().json.inventoryUrl }}`
  - *Connections:* Input: `Use Website Data?` | Output: `Fetch Inventory Page`
  - *Edge Cases:* Throws error if `inventoryUrl` is invalid or missing.

- **Fetch Inventory Page**
  - *Type:* `n8n-nodes-base.httpRequest` (v4.2)
  - *Technical Role:* Fetches inventory web pages via HTTP GET with custom headers and rate-limiting batching.
  - *Configuration:* URL set via expression; 30-second timeout; batch size of 1 with 1500ms interval; text response format; custom User-Agent and Accept headers. Retries enabled (max 2 tries, 2000ms wait).
  - *Key Expressions:* `={{ $json.url }}`
  - *Connections:* Input: `Build Page URLs` | Output: `Parse Listings`
  - *Edge Cases:* Target site blocking via anti-bot or HTTP 4xx/5xx errors. Handled by `continueRegularOutput` error handling.

- **Parse Listings**
  - *Type:* `n8n-nodes-base.code` (v2)
  - *Technical Role:* Parses incoming HTML text or JSON responses to extract clean domain inventory records.
  - *Configuration:* Custom JS parsing script mapping DOM elements or JSON keys to standardized schema fields (Domain, Code, Price, Age, DA, PA, DR, Referring Domains, Google Indexed, Link).
  - *Connections:* Input: `Fetch Inventory Page` | Output: `Pre-filter Candidates`
  - *Edge Cases:* Website layout changes break HTML regex parsing, throwing a descriptive extraction error.

- **Read Domains**
  - *Type:* `n8n-nodes-base.googleSheets` (v4.5)
  - *Technical Role:* Reads pre-existing domain listings from an alternative Google Sheets tab source.
  - *Configuration:* Uses document ID and sheet name expressions from the Config node.
  - *Key Expressions:* `={{ $('Config').first().json.sheetId }}`, `={{ $('Config').first().json.sheetName }}`
  - *Connections:* Input: `Use Website Data?` | Output: `Pre-screen`
  - *Edge Cases:* Auth token expiration, missing sheet name, or incorrect column mappings.

---

#### 1.3 Pre-filtering & Enrichment
**Overview:** Filters raw scraped listings against budget and age constraints, limits candidate volume, and crawls individual domain detail pages for deep SEO signals.

**Nodes Involved:**
- Pre-filter Candidates
- Keep Top 10 Candidates
- Fetch Detail Pages

**Node Details:**
- **Pre-filter Candidates**
  - *Type:* `n8n-nodes-base.code` (v2)
  - *Technical Role:* Filters out domains exceeding budget (`maxPrice`) or falling below minimum age (`minAge`), sorting survivors by authority strength.
  - *Configuration:* Custom JavaScript filtering logic.
  - *Connections:* Input: `Parse Listings` | Output: `Keep Top 10 Candidates`
  - *Edge Cases:* Throws an error if zero domains meet criteria.

- **Keep Top 10 Candidates**
  - *Type:* `n8n-nodes-base.limit` (v1)
  - *Technical Role:* Restricts payload size to optimize downstream HTTP request volume.
  - *Configuration:* Maximum items set to `10`.
  - *Connections:* Input: `Pre-filter Candidates` | Output: `Fetch Detail Pages`
  - *Edge Cases:* Limits execution depth (can be adjusted if broader intake is required).

- **Fetch Detail Pages**
  - *Type:* `n8n-nodes-base.code` (v2)
  - *Technical Role:* Crawls individual domain detail pages to extract spam scores, live backlinks, and trust flow metrics.
  - *Configuration:* Uses internal `this.helpers.httpRequest` wrapper with a 1500ms delay between requests to prevent rate limiting.
  - *Connections:* Input: `Keep Top 10 Candidates` | Output: `Pre-screen`
  - *Edge Cases:* Target detail pages returning 404 or connection timeouts; handled gracefully via try/catch blocks tagging `Detail Status`.

---

#### 1.4 Rule-Based Pre-Screening
**Overview:** Evaluates domain metrics against hard rejection rules and calculates an initial 0–100 metric score, filtering out low-quality candidates before costly AI processing.

**Nodes Involved:**
- Pre-screen
- Passed Pre-screen?

**Node Details:**
- **Pre-screen**
  - *Type:* `n8n-nodes-base.code` (v2)
  - *Technical Role:* Applies hard business rules (spam, budget, age) and computes a weighted rule-based score (`ruleScore`). Enforces `aiLimit` cost control.
  - *Configuration:* Custom scoring algorithm calculating points across age, authority, referring domains, spam score, traffic, keywords, price efficiency, and indexation status.
  - *Connections:* Input: `Fetch Detail Pages` (or `Read Domains`) | Output: `Passed Pre-screen?`
  - *Edge Cases:* Missing optional metrics (e.g., organic traffic) adjust available points dynamically without failing execution.

- **Passed Pre-screen?**
  - *Type:* `n8n-nodes-base.if` (v2.2)
  - *Technical Role:* Separates domains that passed rule-checks from those flagged as rejected.
  - *Configuration:* Evaluates `{{ $json.rejected }}` (boolean equals false).
  - *Connections:* Input: `Pre-screen` | Output: True branch to `AI Fit Analysis`, False branch to `Combine Results` (index 1)
  - *Edge Cases:* None.

---

#### 1.5 AI Fit Analysis
**Overview:** Sends qualified domains to an OpenAI large language model to evaluate niche relevance, project alignment, and risk factors using a strict structured schema.

**Nodes Involved:**
- AI Fit Analysis
- OpenAI Chat Model
- Structured Output Parser

**Node Details:**
- **AI Fit Analysis**
  - *Type:* `@n8n/n8n-nodes-langchain.chainLlm` (v1.5)
  - *Technical Role:* LangChain LLM chain node orchestrating the prompt evaluation for each domain.
  - *Configuration:* Prompt defines evaluation weights (40% niche/goal, 30% backlink/history, 20% risk/spam, 10% value). Enforces strict JSON output rules.
  - *Key Expressions:* References `projectGoal`, `targetNiche`, `maxPrice`, and individual domain properties.
  - *Connections:* Input: `Passed Pre-screen?` (True), `OpenAI Chat Model` (AI Model), `Structured Output Parser` (AI Parser) | Output: `Combine Results`
  - *Edge Cases:* API rate limits, token limits, or malformed model outputs (mitigated by the Structured Output Parser).

- **OpenAI Chat Model**
  - *Type:* `@n8n/n8n-nodes-langchain.lmChatOpenAi` (v1.2)
  - *Technical Role:* Provides the underlying chat completion model for the AI chain.
  - *Configuration:* Model set to `gpt-4o-mini`, temperature set to `0.2`.
  - *Credentials:* OpenAI API credential required.
  - *Connections:* Output linked to `AI Fit Analysis` (ai_languageModel).
  - *Edge Cases:* Authentication failures or quota exhaustion.

- **Structured Output Parser**
  - *Type:* `@n8n/n8n-nodes-langchain.outputParserStructured` (v1.2)
  - *Technical Role:* Ensures LLM output strictly matches the required JSON schema (`domain`, `code`, `fit_score`, `verdict`, `niche_fit`, `risk_flags`, `reasoning`).
  - *Configuration:* JSON schema example defined in node parameters.
  - *Connections:* Output linked to `AI Fit Analysis` (ai_outputParser).
  - *Edge Cases:* Schema validation errors if the model deviates from expected types.

---

#### 1.6 Scoring, Ranking & Persistence
**Overview:** Merges AI evaluation outputs with pre-screened records, calculates a blended final score, ranks candidates, and persists all records to Google Sheets.

**Nodes Involved:**
- Combine Results
- Score & Rank
- Write Results to Sheet

**Node Details:**
- **Combine Results**
  - *Type:* `n8n-nodes-base.merge` (v3)
  - *Technical Role:* Combines items from both branches of the `Passed Pre-screen?` conditional node back into a unified data stream.
  - *Configuration:* Default merge settings.
  - *Connections:* Input: `AI Fit Analysis` and `Passed Pre-screen?` (False branch) | Output: `Score & Rank`
  - *Edge Cases:* Mismatched item ordering (handled by code-based ID mapping in the next node).

- **Score & Rank**
  - *Type:* `n8n-nodes-base.code` (v2)
  - *Technical Role:* Blends metric scores (40%) and AI fit scores (60%), assigns ranks, and categorizes status into Shortlisted, Scored, or Rejected.
  - *Configuration:* Custom JavaScript aggregation and sorting script.
  - *Connections:* Input: `Combine Results` | Output: `Write Results to Sheet`, `Build Report`
  - *Edge Cases:* Missing AI output mappings default to metric-only scoring.

- **Write Results to Sheet**
  - *Type:* `n8n-nodes-base.googleSheets` (v4.5)
  - *Technical Role:* Appends or updates domain evaluation records in the designated Google Sheets tab.
  - *Configuration:* Operation: `appendOrUpdate`. Matching column: `Code`. Maps all domain metrics, scores, verdicts, and timestamps.
  - *Key Expressions:* `={{ $json.code }}`, `={{ $json.finalScore }}`, `={{ $json.status }}` (among others).
  - *Connections:* Input: `Score & Rank` | Output: None (Terminal node for persistence)
  - *Edge Cases:* Sheet header mismatch or API rate limits during bulk writes.

---

#### 1.7 Reporting & Delivery
**Overview:** Compiles shortlisted domain data into formatted Slack messages and HTML email reports, distributing them based on user configuration switches.

**Nodes Involved:**
- Build Report
- Send to Slack?
- Send by Email?
- Post Shortlist to Slack
- Email Shortlist

**Node Details:**
- **Build Report**
  - *Type:* `n8n-nodes-base.code` (v2)
  - *Technical Role:* Generates formatted Markdown text for Slack and styled HTML tables for email reporting.
  - *Configuration:* Custom JavaScript string builder incorporating summaries, shortlists, disclaimers, and HTML templates.
  - *Connections:* Input: `Score & Rank` | Output: `Send to Slack?`, `Send by Email?`
  - *Edge Cases:* Empty shortlists generate a "No domains met the shortlist threshold" notification message.

- **Send to Slack?**
  - *Type:* `n8n-nodes-base.if` (v2.2)
  - *Technical Role:* Conditional gate controlling whether the Slack notification is dispatched.
  - *Configuration:* Evaluates `{{ $('Config').first().json.deliverSlack }}` (boolean equals true).
  - *Connections:* Input: `Build Report` | Output: True branch to `Post Shortlist to Slack`
  - *Edge Cases:* None.

- **Send by Email?**
  - *Type:* `n8n-nodes-base.if` (v2.2)
  - *Technical Role:* Conditional gate controlling whether the Gmail report is dispatched.
  - *Configuration:* Evaluates `{{ $('Config').first().json.deliverEmail }}` (boolean equals true).
  - *Connections:* Input: `Build Report` | Output: True branch to `Email Shortlist`
  - *Edge Cases:* None.

- **Post Shortlist to Slack**
  - *Type:* `n8n-nodes-base.slack` (v2.3)
  - *Technical Role:* Posts formatted markdown message to a specified Slack channel.
  - *Configuration:* Resource: Message. Operation: Post. Channel ID and text configured via expressions.
  - *Key Expressions:* `={{ $json.slackText }}`, `={{ $('Config').first().json.slackChannelId }}`
  - *Credentials:* Slack API credential required.
  - *Connections:* Input: `Send to Slack?` | Output: None (Terminal node)
  - *Edge Cases:* Invalid channel ID or missing bot scope permissions (`chat:write`).

- **Email Shortlist**
  - *Type:* `n8n-nodes-base.gmail` (v2.1)
  - *Technical Role:* Sends HTML-formatted domain shortlist report via Gmail.
  - *Configuration:* Operation: Send. Recipient, subject, and HTML message body configured via expressions. Attribution appending disabled.
  - *Key Expressions:* `={{ $('Config').first().json.reportEmail }}`, `={{ $json.emailSubject }}`, `={{ $json.emailHtml }}`
  - *Credentials:* Gmail OAuth2 credential required.
  - *Connections:* Input: `Send by Email?` | Output: None (Terminal node)
  - *Edge Cases:* OAuth token revocation or recipient address errors.

---

### 3. Summary Table

| Node Name | Node Type | Functional Role | Input Node(s) | Output Node(s) | Sticky Note |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Run Manually | `manualTrigger` | Manual execution trigger | None | Config | 1 · Triggers & config |
| Weekly Schedule | `scheduleTrigger` | Weekly recurring trigger | None | Config | 1 · Triggers & config |
| Config | `set` | Global project & config variables | Run Manually, Weekly Schedule | Use Website Data? | Set up Config first<br>1 · Triggers & config |
| Use Website Data? | `if` | Conditional data source router | Config | Build Page URLs, Read Domains | 2 · Collect the domains |
| Build Page URLs | `code` | Generates paginated crawl URLs | Use Website Data? | Fetch Inventory Page | 2 · Collect the domains |
| Fetch Inventory Page | `httpRequest` | HTTP request to fetch raw listings | Build Page URLs | Parse Listings | 2 · Collect the domains |
| Parse Listings | `code` | Extracts structured listings from HTML/JSON | Fetch Inventory Page | Pre-filter Candidates | 2 · Collect the domains |
| Read Domains | `googleSheets` | Reads domains from Google Sheets | Use Website Data? | Pre-screen | 2 · Collect the domains |
| Pre-filter Candidates | `code` | Filters raw list by budget and age | Parse Listings | Keep Top 10 Candidates | 3 · Pre-filter & detail pages |
| Keep Top 10 Candidates | `limit` | Limits volume to top 10 candidates | Pre-filter Candidates | Fetch Detail Pages | 3 · Pre-filter & detail pages |
| Fetch Detail Pages | `code` | Crawls detail pages for spam/backlinks | Keep Top 10 Candidates | Pre-screen | 3 · Pre-filter & detail pages |
| Pre-screen | `code` | Applies hard rules & metric score | Fetch Detail Pages, Read Domains | Passed Pre-screen? | 4 · Pre-screen |
| Passed Pre-screen? | `if` | Routes domains to AI review or merge | Pre-screen | AI Fit Analysis, Combine Results | 4 · Pre-screen |
| AI Fit Analysis | `chainLlm` | LLM chain for niche fit analysis | Passed Pre-screen?, OpenAI Chat Model, Structured Output Parser | Combine Results | 5 · AI fit analysis |
| OpenAI Chat Model | `lmChatOpenAi` | LLM model (gpt-4o-mini) provider | None | AI Fit Analysis | 5 · AI fit analysis |
| Structured Output Parser | `outputParserStructured`| Enforces JSON schema for LLM | None | AI Fit Analysis | 5 · AI fit analysis |
| Combine Results | `merge` | Merges AI-analyzed and skipped items | AI Fit Analysis, Passed Pre-screen? | Score & Rank | 6 · Rank & save |
| Score & Rank | `code` | Blends scores, ranks & sets statuses | Combine Results | Write Results to Sheet, Build Report | 6 · Rank & save |
| Write Results to Sheet | `googleSheets` | Logs all records to Google Sheets | Score & Rank | None | 6 · Rank & save |
| Build Report | `code` | Formats Slack markdown & HTML email | Score & Rank | Send to Slack?, Send by Email? | 6 · Rank & save |
| Send to Slack? | `if` | Conditional Slack delivery gate | Build Report | Post Shortlist to Slack | 7 · Deliver the shortlist |
| Send by Email? | `if` | Conditional email delivery gate | Build Report | Email Shortlist | 7 · Deliver the shortlist |
| Post Shortlist to Slack | `slack` | Posts shortlist message to Slack | Send to Slack? | None | 7 · Deliver the shortlist |
| Email Shortlist | `gmail` | Sends HTML shortlist email via Gmail | Send by Email? | None | 7 · Deliver the shortlist |

---

### 4. Reproducing the Workflow from Scratch

Follow these step-by-step instructions to rebuild the workflow manually in n8n:

1. **Create Trigger Nodes:**
   - Add a **Manual Trigger** node (`n8n-nodes-base.manualTrigger`).
   - Add a **Schedule Trigger** node (`n8n-nodes-base.scheduleTrigger`) and set the interval to Weekly on Mondays at 9:00 AM.

2. **Create Configuration Node:**
   - Add a **Set** node (`n8n-nodes-base.set`) named `Config`.
   - Configure assignments for: `dataSource` (`website`), `inventoryUrl`, `pageParam` (`page`), `maxPages` (`3`), `aiLimit` (`40`), `sheetId`, `sheetName` (`Domains`), `projectGoal`, `targetNiche`, `maxPrice` (`1500`), `minAge` (`3`), `maxSpam` (`20`), `topN` (`5`), `minScore` (`60`), `deliverSlack` (`true`), `slackChannelId`, `deliverEmail` (`true`), and `reportEmail`.
   - Connect both `Run Manually` and `Weekly Schedule` to `Config`.

3. **Set Up Data Collection Branch:**
   - Add an **If** node (`n8n-nodes-base.if`) named `Use Website Data?`. Set condition: `{{ $('Config').first().json.dataSource }}` equals `website`. Connect `Config` output here.
   - **Website Path:**
     - Add a **Code** node named `Build Page URLs` (connected to the True branch of `Use Website Data?`). Paste JS pagination loop.
     - Add an **HTTP Request** node named `Fetch Inventory Page`. Set URL to `={{ $json.url }}`, method GET, timeout 30000ms, batching (batchSize: 1, batchInterval: 1500ms).
     - Add a **Code** node named `Parse Listings` to parse HTML/JSON cards into structured domain objects.
     - Add a **Code** node named `Pre-filter Candidates` to filter by budget/age.
     - Add a **Limit** node named `Keep Top 10 Candidates` with max items set to `10`.
     - Add a **Code** node named `Fetch Detail Pages` to scrape individual domain metrics.
   - **Google Sheets Path:**
     - Add a **Google Sheets** node named `Read Domains` (connected to the False branch of `Use Website Data?`). Set document ID and sheet name expressions pointing to `Config`.

4. **Set Up Pre-Screening & AI Evaluation:**
   - Add a **Code** node named `Pre-screen` (accepting input from either `Fetch Detail Pages` or `Read Domains`). Implements hard rules and metric scoring.
   - Add an **If** node named `Passed Pre-screen?` checking `{{ $json.rejected }}` equals `false`.
   - **AI Chain Setup:**
     - Add a **Basic LLM Chain** node (`@n8n/n8n-nodes-langchain.chainLlm`) named `AI Fit Analysis`.
     - Add an **OpenAI Chat Model** node (`@n8n/n8n-nodes-langchain.lmChatOpenAi`), select model `gpt-4o-mini`, temperature `0.2`, and configure OpenAI API credentials. Connect to `AI Fit Analysis` via `ai_languageModel`.
     - Add a **Structured Output Parser** node (`@n8n/n8n-nodes-langchain.outputParserStructured`), define the required JSON schema (`domain`, `code`, `fit_score`, `verdict`, `niche_fit`, `risk_flags`, `reasoning`). Connect to `AI Fit Analysis` via `ai_outputParser`.
     - Connect the True branch of `Passed Pre-screen?` to `AI Fit Analysis`.

5. **Set Up Scoring, Ranking & Persistence:**
   - Add a **Merge** node (`n8n-nodes-base.merge`) named `Combine Results`. Connect input 1 from `AI Fit Analysis` and input 2 from the False branch of `Passed Pre-screen?`.
   - Add a **Code** node named `Score & Rank` to blend scores (40% metrics, 60% AI), assign ranks, and set statuses.
   - Add a **Google Sheets** node named `Write Results to Sheet`. Set operation to `appendOrUpdate`, matching column to `Code`, and map all domain properties.

6. **Set Up Reporting & Delivery:**
   - Add a **Code** node named `Build Report` to generate Slack markdown and HTML email bodies.
   - Add two **If** nodes: `Send to Slack?` (checking `deliverSlack`) and `Send by Email?` (checking `deliverEmail`).
   - **Slack Delivery:**
     - Add a **Slack** node (`n8n-nodes-base.slack`) named `Post Shortlist to Slack`. Configure channel ID and message expression (`={{ $json.slackText }}`). Set required Slack API credentials.
   - **Email Delivery:**
     - Add a **Gmail** node (`n8n-nodes-base.gmail`) named `Email Shortlist`. Configure recipient, subject, and HTML message body expressions. Set required Gmail OAuth2 credentials.

---

### 5. General Notes & Resources

| Note Content | Context or Link |
| :--- | :--- |
| Video walkthrough | [YouTube Video: Q9fLGeSLBAc](https://www.youtube.com/watch?v=Q9fLGeSLBAc) |
| Screening disclaimer | Scores are a screening aid, not a guarantee of traffic or rankings. Review each domain's history and backlinks before buying. |