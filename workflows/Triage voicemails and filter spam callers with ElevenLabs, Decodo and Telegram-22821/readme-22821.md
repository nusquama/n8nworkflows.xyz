Triage voicemails and filter spam callers with ElevenLabs, Decodo and Telegram

https://n8nworkflows.xyz/workflows/triage-voicemails-and-filter-spam-callers-with-elevenlabs--decodo-and-telegram-22821


# Triage voicemails and filter spam callers with ElevenLabs, Decodo and Telegram

### 1. Workflow Overview

This workflow is designed to automate the intake, filtering, classification, and reporting of incoming shop voicemails while monitoring customer satisfaction via weekly Google Maps reviews. It stops telemarketers, robocalls, and spam before they interrupt staff, and transforms legitimate customer inquiries into structured, actionable audio and text notifications sent directly via Telegram. Additionally, it audits recent reviews to detect if missed phone calls are hurting the business's public reputation.

The workflow logic is partitioned into the following functional blocks:
- **1.1 Input Reception & Deduplication:** Receives webhook payloads from Twilio, extracts call metadata, filters out duplicate retries, and initializes business configuration variables.
- **1.2 Audio Retrieval & Transcription:** Downloads the voicemail audio file and sends it to ElevenLabs for speech-to-text conversion.
- **1.3 Caller Reputation Lookup:** Queries Decodo to search Google for public spam or scam reports associated with the caller's phone number.
- **1.4 AI Classification & Routing:** Uses a DeepSeek large language model with a structured output parser to categorize the voicemail (real customer, follow-up, vendor, or spam), assess urgency, and generate a callback script. A switch node routes the call accordingly.
- **1.5 Notification & Delivery:** Generates a spoken audio brief using ElevenLabs text-to-speech and delivers an audio card with metadata to Telegram for legitimate inquiries, while ignoring spam.
- **1.6 Weekly Review Audit:** Runs on a weekly schedule to scrape recent Google Maps reviews via Apify, filters for low ratings, and uses DeepSeek to analyze if customers are complaining about communication or phone issues, delivering insights to Telegram.

---

### 2. Block-by-Block Analysis

#### 2.1 Input Reception & Deduplication
- **Overview:** Captures incoming Twilio HTTP POST requests, filters duplicate execution attempts based on unique call identifiers, and defines operational shop parameters.
- **Nodes Involved:** `Voicemail Webhook`, `Skip Repeat Call`, `Config`
- **Node Details:**
  - **Voicemail Webhook**
    - *Type & Technical Role:* `n8n-nodes-base.webhook` (Webhook Trigger). Receives POST requests from Twilio when a voicemail recording is completed.
    - *Configuration:* Path set to `voicemail-in`, HTTP method `POST`.
    - *Input/Output:* Trigger node; outputs incoming HTTP body data to `Skip Repeat Call`.
    - *Potential Failures:* Network dropouts or incorrect webhook URLs configured in Twilio.
  - **Skip Repeat Call**
    - *Type & Technical Role:* `n8n-nodes-base.removeDuplicates` (Flow Control). Prevents processing the same call multiple times if Twilio retries the webhook.
    - *Configuration:* Operation set to remove items seen in previous executions; uses expression `={{ ($json.body || $json).CallSid || ($json.body || $json).From }}` as the deduplication key.
    - *Input/Output:* Input from `Voicemail Webhook`; output to `Config`.
    - *Potential Failures:* Expression failure if payload structure varies unexpectedly.
  - **Config**
    - *Type & Technical Role:* `n8n-nodes-base.set` (Data Transformation). Establishes environment and shop variables used throughout the voicemail processing lane.
    - *Configuration:* Assigns business name, shop type, service list, chat IDs, voice IDs, spam keywords, and extracts dynamic fields (`fromNumber`, `callSid`, `recordingUrl`, `durationSeconds`) from the webhook payload.
    - *Input/Output:* Input from `Skip Repeat Call`; output to `Download Recording`.
    - *Potential Failures:* Missing JSON paths if Twilio payload lacks expected keys.

---

#### 2.2 Audio Retrieval & Transcription
- **Overview:** Fetches the raw audio file from the recording URL and converts speech to text using ElevenLabs Scribe.
- **Nodes Involved:** `Download Recording`, `Transcribe Voicemail`
- **Node Details:**
  - **Download Recording**
    - *Type & Technical Role:* `n8n-nodes-base.httpRequest` (Data Retrieval). Downloads the audio file from the carrier URL.
    - *Configuration:* Evaluates the URL suffix, appending `.mp3` if missing. Timeout set to 120,000ms with binary file response format. Configured with 3 retries and 3000ms wait between tries.
    - *Input/Output:* Input from `Config`; output to `Transcribe Voicemail`.
    - *Potential Failures:* HTTP 401 Unauthorized if the carrier restricts access (requires adding Basic Auth credentials with Account SID and Auth Token).
  - **Transcribe Voicemail**
    - *Type & Technical Role:* `n8n-nodes-base.httpRequest` (AI Integration / Speech-to-Text). Sends the downloaded audio file to ElevenLabs.
    - *Configuration:* POST request to `https://api.elevenlabs.io/v1/speech-to-text` using `multipart/form-data`. Uses model `scribe_v1` and binary data field `data`. Uses predefined ElevenLabs API credentials. Retries up to 3 times on failure.
    - *Input/Output:* Input from `Download Recording`; output to `Caller Search Query`.
    - *Potential Failures:* API rate limits, authentication errors, or unsupported audio codecs.

---

