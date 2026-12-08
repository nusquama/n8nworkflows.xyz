Score Zillow house showings from Telegram voice notes with DeepSeek and ElevenLabs

https://n8nworkflows.xyz/workflows/score-zillow-house-showings-from-telegram-voice-notes-with-deepseek-and-elevenlabs-22822


# Score Zillow house showings from Telegram voice notes with DeepSeek and ElevenLabs

### 1. Workflow Overview

This workflow automates the process of evaluating and scoring residential real estate showings using voice notes and property listings. Designed for home buyers who tour multiple properties, it takes a Telegram voice note containing a Zillow listing link in the caption, transcribes the user's spoken thoughts, pulls detailed real estate data and local environmental signals, and generates a structured scorecard utilizing an AI model. Finally, it saves the evaluation to a database, calculates a running ranking of all visited properties, and responds in Telegram with an audio narration and a detailed text summary of red flags and agent questions.

The workflow is categorized into five logical functional blocks:
- **1. Voice Intake and Transcription:** Handles incoming Telegram messages, validates the presence of a voice file and a Zillow link, transcribes the audio using ElevenLabs, and initializes configuration variables.
- **2. Listing Extraction and Formatting:** Uses Apify to scrape detailed property information from the Zillow URL, standardizing the data into clear facts and generating a structured search prompt.
- **3. Neighbourhood Signal Search:** Performs a targeted geographic search using Decodo to gather neighbourhood indicators such as noise, flood risks, crime rates, and school ratings.
- **4. AI Evaluation and Scoring:** Leverages DeepSeek V4.1 Flash combined with a structured output parser to evaluate the property against user priorities, generating scores, pros, cons, red flags, and a spoken summary.
- **5. Persistence, Ranking, and Response:** Stores the scorecard in an n8n Data Table, retrieves previous evaluations for the chat, compiles an updated ranking, generates an audio narration via ElevenLabs, and sends the final response packets via Telegram.

---

### 2. Block-by-Block Analysis

#### Block 1: Voice Intake and Transcription
- **Overview:** Receives messages from Telegram, validates whether they contain both an audio voice note and a Zillow link, transcribes the audio file into text, and sets up global configuration parameters for the execution.
- **Nodes Involved:** `Voice Debrief In`, `Voice With Zillow Link?`, `Reply How To Use`, `Transcribe Debrief`, `Config`, `Debrief Fields`.
- **Node Details:**
  - **Voice Debrief In**
    - Type: `n8n-nodes-base.telegramTrigger`
    - Role: Triggers the workflow upon receiving any update message in Telegram, specifically configured to download attached files.
    - Credentials: `Telegram account`
    - Inputs: None (Webhook/Trigger)
    - Outputs: `Voice With Zillow Link?`
    - Edge Cases: Fails if the Telegram API token is invalid or webhook configurations are misconfigured.
  - **Voice With Zillow Link?**
    - Type: `n8n-nodes-base.if`
    - Role: Evaluates if the incoming message contains a valid voice file ID and includes the string `"zillow."` in its caption (case-insensitive).
    - Inputs: `Voice Debrief In`
    - Outputs: True branch connects to `Transcribe Debrief`; False branch connects to `Reply How To Use`.
  - **Reply How To Use**
    - Type: `n8n-nodes-base.telegram`
    - Role: Sends an instructional usage message back to the user if the initial validation fails (e.g., text-only message or missing Zillow link).
    - Credentials: `Telegram account`
    - Inputs: `Voice With Zillow Link?` (False branch)
    - Outputs: None (Terminal node for invalid intake)
  - **Transcribe Debrief**
    - Type: `n8n-nodes-base.httpRequest`
    - Role: Sends the downloaded voice audio file via a multipart POST request to the ElevenLabs Speech-to-Text endpoint using the `scribe_v1` model.
    - Credentials: `ElevenLabs account`
    - Inputs: `Voice With Zillow Link?` (True branch)
    - Outputs: `Config`
    - Edge Cases: API rate limits, timeouts on large audio files, or invalid ElevenLabs credentials.
  - **Config**
    - Type: `n8n-nodes-base.set`
    - Role: Establishes global workflow variables including Telegram Chat ID, Voice ID, Apify Actor ID, buyer priorities, search region parameters, score bounds, and data table names.
    - Inputs: `Transcribe Debrief`
    - Outputs: `Debrief Fields`
  - **Debrief Fields**
    - Type: `n8n-nodes-base.set`
    - Role: Parses the Zillow URL and url-derived address hints from the Telegram message caption while appending the transcript text from the transcription step.
    - Inputs: `Config`
    - Outputs: `Apify Zillow Detail`

