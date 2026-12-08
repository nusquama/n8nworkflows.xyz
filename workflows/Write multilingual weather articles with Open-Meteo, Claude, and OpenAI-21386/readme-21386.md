Write multilingual weather articles with Open-Meteo, Claude, and OpenAI

https://n8nworkflows.xyz/workflows/write-multilingual-weather-articles-with-open-meteo--claude--and-openai-21386


# Write multilingual weather articles with Open-Meteo, Claude, and OpenAI

### 1. Workflow Overview

This workflow automates the generation, validation, illustration, and publishing preparation of multilingual weather news articles. Running on a weekly schedule (Mondays at 06:00) or via manual execution, it transforms raw 3-day meteorological forecasts from Open-Meteo into localized, production-ready CMS payloads.

The architecture relies on a deterministic "ground truth" engine where factual records (such as windiest, wettest, and hottest regions) are computed entirely in JavaScript code rather than relying on Large Language Models. Articles undergo rigorous multi-tier quality assurance, deterministic safety guardrails, context-calibrated AI image generation, and are finally uploaded to S3-compatible storage with automated Slack reporting and crash-monitoring mechanisms.

The logic is grouped into the following functional blocks:
- **1.1 Input Reception & Configuration:** Initializes global execution parameters and compiles the target country/city target matrix.
- **1.2 Forecast Data Ingestion:** Iterates through target countries and cities, fetches 3-day forecasts from the Open-Meteo API, and aggregates them into macro-area summaries.
- **1.3 Meteorological Analysis & Source Verification:** Analyzes weather metrics using Anthropic Claude, optionally cross-checks against a secondary source, alerts on source degradation, and computes strict mathematical ground-truth metrics.
- **1.4 Drafting, QA Gates & Rewriting:** Generates localized HTML articles, executes an automated LLM quality review, handles targeted rewrites on failure, and applies deterministic code-based guardrails.
- **1.5 Asset Generation & CMS Delivery:** Calibrates image scene descriptions, generates header images via OpenAI, uploads binary assets and structured JSON payloads to S3-compatible storage, and loops back to process subsequent countries.
- **1.6 Monitoring & Error Handling:** Manages global workflow error reporting and runs a scheduled watchdog to catch incomplete execution cycles.

---

### 2. Block-by-Block Analysis

#### Block 1.1: Input Reception & Configuration
- **Overview:** Initializes execution contexts via manual or scheduled triggers, establishes global brand and storage configurations, and parses the country/city matrix.
- **Nodes Involved:** `Manual Trigger`, `Weekly Trigger at 6 AM`, `Set Configurations`, `Build Country List`
- **Node Details:**
  - **Manual Trigger**
    - Type: `n8n-nodes-base.manualTrigger`
    - Role: Entry point for manual executions.
    - Configuration: Default parameters.
    - Connections: Output connects to `Set Configurations`.
    - Edge Cases: None.
  - **Weekly Trigger at 6 AM**
    - Type: `n8n-nodes-base.scheduleTrigger`
    - Role: Cron-based automated entry point (`0 6 * * 1`).
    - Configuration: Triggers every Monday at 06:00.
    - Connections: Output connects to `Set Configurations`.
    - Edge Cases: System downtime during execution window will miss the schedule (mitigated by the watchdog block).
  - **Set Configurations**
    - Type: `n8n-nodes-base.set`
    - Role: Defines global variables (`brandName`, `countriesToRun`, `s3Bucket`, `s3Prefix`, `imageModel`, `imageSize`, `fallbackImageUrl`, `houseRules`, `bannedTerms`).
    - Configuration: Static key-value assignments.
    - Connections: Inputs from triggers; output connects to `Build Country List`.
    - Edge Cases: Missing configuration keys will cause downstream code nodes to throw errors.
  - **Build Country List**
    - Type: `n8n-nodes-base.code`
    - Role
: Evaluates the target country list against `countriesToRun` to construct the active processing queue.
    - Configuration: JavaScript parsing logic filtering markets (IT, GB, DE) with associated city coordinates and macro-areas.
    - Connections: Input from `Set Configurations`; output connects to `Loop per Country`.
    - Edge Cases: Throws an explicit error if `countriesToRun` matches no configured countries.

---

#### Block 1.2: Forecast Data Ingestion
- **Overview:** Loops through each country in the active queue, sets up city-level batches, fetches 3-day meteorological data from Open-Meteo, and aggregates responses into compact datasets.
- **Nodes Involved:** `Loop per Country`, `Set City List`, `Get Weather Forecast`, `Aggregate Forecast Data`
- **Node Details:**
  - **Loop per Country**
    - Type: `n8n-nodes-base.splitInBatches`
    - Role: Controls batch iteration across the selected country items.
    - Configuration: Default batch splitting.
    - Connections: Input from `Build Country List` and `Upload Article JSON to S3` (loopback); outputs connect to `Summarize Run` (done) and `Set City List` (loop).
    - Edge Cases: Infinite loops prevented by built-in batch termination when items are exhausted.
  - **Set City List**
    - Type: `n8n-nodes-base.code`
    - Role: Extracts the city array for the current country item.
    - Configuration: JavaScript mapping of city objects.
    - Connections: Input from `Loop per Country`; output connects to `Get Weather Forecast`.
    - Edge Cases: Malformed country definitions will fail the mapping.
  - **Get Weather Forecast**
    - Type: `n8n-nodes-base.httpRequest`
    - Role: Fetches daily weather metrics from the Open-Meteo API for each city.
    - Configuration: GET request to `https://api.open-meteo.com/v1/forecast` using query parameters for latitude, longitude, daily metrics (`weather_code`, `temperature_2m_max/min`, `precipitation_sum`, `precipitation_probability_max`, `wind_speed_10m_max`, `wind_gusts_10m_max`), automatic timezone, and 3 forecast days. Enabled 3 retries with 2-second waits.
    - Connections: Input from `Set City List`; output connects to `Aggregate Forecast Data`.
    - Edge Cases: API rate limits, network timeouts, or invalid coordinates. Configured with `neverError: true` and retry policies.
  - **Aggregate Forecast Data**
    - Type: `n8n-nodes-base.code`
    - Role: Normalizes raw Open-Meteo responses, translates WMO weather codes, and builds a compact prompt dataset grouped by macro-areas.
    - Configuration: JavaScript array reduction and validation.
    - Connections: Input from `Get Weather Forecast`; output connects to `Weather Analysis Chain`.
    - Edge Cases: Throws a fatal error if all city requests fail (`if (!allCitiesWeather.length) throw new Error(...)`).