#### 2.3 Caller Reputation Lookup
- **Overview:** Constructs a targeted search query for the caller's phone number and queries Decodo to check public spam or scam databases.
- **Nodes Involved:** `Caller Search Query`, `Decodo Caller Reputation`, `Shape Reputation`
- **Node Details:**
  - **Caller Search Query**
    - *Type & Technical Role:* `n8n-nodes-base.set` (Data Transformation). Builds a Google search query string targeting scam reports for the caller's phone number.
    - *Configuration:* Uses expression `={{ '"' + $('Config').first().json.fromNumber + '" spam OR scam OR robocall' }}`.
    - *Input/Output:* Input from `Transcribe Voicemail`; output to `Decodo Caller Reputation`.
  - **Decodo Caller Reputation**
    - *Type & Technical Role:* `n8n-nodes-base.httpRequest` (API Integration). Scrapes Google Search results via Decodo to gather online indicators for the phone number.
    - *Configuration:* POST request to `https://data.decodo.com/v1/scrape`. Sends JSON payload specifying target `google_search`, search query, geo-location, locale, and parsing rules. Uses HTTP Header Authentication (`x-integration: n8n`). Configured with 3 retries.
    - *Input/Output:* Input from `Caller Search Query`; output to `Shape Reputation`.
    - *Potential Failures:* API rate limits, invalid query syntax, or authentication expiration.
  - **Shape Reputation**
    - *Type & Technical Role:* `n8n-nodes-base.set` (Data Transformation). Parses search results and extracts top reputation snippets.
    - *Configuration:* Maps organic search results up to `maxReviewSnippets` configuration limit into a single text block (`numberReputation`), defaulting to a fallback message if empty.
    - *Input/Output:* Input from `Decodo Caller Reputation`; output to `Classify Voicemail`.

---

#### 2.4 AI Classification & Routing
- **Overview:** Evaluates the transcript and reputation data using DeepSeek LLM, parses the structured JSON classification response, and routes the workflow based on the category.
- **Nodes Involved:** `Classify Voicemail`, `DeepSeek V4.1 Flash`, `Classification Parser`, `Route By Category`, `Ignore Spam`
- **Node Details:**
  - **Classify Voicemail**
    - *Type & Technical Role:* `@n8n/n8n-nodes-langchain.chainLlm` (AI Agent / LLM Chain). Combines business context, transcript, caller number, and reputation data to classify the call.
    - *Configuration:* Uses custom prompt defining categories (`real_customer`, `existing_customer_followup`, `vendor_sales`, `spam`), urgency scoring rules, and callback script generation. Connected to an LLM model and output parser.
    - *Input/Output:* Inputs from `Shape Reputation`, `Transcribe Voicemail`, `Config`, `DeepSeek V4.1 Flash` (AI Model), and `Classification Parser` (Output Parser); output to `Route By Category`.
  - **DeepSeek V4.1 Flash**
    - *Type & Technical Role:* `@n8n/n8n-nodes-langchain.lmChatOpenAi` (AI Model). Provides the underlying language model for voicemail classification.
    - *Configuration:* Model set to `deepseek-v4.1-flash`, temperature set to `0.2`. Uses OpenAI API credentials configured for DeepSeek.
    - *Input/Output:* Output connected to `Classify Voicemail`.
  - **Classification Parser**
    - *Type & Technical Role:* `@n8n/n8n-nodes-langchain.outputParserStructured` (AI Output Parser). Forces the LLM response into a strict JSON schema.
    - *Configuration:* Manual JSON schema enforcing keys: `category`, `confidence`, `caller_name`, `vehicle`, `problem`, `urgency`, `callback_script`, and `summary`.
    - *Input/Output:* Output connected to `Classify Voicemail`.
  - **Route By Category**
    - *Type & Technical Role:* `n8n-nodes-base.switch` (Flow Control). Routes items based on the classified category.
    - *Configuration:* Three output rules:
      1. `Real customer`: Matches `={{ $json.output.category }}` equal to `real_customer`.
      2. `Existing customer`: Matches `={{ $json.output.category }}` equal to `existing_customer_followup`.
      3. `Spam or vendor`: Matches non-empty category fallback for spam/vendors.
    - *Input/Output:* Input from `Classify Voicemail`; outputs connect to `Speak Callback Brief` (for customer routes) and `Ignore Spam` (for spam/vendor route).
  - **Ignore Spam**
    - *Type & Technical Role:* `n8n-nodes-base.noOp` (Flow Control / Terminus). Terminal node for spam and vendor calls to prevent further processing.
    - *Configuration:* Default empty settings.
    - *Input/Output:* Input from `Route By Category`; no further outputs.

---

#### 2.5 Notification & Delivery
- **Overview:** Generates an audio briefing using ElevenLabs text-to-speech and sends an audio message with detailed metadata to a Telegram chat.
- **Nodes Involved:** `Speak Callback Brief`, `Send Voicemail Audio`
- **Node Details:**
  - **Speak Callback Brief**
    - *Type & Technical Role:* `n8n-nodes-elevenlabs.elevenLabs` (AI / Text-to-Speech). Converts the generated callback summary into a spoken audio file.
    - *Configuration:* Generates speech using expression template combining business name, caller, vehicle, problem, and callback script. Voice ID set dynamically via `Config`. Output format set to `mp3_44100_64`. Uses ElevenLabs API credentials with 2 retries.
    - *Input/Output:* Input from `Route By Category`; output to `Send Voicemail Audio`.
  - **Send Voicemail Audio**
    - *Type & Technical Role:* `n8n-nodes-base.telegram` (Communication / Messaging). Sends the generated audio file and structured caption to Telegram.
    - *Configuration:* Operation set to `sendAudio` with binary data enabled. Uses chat ID from `Config`. Caption populated via HTML template containing callback necessity, phone number, urgency rating, problem description, and callback script. Uses Telegram API credentials with 3 retries.
    - *Input/Output:* Input from `Speak Callback Brief`; terminal output.
    - *Potential Failures:* Telegram bot token permission errors or chat ID misconfigurations.