---

#### Block 2: Listing Extraction and Formatting
- **Overview:** Scrapes property details from the provided Zillow URL via Apify, structures the retrieved information into readable listing facts, and formats a search query string.
- **Nodes Involved:** `Apify Zillow Detail`, `Listing Facts`, `Listing Brief`.
- **Node Details:**
  - **Apify Zillow Detail**
    - Type: `@apify/n8n-nodes-apify.apify`
    - Role: Executes the Apify Zillow Detail Scraper actor (`maxcopell~zillow-detail-scraper`) to extract property details, pricing, square footage, and associated metadata.
    - Credentials: `Apify account`
    - Inputs: `Debrief Fields`
    - Outputs: `Listing Facts`
    - Edge Cases: Apify credit exhaustion, timeout limitations (set to 300s), or invalid/expired Zillow URLs resulting in missing data rows.
  - **Listing Facts**
    - Type: `n8n-nodes-base.set`
    - Role: Maps raw Apify actor output into a standardized schema (price, beds, baths, square footage, HOA, days on market, etc.) and flags if listing data is missing.
    - Inputs: `Apify Zillow Detail`
    - Outputs: `Listing Brief`
  - **Listing Brief**
    - Type: `n8n-nodes-base.set`
    - Role: Formats listing details into a unified text block for the AI prompt and constructs the search query string embedding the address and local environmental keywords.
    - Inputs: `Listing Facts`
    - Outputs: `Decodo Neighbourhood Search`

---

#### Block 3: Neighbourhood Signal Search
- **Overview:** Queries Decodo's Web Data API to perform a targeted Google search around the property's location, extracting organic search results concerning environmental and community signals.
- **Nodes Involved:** `Decodo Neighbourhood Search`, `Organic Results`, `Split Results`, `Limit Top Results`, `Signal Fields`, `Collect Signals`.
- **Node Details:**
  - **Decodo Neighbourhood Search**
    - Type: `n8n-nodes-base.httpRequest`
    - Role: Sends a POST request to Decodo's scraping API to perform a localized Google search matching the property's location and search template.
    - Credentials: `Decodo Web Data API` (Header Auth)
    - Inputs: `Listing Brief`
    - Outputs: `Organic Results`
    - Edge Cases: API authentication failures, rate-limiting, or empty search responses if the address is ambiguous.
  - **Organic Results**
    - Type: `n8n-nodes-base.set`
    - Role: Extracts the organic search result array from the raw API response structure.
    - Inputs: `Decodo Neighbourhood Search`
    - Outputs: `Split Results`
  - **Split Results**
    - Type: `n8n-nodes-base.splitOut`
    - Role: Iterates through each organic search result item individually.
    - Inputs: `Organic Results`
    - Outputs: `Limit Top Results`
  - **Limit Top Results**
    - Type: `n8n-nodes-base.limit`
    - Role: Restricts the item stream to the maximum number of results specified in the configuration (default: top 5 items).
    - Inputs: `Split Results`
    - Outputs: `Signal Fields`
  - **Signal Fields**
    - Type: `n8n-nodes-base.set`
    - Role: Sanitizes and truncates individual signal attributes (title, description, URL).
    - Inputs: `Limit Top Results`
    - Outputs: `Collect Signals`
  - **Collect Signals**
    - Type: `n8n-nodes-base.aggregate`
    - Role: Combines individual signal items back into a single array containing all neighbourhood indicators.
    - Inputs: `Signal Fields`
    - Outputs: `Score Showing`