---

#### Block 1.3: Meteorological Analysis & Source Verification
- **Overview:** Leverages Anthropic Claude to generate a structured weather analysis, cross-checks against optional secondary sources, handles source degradation alerts, and computes exact ground-truth records in code.
- **Nodes Involved:** `Weather Analysis Chain`, `Claude Analysis Model`, `Retrieve Secondary Source`, `Normalize Secondary Source`, `Sources Degraded?`, `Slack - Source Unavailable`, `Source Verification Chain`, `Claude Verification Model`, `Compute Verified Data`
- **Node Details:**
  - **Weather Analysis Chain**
    - Type: `@n8n/n8n-nodes-langchain.chainLlm`
    - Role: AI text generation node creating structured meteorological summaries per macro-area.
    - Configuration: Uses localized prompt templates requesting precipitation, phenomena, sky, wind, and temperature summaries.
    - Connections: Input from `Aggregate Forecast Data`, connected to `Claude Analysis Model`; output connects to `Retrieve Secondary Source`.
    - Edge Cases: LLM output truncation or API auth errors.
  - **Claude Analysis Model**
    - Type: `@n8n/n8n-nodes-langchain.lmChatAnthropic`
    - Role: LLM language model provider for weather analysis.
    - Configuration: Model set to `Claude Sonnet 5` with `maxTokensToSample: 4096`. Requires Anthropic API credentials.
    - Connections: Connected to `Weather Analysis Chain`.
    - Edge Cases: Authentication failure or rate limits.
  - **Retrieve Secondary Source**
    - Type: `n8n-nodes-base.httpRequest`
    - Role: Fetches an optional secondary weather URL for cross-referencing.
    - Configuration: GET request with 15-second timeout, `neverError: true`, full response format, and locale headers. Configured with `executeOnce: true`.
    - Connections: Input from `Weather Analysis Chain`; output connects to `Normalize Secondary Source`.
    - Edge Cases: Destination down or returning 404/500 errors (handled gracefully via `continueRegularOutput`).
  - **Normalize Secondary Source**
    - Type: `n8n-nodes-base.code`
    - Role: Sanitizes and validates secondary source HTML/text responses, enforcing minimum character limits and status code checks.
    - Configuration: JavaScript text cleaning and length verification.
    - Connections: Input from `Retrieve Secondary Source`; outputs connect to `Source Verification Chain` and `Sources Degraded?`.
    - Edge Cases: SEO error pages returning HTTP 200 with menu text are successfully discarded if shorter than 200 characters.
  - **Sources Degraded?**
    - Type: `n8n-nodes-base.if`
    - Role: Checks if a secondary source was configured but returned no usable content.
    - Configuration: Evaluates `={{ $json.sourceConfigured && $json.sourcesAvailable < 1 }}`.
    - Connections: Input from `Normalize Secondary Source`; true output connects to `Slack - Source Unavailable`.
    - Edge Cases: None.
  - **Slack - Source Unavailable**
    - Type: `n8n-nodes-base.slack`
    - Role: Sends warning notifications to Slack when secondary sources fail.
    - Configuration: Posts formatted alert text to a selected Slack channel using Slack credentials.
    - Connections: Input from `Sources Degraded?`.
    - Edge Cases: Slack API failures (mitigated by `continueRegularOutput`).
  - **Source Verification Chain**
    - Type: `@n8n/n8n-nodes-langchain.chainLlm`
    - Role: Compares primary and secondary weather data to classify agreements or discrepancies.
    - Configuration: Prompt template enforcing fail-safe handling of unavailable markers.
    - Connections: Input from `Normalize Secondary Source`, connected to `Claude Verification Model`; output connects to `Compute Verified Data`.
    - Edge Cases: LLM failures handled by retry configurations.
  - **Claude Verification Model**
    - Type: `@n8n/n8n-nodes-langchain.lmChatAnthropic`
    - Role: LLM language model provider for source verification.
    - Configuration: Model set to `Claude Sonnet 5` with `maxTokensToSample: 4096`. Requires Anthropic API credentials.
    - Connections: Connected to `Source Verification Chain`.
    - Edge Cases: API limits.
  - **Compute Verified Data**
    - Type: `n8n-nodes-base.code`
    - Role: Determines deterministic ground-truth values and records (windiest, wettest, hottest areas) in JavaScript.
    - Configuration: JavaScript data aggregation resolving ties and establishing numerical baselines.
    - Connections: Input from `Source Verification Chain`; output connects to `Article Writing Chain`.
    - Edge Cases: Missing daily metrics fallback to default numerical states.