---

#### 2.6 Weekly Review Audit
- **Overview:** Periodically scrapes Google Maps reviews, filters low-star ratings, analyzes them via DeepSeek for missed phone call complaints, and reports insights to Telegram.
- **Nodes Involved:** `Weekly Review Check`, `Review Config`, `Scrape Shop Reviews`, `Low Ratings Only`, `Collect Reviews`, `Any Low Reviews?`, `Summarize Phone Complaints`, `DeepSeek Review Model`, `Complaint Parser`, `Send Review Insight`, `No Low Ratings`
- **Node Details:**
  - **Weekly Review Check**
    - *Type & Technical Role:* `n8n-nodes-base.scheduleTrigger` (Trigger). Triggers the review audit on a scheduled interval.
    - *Configuration:* Rule set to trigger weekly every Monday at 08:00.
    - *Input/Output:* Trigger node; output to `Review Config`.
  - **Review Config**
    - *Type & Technical Role:* `n8n-nodes-base.set` (Data Transformation). Establishes configuration variables specific to the review auditing lane.
    - *Configuration:* Assigns business name, business type, Telegram chat ID, Google Maps URL, review count limit (e.g., 30), and star threshold (e.g., 3).
    - *Input/Output:* Input from `Weekly Review Check`; output to `Scrape Shop Reviews`.
  - **Scrape Shop Reviews**
    - *Type & Technical Role:* `@apify/n8n-nodes-apify.apify` (Scraper / Integration). Scrapes Google Maps reviews using an Apify actor.
    - *Configuration:* Actor ID set to `compass~google-maps-reviews-scraper`. Passes custom JSON body with start URLs, max reviews limit, and sorting order. Enforces max total charge of 0.50 USD. Uses Apify API credentials with 2 retries.
    - *Input/Output:* Input from `Review Config`; output to `Low Ratings Only`.
    - *Potential Failures:* Apify credit exhaustion or actor schema updates.
  - **Low Ratings Only**
    - *Type & Technical Role:* `n8n-nodes-base.filter` (Flow Control). Filters out reviews above the star threshold.
    - *Configuration:* Condition checks if review star rating (`<= starThreshold`). Always outputs data.
    - *Input/Output:* Input from `Scrape Shop Reviews`; output to `Collect Reviews`.
  - **Collect Reviews**
    - *Type & Technical Role:* `n8n-nodes-base.aggregate` (Data Transformation). Aggregates filtered low-rating reviews into a single data array item.
    - *Configuration:* Aggregate mode set to aggregate all item data into destination field `reviews`. Always outputs data.
    - *Input/Output:* Input from `Low Ratings Only`; output to `Any Low Reviews?`.
  - **Any Low Reviews?**
    - *Type & Technical Role:* `n8n-nodes-base.if` (Flow Control). Checks if any low-rating reviews were collected.
    - *Configuration:* Condition checks if `reviews` array length is greater than 0.
    - *Input/Output:* Input from `Collect Reviews`; true branch outputs to `Summarize Phone Complaints`, false branch outputs to `No Low Ratings`.
  - **Summarize Phone Complaints**
    - *Type & Technical Role:* `@n8n/n8n-nodes-langchain.chainLlm` (AI Agent / LLM Chain). Analyzes low-rating reviews for mentions of phone communication issues.
    - *Configuration:* Custom prompt instructing the model to count mentions of unreachable shop lines, missed calls, or unreturned voicemails, and propose an action. Connected to an LLM model and structured output parser.
    - *Input/Output:* Inputs from `Any Low Reviews?`, `Review Config`, `DeepSeek Review Model` (AI Model), and `Complaint Parser` (Output Parser); output to `Send Review Insight`.
  - **DeepSeek Review Model**
    - *Type & Technical Role:* `@n8n/n8n-nodes-langchain.lmChatOpenAi` (AI Model). Provides the LLM backend for review analysis.
    - *Configuration:* Model set to `deepseek-v4.1-flash`, temperature set to `0.3`. Uses OpenAI API credentials configured for DeepSeek.
    - *Input/Output:* Output connected to `Summarize Phone Complaints`.
  - **Complaint Parser**
    - *Type & Technical Role:* `@n8n/n8n-nodes-langchain.outputParserStructured` (AI Output Parser). Enforces a strict JSON output schema for review insights.
    - *Configuration:* Manual JSON schema enforcing keys: `phoneComplaintFound`, `mentionCount`, `topComplaint`, `quote`, and `action`.
    - *Input/Output:* Output connected to `Summarize Phone Complaints`.
  - **Send Review Insight**
    - *Type & Technical Role:* `n8n-nodes-base.telegram` (Communication / Messaging). Sends the weekly review audit summary to Telegram.
    - *Configuration:* Message text uses HTML formatting to display review metrics, phone complaint counts, top complaint themes, direct customer quotes, and weekly recommended actions. Uses Telegram API credentials with 3 retries.
    - *Input/Output:* Input from `Summarize Phone Complaints`; terminal output.
  - **No Low Ratings**
    - *Type & Technical Role:* `n8n-nodes-base.noOp` (Flow Control / Terminus). Terminal node executed when no low-rating reviews are found.
    - *Configuration:* Default empty settings.
    - *Input/Output:* Input from `Any Low Reviews?`; no further outputs.