---

#### Block 4: AI Evaluation and Scoring
- **Overview:** Feeds the collected property data, buyer voice transcript, and neighbourhood signals into DeepSeek V4.1 Flash to evaluate the property against user priorities.
- **Nodes Involved:** `Score Showing`, `DeepSeek V4.1 Flash`, `Scorecard Parser`.
- **Node Details:**
  - **Score Showing**
    - Type: `@n8n/n8n-nodes-langchain.chainLlm`
    - Role: LangChain basic LLM chain that constructs the evaluation prompt combining buyer priorities, listing facts, transcript data, and neighbourhood signals.
    - Inputs: `Collect Signals`, `DeepSeek V4.1 Flash` (AI Language Model), `Scorecard Parser` (AI Output Parser)
    - Outputs: `Save Scorecard`
    - Edge Cases: LLM hallucination, context length overflow, or generation failures if API credentials are invalid.
  - **DeepSeek V4.1 Flash**
    - Type: `@n8n/n8n-nodes-langchain.lmChatOpenAi`
    - Role: Provides the DeepSeek chat model configuration (`deepseek-v4.1-flash`) with a low temperature (0.3) for factual evaluation consistency.
    - Credentials: `DeepSeek account`
    - Inputs: Connected to `Score Showing`
    - Outputs: Connected to `Score Showing`
  - **Scorecard Parser**
    - Type: `@n8n/n8n-nodes-langchain.outputParserStructured`
    - Role: Enforces a strict JSON schema on the LLM's output, requiring specific fields such as address, overall score, priority scores, pros, cons, red flags, agent questions, and a spoken summary.
    - Inputs: Connected to `Score Showing`
    - Outputs: Connected to `Score Showing`

---

#### Block 5: Persistence, Ranking, and Response
- **Overview:** Persists the evaluation results to a Data Table, aggregates past entries for the same chat to generate a running property ranking, synthesizes an audio narration via ElevenLabs, and sends the final output through Telegram.
- **Nodes Involved:** `Save Scorecard`, `Get Chat Scorecards`, `Sort By Score`, `Collect Ranking`, `One Row Per House`, `Build Ranking Text`, `Narrate Scorecard`, `Send Voice Scorecard`, `Send Red Flags`.
- **Node Details:**
  - **Save Scorecard**
    - Type: `n8n-nodes-base.dataTable`
    - Role: Appends a new record containing the generated scorecard metrics, flags, and source URLs into the `showing_scorecards` Data Table.
    - Inputs: `Score Showing`
    - Outputs: `Get Chat Scorecards`
    - Edge Cases: Fails if the Data Table schema does not match the mapped fields or if table ID references are incorrect.
  - **Get Chat Scorecards**
    - Type: `n8n-nodes-base.dataTable`
    - Role: Queries up to 25 historical scorecard rows associated with the active Telegram chat ID.
    - Inputs: `Save Scorecard`
    - Outputs: `Sort By Score`
  - **Sort By Score**
    - Type: `n8n-nodes-base.sort`
    - Role: Sorts the retrieved scorecard records in descending order based on their numerical score.
    - Inputs: `Get Chat Scorecards`
    - Outputs: `Collect Ranking`
  - **Collect Ranking**
    - Type: `n8n-nodes-base.aggregate`
    - Role: Aggregates the sorted scorecards into a single item array for list reduction.
    - Inputs: `Sort By Score`
    - Outputs: `One Row Per House`
  - **One Row Per House**
    - Type: `n8n-nodes-base.set`
    - Role: Filters duplicate property addresses, retaining only the highest-scored entry per unique address.
    - Inputs: `Collect Ranking`
    - Outputs: `Build Ranking Text`
  - **Build Ranking Text**
    - Type: `n8n-nodes-base.set`
    - Role: Formats the top-ranked properties into readable textual strings and voice narration scripts.
    - Inputs: `One Row Per House`
    - Outputs: `Narrate Scorecard`
  - **Narrate Scorecard**
    - Type: `n8n-nodes-elevenlabs.elevenLabs`
    - Role: Converts the combined property summary and current ranking text into an MP3 audio file using ElevenLabs text-to-speech (`eleven_multilingual_v2`).
    - Credentials: `ElevenLabs account`
    - Inputs: `Build Ranking Text`
    - Outputs: `Send Voice Scorecard`
  - **Send Voice Scorecard**
    - Type: `n8n-nodes-base.telegram`
    - Role: Sends the generated MP3 audio scorecard file to the user via Telegram, including the property score and ranking caption.
    - Credentials: `Telegram account`
    - Inputs: `Narrate Scorecard`
    - Outputs: `Send Red Flags`
  - **Send Red Flags**
    - Type: `n8n-nodes-base.telegram`
    - Role: Sends a follow-up text message containing identified red flags, agent verification questions, and overall ranking context.
    - Credentials: `Telegram account`
    - Inputs: `Send Voice Scorecard`
    - Outputs: None (Terminal node)

