Shortlist LinkedIn candidates from competitors with Apify, OpenAI and Slack

https://n8nworkflows.xyz/workflows/shortlist-linkedin-candidates-from-competitors-with-apify--openai-and-slack-22769


# Shortlist LinkedIn candidates from competitors with Apify, OpenAI and Slack

### 1. Workflow Overview

This workflow automates candidate sourcing and screening by mapping competitor teams on LinkedIn, searching for relevant roles locally, enriching profiles, and leveraging AI to score candidates against a job description. The final output is recorded in Google Sheets and sent as a structured shortlist (or troubleshooting report) to Slack.

The workflow logic is grouped into the following functional blocks:
- **1.1 Input Reception & Configuration:** Captures role details via an n8n form and normalizes search criteria.
- **1.2 Parallel Sourcing:** Simultaneously queries Apify Actors to map competitor teams and run a broader LinkedIn keyword search.
- **1.3 Data Consolidation & Fallback:** Merges results, deduplicates profiles, filters out internal employees, and decides whether to proceed with deep profile scraping or log an empty search.
- **1.4 Profile Enrichment & AI Evaluation:** Scrapes public profiles, builds structured candidate cards, and uses an OpenAI model via LangChain to extract scores, justifications, gaps, and exact-phrase evidence.
- **1.5 Ranking & Validation:** Validates the AI’s evidence against the profile text, categorizes candidates, and commits all data to Google Sheets.
- **1.6 Notification Routing:** Evaluates the shortlist status and posts either a candidate summary or a helpful diagnostic message to Slack.
- **1.7 Optional Modules:** Includes unlinked triggers and actions for recurring weekly schedules and Gmail draft generation.

---

### 2. Block-by-Block Analysis

#### 1.1 Input Reception & Configuration
- **Overview:** Receives raw inputs from a recruiting form and sets global evaluation variables such as thresholds, company identifiers, and search caps.
- **Nodes Involved:** 
  - `Open a role`
  - `Set your search and scoring rules`
- **Node Details:**
  - **Open a role**
    - *Type & Role:* `n8n-nodes-base.formTrigger` (Webhook-based form trigger).
    - *Configuration:* Collects `Role title`, `Job description`, `Location`, `Competitor companies`, and `Title keywords`. Responds to submissions with a custom success message.
    - *Connections:* Outputs to `Set your search and scoring rules`.
    - *Edge Cases:* Missing required fields block form submission; malformed competitor text inputs require downstream parsing.
  - **Set your search and scoring rules**
    - *Type & Role:* `n8n-nodes-base.set` (Data transformation and assignment).
    - *Configuration:* Defines global variables (`yourCompany`, `peoplePerCompany: 5`, `searchSize: 10`, `maxCandidates: 30`, `shortlistSize: 5`, `shortlistScore: 70`) and parses comma/newline-separated strings into arrays using JavaScript expressions.
    - *Key Expressions:* `={{ $json['Competitor companies'].split(/\n/).map((s) => s.trim()).filter(Boolean).slice(0, 50) }}`
    - *Connections:* Input from `Open a role`; outputs concurrently to `Find people on competitor teams` and `Search LinkedIn for the role`.
    - *Edge Cases:* Unhandled regex formatting on malformed URLs or empty competitor strings.

---

#### 1.2 Parallel Sourcing
- **Overview:** Executes parallel API requests via Apify to map employee bases of specified competitors and perform generalized location-based searches for the role.
- **Nodes Involved:**
  - `Find people on competitor teams`
  - `Search LinkedIn for the role`
  - `Wait for both searches`