---

### 3. Summary Table

| Node Name | Node Type | Functional Role | Input Node(s) | Output Node(s) | Sticky Note |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Voicemail Webhook | n8n-nodes-base.webhook | Trigger workflow upon Twilio POST request | None | Skip Repeat Call | ## Triage shop voicemails and filter spam callers with ElevenLabs, Decodo, and Apify<br><br>Every voicemail from the shop line gets downloaded, transcribed, checked against the caller number, classified, and delivered to Telegram as a spoken callback brief. Robocalls and vendor pitches never reach the owner. A weekly lane checks the Google reviews for phone complaints, which is the evidence that missed calls are costing customers.<br><br>### How it works<br>1. **Voicemail Webhook** receives the Twilio recording callback (`RecordingUrl`, `From`, `CallSid`, `RecordingDuration`) and answers immediately.<br>2. **Skip Repeat Call** drops a `CallSid` seen in an earlier execution.<br>3. **Config** holds the business name, services, voice, spam keywords and the Maps URL.<br>4. **Download Recording** pulls the mp3, **Transcribe Voicemail** sends it to ElevenLabs Scribe and returns the transcript.<br>5. **Decodo Caller Reputation** searches the caller number for spam or scam reports; **Shape Reputation** keeps the top 5 titles and snippets.<br>6. **Classify Voicemail** (DeepSeek V4.1 Flash, structured output) labels the call `real_customer`, `existing_customer_followup`, `vendor_sales` or `spam` and writes a two sentence callback script.<br>7. **Route By Category** sends real and existing customers to ElevenLabs text to speech, then to Telegram as an audio message with the number, urgency and script. Spam and vendors hit **Ignore Spam**.<br>8. The lower lane runs every Monday at 08:00: Apify scrapes the shop reviews, keeps 3 stars and below, and DeepSeek reports whether people complain about phone contact.<br><br>### Setup<br>- [ ] Point the Twilio number webhook at the production URL of `voicemail-in` and keep `RecordingStatusCallback` on completed.<br>- [ ] If Twilio protects the recording, switch **Download Recording** to a Basic Auth credential with the Account SID and Auth Token; the URL itself stays the same.<br>- [ ] Set `telegramChatId`, `businessName`, `services`, `spamKeywords` and `voiceId` in **Config** and again in **Review Config** (separate lane, separate item).<br>- [ ] Paste the real Google Maps place URL into `googleMapsUrl` in **Config** and **Review Config**.<br>- [ ] Connect the Decodo, Apify, ElevenLabs, DeepSeek and Telegram credentials.<br>- [ ] Send one test POST with a real `RecordingUrl` to confirm the transcript path.<br><br>### Customization<br>- Raise `maxReviewSnippets` to look deeper into a number, or drop it to 3 for cheaper searches.<br>- Edit the category rules in the **Classify Voicemail** prompt to add a category of your own, but remember to add a matching rule in **Route By Category**.<br>- Swap `spamKeywords` instead of rewriting the prompt when a new vendor campaign starts calling.<br>- Change `reviewCount` and `starThreshold` in **Review Config** to widen or tighten the weekly review check. |
| Skip Repeat Call | n8n-nodes-base.removeDuplicates | Filter out duplicate call executions | Voicemail Webhook | Config | ## Intake and transcription<br>Twilio posts the recording as form or JSON; both shapes are read. `Skip Repeat Call` keeps one run per `CallSid` so a Twilio retry never sends a second audio card.<br>`Download Recording` is a plain GET with no auth. If Twilio starts returning 401, attach a Basic Auth credential instead of editing the URL.<br>ElevenLabs Scribe returns the transcript in `text`. |
| Config | n8n-nodes-base.set | Assign shop configuration variables and webhook properties | Skip Repeat Call | Download Recording | ## Intake and transcription<br>Twilio posts the recording as form or JSON; both shapes are read. `Skip Repeat Call` keeps one run per `CallSid` so a Twilio retry never sends a second audio card.<br>`Download Recording` is a plain GET with no auth. If Twilio starts returning 401, attach a Basic Auth credential instead of editing the URL.<br>ElevenLabs Scribe returns the transcript in `text`. |
| Download Recording | n8n-nodes-base.httpRequest | Download raw audio recording file | Config | Transcribe Voicemail | ## Intake and transcription<br>Twilio posts the recording as form or JSON; both shapes are read. `Skip Repeat Call` keeps one run per `CallSid` so a Twilio retry never sends a second audio card.<br>`Download Recording` is a plain GET with no auth. If Twilio starts returning 401, attach a Basic Auth credential instead of editing the URL.<br>ElevenLabs Scribe returns the transcript in `text`. |
| Transcribe Voicemail | n8n-nodes-base.httpRequest | Transcribe audio file using ElevenLabs Scribe | Download Recording | Caller Search Query | ## Intake and transcription<br>Twilio posts the recording as form or JSON; both shapes are read. `Skip Repeat Call` keeps one run per `CallSid` so a Twilio retry never sends a second audio card.<br>`Download Recording` is a plain GET with no auth. If Twilio starts returning 401, attach a Basic Auth credential instead of editing the URL.<br>ElevenLabs Scribe returns the transcript in `text`. |
| Caller Search Query | n8n-nodes-base.set | Build search query string for caller reputation check | Transcribe Voicemail | Decodo Caller Reputation | ## Caller reputation<br>[Decodo](https://decodo.com) searches Google for the number in quotes plus `spam OR scam OR robocall`, so a robocall signature appears before the LLM reads anything.<br>`Shape Reputation` keeps the top `maxReviewSnippets` titles and descriptions as `numberReputation`; an empty result is passed through as a sentence, not as blank text. |
| Decodo Caller Reputation | n8n-nodes-base.httpRequest | Query Decodo API to scrape Google search results for caller number | Caller Search Query | Shape Reputation | ## Caller reputation<br>[Decodo](https://decodo.com) searches Google for the number in quotes plus `spam OR scam OR robocall`, so a robocall signature appears before the LLM reads anything.<br>`Shape Reputation` keeps the top `maxReviewSnippets` titles and descriptions as `numberReputation`; an empty result is passed through as a sentence, not as blank text. |
| Shape Reputation | n8n-nodes-base.set | Format caller reputation search results into structured text | Decodo Caller Reputation | Classify Voicemail | ## Caller reputation<br>[Decodo](https://decodo.com) searches Google for the number in quotes plus `spam OR scam OR robocall`, so a robocall signature appears before the LLM reads anything.<br>`Shape Reputation` keeps the top `maxReviewSnippets` titles and descriptions as `numberReputation`; an empty result is passed through as a sentence, not as blank text. |
| Classify Voicemail | @n8n/n8n-nodes-langchain.chainLlm | Classify voicemail intent and urgency via DeepSeek | Shape Reputation, DeepSeek V4.1 Flash, Classification Parser | Route By Category | ## Classify and route<br>A silent or two word transcript plus a spammy number is scored as spam; a car in the bay is an existing customer follow-up.<br>Real customers and follow-ups both go to the audio brief. Spam and vendor sales stop at `Ignore Spam`, so the owner is never interrupted. |
| DeepSeek V4.1 Flash | @n8n/n8n-nodes-langchain.lmChatOpenAi | Provide language model backend for voicemail classification | None | Classify Voicemail | ## Classify and route<br>A silent or two word transcript plus a spammy number is scored as spam; a car in the bay is an existing customer follow-up.<br>Real customers and follow-ups both go to the audio brief. Spam and vendor sales stop at `Ignore Spam`, so the owner is never interrupted. |
| Classification Parser | @n8n/n8n-nodes-langchain.outputParserStructured | Enforce strict JSON output schema for voicemail classification | None | Classify Voicemail | ## Classify and route<br>A silent or two word transcript plus a spammy number is scored as spam; a car in the bay is an existing customer follow-up.<br>Real customers and follow-ups both go to the audio brief. Spam and vendor sales stop at `Ignore Spam`, so the owner is never interrupted. |
| Route By Category | n8n-nodes-base.switch | Route execution path based on voicemail category | Classify Voicemail | Speak Callback Brief, Ignore Spam | ## Classify and route<br>A silent or two word transcript plus a spammy number is scored as spam; a car in the bay is an existing customer follow-up.<br>Real customers and follow-ups both go to the audio brief. Spam and vendor sales stop at `Ignore Spam`, so the owner is never interrupted. |
| Speak Callback Brief | n8n-nodes-elevenlabs.elevenLabs | Generate spoken audio callback summary | Route By Category | Send Voicemail Audio | ## Delivery<br>ElevenLabs speaks a 15 second brief, Telegram sends it as audio with the caller number, urgency, problem and callback script in the caption. |
| Send Voicemail Audio | n8n-nodes-base.telegram | Send audio brief and metadata card to Telegram | Speak Callback Brief | None | ## Delivery<br>ElevenLabs speaks a 15 second brief, Telegram sends it as audio with the caller number, urgency, problem and callback script in the caption. |
| Ignore Spam | n8n-nodes-base.noOp | Terminate execution for spam and vendor calls | Route By Category | None | ## Classify and route<br>A silent or two word transcript plus a spammy number is scored as spam; a car in the bay is an existing customer follow-up.<br>Real customers and follow-ups both go to the audio brief. Spam and vendor sales stop at `Ignore Spam`, so the owner is never interrupted. |
| Weekly Review Check | n8n-nodes-base.scheduleTrigger | Trigger weekly review audit every Monday at 08:00 | None | Review Config | ## Weekly review check<br>[Apify](https://apify.com/compass/google-maps-reviews-scraper) scrapes the last `reviewCount` reviews of the shop, newest first. Ratings of `starThreshold` or lower are collected and DeepSeek answers one question: are people complaining that they cannot reach the shop by phone?<br>That is the number the owner needs before deciding to pay for call answering: how many 1 to 3 star reviews mention missed calls.<br>`Review Config` repeats the shared settings because this lane is triggered by a schedule, not by the webhook. Keep both config nodes in sync.<br>`No Low Ratings` ends the run quietly when nothing is 3 stars or lower. |
| Review Config | n8n-nodes-base.set | Assign configuration variables for review auditing lane | Weekly Review Check | Scrape Shop Reviews | ## Weekly review check<br>[Apify](https://apify.com/compass/google-maps-reviews-scraper) scrapes the last `reviewCount` reviews of the shop, newest first. Ratings of `starThreshold` or lower are collected and DeepSeek answers one question: are people complaining that they cannot reach the shop by phone?<br>That is the number the owner needs before deciding to pay for call answering: how many 1 to 3 star reviews mention missed calls.<br>`Review Config` repeats the shared settings because this lane is triggered by a schedule, not by the webhook. Keep both config nodes in sync.<br>`No Low Ratings` ends the run quietly when nothing is 3 stars or lower. |
| Scrape Shop Reviews | @apify/n8n-nodes-apify.apify | Scrape Google Maps reviews via Apify actor | Review Config | Low Ratings Only | ## Weekly review check<br>[Apify](https://apify.com/compass/google-maps-reviews-scraper) scrapes the last `reviewCount` reviews of the shop, newest first. Ratings of `starThreshold` or lower are collected and DeepSeek answers one question: are people complaining that they cannot reach the shop by phone?<br>That is the number the owner needs before deciding to pay for call answering: how many 1 to 3 star reviews mention missed calls.<br>`Review Config` repeats the shared settings because this lane is triggered by a schedule, not by the webhook. Keep both config nodes in sync.<br>`No Low Ratings` ends the run quietly when nothing is 3 stars or lower. |
| Low Ratings Only | n8n-nodes-base.filter | Filter reviews meeting the low star rating threshold | Scrape Shop Reviews | Collect Reviews | ## Weekly review check<br>[Apify](https://apify.com/compass/google-maps-reviews-scraper) scrapes the last `reviewCount` reviews of the shop, newest first. Ratings of `starThreshold` or lower are collected and DeepSeek answers one question: are people complaining that they cannot reach the shop by phone?<br>That is the number the owner needs before deciding to pay for call answering: how many 1 to 3 star reviews mention missed calls.<br>`Review Config` repeats the shared settings because this lane is triggered by a schedule, not by the webhook. Keep both config nodes in sync.<br>`No Low Ratings` ends the run quietly when nothing is 3 stars or lower. |
| Collect Reviews | n8n-nodes-base.aggregate | Aggregate filtered reviews into a single data collection | Low Ratings Only | Any Low Reviews? | ## Weekly review check<br>[Apify](https://apify.com/compass/google-maps-reviews-scraper) scrapes the last `reviewCount` reviews of the shop, newest first. Ratings of `starThreshold` or lower are collected and DeepSeek answers one question: are people complaining that they cannot reach the shop by phone?<br>That is the number the owner needs before deciding to pay for call answering: how many 1 to 3 star reviews mention missed calls.<br>`Review Config` repeats the shared settings because this lane is triggered by a schedule, not by the webhook. Keep both config nodes in sync.<br>`No Low Ratings` ends the run quietly when nothing is 3 stars or lower. |
| Any Low Reviews? | n8n-nodes-base.if | Check if any low-rating reviews exist | Collect Reviews | Summarize Phone Complaints, No Low Ratings | ## Weekly review check<br>[Apify](https://apify.com/compass/google-maps-reviews-scraper) scrapes the last `reviewCount` reviews of the shop, newest first. Ratings of `starThreshold` or lower are collected and DeepSeek answers one question: are people complaining that they cannot reach the shop by phone?<br>That is the number the owner needs before deciding to pay for call answering: how many 1 to 3 star reviews mention missed calls.<br>`Review Config` repeats the shared settings because this lane is triggered by a schedule, not by the webhook. Keep both config nodes in sync.<br>`No Low Ratings` ends the run quietly when nothing is 3 stars or lower. |
| Summarize Phone Complaints | @n8n/n8n-nodes-langchain.chainLlm | Analyze reviews for communication and phone complaints via DeepSeek | Any Low Reviews?, Review Config, DeepSeek Review Model, Complaint Parser | Send Review Insight | ## Weekly review check<br>[Apify](https://apify.com/compass/google-maps-reviews-scraper) scrapes the last `reviewCount` reviews of the shop, newest first. Ratings of `starThreshold` or lower are collected and DeepSeek answers one question: are people complaining that they cannot reach the shop by phone?<br>That is the number the owner needs before deciding to pay for call answering: how many 1 to 3 star reviews mention missed calls.<br>`Review Config` repeats the shared settings because this lane is triggered by a schedule, not by the webhook. Keep both config nodes in sync.<br>`No Low Ratings` ends the run quietly when nothing is 3 stars or lower. |
| DeepSeek Review Model | @n8n/n8n-nodes-langchain.lmChatOpenAi | Provide language model backend for review analysis | None | Summarize Phone Complaints | ## Weekly review check<br>[Apify](https://apify.com/compass/google-maps-reviews-scraper) scrapes the last `reviewCount` reviews of the shop, newest first. Ratings of `starThreshold` or lower are collected and DeepSeek answers one question: are people complaining that they cannot reach the shop by phone?<br>That is the number the owner needs before deciding to pay for call answering: how many 1 to 3 star reviews mention missed calls.<br>`Review Config` repeats the shared settings because this lane is triggered by a schedule, not by the webhook. Keep both config nodes in sync.<br>`No Low Ratings` ends the run quietly when nothing is 3 stars or lower. |
| Complaint Parser | @n8n/n8n-nodes-langchain.outputParserStructured | Enforce strict JSON output schema for review insights | None | Summarize Phone Complaints | ## Weekly review check<br>[Apify](https://apify.com/compass/google-maps-reviews-scraper) scrapes the last `reviewCount` reviews of the shop, newest first. Ratings of `starThreshold` or lower are collected and DeepSeek answers one question: are people complaining that they cannot reach the shop by phone?<br>That is the number the owner needs before deciding to pay for call answering: how many 1 to 3 star reviews mention missed calls.<br>`Review Config` repeats the shared settings because this lane is triggered by a schedule, not by the webhook. Keep both config nodes in sync.<br>`No Low Ratings` ends the run quietly when nothing is 3 stars or lower. |
| Send Review Insight | n8n-nodes-base.telegram | Send weekly review analysis insight to Telegram | Summarize Phone Complaints | None | ## Weekly review check<br>[Apify](https://apify.com/compass/google-maps-reviews-scraper) scrapes the last `reviewCount` reviews of the shop, newest first. Ratings of `starThreshold` or lower are collected and DeepSeek answers one question: are people complaining that they cannot reach the shop by phone?<br>That is the number the owner needs before deciding to pay for call answering: how many 1 to 3 star reviews mention missed calls.<br>`Review Config` repeats the shared settings because this lane is triggered by a schedule, not by the webhook. Keep both config nodes in sync.<br>`No Low Ratings` ends the run quietly when nothing is 3 stars or lower. |
| No Low Ratings | n8n-nodes-base.noOp | Terminate execution when no low ratings exist | Any Low Reviews? | None | ## Weekly review check<br>[Apify](https://apify.com/compass/google-maps-reviews-scraper) scrapes the last `reviewCount` reviews of the shop, newest first. Ratings of `starThreshold` or lower are collected and DeepSeek answers one question: are people complaining that they cannot reach the shop by phone?<br>That is the number the owner needs before deciding to pay for call answering: how many 1 to 3 star reviews mention missed calls.<br>`Review Config` repeats the shared settings because this lane is triggered by a schedule, not by the webhook. Keep both config nodes in sync.<br>`No Low Ratings` ends the run quietly when nothing is 3 stars or lower. |