---

#### Block 1.4: Drafting, QA Gates & Rewriting
- **Overview:** Writes the localized weather article, performs multi-level AI quality reviews, handles automated rewrites for failing articles, and applies deterministic safety guardrails.
- **Nodes Involved:** `Article Writing Chain`, `Claude Writing Model`, `Parse Article Output`, `QA Review Process`, `Claude QA Model`, `QA Results Parser`, `Claude Parser Enhancement`, `Check QA Success`, `Attach QA Verdict`, `Apply Guardrails Post-QA`, `Article Rewrite Chain`, `Claude Rewriting Model`, `Rewrite Results Parser`, `Integrate Rewritten Content`, `Second QA Review`, `Claude - QA Re-check`, `QA Re-check Parser`, `Finalize QA (Retry)`
- **Node Details:**
  - **Article Writing Chain**
    - Type: `@n8n/n8n-nodes-langchain.chainLlm`
    - Role: Generates the structured HTML weather article and plain-text title.
    - Configuration: Prompt enforcing strict HTML tags (`<h1>`, `<h2>`, `<p>`, `<b>`), word limits (<240 words), and ground-truth compliance.
    - Connections: Input from `Compute Verified Data`, connected to `Claude Writing Model`; output connects to `Parse Article Output`.
    - Edge Cases: Model hallucination (mitigated by subsequent QA gates).
  - **Claude Writing Model**
    - Type: `@n8n/n8n-nodes-langchain.lmChatAnthropic`
    - Role: LLM language model provider for article drafting.
    - Configuration: Model set to `Claude Sonnet 5` with `maxTokensToSample: 8000`. Requires Anthropic API credentials.
    - Connections: Connected to `Article Writing Chain`.
    - Edge Cases: Rate limits.
  - **Parse Article Output**
    - Type: `n8n-nodes-base.code`
    - Role: Splits raw writer output into clean HTML body and title strings using separators.
    - Configuration: JavaScript string parsing and regex extraction.
    - Connections: Input from `Article Writing Chain`; output connects to `QA Review Process`.
    - Edge Cases: Missing separators fallback to header tag extraction.
  - **QA Review Process**
    - Type: `@n8n/n8n-nodes-langchain.chainLlm`
    - Role: Evaluates article quality against 10 strict editorial and factual rules.
    - Configuration: Structured output parser chain enforcing JSON schema (`verdict`, `severity`, `issues`, `summary`).
    - Connections: Input from `Parse Article Output`, connected to `Claude QA Model` and `QA Results Parser`; output connects to `Check QA Success`.
    - Edge Cases: Malformed JSON output caught by downstream parser enhancement.
  - **Claude QA Model**
    - Type: `@n8n/n8n-nodes-langchain.lmChatAnthropic`
    - Role: LLM model for primary QA checks (`Claude Sonnet 5`).
    - Connections: Connected to `QA Review Process`.
  - **QA Results Parser**
    - Type: `@n8n/n8n-nodes-langchain.outputParserStructured`
    - Role: Enforces structured schema compliance on QA results.
    - Configuration: Manual schema definition with fail-closed retry instructions.
    - Connections: Connected to `QA Review Process` and `Claude Parser Enhancement`.
  - **Claude Parser Enhancement**
    - Type: `@n8n/n8n-nodes-langchain.lmChatAnthropic`
    - Role: Haiku model (`Claude Haiku 5.5`) utilized for auto-fixing malformed parser outputs.
    - Connections: Connected to `QA Results Parser`, `Rewrite Results Parser`, and `QA Re-check Parser`.
  - **Check QA Success**
    - Type: `n8n-nodes-base.if`
    - Role: Evaluates whether the QA verdict is PASS.
    - Configuration: Checks `={{ $json.output.verdict }} === 'PASS'`.
    - Connections: Input from `QA Review Process`; true branch connects to `Attach QA Verdict`, false branch connects to `Article Rewrite Chain`.
  - **Attach QA Verdict**
    - Type: `n8n-nodes-base.code`
    - Role: Appends passing QA metadata to the article payload.
    - Configuration: JavaScript object spread.
    - Connections: Input from `Check QA Success` (true); output connects to `Apply Guardrails Post-QA`.
  - **Article Rewrite Chain**
    - Type: `@n8n/n8n-nodes-langchain.chainLlm`
    - Role: Rewrites failing articles addressing specific QA issues.
    - Configuration: Structured output parser enforcing JSON replacement schema (`title`, `articleHtml`).
    - Connections: Input from `Check QA Success` (false), connected to `Claude Rewriting Model` and `Rewrite Results Parser`; output connects to `Integrate Rewritten Content`.
  - **Claude Rewriting Model**
    - Type: `@n8n/n8n-nodes-langchain.lmChatAnthropic`
    - Role: LLM model for rewriting (`Claude Sonnet 5`).
    - Connections: Connected to `Article Rewrite Chain`.
  - **Rewrite Results Parser**
    - Type: `@n8n/n8n-nodes-langchain.outputParserStructured`
    - Role: Enforces schema on rewritten output.
    - Connections: Connected to `Article Rewrite Chain` and `Claude Parser Enhancement`.
  - **Integrate Rewritten Content**
    - Type: `n8n-nodes-base.code`
    - Role: Merges rewritten title and HTML into the original article structure.
    - Configuration: JavaScript object merging.
    - Connections: Input from `Article Rewrite Chain`; output connects to `Second QA Review`.
  - **Second QA Review**
    - Type: `@n8n/n8n-nodes-langchain.chainLlm`
    - Role: Re-evaluates rewritten articles using the same 10-point QA criteria.
    - Configuration: Structured output chain (`Claude Sonnet 5` + `QA Re-check Parser`).
    - Connections: Input from `Integrate Rewritten Content`, connected to `Claude - QA Re-check` and `QA Re-check Parser`; output connects to `Finalize QA (Retry)`.
  - **Claude - QA Re-check**
    - Type: `@n8n/n8n-nodes-langchain.lmChatAnthropic`
    - Role: LLM model for second QA pass (`Claude Sonnet 5`).
    - Connections: Connected to `Second QA Review`.
  - **QA Re-check Parser**
    - Type: `@n8n/n8n-nodes-langchain.outputParserStructured`
    - Role: Enforces schema on second QA review.
    - Connections: Connected to `Second QA Review` and `Claude Parser Enhancement`.
  - **Finalize QA (Retry)**
    - Type: `n8n-nodes-base.code`
    - Role: Finalizes second QA pass results (fails remain published with a review flag, never dropped).
    - Configuration: JavaScript object mapping.
    - Connections: Input from `Second QA Review`; output connects to `Apply Guardrails Post-QA`.
  - **Apply Guardrails Post-QA**
    - Type: `n8n-nodes-base.code`
    - Role: Runs deterministic code checks against warning terminology, color mentions, negation contexts, and banned terms.
    - Configuration: JavaScript regex pattern matching across plain-text article content.
    - Connections: Inputs from `Attach QA Verdict` and `Finalize QA (Retry)`; output connects to `Write Image Scene`.
    - Edge Cases: None (operates purely deterministically).

