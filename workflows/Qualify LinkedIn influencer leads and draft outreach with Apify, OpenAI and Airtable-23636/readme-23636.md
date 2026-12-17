Qualify LinkedIn influencer leads and draft outreach with Apify, OpenAI and Airtable

https://n8nworkflows.xyz/workflows/qualify-linkedin-influencer-leads-and-draft-outreach-with-apify--openai-and-airtable-23636


# Qualify LinkedIn influencer leads and draft outreach with Apify, OpenAI and Airtable

### 1. Workflow Overview

This workflow automates the identification, qualification, enrichment, and outreach drafting for LinkedIn leads who engage with relevant posts by industry influencers. It operates on two distinct schedules: a daily ingestion sequence at 8:00 AM and a recurring qualification and drafting sequence every 2 hours. 

The execution logic divides into functional blocks:
- **1.1 Initialization & Configuration:** Receives triggers, establishes global operating parameters, and branches execution flows.
- **1.2 Influencer Ingestion & Post Retrieval:** Queries Airtable for active influencer profiles and scrapes their recent LinkedIn activity via Apify.
- **1.3 Post Filtering & Comment/Reaction Analysis:** Evaluates posts against business topics using OpenAI, then evaluates user engagement (comments and reactions) to isolate high-intent prospects.
- **1.4 Lead Creation & Deduplication:** Cleans user headlines, compares records against existing Airtable entries, and stores new prospects with the status `New`.
- **1.5 ICP Scoring & Validation:** Retrieves uncalibrated leads, scrapes profile details, and scores them against ideal customer parameters using OpenAI.
- **1.6 Email Discovery & Outreach Generation:** Queries email providers (Icypeas) for verified work emails, segments leads into `Qualified` or `Disqualified`, and crafts tailored outreach drafts using OpenAI.

---

### 2. Block-by-Block Analysis

#### 2.1 Initialization & Configuration
- **Overview:** Acts as the entry point for the workflow, standardizing system configurations and routing execution based on the active trigger.
- **Nodes Involved:** `Capture Daily at 8 AM`, `Qualify Every 2 Hours`, `Settings`, `Capture Run?`
- **Node Details:**
  - **Capture Daily at 8 AM**
    - *Type/Role:* `n8n-nodes-base.scheduleTrigger` (Trigger)
    - *Configuration:* Scheduled to fire daily at hour 8.
    - *Connections:* Output connects to `Settings`.
  - **Qualify Every 2 Hours**
    - *Type/Role:* `n8n-nodes-base.scheduleTrigger` (Trigger)
    - *Configuration:* Scheduled to fire every 2 hours.
    - *Connections:* Output connects to `Settings`.
  - **Settings**
    - *Type/Role:* `n8n-nodes-base.set` (Data Transformation)
    - *Configuration:* Establishes global configuration parameters including topic definitions, ICP descriptions, score thresholds, run limits, and outreach messaging variables.
    - *Connections:* Input from both schedule triggers; output connects to `Capture Run?`.
  - **Capture Run?**
    - *Type/Role:* `n8n-nodes-base.if` (Flow Control)
    - *Configuration:* Evaluates whether the execution was initiated by the daily capture trigger (`Capture Daily at 8 AM`).
    - *Connections:* Input from `Settings`; true branch routes to `Get Active Influencers`, false branch routes to `Get New Leads`.

#### 2.2 Influencer Ingestion & Post Retrieval
- **Overview:** Pulls active influencer URLs from Airtable and triggers an Apify actor to scrape their posts published within the last 24 hours.
- **Nodes Involved:** `Get Active Influencers`, `Bundle Influencer URLs`, `Scrape Influencer Posts`
- **Node Details:**
  - **Get Active Influencers**
    - *Type/Role:* `n8n-nodes-base.airtable` (Integration)
    - *Configuration:* Searches the Airtable base using the formula `{Active} = 1`. Maximum 3 retries on failure.
    - *Connections:* Input from `Capture Run?`; output connects to `Bundle Influencer URLs`.
  - **Bundle Influencer URLs**
    - *Type/Role:* `n8n-nodes-base.code` (Data Transformation)
    - *Configuration:* Aggregates unique influencer profile URLs into an array and establishes a timestamp window (`sinceDate`) 24 hours in the past.
    - *Connections:* Input from `Get Active Influencers`; output connects to `Scrape Influencer Posts`.
  - **Scrape Influencer Posts**
    - *Type/Role:* `n8n-nodes-base.httpRequest` (Integration)
    - *Configuration:* Calls the Apify API (`harvestapi~linkedin-profile-posts`) via POST using Generic HTTP Header Authentication (`Bearer <token>`). Sets a 320-second timeout.
    - *Connections:* Input from `Bundle Influencer URLs`; output connects to `Filter Posts by Topic (OpenAI)`.