- **Node Details:**
  - **Find people on competitor teams**
    - *Type & Role:* `@apify/n8n-nodes-apify.apify` (Apify Actor execution).
    - *Configuration:* Runs actor `johnvc~linkedin-company-employees-api` with 256MB memory. Passes companies, title keywords, location, and employment verification flags via a custom JSON body.
    - *Key Expressions:* `={{ JSON.stringify({ companies: $json.companies, titleKeywords: $json.titleKeywords, locations: [$json.location], maxResultsPerCompany: $json.peoplePerCompany, maxSearchQueriesPerCompany: $json.titleKeywords.length + 1, verifyEmployment: true }) }}`
    - *Connections:* Input from `Set your search and scoring rules`; outputs to `Wait for both searches` (Input 0).
    - *Edge Cases:* API rate limits, authentication failures, or empty responses from specific domains.
  - **Search LinkedIn for the role**
    - *Type & Role:* `@apify/n8n-nodes-apify.apify` (Apify Actor execution).
    - *Configuration:* Runs actor `johnvc~linkedin-people-search-api` with 512MB memory. Searches for the role title and location.
    - *Key Expressions:* `={{ JSON.stringify({ jobTitle: $json.role, location: $json.location, maxResults: $json.searchSize, enrichProfiles: false }) }}`
    - *Connections:* Input from `Set your search and scoring rules`; outputs to `Wait for both searches` (Input 1).
    - *Edge Cases:* Timeouts or broad matches returning irrelevant profiles.
  - **Wait for both searches**
    - *Type & Role:* `n8n-nodes-base.merge` (Wait and merge synchronization).
    - *Configuration:* Merges parallel streams using default combine behavior.
    - *Connections:* Inputs from both Apify nodes; outputs to `Merge and dedupe the candidates`.

---

#### 1.3 Data Consolidation & Fallback
- **Overview:** Combines search datasets, eliminates duplicates by LinkedIn profile URL, filters out internal employees, and checks if any viable candidate data was returned.
- **Nodes Involved:**
  - `Merge and dedupe the candidates`
  - `Anyone found?`
  - `Log that nobody was found`
- **Node Details:**
  - **Merge and dedupe the candidates**
    - *Type & Role:* `n8n-nodes-base.code` (JavaScript processing).
    - *Configuration:* Aggregates employee arrays and search results, extracts unique LinkedIn handles, filters out profiles belonging to the user's company, caps results to `maxCandidates`, and records diagnostic error notes.
    - *Connections:* Input from `Wait for both searches`; outputs to `Anyone found?`.
    - *Edge Cases:* Non-standard URL patterns that break profile handle regex extraction.
  - **Anyone found?**
    - *Type & Role:* `n8n-nodes-base.if` (Conditional branching).
    - *Configuration:* Evaluates `={{ $json.found }}` as a boolean true/false condition.
    - *Connections:* Input from `Merge and dedupe the candidates`; outputs true path to `Read their public profiles` and false path to `Log that nobody was found`.
  - **Log that nobody was found**
    - *Type & Role:* `n8n-nodes-base.code` (Fallback formatting).
    - *Configuration:* Generates a fallback data row indicating an empty search result for logging and alerting.
    - *Connections:* Input from `Anyone found?` (false branch); outputs to `Log every candidate`.

---

#### 1.4 Profile Enrichment & AI Evaluation
- **Overview:** Scrapes full public profiles for candidates, structures data into readable text cards, and runs an LLM information extractor to score candidates against job requirements.
- **Nodes Involved:**
  - `Read their public profiles`
  - `Build a card per candidate`
  - `Score each candidate against the job`
  - `OpenAI chat model`
  - `Put each score back with its card`
- **Node Details:**
  - **Read their public profiles**
    - *Type & Role:* `@apify/n8n-nodes-apify.apify` (Apify Actor execution).
    - *Configuration:* Runs actor `johnvc~linkedin-profile-api` with 128MB memory using profile URLs collected from the preceding node.
    - *Key Expressions:* `={{ JSON.stringify({ profileUrls: $json.profileUrls }) }}`
    - *Connections:* Input from `Anyone found?` (true branch); outputs to `Build a card per candidate`.
    - *Edge Cases:* Failed scrapes for deleted or restricted profiles.
  - **Build a card per candidate**
    - *Type & Role:* `n8n-nodes-base.code` (Data formatting).
    - *Configuration:* Combines search snippets with scraped profile fields (about text, past companies, education, awards) into a unified string card.
    - *Connections:* Input from `Read their public profiles`; outputs to `Score each candidate against the job` and `Put each score back with its card`.
  - **Score each candidate against the job**
    - *Type & Role:* `@n8n/n8n-nodes-langchain.informationExtractor` (AI Information Extractor).
    - *Configuration:* Uses structured attribute schema (`score`, `why`, `gaps`, `evidence`, `outreachAngle`) with a strict system prompt requiring exact-phrase evidence extraction. Configured with error handling to continue on regular output.
    - *Key Expressions:* Constructs prompt dynamically referencing role, location, job description, and candidate card text.
    - *Connections:* Inputs from `Build a card per candidate` (text input) and `OpenAI chat model` (AI language model); outputs to `Put each score back with its card`.
    - *Edge Cases:* Model hallucination or failure to output valid JSON schema attributes.
  - **OpenAI chat model**
    - *Type & Role:* `@n8n/n8n-nodes-langchain.lmChatOpenAi` (Language Model configuration).
    - *Configuration:* Connects to OpenAI chat model (e.g., `gpt-5-mini`).
    - *Connections:* Outputs configuration link to `Score each candidate against the job`.
  - **Put each score back with its card**
    - *Type & Role:* `n8n-nodes-base.merge` (Combine by position).
    - *Configuration:* Realigns AI evaluation outputs with original candidate cards by position.
    - *Connections:* Inputs from `Build a card per candidate` and `Score each candidate against the job`; outputs to `Rank and decide`.