---

#### Block 1.5: Asset Generation & CMS Delivery
- **Overview:** Calibrates image scene descriptions with Claude, generates header images via OpenAI (with fallbacks), converts binary data, uploads files and structured JSON to S3 storage, logs execution data, and controls loop continuation.
- **Nodes Involved:** `Write Image Scene`, `Claude - Image Scene`, `Build Image Prompt`, `Generate Image (OpenAI)`, `Image OK?`, `Prepare Image`, `Convert Image to File`, `Upload Image to S3`, `Set Image URL`, `Use Fallback Image`, `Build Article JSON`, `Upload Article JSON to S3`, `Summarize Run`, `Log Run Data`
- **Node Details:**
  - **Write Image Scene**
    - Type: `@n8n/n8n-nodes-langchain.chainLlm`
    - Role: Generates a photorealistic photographic scene description calibrated against ground-truth weather metrics.
    - Configuration: Prompt enforcing strict visual intensity rules (preventing disaster imagery or wet pavement at 0mm precipitation).
    - Connections: Input from `Apply Guardrails Post-QA`, connected to `Claude - Image Scene`; output connects to `Build Image Prompt`.
    - Edge Cases: Model token limits.
  - **Claude - Image Scene**
    - Type: `@n8n/n8n-nodes-langchain.lmChatAnthropic`
    - Role: LLM model for scene description (`Claude Sonnet 5`).
    - Connections: Connected to `Write Image Scene`.
  - **Build Image Prompt**
    - Type: `n8n-nodes-base.set`
    - Role: Appends editorial style modifiers to the generated scene description.
    - Configuration: JavaScript string formatting.
    - Connections: Input from `Write Image Scene`; output connects to `Generate Image (OpenAI)`.
  - **Generate Image (OpenAI)**
    - Type: `n8n-nodes-base.httpRequest`
    - Role: Calls the OpenAI Images API to render header graphics.
    - Configuration: POST request to `https://api.openai.com/v1/images/generations` with 180-second timeout, JSON body containing model, prompt, size (`1536x1024`), and count. Authenticated via OpenAI API credentials.
    - Connections: Input from `Build Image Prompt`; output connects to `Image OK?`.
    - Edge Cases: API timeouts, safety filter rejections (handled by `neverError: true` and fallback logic).
  - **Image OK?**
    - Type: `n8n-nodes-base.if`
    - Role: Verifies if OpenAI successfully returned base64 image data.
    - Configuration: Evaluates `={{ !!($json.data && $json.data[0] && $json.data[0].b64_json) }}`.
    - Connections: Input from `Generate Image (OpenAI)`; true branch connects to `Prepare Image`, false branch connects to `Use Fallback Image`.
  - **Prepare Image**
    - Type: `n8n-nodes-base.set`
    - Role: Extracts base64 image payload and formulates the target S3 storage key.
    - Configuration: Dynamic timestamp and country code path assignment.
    - Connections: Input from `Image OK?` (true); output connects to `Convert Image to File`.
  - **Convert Image to File**
    - Type: `n8n-nodes-base.convertToFile`
    - Role: Converts base64 image data into binary PNG file format.
    - Configuration: Mime type `image/png` with filename extraction.
    - Connections: Input from `Prepare Image`; output connects to `Upload Image to S3`.
  - **Upload Image to S3**
    - Type: `n8n-nodes-base.s3`
    - Role: Uploads the generated PNG image to S3-compatible storage.
    - Configuration: Upload operation configured with bucket name, file name, and S3 credentials. Enabled 3 retries.
    - Connections: Input from `Convert Image to File`; output connects to `Set Image URL`.
    - Edge Cases: S3 credential or network errors.
  - **Set Image URL**
    - Type: `n8n-nodes-base.set`
    - Role: Sets the S3 storage URI and marks the image as AI-generated.
    - Configuration: Assigns `imageUri` and `imageIsAiGenerated: true`.
    - Connections: Input from `Upload Image to S3`; output connects to `Build Article JSON`.
  - **Use Fallback Image**
    - Type: `n8n-nodes-base.set`
    - Role: Fallback mechanism when OpenAI image generation fails.
    - Configuration: Assigns fallback image URL and sets `imageIsAiGenerated: false`.
    - Connections: Input from `Image OK?` (false); output connects to `Build Article JSON`.
  - **Build Article JSON**
    - Type: `n8n-nodes-base.code`
    - Role: Packages metadata, HTML content (including conditional NEEDS REVIEW warning banners), QA results, and regional data into a CMS-agnostic JSON payload.
    - Configuration: JavaScript payload construction.
    - Connections: Inputs from `Set Image URL` and `Use Fallback Image`; output connects to `Upload Article JSON to S3`.
  - **Upload Article JSON to S3**
    - Type: `n8n-nodes-base.s3`
    - Role: Uploads the structured article JSON payload to S3 storage.
    - Configuration: S3 upload operation (`fileContent` from expression, `binaryData: false`). Enabled 3 retries.
    - Connections: Input from `Build Article JSON`; output loops back to `Loop per Country`.
  - **Summarize Run**
    - Type: `n8n-nodes-base.code`
    - Role: Compiles batch summary metrics after all countries have been processed.
    - Configuration: JavaScript aggregation reading from `Build Country List`.
    - Connections: Input from `Loop per Country` (done); output connects to `Log Run Data`.
  - **Log Run Data**
    - Type: `n8n-nodes-base.dataTable`
    - Role: Writes execution summary rows to the `article_runs` Data Table.
    - Configuration: Maps fields (`runDate`, `countriesProcessed`, `countries`, `completedAt`, `mode`) to Data Table schema.
    - Connections: Input from `Summarize Run`.
    - Edge Cases: Missing table schema will cause write errors.