#### 2.3 Post Filtering & Comment/Reaction Analysis
- **Overview:** Classifies scraped posts using OpenAI for business relevance, filters out noise, and harvests comments and reactions from valid posts to score buying intent.
- **Nodes Involved:** `Filter Posts by Topic (OpenAI)`, `Attach Verdict to Post`, `Keep Relevant Posts`, `Bundle Post URLs`, `Scrape Post Comments`, `Prepare Comments for AI`, `Any Comments to Score?`, `Score Comment Intent (OpenAI)`, `Attach Comment Verdict`, `Collect Passing Commenters`, `Any Relevant Posts?`, `Split Posts One by One`, `Scrape Post Reactions`, `Merge Commenters and Reactors`
- **Node Details:**
  - **Filter Posts by Topic (OpenAI)**
    - *Type/Role:* `@n8n/n8n-nodes-langchain.openAi` (AI / LLM)
    - *Configuration:* Uses model `gpt-4o-mini` with temperature 0. Enforces JSON output format based on system instructions and topic criteria.
    - *Connections:* Input from `Scrape Influencer Posts`; output connects to `Attach Verdict to Post`.
  - **Attach Verdict to Post**
    - *Type/Role:* `n8n-nodes-base.code` (Data Transformation)
    - *Configuration:* Recursively inspects AI responses to extract relevance flags, merging them with original post payloads.
    - *Connections:* Input from `Filter Posts by Topic (OpenAI)`; output connects to `Keep Relevant Posts`.
  - **Keep Relevant Posts**
    - *Type/Role:* `n8n-nodes-base.filter` (Flow Control)
    - *Configuration:* Filters items to retain only those where `is_relevant` is true and `postUrl` is not empty.
    - *Connections:* Input from `Attach Verdict to Post`; output connects to `Bundle Post URLs`.
  - **Bundle Post URLs**
    - *Type/Role:* `n8n-nodes-base.aggregate` (Data Transformation)
    - *Configuration:* Consolidates relevant post URLs into an array named `postUrls`.
    - *Connections:* Input from `Keep Relevant Posts`; output connects to `Scrape Post Comments`.
  - **Scrape Post Comments**
    - *Type/Role:* `n8n-nodes-base.httpRequest` (Integration)
    - *Configuration:* Calls Apify (`harvestapi~linkedin-post-comments`) via POST using Header Authentication.
    - *Connections:* Input from `Bundle Post URLs`; output connects to `Prepare Comments for AI`.
  - **Prepare Comments for AI**
    - *Type/Role:* `n8n-nodes-base.code` (Data Transformation)
    - *Configuration:* Pairs comments with corresponding post texts while filtering out self-replies by the post author.
    - *Connections:* Input from `Scrape Post Comments`; output connects to `Any Comments to Score?`.
  - **Any Comments to Score?**
    - *Type/Role:* `n8n-nodes-base.if` (Flow Control)
    - *Configuration:* Evaluates whether any comments were flagged for AI processing (`hasComment` equals true).
    - *Connections:* Input from `Prepare Comments for AI`; true branch connects to `Score Comment Intent (OpenAI)`, false branch connects to `Collect Passing Commenters`.
  - **Score Comment Intent (OpenAI)**
    - *Type/Role:* `@n8n/n8n-nodes-langchain.openAi` (AI / LLM)
    - *Configuration:* Uses model `gpt-4o-mini` with temperature 0 to score comment buying intent between 0.0 and 1.0.
    - *Connections:* Input from `Any Comments to Score?`; output connects to `Attach Comment Verdict`.
  - **Attach Comment Verdict**
    - *Type/Role:* `n8n-nodes-base.code` (Data Transformation)
    - *Configuration:* Normalizes intent scores and calculates passing thresholds against settings.
    - *Connections:* Input from `Score Comment Intent (OpenAI)`; output connects to `Collect Passing Commenters`.
  - **Collect Passing Commenters**
    - *Type/Role:* `n8n-nodes-base.code` (Data Transformation)
    - *Configuration:* Deduplicates commenters based on canonical profile URLs, retaining the highest scoring instance per user.
    - *Connections:* Input from `Attach Comment Verdict` and `Any Comments to Score?`; output connects to `Any Relevant Posts?`.
  - **Any Relevant Posts?**
    - *Type/Role:* `n8n-nodes-base.if` (Flow Control)
    - *Configuration:* Checks if `postUrls` array length is greater than 0.
    - *Connections:* Input from `Collect Passing Commenters`; true branch connects to `Split Posts One by One`.
  - **Split Posts One by One**
    - *Type/Role:* `n8n-nodes-base.splitOut` (Data Transformation)
    - *Configuration:* Iterates through individual items in the `postUrls` array.
    - *Connections:* Input from `Any Relevant Posts?`; output connects to `Scrape Post Reactions`.
  - **Scrape Post Reactions**
    - *Type/Role:* `n8n-nodes-base.httpRequest` (Integration)
    - *Configuration:* Calls Apify (`harvestapi~linkedin-post-reactions`) via POST with Header Authentication to retrieve post reactors.
    - *Connections:* Input from `Split Posts One by One`; output connects to `Merge Commenters and Reactors`.
  - **Merge Commenters and Reactors**
    - *Type/Role:* `n8n-nodes-base.code` (Data Transformation)
    - *Configuration:* Combines passing commenters with post reactors into a uniform data structure.
    - *Connections:* Input from `Scrape Post Reactions`; output connects to `Remove Duplicate People`.