---

#### 1.5 Ranking & Validation
- **Overview:** Validates whether the AI-extracted evidence phrase genuinely exists within the candidate's profile text, sorts candidates by score, assigns status tiers, and persists records to Google Sheets.
- **Nodes Involved:**
  - `Rank and decide`
  - `Log every candidate`
- **Node Details:**
  - **Rank and decide**
    - *Type & Role:* `n8n-nodes-base.code` (JavaScript ranking and validation).
    - *Configuration:* Normalizes text strings to verify that the AI's `evidence` phrase exists inside the candidate's `card`. Assigns status labels (`Shortlist`, `Check by hand`, `Also strong`, `Below cut-off`, `Model error`) based on scores and evidence validation.
    - *Connections:* Input from `Put each score back with its card`; outputs to `Log every candidate`.
    - *Edge Cases:* Mismatched substring checks due to whitespace variations.
  - **Log every candidate**
    - *Type & Role:* `n8n-nodes-base.googleSheets` (Google Sheets integration).
    - *Configuration:* Appends rows using auto-mapped input data matching candidate properties and status fields.
    - *Connections:* Inputs from `Rank and decide` and `Log that nobody was found`; outputs to `Write the Slack message`.
    - *Edge Cases:* Spreadsheet permission issues or quota limits.

---

#### 1.6 Notification Routing
- **Overview:** Formats a comprehensive Slack message summarizing the shortlist or diagnosing empty results, evaluates whether a shortlist was generated, and routes the notification accordingly.
- **Nodes Involved:**
  - `Write the Slack message`
  - `Anyone on the shortlist?`
  - `Post the shortlist to Slack`
  - `Tell Slack why there is no shortlist`
- **Node Details:**
  - **Write the Slack message**
    - *Type & Role:* `n8n-nodes-base.code` (Markdown template generator).
    - *Configuration:* Compiles markdown strings containing candidate ranks, profile links, scores, gap analysis, outreach angles, or troubleshooting suggestions for empty runs.
    - *Connections:* Input from `Log every candidate`; outputs to `Anyone on the shortlist?`.
  - **Anyone on the shortlist?**
    - *Type & Role:* `n8n-nodes-base.if` (Conditional routing).
    - *Configuration:* Evaluates `={{ $json.hasShortlist }}` to determine notification path.
    - *Connections:* Input from `Write the Slack message`; outputs true path to `Post the shortlist to Slack` and false path to `Tell Slack why there is no shortlist`.
  - **Post the shortlist to Slack**
    - *Type & Role:* `n8n-nodes-base.slack` (Slack message delivery).
    - *Configuration:* Posts formatted markdown text to a configured Slack channel.
    - *Connections:* Input from `Anyone on the shortlist?` (true branch).
    - *Edge Cases:* Slack token authorization errors or invalid channel IDs.
  - **Tell Slack why there is no shortlist**
    - *Type & Role:* `n8n-nodes-base.slack` (Slack diagnostic delivery).
    - *Configuration:* Posts diagnostic guidance and top closest matches to Slack.
    - *Connections:* Input from `Anyone on the shortlist?` (false branch).

---