---

### 3. Summary Table

| Node Name | Node Type | Functional Role | Input Node(s) | Output Node(s) | Sticky Note |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Voice Debrief In | n8n-nodes-base.telegramTrigger | Receives Telegram voice note and downloads audio | None | Voice With Zillow Link? | ## Score house showings from voice debriefs with ElevenLabs, Apify Zillow data, and Decodo<br><br>Send a voice note in Telegram with a Zillow link as the caption right after a showing. You get back a scored scorecard as audio, the red flags to verify and your running ranking.<br><br>### How it works<br>1. **Voice Debrief In** receives the Telegram voice note and downloads the audio. **Voice With Zillow Link?** sends anything without a voice note plus a Zillow caption to a short usage reply.<br>2. **Config** holds the voice, the Apify actor, the buyer priorities, the search geo and the search query template.<br>3. [ElevenLabs](https://try.elevenlabs.io/khmuhtadin-creator) scribe transcribes the debrief, so the score is built on what the buyer actually said.<br>4. [Apify](https://apify.com/maxcopell/zillow-detail-scraper) reads the listing: price, beds, baths, sqft, year built, HOA, days on market and the agent. **Listing Brief** flattens it into one text block and builds the search query. If the actor returns no rows, the workflow still scores and flags the missing data.<br>5. [Decodo](https://decodo.com) runs a Google search for noise, flood, crime and school rating around that address and keeps the top 5 results.<br>6. **DeepSeek V4.1 Flash** scores the house 1-10 overall and per priority, lists pros, cons, red flags, questions for the agent and a 60 second spoken summary.<br>7. The scorecard is saved in the **showing_scorecards** Data Table. The workflow then reads every scorecard for this Telegram chat, keeps the best score per address and builds the ranking.<br>8. ElevenLabs narrates the summary plus the ranking, Telegram sends it as an audio with the score in the caption, followed by a text with the red flags and the agent questions.<br><br>### Setup<br>- [ ] Telegram credential on the trigger and both send nodes<br>- [ ] [ElevenLabs](https://try.elevenlabs.io/khmuhtadin-creator) API key credential (speech to text and text to speech)<br>- [ ] [Apify](https://apify.com) API key credential and enough credit for the Zillow Detail Scraper<br>- [ ] [Decodo](https://decodo.com) Web Data API key as a Header Auth credential (`Authorization: Bearer <key>`j)<br>- [ ] DeepSeek (or any OpenAI compatible) chat model credential on **DeepSeek V4.1 Flash**<br>- [ ] Create a Data Table **showing_scorecards** with columns created_at, chat_id, address, score (number), spoken_summary, red_flags, pros, cons, listing_missing, source_url, then pick it in **Save Scorecard** and **Get Chat Scorecards** (both currently point at SET_DATA_TABLE)<br><br>### Customization<br>- Rewrite **buyerPriorities** in Config to your own list. The model scores exactly those priorities.<br>- Keep the Zillow link in the caption. A text message first, then a voice note, also works if you paste the link again.<br>- Change **searchTemplate** to add HOA rules, commute time or permit history to the neighbourhood search.<br>- Swap **voiceId** for any ElevenLabs voice, and **apifyActorId** for another Zillow actor if the input fields differ.<br><br>## 1. Voice intake and transcription<br>Only a voice note whose caption contains a Zillow link goes down the main lane; anything else gets a usage reply.<br>ElevenLabs scribe transcribes the audio, **Config** holds every tunable value. |
| Voice With Zillow Link? | n8n-nodes-base.if | Checks for voice file and "zillow." in caption | Voice Debrief In | Transcribe Debrief, Reply How To Use | [Same as above] |
| Reply How To Use | n8n-nodes-base.telegram | Sends usage instructions if validation fails | Voice With Zillow Link? | None | [Same as above] |
| Transcribe Debrief | n8n-nodes-base.httpRequest | Transcribes audio via ElevenLabs scribe_v1 API | Voice With Zillow Link? | Config | [Same as above] |
| Config | n8n-nodes-base.set | Sets configuration variables for the execution | Transcribe Debrief | Debrief Fields | [Same as above] |
| Debrief Fields | n8n-nodes-base.set | Extracts Zillow URL and transcript metadata | Config | Apify Zillow Detail | [Same as above] |
| Apify Zillow Detail | @apify/n8n-nodes-apify.apify | Scrapes Zillow listing data via Apify actor | Debrief Fields | Listing Facts | ## Score house showings from voice debriefs with ElevenLabs, Apify Zillow data, and Decodo<br>...<br>## 2. Listing facts with Apify<br>Run actor and get dataset on the Zillow URL from the caption.<br>**Listing Facts** keeps only the fields the scorecard needs, **Listing Brief** builds the prompt block and the search query. |
| Listing Facts | n8n-nodes-base.set | Maps raw listing details to standardized attributes | Apify Zillow Detail | Listing Brief | [Same as above] |
| Listing Brief | n8n-nodes-base.set | Formats listing block and search query string | Listing Facts | Decodo Neighbourhood Search | [Same as above] |
| Decodo Neighbourhood Search | n8n-nodes-base.httpRequest | Performs localized neighbourhood Google search | Listing Brief | Organic Results | ## Score house showings from voice debriefs with ElevenLabs, Apify Zillow data, and Decodo<br>...<br>## 3. Neighbourhood signals with Decodo<br>One Google search for noise, flood, crime and school rating around the address, top 5 organic results only.<br>Empty or blocked search never stops the run, the scorecard just has fewer signals. |
| Organic Results | n8n-nodes-base.set | Extracts organic search result array | Decodo Neighbourhood Search | Split Results | [Same as above] |
| Split Results | n8n-nodes-base.splitOut | Splits search results into individual items | Organic Results | Limit Top Results | [Same as above] |
| Limit Top Results | n8n-nodes-base.limit | Limits items to configured top results count | Split Results | Signal Fields | [Same as above] |
| Signal Fields | n8n-nodes-base.set | Sanitizes title, description, and URL per signal | Limit Top Results | Collect Signals | [Same as above] |
| Collect Signals | n8n-nodes-base.aggregate | Combines signals back into a single array | Signal Fields | Score Showing | [Same as above] |
| Score Showing | @n8n/n8n-nodes-langchain.chainLlm | Evaluates property data against priorities via LLM | Collect Signals, DeepSeek V4.1 Flash, Scorecard Parser | Save Scorecard | ## Score house showings from voice debriefs with ElevenLabs, Apify Zillow data, and Decodo<br>...<br>## 4. Score the house<br>DeepSeek V4.1 Flash reads transcript, listing facts and signals, then fills the scorecard schema.<br>If the listing data is missing the prompt still scores from the debrief and flags it. |
| DeepSeek V4.1 Flash | @n8n/n8n-nodes-langchain.lmChatOpenAi | Provides DeepSeek chat model configuration | None (Linked to Score Showing) | Score Showing | [Same as above] |
| Scorecard Parser | @n8n/n8n-nodes-langchain.outputParserStructured | Enforces strict JSON output schema for scorecard | None (Linked to Score Showing) | Score Showing | [Same as above] |
| Save Scorecard | n8n-nodes-base.dataTable | Saves evaluation results to data table | Score Showing | Get Chat Scorecards | ## Score house showings from voice debriefs with ElevenLabs, Apify Zillow data, and Decodo<br>...<br>## 5. Save, rank, reply<br>Every scorecard lands in the **showing_scorecards** Data Table, then all scorecards for this chat are read back, sorted by score and reduced to one row per house.<br>ElevenLabs narrates summary plus ranking, Telegram sends the audio and then the red flags. |
| Get Chat Scorecards | n8n-nodes-base.dataTable | Retrieves past scorecards for the chat ID | Save Scorecard | Sort By Score | [Same as above] |
| Sort By Score | n8n-nodes-base.sort | Sorts scorecards by score descending | Get Chat Scorecards | Collect Ranking | [Same as above] |
| Collect Ranking | n8n-nodes-base.aggregate | Aggregates sorted scorecards into an array | Sort By Score | One Row Per House | [Same as above] |
| One Row Per House | n8n-nodes-base.set | Filters duplicate addresses to keep the best score | Collect Ranking | Build Ranking Text | [Same as above] |
| Build Ranking Text | n8n-nodes-base.set | Formats ranking summary and speech texts | One Row Per House | Narrate Scorecard | [Same as above] |
| Narrate Scorecard | n8n-nodes-elevenlabs.elevenLabs | Generates MP3 audio narration of summary & ranking | Build Ranking Text | Send Voice Scorecard | [Same as above] |
| Send Voice Scorecard | n8n-nodes-base.telegram | Sends audio scorecard via Telegram | Narrate Scorecard | Send Red Flags | [Same as above] |
| Send Red Flags | n8n-nodes-base.telegram | Sends text message with red flags and questions | Send Voice Scorecard | None | [Same as above] |