#### 2.4 Lead Creation & Deduplication
- **Overview:** Eliminates duplicate profiles, filters out irrelevant job titles (e.g., students, interns, recruiters), checks against existing Airtable records, and creates new lead entries.
- **Nodes Involved:** `Remove Duplicate People`, `Drop Junk Headlines`, `Get Existing Leads`, `Net-New Leads Only`, `Create Lead`
- **Node Details:**
  - **Remove Duplicate People**
    - *Type/Role:* `n8n-nodes-base.removeDuplicates` (Data Transformation)
    - *Configuration:* Compares records using the field selector `actor.linkedinUrl`.
    - *Connections:* Input from `Merge Commenters and Reactors`; output connects to `Drop Junk Headlines`.
  - **Drop Junk Headlines**
    - *Type/Role:* `n8n-nodes-base.filter` (Flow Control)
    - *Configuration:* Filters out records containing terms like students, interns, recruiters, or job-seeking keywords in professional headlines.
    - *Connections:* Input from `Remove Duplicate People`; output connects to `Get Existing Leads`.
  - **Get Existing Leads**
    - *Type/Role:* `n8n-nodes-base.airtable` (Integration)
    - *Configuration:* Searches the Airtable Leads table, returning only the `LinkedIn URL` field to optimize payload size.
    - *Connections:* Input from `Drop Junk Headlines`; output connects to `Net-New Leads Only`.
  - **Net-New Leads Only**
    - *Type/Role:* `n8n-nodes-base.code` (Data Transformation)
    - *Configuration:* Compares scraped prospects against existing records using normalized URL keys to prevent duplicates.
    - *Connections:* Input from `Get Existing Leads`; output connects to `Create Lead`.
  - **Create Lead**
    - *Type/Role:* `n8n-nodes-base.airtable` (Integration)
    - *Configuration:* Creates new records in Airtable with status `New`, mapping signal metadata, post context, and comment text.
    - *Connections:* Input from `Net-New Leads Only`.

#### 2.5 ICP Scoring & Validation
- **Overview:** Retrieves new leads from Airtable in batches, scrapes their complete LinkedIn profiles using Apify, and scores them against the configured Ideal Customer Profile (ICP) using OpenAI.
- **Nodes Involved:** `Get New Leads`, `Bundle Profile URLs`, `Scrape Profiles`, `Profiles With Data`, `Score Lead Against ICP (OpenAI)`, `Attach Score to Lead`, `Score Meets Threshold?`
- **Node Details:**
  - **Get New Leads**
    - *Type/Role:* `n8n-nodes-base.airtable` (Integration)
    - *Configuration:* Searches records where `{Status} = 'New'`, limited by the `leads_per_run` setting.
    - *Connections:* Input from `Capture Run?`; output connects to `Bundle Profile URLs`.
  - **Bundle Profile URLs**
    - *Type/Role:* `n8n-nodes-base.code` (Data Transformation)
    - *Configuration:* Aggregates LinkedIn URLs from retrieved Airtable records into a target array.
    - *Connections:* Input from `Get New Leads`; output connects to `Scrape Profiles`.
  - **Scrape Profiles**
    - *Type/Role:* `n8n-nodes-base.httpRequest` (Integration)
    - *Configuration:* Calls Apify (`harvestapi~linkedin-profile-scraper`) via POST using Header Authentication.
    - *Connections:* Input from `Bundle Profile URLs`; output connects to `Profiles With Data`.
  - **Profiles With Data**
    - *Type/Role:* `n8n-nodes-base.filter` (Flow Control)
    - *Configuration:* Ensures profiles contain valid identifiers or URLs before proceeding.
    - *Connections:* Input from `Scrape Profiles`; output connects to `Score Lead Against ICP (OpenAI)`.
  - **Score Lead Against ICP (OpenAI)**
    - *Type/Role:* `@n8n/n8n-nodes-langchain.openAi` (AI / LLM)
    - *Configuration:* Uses model `gpt-4o-mini` with temperature 0 to score profiles between 0 and 1 against the configured ICP description.
    - *Connections:* Input from `Profiles With Data`; output connects to `Attach Score to Lead`.
  - **Attach Score to Lead**
    - *Type/Role:* `n8n-nodes-base.code` (Data Transformation)
    - *Configuration:* Parses AI scores, extracts clean names and company names, and aligns profile data with original Airtable record IDs.
    - *Connections:* Input from `Score Lead Against ICP (OpenAI)`; output connects to `Score Meets Threshold?`.
  - **Score Meets Threshold?**
    - *Type/Role:* `n8n-nodes-base.if` (Flow Control)
    - *Configuration:* Evaluates if `score` is greater than or equal to the `score_threshold` setting value.
    - *Connections:* Input from `Attach Score to Lead`; true branch connects to `Launch Email Search (Icypeas)`, false branch connects to `Mark Disqualified`.