#### 1.7 Optional Modules
- **Overview:** Standby unlinked nodes intended for scheduled recurring talent mapping and automated draft outreach.
- **Nodes Involved:**
  - `Optional: re-run a saved role every Monday`
  - `Optional: draft outreach to the shortlist in Gmail`
- **Node Details:**
  - **Optional: re-run a saved role every Monday**
    - *Type & Role:* `n8n-nodes-base.scheduleTrigger` (Cron/Interval trigger).
    - *Configuration:* Scheduled to fire weekly on Mondays at 08:00.
    - *Connections:* None active by default.
  - **Optional: draft outreach to the shortlist in Gmail**
    - *Type & Role:* `n8n-nodes-base.gmail` (Gmail draft creation).
    - *Configuration:* Creates email drafts using the `Outreach angle` and role title.
    - *Connections:* None active by default.

---

### 3. Summary Table

| Node Name | Node Type | Functional Role | Input Node(s) | Output Node(s) | Sticky Note |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `Open a role` | n8n-nodes-base.formTrigger | Captures recruitment requirements via form submission. | None | `Set your search and scoring rules` | ### 1. The form<br>n8n hosts it. Role, job description, city, and competitors one per line: a name or a LinkedIn company URL. |
| `Set your search and scoring rules` | n8n-nodes-base.set | Assigns global configuration and parses input criteria arrays. | `Open a role` | `Find people on competitor teams`, `Search LinkedIn for the role` | ### 2. Your rules<br>The only node you edit: your company name, people per company, search size, shortlist size and the score cut-off. |
| `Find people on competitor teams` | @apify/n8n-nodes-apify.apify | Maps competitor employee bases via Apify Actor. | `Set your search and scoring rules` | `Wait for both searches` | ### 3. Two searches<br>Competitor teams by title and city, confirmed current, above. LinkedIn search for the title in the city, below. |
| `Search LinkedIn for the role` | @apify/n8n-nodes-apify.apify | Executes location-based role search via Apify Actor. | `Set your search and scoring rules` | `Wait for both searches` | ### 3. Two searches<br>Competitor teams by title and city, confirmed current, above. LinkedIn search for the title in the city, below. |
| `Wait for both searches` | n8n-nodes-base.merge | Synchronizes parallel Apify search streams. | `Find people on competitor teams`, `Search LinkedIn for the role` | `Merge and dedupe the candidates` | ### 4. Wait<br>Holds until both searches are back, so the merge sees everyone. |
| `Merge and dedupe the candidates` | n8n-nodes-base.code | Consolidates, deduplicates, and filters candidate datasets. | `Wait for both searches` | `Anyone found?` | ### 5. Merge and dedupe<br>One row per profile. Someone found by both keeps both sources. Companies that came back empty get a note. |
| `Anyone found?` | n8n-nodes-base.if | Checks if any valid candidate records exist. | `Merge and dedupe the candidates` | `Read their public profiles`, `Log that nobody was found` | ### 6. Anyone?<br>Nobody found from either search goes to the lower path, which still logs a row with the reason. |
| `Read their public profiles` | @apify/n8n-nodes-apify.apify | Scrapes full public profile details via Apify Actor. | `Anyone found?` | `Build a card per candidate` | ### 7. Profiles<br>One call reads every public profile: about, past employers, schools, awards, languages. |
| `Build a card per candidate` | n8n-nodes-base.code | Formats scraped profiles into structured evaluation cards. | `Read their public profiles` | `Score each candidate against the job`, `Put each score back with its card` | ### 8. Candidate card<br>One short text per person. A profile that could not be read is stated, not hidden. |
| `Score each candidate against the job` | @n8n/n8n-nodes-langchain.informationExtractor | Extracts AI fit scores, evidence quotes, and gap analysis. | `Build a card per candidate`, `OpenAI chat model` | `Put each score back with its card` | ### 9. AI score<br>Score 0 to 100, the reason, the gaps, a phrase quoted from the card, and an opening line. |
| `OpenAI chat model` | @n8n/n8n-nodes-langchain.lmChatOpenAi | Provides LLM backend configuration for scoring. | None | `Score each candidate against the job` | |
| `Put each score back with its card` | n8n-nodes-base.merge | Realigns evaluation results with original candidate data. | `Build a card per candidate`, `Score each candidate against the job` | `Rank and decide` | ### 10. Rejoin<br>Puts each score back with its candidate card. |
| `Rank and decide` | n8n-nodes-base.code | Validates evidence text, calculates ranking tiers, and sets statuses. | `Put each score back with its card` | `Log every candidate` | ### 11. Rank and decide<br>Ranks by score. A quote that is not on the card means Check by hand, never the shortlist. |
| `Log that nobody was found` | n8n-nodes-base.code | Formats fallback logging row for empty searches. | `Anyone found?` | `Log every candidate` | ### Lower path: nobody found<br>Both searches came back empty, or every company errored. The run logs one row with the reason and tells Slack how to widen the search. |
| `Log every candidate` | n8n-nodes-base.googleSheets | Appends candidate rows and status logs to Google Sheets. | `Rank and decide`, `Log that nobody was found` | `Write the Slack message` | ### 12. Sheets<br>Every candidate, every status, with the profile link. Columns are created from the first row. |
| `Write the Slack message` | n8n-nodes-base.code | Generates markdown summary or diagnostic alert text for Slack. | `Log every candidate` | `Anyone on the shortlist?` | ### 13. Slack message<br>The shortlist, or why there is none and the three closest people. |
| `Anyone on the shortlist?` | n8n-nodes-base.if | Routes notification based on whether a shortlist was populated. | `Write the Slack message` | `Post the shortlist to Slack`, `Tell Slack why there is no shortlist` | ### 14. Shortlist?<br>Routes to one of the two Slack posts. |
| `Post the shortlist to Slack` | n8n-nodes-base.slack | Delivers candidate shortlists to Slack. | `Anyone on the shortlist?` | None | ### 15. Slack<br>One message per role, with each name linked to their profile. |
| `Tell Slack why there is no shortlist` | n8n-nodes-base.slack | Delivers diagnostic search failure advice to Slack. | `Anyone on the shortlist?` | None | ### 15. Slack<br>One message per role, with each name linked to their profile. |
| `Optional: re-run a saved role every Monday` | n8n-nodes-base.scheduleTrigger | Scheduled trigger for weekly workflow executions. | None | None | ### Optional add-ons, not wired up<br>A Monday schedule that re-runs a saved role (put the role in the Set node instead of the form), and a Gmail draft per shortlisted candidate using the outreach angle as the first line. |
| `Optional: draft outreach to the shortlist in Gmail` | n8n-nodes-base.gmail | Generates email drafts in Gmail using AI outreach angles. | None | None | ### Optional add-ons, not wired up<br>A Monday schedule that re-runs a saved role (put the role in the Set node instead of the form), and a Gmail draft per shortlisted candidate using the outreach angle as the first line. |