---

### 4. Reproducing the Workflow from Scratch

To rebuild this workflow manually in n8n, follow these sequential steps:

1. **Create the Entry Point:**
   - Add a **Telegram Trigger** node named `Voice Debrief In`. Configure it to watch for `message` updates and enable the option to download files. Configure credential: `Telegram account`.
2. **Add Validation and Fallback:**
   - Add an **If** node named `Voice With Zillow Link?`. Set condition expressions to verify that the voice file ID is not empty and that the caption contains the string `"zillow."`.
   - Add a **Telegram** node named `Reply How To Use`. Set its chat ID and configure text explaining the required usage format. Connect the false branch of the If node to this node.
3. **Configure Transcription:**
   - Add an **HTTP Request** node named `Transcribe Debrief`. Set method to `POST`, URL to `https://api.elevenlabs.io/v1/speech-to-text`, body content type to `multipart-form-data`, add parameter `model_id` set to `scribe_v1`, and form binary data input `data`. Configure credential: `ElevenLabs account`. Connect the true branch of the If node here.
4. **Setup Configuration and Field Parsing:**
   - Add a **Set** node named `Config`. Assign variables such as `telegramChatId`, `voiceId` (`JBFqnCBsd6RMkjVDRZzb`), `apifyActorId` (`maxcopell~zillow-detail-scraper`), `propertyStatus` (`FOR_SALE`), `buyerPriorities`, search parameters, score ranges, and data table name.
   - Add a **Set** node named `Debrief Fields` to extract the Zillow URL and url-address hints from the message caption using regular expressions, while keeping the transcript text.