#### 2.6 Email Discovery & Outreach Generation
- **Overview:** Finds email addresses for qualified leads via Icypeas, processes results, updates Airtable statuses, and generates personalized outreach email drafts with OpenAI.
- **Nodes Involved:** `Launch Email Search (Icypeas)`, `Wait for Icypeas`, `Read Email Result (Icypeas)`, `Build Qualified Update`, `Mark Qualified`, `Mark Disqualified`, `Plan Outreach Draft`, `Write Outreach Draft (OpenAI)`, `Parse Outreach Draft`, `Save Outreach Draft`
- **Node Details:**
  - **Launch Email Search (Icypeas)**
    - *Type/Role:* `n8n-nodes-base.httpRequest` (Integration)
    - *Configuration:* Calls Icypeas email search endpoint (`https://app.icypeas.com/api/email-search`) via POST with Header Authentication, using batching of 5.
    - *Connections:* Input from `Score Meets Threshold?`; output connects to `Wait for Icypeas`.
  - **Wait for Icypeas**
    - *Type/Role:* `n8n-nodes-base.wait` (Flow Control)
    - *Configuration:* Pauses execution for 30 seconds to allow asynchronous processing.
    - *Connections:* Input from `Launch Email Search (Icypeas)`; output connects to `Read Email Result (Icypeas)`.
  - **Read Email Result (Icypeas)**
    - *Type/Role:* `n8n-nodes-base.httpRequest` (Integration)
    - *Configuration:* Calls Icypeas read endpoint (`https://app.icypeas.com/api/bulk-single-searchs/read`) via POST with Header Authentication to retrieve search results.
    - *Connections:* Input from `Wait for Icypeas`; output connects to `Build Qualified Update`.
  - **Build Qualified Update**
    - *Type/Role:* `n8n-nodes-base.code` (Data Transformation)
    - *Configuration:* Evaluates email certainty rankings, validates name matches against email local-parts, and prepares qualified update payloads.
    - *Connections:* Input from `Read Email Result (Icypeas)`; output connects to `Mark Qualified`.
  - **Mark Qualified**
    - *Type/Role:* `n8n-nodes-base.airtable` (Integration)
    - *Configuration:* Updates Airtable records with status `Qualified`, email addresses, ICP scores, and company names.
    - *Connections:* Input from `Build Qualified Update`; output connects to `Plan Outreach Draft`.
  - **Mark Disqualified**
    - *Type/Role:* `n8n-nodes-base.airtable` (Integration)
    - *Configuration:* Updates Airtable records where the ICP score falls below the threshold, setting status to `Disqualified`.
    - *Connections:* Input from `Score Meets Threshold?`.
  - **Plan Outreach Draft**
    - *Type/Role:* `n8n-nodes-base.code` (Data Transformation)
    - *Configuration:* Constructs customized AI prompt strings incorporating post context, sender information, offer parameters, and scheduling slots.
    - *Connections:* Input from `Mark Qualified`; output connects to `Write Outreach Draft (OpenAI)`.
  - **Write Outreach Draft (OpenAI)**
    - *Type/Role:* `@n8n/n8n-nodes-langchain.openAi` (AI / LLM)
    - *Configuration:* Uses model `gpt-4o-mini` with temperature 0.85 to draft concise cold emails based on generated prompts.
    - *Connections:* Input from `Plan Outreach Draft`; output connects to `Parse Outreach Draft`.
  - **Parse Outreach Draft**
    - *Type/Role:* `n8n-nodes-base.code` (Data Transformation)
    - *Configuration:* Parses AI-generated JSON outputs, formatting email bodies and separating icebreakers and subjects.
    - *Connections:* Input from `Write Outreach Draft (OpenAI)`; output connects to `Save Outreach Draft`.
  - **Save Outreach Draft**
    - *Type/Role:* `n8n-nodes-base.airtable` (Integration)
    - *Configuration:* Updates Airtable records with subject lines, email bodies, icebreakers, and sets outreach status to `Draft Ready`.
    - *Connections:* Input from `Parse Outreach Draft`.