---

#### Block 1.6: Monitoring & Error Handling
- **Overview:** Catches unhandled workflow execution errors and runs a scheduled watchdog to alert on missing scheduled runs.
- **Nodes Involved:** `Error Trigger`, `Format Error Alert`, `Slack - Error Alert`, `Watchdog (Mon 09:00)`, `Fetch Today's Runs`, `Check Run Completed`, `Run Missing?`, `Slack - Run Missing Alert`
- **Node Details:**
  - **Error Trigger**
    - Type: `n8n-nodes-base.errorTrigger`
    - Role: Global error-handling entry point.
    - Configuration: Triggers upon any unhandled workflow failure.
    - Connections: Output connects to `Format Error Alert`.
  - **Format Error Alert**
    - Type: `n8n-nodes-base.code`
    - Role: Formats error context into a readable Slack alert message defensively.
    - Configuration: JavaScript string formatting reading execution metadata.
    - Connections: Input from `Error Trigger`; output connects to `Slack - Error Alert`.
  - **Slack - Error Alert**
    - Type: `n8n-nodes-base.slack`
    - Role: Posts execution crash alerts to Slack.
    - Configuration: Webhook channel alert using Slack credentials.
    - Connections: Input from `Format Error Alert`.
  - **Watchdog (Mon 09:00)**
    - Type: `n8n-nodes-base.scheduleTrigger`
    - Role: Scheduled watchdog entry point (`0 9 * * 1`, 3 hours after main run).
    - Configuration: Cron expression for Mondays at 09:00.
    - Connections: Output connects to `Fetch Today's Runs`.
  - **Fetch Today's Runs**
    - Type: `n8n-nodes-base.dataTable`
    - Role: Queries the `article_runs` Data Table for today's execution entries.
    - Configuration: Filter matching `runDate` against current date. `alwaysOutputData` enabled.
    - Connections: Input from `Watchdog (Mon 09:00)`; output connects to `Check Run Completed`.
  - **Check Run Completed**
    - Type: `n8n-nodes-base.code`
    - Role: Evaluates whether any non-test run completed successfully today.
    - Configuration: JavaScript array filtering.
    - Connections: Input from `Fetch Today's Runs`; output connects to `Run Missing?`.
  - **Run Missing?**
    - Type: `n8n-nodes-base.if`
    - Role: Checks if required run records are absent.
    - Configuration: Evaluates `={{ $json.runMissing }}`.
    - Connections: Input from `Check Run Completed`; true branch connects to `Slack - Run Missing Alert`.
  - **Slack - Run Missing Alert**
    - Type: `n8n-nodes-base.slack`
    - Role: Alerts administrators via Slack when a scheduled run crashes without completion.
    - Configuration: Slack channel alert message.
    - Connections: Input from `Run Missing?` (true).

---

### 3. Summary Table