5. **Integrate Apify Listing Scraper:**
   - Add an **Apify** node named `Apify Zillow Detail`. Set operation to `Run actor and get dataset`, actor ID from config, timeout to `300`, and custom body JSON containing `propertyStatus` and `startUrls`. Configure credential: `Apify account`.
   - Add a **Set** node named `Listing Facts` to map the Apify output fields (price, beds, baths, sqft, year built, HOA, etc.) and calculate `listingMissing`.
   - Add a **Set** node named `Listing Brief` to combine listing attributes into a single text block and construct the search query string.
6. **Implement Decodo Neighbourhood Search:**
   - Add an **HTTP Request** node named `Decodo Neighbourhood Search`. Set method to `POST`, URL to `https://data.decodo.com/v1/scrape`, body parameters to JSON containing target `google_search`, query, geo, locale, and parse flag. Add header parameters (`Accept: application/json`, `x-integration: n8n`). Configure credential: `Decodo Web Data API` (Header Auth).
   - Add a **Set** node named `Organic Results` to isolate the organic results array.
   - Add a **Split Out** node named `Split Results` targeting `organic`.
   - Add a **Limit** node named `Limit Top Results` set to the max results configured (e.g., 5).
   - Add a **Set** node named `Signal Fields` to truncate titles and descriptions.
   - Add an **Aggregate** node named `Collect Signals` to combine items into a `signals` array.