---

### 3. Summary Table

| Node Name | Node Type | Functional Role | Input Node(s) | Output Node(s) | Sticky Note |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Capture Daily at 8 AM | n8n-nodes-base.scheduleTrigger | Triggers workflow daily at 8 AM | None | Settings | ## 1. Start and settings<br>Two schedules share one Settings node. The daily run captures new leads. The 2-hourly run qualifies them and writes drafts. |
| Qualify Every 2 Hours | n8n-nodes-base.scheduleTrigger | Triggers workflow every 2 hours | None | Settings | ## 1. Start and settings<br>Two schedules share one Settings node. The daily run captures new leads. The 2-hourly run qualifies them and writes drafts. |
| Settings | n8n-nodes-base.set | Defines global configuration variables | Capture Daily at 8 AM, Qualify Every 2 Hours | Capture Run? | ## 1. Start and settings<br>Two schedules share one Settings node. The daily run captures new leads. The 2-hourly run qualifies them and writes drafts. |
| Capture Run? | n8n-nodes-base.if | Routes execution based on trigger source | Settings | Get Active Influencers, Get New Leads | ## 1. Start and settings<br>Two schedules share one Settings node. The daily run captures new leads. The 2-hourly run qualifies them and writes drafts. |
| Get Active Influencers | n8n-nodes-base.airtable | Queries active influencers from Airtable | Capture Run? | Bundle Influencer URLs | ## 2. Load influencers and fetch posts<br>Reads influencers marked Active in Airtable and pulls their original posts from the last 24 hours with Apify. |
| Bundle Influencer URLs | n8n-nodes-base.code | Bundles influencer profile URLs | Get Active Influencers | Scrape Influencer Posts | ## 2. Load influencers and fetch posts<br>Reads influencers marked Active in Airtable and pulls their original posts from the last 24 hours with Apify. |
| Scrape Influencer Posts | n8n-nodes-base.httpRequest | Scrapes influencer posts via Apify | Bundle Influencer URLs | Filter Posts by Topic (OpenAI) | ## 2. Load influencers and fetch posts<br>Reads influencers marked Active in Airtable and pulls their original posts from the last 24 hours with Apify. |
| Filter Posts by Topic (OpenAI) | @n8n/n8n-nodes-langchain.openAi | Classifies post relevance using OpenAI | Scrape Influencer Posts | Attach Verdict to Post | ## 3. Keep posts about your topic<br>OpenAI labels each post relevant or not, using the topic from Settings. Only relevant posts with a URL continue. |
| Attach Verdict to Post | n8n-nodes-base.code | Attaches relevance verdict to posts | Filter Posts by Topic (OpenAI) | Keep Relevant Posts | ## 3. Keep posts about your topic<br>OpenAI labels each post relevant or not, using the topic from Settings. Only relevant posts with a URL continue. |
| Keep Relevant Posts | n8n-nodes-base.filter | Filters relevant posts with URLs | Attach Verdict to Post | Bundle Post URLs | ## 3. Keep posts about your topic<br>OpenAI labels each post relevant or not, using the topic from Settings. Only relevant posts with a URL continue. |
| Bundle Post URLs | n8n-nodes-base.aggregate | Bundles relevant post URLs into an array | Keep Relevant Posts | Scrape Post Comments | ## 4. Score commenters for buying intent<br>Scrapes comments, ignores the author's own replies and lets OpenAI score each one. Commenters at or above the minimum score are kept. |
| Scrape Post Comments | n8n-nodes-base.httpRequest | Scrapes comments from posts via Apify | Bundle Post URLs | Prepare Comments for AI | ## 4. Score commenters for buying intent<br>Scrapes comments, ignores the author's own replies and lets OpenAI score each one. Commenters at or above the minimum score are kept. |
| Prepare Comments for AI | n8n-nodes-base.code | Prepares comments for intent scoring | Scrape Post Comments | Any Comments to Score? | ## 4. Score commenters for buying intent<br>Scrapes comments, ignores the author's own replies and lets OpenAI score each one. Commenters at or above the minimum score are kept. |
| Any Comments to Score? | n8n-nodes-base.if | Checks if comments require scoring | Prepare Comments for AI | Score Comment Intent (OpenAI), Collect Passing Commenters | ## 4. Score commenters for buying intent<br>Scrapes comments, ignores the author's own replies and lets OpenAI score each one. Commenters at or above the minimum score are kept. |
| Score Comment Intent (OpenAI) | @n8n/n8n-nodes-langchain.openAi | Scores comment buying intent via OpenAI | Any Comments to Score? | Attach Comment Verdict | ## 4. Score commenters for buying intent<br>Scrapes comments, ignores the author's own replies and lets OpenAI score each one. Commenters at or above the minimum score are kept. |
| Attach Comment Verdict | n8n-nodes-base.code | Attaches comment intent verdicts | Score Comment Intent (OpenAI) | Collect Passing Commenters | ## 4. Score commenters for buying intent<br>Scrapes comments, ignores the author's own replies and lets OpenAI score each one. Commenters at or above the minimum score are kept. |
| Collect Passing Commenters | n8n-nodes-base.code | Collects and deduplicates passing commenters | Any Comments to Score?, Attach Comment Verdict | Any Relevant Posts? | ## 4. Score commenters for buying intent<br>Scrapes comments, ignores the author's own replies and lets OpenAI score each one. Commenters at or above the minimum score are kept. |
| Any Relevant Posts? | n8n-nodes-base.if | Checks for relevant post URLs | Collect Passing Commenters | Split Posts One by One | ## 5. Scrape reactions per post<br>Stops when no relevant posts were found. Otherwise scrapes up to 500 reactions per post and adds the passing commenters. |
| Split Posts One by One | n8n-nodes-base.splitOut | Splits post URLs for iteration | Any Relevant Posts? | Scrape Post Reactions | ## 5. Scrape reactions per post<br>Stops when no relevant posts were found. Otherwise scrapes up to 500 reactions per post and adds the passing commenters. |
| Scrape Post Reactions | n8n-nodes-base.httpRequest | Scrapes post reactions via Apify | Split Posts One by One | Merge Commenters and Reactors | ## 5. Scrape reactions per post<br>Stops when no relevant posts were found. Otherwise scrapes up to 500 reactions per post and adds the passing commenters. |
| Merge Commenters and Reactors | n8n-nodes-base.code | Merges commenters and post reactors | Scrape Post Reactions | Remove Duplicate People | ## 6. Clean and save new leads<br>Removes duplicates and junk headlines, skips people already in Leads and creates the rest with status New. |
| Remove Duplicate People | n8n-nodes-base.removeDuplicates | Removes duplicate profiles by URL | Merge Commenters and Reactors | Drop Junk Headlines | ## 6. Clean and save new leads<br>Removes duplicates and junk headlines, skips people already in Leads and creates the rest with status New. |
| Drop Junk Headlines | n8n-nodes-base.filter | Filters out unwanted headlines | Remove Duplicate People | Get Existing Leads | ## 6. Clean and save new leads<br>Removes duplicates and junk headlines, skips people already in Leads and creates the rest with status New. |
| Get Existing Leads | n8n-nodes-base.airtable | Retrieves existing leads from Airtable | Drop Junk Headlines | Net-New Leads Only | ## 6. Clean and save new leads<br>Removes duplicates and junk headlines, skips people already in Leads and creates the rest with status New. |
| Net-New Leads Only | n8n-nodes-base.code | Identifies net-new leads | Get Existing Leads | Create Lead | ## 6. Clean and save new leads<br>Removes duplicates and junk headlines, skips people already in Leads and creates the rest with status New. |
| Create Lead | n8n-nodes-base.airtable | Creates new lead records in Airtable | Net-New Leads Only | None | ## 6. Clean and save new leads<br>Removes duplicates and junk headlines, skips people already in Leads and creates the rest with status New. |
| Get New Leads | n8n-nodes-base.airtable | Retrieves new leads from Airtable | Capture Run? | Bundle Profile URLs | ## 7. Scrape profiles and score against your ICP<br>Takes a batch of New leads, scrapes their profiles with Apify and lets OpenAI score each one from 0 to 1. |
| Bundle Profile URLs | n8n-nodes-base.code | Bundles profile URLs for scraping | Get New Leads | Scrape Profiles | ## 7. Scrape profiles and score against your ICP<br>Takes a batch of New leads, scrapes their profiles with Apify and lets OpenAI score each one from 0 to 1. |
| Scrape Profiles | n8n-nodes-base.httpRequest | Scrapes LinkedIn profiles via Apify | Bundle Profile URLs | Profiles With Data | ## 7. Scrape profiles and score against your ICP<br>Takes a batch of New leads, scrapes their profiles with Apify and lets OpenAI score each one from 0 to 1. |
| Profiles With Data | n8n-nodes-base.filter | Filters profiles containing valid data | Scrape Profiles | Score Lead Against ICP (OpenAI) | ## 7. Scrape profiles and score against your ICP<br>Takes a batch of New leads, scrapes their profiles with Apify and lets OpenAI score each one from 0 to 1. |
| Score Lead Against ICP (OpenAI) | @n8n/n8n-nodes-langchain.openAi | Scores leads against ICP using OpenAI | Profiles With Data | Attach Score to Lead | ## 7. Scrape profiles and score against your ICP<br>Takes a batch of New leads, scrapes their profiles with Apify and lets OpenAI score each one from 0 to 1. |
| Attach Score to Lead | n8n-nodes-base.code | Attaches ICP scores to lead objects | Score Lead Against ICP (OpenAI) | Score Meets Threshold? | ## 7. Scrape profiles and score against your ICP<br>Takes a batch of New leads, scrapes their profiles with Apify and lets OpenAI score each one from 0 to 1. |
| Score Meets Threshold? | n8n-nodes-base.if | Evaluates score against threshold | Attach Score to Lead | Launch Email Search (Icypeas), Mark Disqualified | ## 8. Find emails and mark qualified<br>Icypeas searches a work email for each lead above the threshold. The best match is saved with the score and company. |
| Launch Email Search (Icypeas) | n8n-nodes-base.httpRequest | Initiates email search via Icypeas | Score Meets Threshold? | Wait for Icypeas | ## 8. Find emails and mark qualified<br>Icypeas searches a work email for each lead above the threshold. The best match is saved with the score and company. |
| Wait for Icypeas | n8n-nodes-base.wait | Pauses execution for API processing | Launch Email Search (Icypeas) | Read Email Result (Icypeas) | ## 8. Find emails and mark qualified<br>Icypeas searches a work email for each lead above the threshold. The best match is saved with the score and company. |
| Read Email Result (Icypeas) | n8n-nodes-base.httpRequest | Reads email search results from Icypeas | Wait for Icypeas | Build Qualified Update | ## 8. Find emails and mark qualified<br>Icypeas searches a work email for each lead above the threshold. The best match is saved with the score and company. |
| Build Qualified Update | n8n-nodes-base.code | Selects best email and builds update payload | Read Email Result (Icypeas) | Mark Qualified | ## 8. Find emails and mark qualified<br>Icypeas searches a work email for each lead above the threshold. The best match is saved with the score and company. |
| Mark Qualified | n8n-nodes-base.airtable | Marks records as Qualified in Airtable | Build Qualified Update | Plan Outreach Draft | ## 8. Find emails and mark qualified<br>Icypeas searches a work email for each lead above the threshold. The best match is saved with the score and company. |
| Mark Disqualified | n8n-nodes-base.airtable | Marks records as Disqualified in Airtable | Score Meets Threshold? | None | ## 9. Mark disqualified<br>Saves the score and the status Disqualified, so these leads are never scored again. |
| Plan Outreach Draft | n8n-nodes-base.code | Prepares email draft prompts | Mark Qualified | Write Outreach Draft (OpenAI) | ## 10. Write outreach drafts<br>For qualified leads with a matching email, OpenAI writes an icebreaker, subject and body from the post they engaged with. Saved as Draft Ready. |
| Write Outreach Draft (OpenAI) | @n8n/n8n-nodes-langchain.openAi | Drafts cold emails via OpenAI | Plan Outreach Draft | Parse Outreach Draft | ## 10. Write outreach drafts<br>For qualified leads with a matching email, OpenAI writes an icebreaker, subject and body from the post they engaged with. Saved as Draft Ready. |
| Parse Outreach Draft | n8n-nodes-base.code | Parses AI-generated outreach drafts | Write Outreach Draft (OpenAI) | Save Outreach Draft | ## 10. Write outreach drafts<br>For qualified leads with a matching email, OpenAI writes an icebreaker, subject and body from the post they engaged with. Saved as Draft Ready. |
| Save Outreach Draft | n8n-nodes-base.airtable | Saves draft and sets status to Draft Ready | Parse Outreach Draft | None | ## 10. Write outreach drafts<br>For qualified leads with a matching email, OpenAI writes an icebreaker, subject and body from the post they engaged with. Saved as Draft Ready. |