---

### 4. Reproducing the Workflow from Scratch

1. **Create Node:** `Voicemail Webhook` (Type: `n8n-nodes-base.webhook`)
   - Set Path to `voicemail-in`, HTTP Method to `POST`.
2. **Create Node:** `Skip Repeat Call` (Type: `n8n-nodes-base.removeDuplicates`)
   - Set operation to `removeItemsSeenInPreviousExecutions`.
   - Set Dedupe Value expression to `={{ ($json.body || $json).CallSid || ($json.body || $json).From }}`.
   - *Connect:* `Voicemail Webhook` -> `Skip Repeat Call`
3. **Create Node:** `Config` (Type: `n8n-nodes-base.set`)
   - Add assignments for `businessName` (string: "Riverside Auto Repair"), `businessType` (string: "auto repair shop"), `services` (array: JSON list of services), `telegramChatId` (string: "123456789"), `voiceId` (string: "JBFqnCBsd6RMkjVDRZzb"), `spamKeywords` (array: list of vendor/spam keywords), `googleMapsUrl` (string), `maxReviewSnippets` (number: 5), `geo` (string: "United States"), `fromNumber`, `callSid`, `recordingUrl`, and `durationSeconds` (extracted from webhook payload).
   - *Connect:* `Skip Repeat Call` -> `Config`