---

### 4. Reproducing the Workflow from Scratch

Follow these sequential steps to rebuild the workflow manually in n8n:

1. **Trigger Node:** Create an `n8n-nodes-base.formTrigger` node named `Open a role`. Configure form fields for Role title, Job description, Location, Competitor companies, and Title keywords. Set response mode to handle submissions directly.
2. **Configuration Node:** Add an `n8n-nodes-base.set` node named `Set your search and scoring rules`. Assign assignments for `yourCompany`, `peoplePerCompany` (number: 5), `searchSize` (number: 10), `maxCandidates` (number: 30), `shortlistSize` (number: 5), and `shortlistScore` (number: 70). Add expression-based assignments to parse `role`, `jobDescription`, `location`, `companies` (split by newline), and `titleKeywords` (split by comma). Connect `Open a role` to this node.
3. **Parallel Apify Actors:**
   - Create an Apify node named `Find people on competitor teams` (`@apify/n8n-nodes-apify.apify`). Set resource to `Actors`, operation to `Run actor and get dataset`, actor ID to `johnvc~linkedin-company-employees-api`, memory to 256MB, and configure the custom JSON body expression using inputs from the set node. Configure Apify API credentials.
   - Create a second Apify node named `Search LinkedIn for the role` (`@apify/n8n-nodes-apify.apify`). Set actor ID to `johnvc~linkedin-people-search-api`, memory to 512MB, and configure the custom JSON body expression. Connect both Apify nodes to receive input from `Set your search and scoring rules`.