---

### 4. Reproducing the Workflow from Scratch

1. **Create Database Structure:** Set up an Airtable base containing two tables:
   - **Influencers Table:** Include fields `Profile URL` (Single line text) and `Active` (Checkbox).
   - **Leads Table:** Include fields `LinkedIn URL`, `Full Name`, `Headline`, `Status` (Single select: `New`, `Qualified`, `Disqualified`), `Signal` (Single select: `Comment`, `Like`), `Post URL`, `Post Text`, `Comment Text`, `ICP Score` (Number), `Company`, `Email`, `Icebreaker`, `Email Subject`, `Email Body`, and `Outreach Status` (Single select: `Draft Ready`).
2. **Set Up Credentials:**
   - **Apify API:** Configure a Generic HTTP Header Auth credential with Header Name `Authorization` and value `Bearer <your_apify_token>`.
   - **OpenAI API:** Configure an OpenAI credential linked to model `gpt-4o-mini`.
   - **Icypeas API:** Configure a Generic HTTP Header Auth credential with Header Name `Authorization` and value `<your_icypeas_api_key>`.
3. **Build Execution Triggers & Settings:**
   - Create a **Schedule Trigger** node (`Capture Daily at 8 AM`) set to trigger at hour 8.
   - Create a **Schedule Trigger** node (`Qualify Every 2 Hours`) set to trigger every 2 hours.
   - Create a **Set** node (`Settings`) mapping global business variables (`topic_description`, `icp_description`, `score_threshold`, `leads_per_run`, etc.).
   - Create an **If** node (`Capture Run?`) verifying if the daily schedule triggered the execution.