4. **Create Node:** `Download Recording` (Type: `n8n-nodes-base.httpRequest`)
   - Set URL expression: `={{ /\.(mp3|wav|ogg|m4a)$/i.test($json.recordingUrl) ? $json.recordingUrl : $json.recordingUrl + '.mp3' }}`.
   - Configure options: Response Format as File, Timeout to 120,000ms. Enable `Retry On Fail` (3 tries, 3000ms wait).
   - *Connect:* `Config` -> `Download Recording`
5. **Create Node:** `Transcribe Voicemail` (Type: `n8n-nodes-base.httpRequest`)
   - Set Method to `POST`, URL to `https://api.elevenlabs.io/v1/speech-to-text`.
   - Configure Body: Content-Type `multipart-form-data`, parameter `model_id` (`scribe_v1`), binary parameter `file` (input field `data`).
   - Configure Authentication: Predefined credential type `ElevenLabs account`. Enable `Retry On Fail`.
   - *Connect:* `Download Recording` -> `Transcribe Voicemail`
6. **Create Node:** `Caller Search Query` (Type: `n8n-nodes-base.set`)
   - Add assignment `query` with expression: `={{ '"' + $('Config').first().json.fromNumber + '" spam OR scam OR robocall' }}`.
   - *Connect:* `Transcribe Voicemail` -> `Caller Search Query`