| Node Name | Node Type | Functional Role | Input Node(s) | Output Node(s) | Sticky Note |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Manual Trigger | n8n-nodes-base.manualTrigger | Entry point for manual executions | None | Set Configurations | Start and configure |
| Weekly Trigger at 6 AM | n8n-nodes-base.scheduleTrigger | Cron schedule for weekly runs | None | Set Configurations | Start and configure |
| Set Configurations | n8n-nodes-base.set | Assigns global configuration variables | Manual Trigger, Weekly Trigger at 6 AM | Build Country List | Start and configure |
| Build Country List | n8n-nodes-base.code | Parses and filters target country matrix | Set Configurations | Loop per Country | Start and configure |
| Loop per Country | n8n-nodes-base.splitInBatches | Iterates country processing queue | Build Country List, Upload Article JSON to S3 | Summarize Run, Set City List | Country loop control |
| Summarize Run | n8n-nodes-base.code | Compiles run completion metrics | Loop per Country | Log Run Data | Run completion log |
| Log Run Data | n8n-nodes-base.dataTable | Writes execution log to Data Table | Summarize Run | None | Run completion log |
| Set City List | n8n-nodes-base.code | Extracts city list for current country | Loop per Country | Get Weather Forecast | Fetch city forecasts |
| Get Weather Forecast | n8n-nodes-base.httpRequest | Fetches Open-Meteo weather forecasts | Set City List | Aggregate Forecast Data | Fetch city forecasts |
| Aggregate Forecast Data | n8n-nodes-base.code | Normalizes weather responses into compact data | Get Weather Forecast | Weather Analysis Chain | Fetch city forecasts |
| Weather Analysis Chain | @n8n/n8n-nodes-langchain.chainLlm | Generates meteorological summary via Claude | Aggregate Forecast Data | Retrieve Secondary Source | Analyze weather data |
| Claude Analysis Model | @n8n/n8n-nodes-langchain.lmChatAnthropic | LLM model for weather analysis | None | None | Analyze weather data |
| Retrieve Secondary Source | n8n-nodes-base.httpRequest | Fetches optional secondary source URL | Weather Analysis Chain | Normalize Secondary Source | Prepare source verification |
| Normalize Secondary Source | n8n-nodes-base.code | Sanitizes and validates secondary source text | Retrieve Secondary Source | Source Verification Chain, Sources Degraded? | Prepare source verification |
| Sources Degraded? | n8n-nodes-base.if | Checks if secondary source failed | Normalize Secondary Source | Slack - Source Unavailable | Source degradation alert |
| Slack - Source Unavailable | n8n-nodes-base.slack | Sends Slack alert on secondary source failure | Sources Degraded? | None | Source degradation alert |
| Source Verification Chain | @n8n/n8n-nodes-langchain.chainLlm | Cross-checks primary and secondary sources | Normalize Secondary Source | Compute Verified Data | Verify weather facts |
| Claude Verification Model | @n8n/n8n-nodes-langchain.lmChatAnthropic | LLM model for source verification | None | None | Verify weather facts |
| Compute Verified Data | n8n-nodes-base.code | Computes ground-truth facts and records in code | Source Verification Chain | Article Writing Chain | Verify weather facts |
| Article Writing Chain | @n8n/n8n-nodes-langchain.chainLlm | Generates weather article HTML and title | Compute Verified Data | Parse Article Output | Write article draft |
| Claude Writing Model | @n8n/n8n-nodes-langchain.lmChatAnthropic | LLM model for article drafting | None | None | Write article draft |
| Parse Article Output | n8n-nodes-base.code | Parses writer output into HTML and title | Article Writing Chain | QA Review Process | Write article draft |
| QA Review Process | @n8n/n8n-nodes-langchain.chainLlm | Evaluates article quality against 10 criteria | Parse Article Output | Check QA Success | Review article quality |
| Claude QA Model | @n8n/n8n-nodes-langchain.lmChatAnthropic | LLM model for QA review | None | None | Review article quality |
| QA Results Parser | @n8n/n8n-nodes-langchain.outputParserStructured | Enforces JSON schema on QA results | None | None | Review article quality |
| Claude Parser Enhancement | @n8n/n8n-nodes-langchain.lmChatAnthropic | Haiku model for parser error recovery | None | None | Review article quality |
| Check QA Success | n8n-nodes-base.if | Evaluates QA pass/fail verdict | QA Review Process | Attach QA Verdict, Article Rewrite Chain | Review article quality |
| Attach QA Verdict | n8n-nodes-base.code | Attaches passing QA metadata | Check QA Success | Apply Guardrails Post-QA | Finalize first QA pass |
| Article Rewrite Chain | @n8n/n8n-nodes-langchain.chainLlm | Rewrites failing articles based on QA feedback | Check QA Success | Integrate Rewritten Content | Rewrite failed article |
| Claude Rewriting Model | @n8n/n8n-nodes-langchain.lmChatAnthropic | LLM model for article rewriting | None | None | Rewrite failed article |
| Rewrite Results Parser | @n8n/n8n-nodes-langchain.outputParserStructured | Enforces JSON schema on rewrite results | None | None | Rewrite failed article |
| Integrate Rewritten Content | n8n-nodes-base.code | Integrates rewritten title and HTML | Article Rewrite Chain | Second QA Review | Rewrite failed article |
| Second QA Review | @n8n/n8n-nodes-langchain.chainLlm | Re-checks rewritten articles | Integrate Rewritten Content | Finalize QA (Retry) | Recheck rewritten article |
| Claude - QA Re-check | @n8n/n8n-nodes-langchain.lmChatAnthropic | LLM model for second QA pass | None | None | Recheck rewritten article |
| QA Re-check Parser | @n8n/n8n-nodes-langchain.outputParserStructured | Enforces JSON schema on re-check | None | None | Recheck rewritten article |
| Finalize QA (Retry) | n8n-nodes-base.code | Finalizes second QA pass results | Second QA Review | Apply Guardrails Post-QA | Recheck rewritten article |
| Apply Guardrails Post-QA | n8n-nodes-base.code | Runs deterministic guardrails on warnings/terms | Attach QA Verdict, Finalize QA (Retry) | Write Image Scene | Apply deterministic guardrails |
| Write Image Scene | @n8n/n8n-nodes-langchain.chainLlm | Generates calibrated image scene description | Apply Guardrails Post-QA | Build Image Prompt | Generate article image |
| Claude - Image Scene | @n8n/n8n-nodes-langchain.lmChatAnthropic | LLM model for image scene generation | None | None | Generate article image |
| Build Image Prompt | n8n-nodes-base.set | Appends editorial style modifiers to prompt | Write Image Scene | Generate Image (OpenAI) | Generate article image |
| Generate Image (OpenAI) | n8n-nodes-base.httpRequest | Requests header image from OpenAI API | Build Image Prompt | Image OK? | Generate article image |
| Image OK? | n8n-nodes-base.if | Verifies successful OpenAI image response | Generate Image (OpenAI) | Prepare Image, Use Fallback Image | Generate article image |
| Prepare Image | n8n-nodes-base.set | Extracts base64 image and forms S3 key | Image OK? | Convert Image to File | Store generated image |
| Convert Image to File | n8n-nodes-base.convertToFile | Converts base64 image data to binary PNG file | Prepare Image | Upload Image to S3 | Store generated image |
| Upload Image to S3 | n8n-nodes-base.s3 | Uploads binary image PNG to S3 storage | Convert Image to File | Set Image URL | Store generated image |
| Set Image URL | n8n-nodes-base.set | Sets S3 image URI and metadata flag | Upload Image to S3 | Build Article JSON | Store generated image |
| Use Fallback Image | n8n-nodes-base.set | Fallback handler when image generation fails | Image OK? | Build Article JSON | Package and upload article |
| Build Article JSON | n8n-nodes-base.code | Packages CMS-agnostic JSON payload and banner | Set Image URL, Use Fallback Image | Upload Article JSON to S3 | Package and upload article |
| Upload Article JSON to S3 | n8n-nodes-base.s3 | Uploads article JSON payload to S3 storage | Build Article JSON | Loop per Country | Package and upload article |
| Error Trigger | n8n-nodes-base.errorTrigger | Catches unhandled workflow execution errors | None | Format Error Alert | Workflow error alert |
| Format Error Alert | n8n-nodes-base.code | Formats workflow execution error message | Error Trigger | Slack - Error Alert | Workflow error alert |
| Slack - Error Alert | n8n-nodes-base.slack | Posts execution crash alerts to Slack | Format Error Alert | None | Workflow error alert |
| Watchdog (Mon 09:00) | n8n-nodes-base.scheduleTrigger | Scheduled watchdog entry point for run checks | None | Fetch Today's Runs | Scheduled run watchdog |
| Fetch Today's Runs | n8n-nodes-base.dataTable | Queries `article_runs` table for today's runs | Watchdog (Mon 09:00) | Check Run Completed | Scheduled run watchdog |
| Check Run Completed | n8n-nodes-base.code | Verifies presence of completed run entries | Fetch Today's Runs | Run Missing? | Scheduled run watchdog |
| Run Missing? | n8n-nodes-base.if | Checks if scheduled run failed or crashed | Check Run Completed | Slack - Run Missing Alert | Scheduled run watchdog |
| Slack - Run Missing Alert | n8n-nodes-base.slack | Alerts administrators of missing scheduled runs | Run Missing? | None | Scheduled run watchdog |