4. **Build Ingestion & Post Retrieval Sequence:**
   - Add an **Airtable** node (`Get Active Influencers`) configured to search records where `{Active} = 1`.
   - Add a **Code** node (`Bundle Influencer URLs`) to collect profile URLs and format the timeframe.
   - Add an **HTTP Request** node (`Scrape Influencer Posts`) targeting Apify (`harvestapi~linkedin-profile-posts`) via POST.
5. **Build Filtering & Engagement Sequence:**
   - Add an **OpenAI** node (`Filter Posts by Topic (OpenAI)`) using `gpt-4o-mini` to evaluate post relevance.
   - Add a **Code** node (`Attach Verdict to Post`) and a **Filter** node (`Keep Relevant Posts`).
   - Add an **Aggregate** node (`Bundle Post URLs`) and an **HTTP Request** node (`Scrape Post Comments`) targeting Apify (`harvestapi~linkedin-post-comments`).
   - Add a **Code** node (`Prepare Comments for AI`), an **If** node (`Any Comments to Score?`), an **OpenAI** node (`Score Comment Intent (OpenAI)`), and a **Code** node (`Attach Comment Verdict`).
   - Add a **Code** node (`Collect Passing Commenters`), an **If** node (`Any Relevant Posts?`), a **Split Out** node (`Split Posts One by One`), an **HTTP Request** node (`Scrape Post Reactions`) targeting Apify (`harvestapi~linkedin-post-reactions`), and a **Code** node (`Merge Commenters and Reactors`).