7. **Create Node:** `Decodo Caller Reputation` (Type: `n8n-nodes-base.httpRequest`)
   - Set Method to `POST`, URL to `https://data.decodo.com/v1/scrape`.
   - Configure Body (JSON): `={{ JSON.stringify({ target: 'google_search', query: $json.query, geo: $('Config').first().json.geo, locale: 'en', parse: true }) }}`.
   - Configure Headers: `Accept: application/json`, `x-integration: n8n`.
   - Configure Authentication: Generic Credential Type `HTTP Header Auth` ("Decodo Web Data API"). Enable `Retry On Fail`.
   - *Connect:* `Caller Search Query` -> `Decodo Caller Reputation`
8. **Create Node:** `Shape Reputation` (Type: `n8n-nodes-base.set`)
   - Add assignments: `numberReputation` (string mapping organic search snippets up to `maxReviewSnippets`) and `numberSearchHits` (number).
   - *Connect:* `Decodo Caller Reputation` -> `Shape Reputation`
9. **Create Node:** `Classify Voicemail` (Type: `@n8n/n8n-nodes-langchain.chainLlm`)
   - Set prompt text incorporating business details, transcript, caller number, reputation results, spam keywords, and classification rules (`real_customer`, `existing_customer_followup`, `vendor_sales`, `spam`).
   - *Connect:* `Shape Reputation` -> `Classify Voicemail`
10. **Create Node:** `DeepSeek V4.1 Flash` (Type: `@n8n/n8n-nodes-langchain.lmChatOpenAi`)
    - Set model to `deepseek-v4.1-flash`, temperature to `0.2`. Configure OpenAI API credentials for DeepSeek.
    - *Connect:* Output `ai_languageModel` -> `Classify Voicemail`