4. **Synchronization:** Add an `n8n-nodes-base.merge` node named `Wait for both searches`. Connect `Find people on competitor teams` to Input 0 and `Search LinkedIn for the role` to Input 1.
5. **Deduplication & Filtering:** Add an `n8n-nodes-base.code` node named `Merge and dedupe the candidates`. Insert the JavaScript snippet to merge employee arrays and search results, extract handle keys, drop internal employees, handle empty search errors, and output candidate arrays and profile URL lists. Connect `Wait for both searches` to this node.
6. **Conditional Branching (Found Check):** Add an `n8n-nodes-base.if` node named `Anyone found?`. Set condition to evaluate `={{ $json.found }}` as true. Connect `Merge and dedupe the candidates` output to this node.
7. **Profile Scraping & Card Generation:**
   - On the true branch of `Anyone found?`, add an Apify node named `Read their public profiles` (`@apify/n8n-nodes-apify.apify`). Set actor ID to `johnvc~linkedin-profile-api`, memory to 128MB, and pass profile URLs via custom JSON body. Configure Apify credentials.
   - Add a `n8n-nodes-base.code` node named `Build a card per candidate` to compile search snippets and scraped attributes into structured text cards. Connect `Read their public profiles` to this node.
8. **AI Scoring Setup:**
   - Add an `@n8n/n8n-nodes-langchain.informationExtractor` node named `Score each candidate against the job`. Configure schema attributes (`score`, `why`, `gaps`, `evidence`, `outreachAngle`), set error handling to continue on regular output, and prompt template as specified in the workflow configuration.
   - Add an `@n8n/n8n-nodes-langchain.lmChatOpenAi` node named `OpenAI chat model`. Configure model (e.g., `gpt-5-mini`) and add valid OpenAI API credentials. Connect its AI language model output to `Score each candidate against the job`.
   - Connect `Build a card per candidate` text output to `Score each candidate against the job`.
9. **Score Re-alignment & Ranking:**
   - Add an `n8n-nodes-base.merge` node named `Put each score back with its card`. Connect `Build a card per candidate` to Input 0 and `Score each candidate against the job` to Input 1.
   - Add a `n8n-nodes-base.code` node named `Rank and decide`. Insert JavaScript code to validate evidence phrases against candidate cards, calculate numeric scores, and assign statuses (`Shortlist`, `Check by hand`, `Also strong`, `Below cut-off`, `Model error`). Connect `Put each score back with its card` to this node.
10. **Fallback Path:** On the false branch of `Anyone found?`, add a `n8n-nodes-base.code` node named `Log that nobody was found` to format an empty diagnostic row.
11. **Google Sheets Logging:** Add an `n8n-nodes-base.googleSheets` node named `Log every candidate`. Connect both `Rank and decide` and `Log that nobody was found` outputs to this node. Configure Google Sheets credentials and select the target document and tab.
12. **Slack Notification Pipeline:**
    - Add an `n8n-nodes-base.code` node named `Write the Slack message` to format markdown text for shortlists or diagnostic error reports. Connect `Log every candidate` to this node.
    - Add an `n8n-nodes-base.if` node named `Anyone on the shortlist?` evaluating `={{ $json.hasShortlist }}`. Connect `Write the Slack message` to this node.
    - Add two `n8n-nodes-base.slack` nodes (`Post the shortlist to Slack` and `Tell Slack why there is no shortlist`). Connect the true branch of `Anyone on the shortlist?` to the shortlist node and the false branch to the diagnostic node. Configure Slack credentials and destination channel IDs.

---

### 5. General Notes & Resources

| Note Content | Context or Link |
| :--- | :--- |
| LinkedIn Company Employees API Actor | [Apify Actor Documentation](https://apify.com/johnvc/linkedin-company-employees-api?fpr=9n7kx3&fp_sid=n8n) |
| LinkedIn People Search API Actor | [Apify Actor Documentation](https://apify.com/johnvc/linkedin-people-search-api?fpr=9n7kx3&fp_sid=n8n) |
| LinkedIn Profile API Actor | [Apify Actor Documentation](https://apify.com/johnvc/linkedin-profile-api?fpr=9n7kx3&fp_sid=n8n) |
| Apify Platform & Free Tier Setup | [Apify Registration](https://apify.com?fpr=9n7kx3&fp_sid=n8n) |