6. **Build Lead Creation Sequence:**
   - Add a **Remove Duplicates** node (`Remove Duplicate People`), a **Filter** node (`Drop Junk Headlines`), an **Airtable** node (`Get Existing Leads`), a **Code** node (`Net-New Leads Only`), and an **Airtable** node (`Create Lead`) configured to create records with status `New`.
7. **Build ICP Scoring & Qualification Sequence:**
   - Add an **Airtable** node (`Get New Leads`) searching records where `{Status} = 'New'`.
   - Add a **Code** node (`Bundle Profile URLs`), an **HTTP Request** node (`Scrape Profiles`) targeting Apify (`harvestapi~linkedin-profile-scraper`), and a **Filter** node (`Profiles With Data`).
   - Add an **OpenAI** node (`Score Lead Against ICP (OpenAI)`), a **Code** node (`Attach Score to Lead`), and an **If** node (`Score Meets Threshold?`).
   - Connect the false branch of `Score Meets Threshold?` to an **Airtable** node (`Mark Disqualified`) updating the status to `Disqualified`.
8. **Build Email Discovery & Outreach Drafting Sequence:**
   - Connect the true branch of `Score Meets Threshold?` to an **HTTP Request** node (`Launch Email Search (Icypeas)`) targeting Icypeas (`https://app.icypeas.com/api/email-search`).
   - Add a **Wait** node (`Wait for Icypeas`) set to 30 seconds.
   - Add an **HTTP Request** node (`Read Email Result (Icypeas)`) targeting Icypeas (`https://app.icypeas.com/api/bulk-single-searchs/read`).
   - Add a **Code** node (`Build Qualified Update`) and an **Airtable** node (`Mark Qualified`) updating status to `Qualified`.
   - Add a **Code** node (`Plan Outreach Draft`), an **OpenAI** node (`Write Outreach Draft (OpenAI)`), a **Code** node (`Parse Outreach Draft`), and an **Airtable** node (`Save Outreach Draft`) updating records with outreach details and setting status to `Draft Ready`.

---

### 5. General Notes & Resources

| Note Content | Context or Link |
| :--- | :--- |
| Edit Settings first before activating the workflow to ensure targeting parameters match your specific niche and ICP. | Settings Node configuration |
| Apify and Icypeas executions incur per-result API costs. Keep batch limits small to prevent timeouts. | General API Limitations |