7. **Configure AI Scoring Chain:**
   - Add an **Advanced AI - Basic LLM Chain** node named `Score Showing`. Set the prompt template to incorporate priorities, listing block, transcript, and signals, instructing the model to output scores, pros, cons, red flags, agent questions, and a spoken summary.
   - Add a **Chat Model - OpenAi Chat Model** node named `DeepSeek V4.1 Flash`. Set model to `deepseek-v4.1-flash` and temperature to `0.3`. Configure credential: `DeepSeek account`. Connect it as the AI Language Model input to `Score Showing`.
   - Add a **Structured Output Parser** node named `Scorecard Parser`. Define the JSON schema requiring `address`, `overallScore`, `priorityScores`, `pros`, `cons`, `redFlags`, `agentQuestions`, and `spokenSummary`. Connect it as the AI Output Parser input to `Score Showing`.
8. **Configure Persistence and Ranking Pipeline:**
   - Add a **Data Table** node named `Save Scorecard`. Set operation to save/append rows, mapping fields to the Data Table `showing_scorecards`.
   - Add a **Data Table** node named `Get Chat Scorecards`. Set operation to read/get rows filtered by `chat_id`.
   - Add a **Sort** node named `Sort By Score` sorting by `score` descending.
   - Add an **Aggregate** node named `Collect Ranking` aggregating all items into a `rows` array.
   - Add a **Set** node named `One Row Per House` to filter out duplicate addresses, keeping the highest score per property.
   - Add a **Set** node named `Build Ranking Text` to generate ranking speech strings, captions, and house counts.
9. **Configure Response Generation (ElevenLabs & Telegram):**
   - Add an **ElevenLabs** node named `Narrate Scorecard`. Set text expression combining the spoken summary and ranking speech, voice ID from config, model `eleven_multilingual_v2`, output format `mp3_44100_64`. Configure credential: `ElevenLabs account`.
   - Add a **Telegram** node named `Send Voice Scorecard`. Set operation to `sendAudio`, mapping binary data and a caption with the score and ranking text. Configure credential: `Telegram account`.
   - Add a **Telegram** node named `Send Red Flags`. Set the text expression to compile the property address, score, warnings, red flags, agent questions, and total houses scored. Configure credential: `Telegram account`.

---

### 5. General Notes & Resources

| Note Content | Context or Link |
| :--- | :--- |
| ElevenLabs Speech-to-Text & TTS Creator Link | [https://try.elevenlabs.io/khmuhtadin-creator](https://try.elevenlabs.io/khmuhtadin-creator) |
| Decodo Web Data API | [https://decodo.com?utm_medium=affiliate&utm_source=khmuhtadin+&promoter_id=15854365&fpr=6636431](https://decodo.com?utm_medium=affiliate&utm_source=khmuhtadin+&promoter_id=15854365&fpr=6636431) |
| n8n Partner Link | [https://n8n.partnerlinks.io/creator-khmuhtadin](https://n8n.partnerlinks.io/creator-khmuhtadin) |
| Business Assessment & Consultation | [https://khmuhtadin.com/consultation/](https://khmuhtadin.com/consultation/) |