---

### 4. Reproducing the Workflow from Scratch

Rebuild the workflow manually in n8n by following these sequential steps:

1. **Create Entry Points & Configuration Nodes:**
   - Add a **Manual Trigger** node.
   - Add a **Schedule Trigger** node (`Weekly Trigger at 6 AM`) configured with cron expression `0 6 * * 1`.
   - Add a **Set** node (`Set Configurations`) and assign global string values for `brandName`, `countriesToRun` (e.g., `IT,GB,DE`), `s3Bucket`, `s3Prefix`, `imageModel`, `imageSize`, `fallbackImageUrl`, `houseRules`, and `bannedTerms`.
   - Connect both triggers to `Set Configurations`.

2. **Set Up Country and City Processing Matrix:**
   - Add a **Code** node (`Build Country List`) to parse market configurations and city arrays (with latitude, longitude, and macro-areas). Connect `Set Configurations` to this node.
   - Add a **Split in Batches** node (`Loop per Country`) connected to `Build Country List`.
   - Add a **Code** node (`Set City List`) connected to the loop output, mapping city arrays for batch requests.
   - Add an **HTTP Request** node (`Get Weather Forecast`) configured for `https://api.open-meteo.com/v1/forecast` with query parameters (`latitude`, `longitude`, `daily`, `timezone=auto`, `forecast_days=3`, `wind_speed_unit=kmh`). Enable retries (3 tries, 2-second wait). Connect `Set City List` to this node.
   - Add a **Code** node (`Aggregate Forecast Data`) connected to `Get Weather Forecast` to compile compact macro-area weather datasets.