11. **Create Node:** `Classification Parser` (Type: `@n8n/n8n-nodes-langchain.outputParserStructured`)
    - Set manual schema defining properties (`category`, `confidence`, `caller_name`, `vehicle`, `problem`, `urgency`, `callback_script`, `summary`) and required fields.
    - *Connect:* Output `ai_outputParser` -> `Classify Voicemail`
12. **Create Node:** `Route By Category` (Type: `n8n-nodes-base.switch`)
    - Configure rules:
      - Output 1 (`Real customer`): `={{ $json.output.category }}` equals `real_customer`
      - Output 2 (`Existing customer`): `={{ $json.output.category }}` equals `existing_customer_followup`
      - Output 3 (`Spam or vendor`): `={{ $json.output.category }}` is not empty
    - *Connect:* `Classify Voicemail` -> `Route By Category`
13. **Create Node:** `Ignore Spam` (Type: `n8n-nodes-base.noOp`)
    - *Connect:* `Route By Category` (Output 3) -> `Ignore Spam`
14. **Create Node:** `Speak Callback Brief` (Type: `n8n-nodes-elevenlabs.elevenLabs`)
    - Set text expression summarizing the voicemail for the callback brief.
    - Set Voice ID expression: `={{ $('Config').first().json.voiceId }}`. Configure model `eleven_multilingual_v2`. Use ElevenLabs API credentials.
    - *Connect:* `Route By Category` (Outputs 1 & 2) -> `Speak Callback Brief`
15. **Create Node:** `Send Voicemail Audio` (Type: `n8n-nodes-base.telegram`)
    - Set operation to `sendAudio`, enable binary data. Set Chat ID expression: `={{ $('Config').first().json.telegramChatId }}`.
    - Populate HTML caption template with callback details, urgency, problem, and script. Configure Telegram API credentials.
    - *Connect:* `Speak Callback Brief` -> `Send Voicemail Audio`
16. **Create Node:** `Weekly Review Check` (Type: `n8n-nodes-base.scheduleTrigger`)
    - Configure trigger interval: Weekly on Mondays at 08:00.
17. **Create Node:** `Review Config` (Type: `n8n-nodes-base.set`)
    - Set shop configuration values (`businessName`, `businessType`, `telegramChatId`, `googleMapsUrl`, `reviewCount`, `starThreshold`).
    - *Connect:* `Weekly Review Check` -> `Review Config`
18. **Create Node:** `Scrape Shop Reviews` (Type: `@apify/n8n-nodes-apify.apify`)
    - Set actor ID to `compass~google-maps-reviews-scraper`. Configure custom body JSON with start URLs, max reviews, and sorting. Set max total charge to 0.50 USD. Configure Apify API credentials.
    - *Connect:* `Review Config` -> `Scrape Shop Reviews`
19. **Create Node:** `Low Ratings Only` (Type: `n8n-nodes-base.filter`)
    - Set condition: star rating `<= starThreshold`. Enable always output data.
    - *Connect:* `Scrape Shop Reviews` -> `Low Ratings Only`
20. **Create Node:** `Collect Reviews` (Type: `n8n-nodes-base.aggregate`)
    - Set aggregation mode to aggregate all item data into destination field `reviews`. Enable always output data.
    - *Connect:* `Low Ratings Only` -> `Collect Reviews`
21. **Create Node:** `Any Low Reviews?` (Type: `n8n-nodes-base.if`)
    - Set condition: `reviews` array length `> 0`.
    - *Connect:* `Collect Reviews` -> `Any Low Reviews?`
22. **Create Node:** `Summarize Phone Complaints` (Type: `@n8n/n8n-nodes-langchain.chainLlm`)
    - Set prompt text instructing the LLM to analyze reviews for phone communication complaints, count mentions, and propose an action.
    - *Connect:* `Any Low Reviews?` (True branch) -> `Summarize Phone Complaints`
23. **Create Node:** `DeepSeek Review Model` (Type: `@n8n/n8n-nodes-langchain.lmChatOpenAi`)
    - Set model to `deepseek-v4.1-flash`, temperature to `0.3`. Configure OpenAI API credentials for DeepSeek.
    - *Connect:* Output `ai_languageModel` -> `Summarize Phone Complaints`
24. **Create Node:** `Complaint Parser` (Type: `@n8n/n8n-nodes-langchain.outputParserStructured`)
    - Set manual schema defining keys (`phoneComplaintFound`, `mentionCount`, `topComplaint`, `quote`, `action`) and required fields.
    - *Connect:* Output `ai_outputParser` -> `Summarize Phone Complaints`
25. **Create Node:** `Send Review Insight` (Type: `n8n-nodes-base.telegram`)
    - Set chat ID expression: `={{ $('Review Config').first().json.telegramChatId }}`. Configure HTML message text and credentials.
    - *Connect:* `Summarize Phone Complaints` -> `Send Review Insight`
26. **Create Node:** `No Low Ratings` (Type: `n8n-nodes-base.noOp`)
    - *Connect:* `Any Low Reviews?` (False branch) -> `No Low Ratings`

---

### 5. General Notes & Resources

| Note Content | Context or Link |
| :--- | :--- |
| ElevenLabs Platform | [ElevenLabs](https://try.elevenlabs.io/khmuhtadin-creator) |
| Decodo Web Data API | [Decodo](https://decodo.com?utm_medium=affiliate&utm_source=khmuhtadin+&promoter_id=15854365&fpr=6636431) |
| Apify Google Maps Reviews Scraper | [Apify](https://apify.com/compass/google-maps-reviews-scraper) |
| n8n Integration Platform | [n8n](https://n8n.partnerlinks.io/creator-khmuhtadin) |
| Business Consulting & Assessments | [Khmuhtadin Consultation](https://khmuhtadin.com/consultation/) |