3. **Configure Meteorological Analysis & Source Verification:**
   - Add an **Advanced AI Chain** node (`Weather Analysis Chain`) connected to `Aggregate Forecast Data`. Link it to an **Anthropic Chat Model** (`Claude Analysis Model`) configured with model `claude-sonnet-5`.
   - Add an HTTP Request node (`Retrieve Secondary Source`) connected to `Weather Analysis Chain`, requesting `secondarySourceUrl` with locale headers (`executeOnce: true`, `neverError: true`).
   - Add a **Code** node (`Normalize Secondary Source`) connected to `Retrieve Secondary Source` to clean and validate text length.
   - Add an **If** node (`Sources Degraded?`) connected to `Normalize Secondary Source` checking if source was configured but unavailable. Connect true output to a **Slack** node (`Slack - Source Unavailable`).
   - Add an **Advanced AI Chain** node (`Source Verification Chain`) connected to `Normalize Secondary Source`. Link it to an **Anthropic Chat Model** (`Claude Verification Model`, `claude-sonnet-5`).
   - Add a **Code** node (`Compute Verified Data`) connected to `Source Verification Chain` to calculate exact ground-truth weather records in JavaScript.

4. **Implement Article Writing, QA, and Rewriting Pipeline:**
   - Add an **Advanced AI Chain** node (`Article Writing Chain`) connected to `Compute Verified Data`. Link it to an **Anthropic Chat Model** (`Claude Writing Model`, `claude-sonnet-5`).
   - Add a **Code** node (`Parse Article Output`) connected to `Article Writing Chain` to split HTML and titles.
   - Add an **Advanced AI Chain** node (`QA Review Process`) connected to `Parse Article Output`, linked to an **Anthropic Chat Model** (`Claude QA Model`, `claude-sonnet-5`) and a **Structured Output Parser** (`QA Results Parser`) enhanced by a **Claude Haiku 5.5** model (`Claude Parser Enhancement`).
   - Add an **If** node (`Check QA Success`) connected to `QA Review Process` verifying if verdict equals `PASS`.
   - *If PASS:* Connect true output to a **Code** node (`Attach QA Verdict`) and then to `Apply Guardrails Post-QA`.
   - *If FAIL:* Connect false output to an **Advanced AI Chain** node (`Article Rewrite Chain`) linked to `Claude Rewriting Model` (`claude-sonnet-5`) and a structured parser (`Rewrite Results Parser` + `Claude Parser Enhancement`).
   - Connect `Article Rewrite Chain` to a **Code** node (`Integrate Rewritten Content`), then to a second **Advanced AI Chain** (`Second QA Review`) linked to `Claude - QA Re-check` (`claude-sonnet-5`) and `QA Re-check Parser`. Connect to a **Code** node (`Finalize QA (Retry)`) and then to `Apply Guardrails Post-QA`.
   - Add a **Code** node (`Apply Guardrails Post-QA`) executing deterministic warning and banned-term regex checks.

5. **Build Image Generation & S3 Storage Blocks:**
   - Add an **Advanced AI Chain** node (`Write Image Scene`) connected to `Apply Guardrails Post-QA`. Link to an **Anthropic Chat Model** (`Claude - Image Scene`, `claude-sonnet-5`).
   - Add a **Set** node (`Build Image Prompt`) connected to `Write Image Scene` to append style modifiers.
   - Add an **HTTP Request** node (`Generate Image (OpenAI)`) connected to `Build Image Prompt`, configured via POST to `https://api.openai.com/v1/images/generations` with OpenAI API credentials.
   - Add an **If** node (`Image OK?`) connected to `Generate Image (OpenAI)` verifying base64 response presence.
   - *If OK:* Connect true output to a **Set** node (`Prepare Image`), then to a **Convert to File** node (`Convert Image to File`), then to an **S3** node (`Upload Image to S3`), and then to a **Set** node (`Set Image URL`).
   - *If NOT OK:* Connect false output to a **Set** node (`Use Fallback Image`).
   - Connect both `Set Image URL` and `Use Fallback Image` to a **Code** node (`Build Article JSON`).
   - Connect `Build Article JSON` to an **S3** node (`Upload Article JSON to S3`) using S3 credentials to store the payload, and wire its output back to `Loop per Country` to complete the loop.
   - After the loop completes (`Loop per Country` done output), add a **Code** node (`Summarize Run`) connected to a **Data Table** node (`Log Run Data`) targeting the `article_runs` table.

6. **Configure Monitoring & Error Handling:**
   - Add an **Error Trigger** node connected to a **Code** node (`Format Error Alert`) and a **Slack** node (`Slack - Error Alert`).
   - Add a **Schedule Trigger** node (`Watchdog (Mon 09:00)`) configured with cron `0 9 * * 1`.
   - Connect the watchdog to a **Data Table** node (`Fetch Today's Runs`) querying `article_runs` for today's date (`alwaysOutputData` enabled).
   - Connect `Fetch Today's Runs` to a **Code** node (`Check Run Completed`), then to an **If** node (`Run Missing?`), and connect the true output to a **Slack** node (`Slack - Run Missing Alert`).

---

### 5. General Notes & Resources

| Note Content | Context or Link |
| :--- | :--- |
| This workflow processes free meteorological forecasts from Open-Meteo without requiring API keys. | [Open-Meteo API Documentation](https://open-meteo.com/) |
| Requires an n8n Data Table named `article_runs` with columns `runDate`, `countriesProcessed`, `countries`, `completedAt`, and `mode`. | n8n Data Tables Feature |
| Implements fail-closed QA verification and transparent AI tagging complying with regulatory standards (e.g., EU AI Act, Art. 50). | Regulatory Compliance Guidelines |