Save YouTube video transcripts to Data Tables with yTranscript AI

https://n8nworkflows.xyz/workflows/save-youtube-video-transcripts-to-data-tables-with-ytranscript-ai-23425


# Save YouTube video transcripts to Data Tables with yTranscript AI

### 1. Workflow Overview

This workflow automates the monitoring of a YouTube channel to extract video transcripts and store them in an n8n Data Table. It handles standard caption extraction as well as AI-powered speech-to-text transcription for videos lacking subtitles (such as shorts, podcasts, or raw uploads). It is fully compatible with cloud environments where direct scraping or YouTube-targeted requests may encounter blocking restrictions.

The logic is organized into three primary functional blocks:

- **1.1 Input Reception & Deduplication:** Periodically triggers every hour, loads configuration parameters, reads the target YouTube channel's RSS feed, maps raw feed attributes to clean data structures, checks against existing Data Table entries to prevent duplicates, and limits processing to a specified maximum number of new items.
- **1.2 Transcript Extraction & Error Routing:** Requests transcripts from the external yTranscript API. Successful responses are routed to formatting; failed responses are analyzed using a conditional switch to handle missing transcripts, authentication/quota failures, or temporary network/API errors.
- **1.3 Persistence & Error Handling:** Normalizes valid transcripts or missing-transcript placeholders into a schema compatible with n8n Data Tables, routes critical failures to execution-halting error nodes, allows temporary errors to pass for future retries, and saves finalized records to storage.

---

### 2. Block-by-Block Analysis

#### 2.1 Block 1: Input Reception & Deduplication

- **Overview:** Initializes the execution schedule, injects channel and filtering settings, fetches the channel RSS feed, normalizes video metadata, filters out previously saved videos, and restricts the batch size to the configured maximum limit.
- **Nodes Involved:** 
  - `Every hour`
  - `Settings`
  - `Read channel feed`
  - `Video details`
  - `Skip videos already saved`
  - `Keep newest videos`

- **Node Details:**
  - **Every hour**
    - *Type and role:* Schedule Trigger node that starts the workflow execution at hourly intervals.
    - *Configuration choices:* Interval rule set to every `hours`.
    - *Input/Output:* No inputs; outputs to `Settings`.
    - *Edge cases:* Missed executions if n8n instance is offline during the specific hour mark.
  - **Settings**
    - *Type and role:* Set node used to define global execution variables (`channel_id`, `language`, `max_videos_per_run`).
    - *Configuration choices:* String and number assignments.
    - *Key expressions:* `channel_id` (placeholder `UCxxxxxxxxxxxxxxxxxxxxxx`), `language` (blank by default), `max_videos_per_run` (`5`).
    - *Input/Output:* Input from `Every hour`; output to `Read channel feed`.
    - *Edge cases:* Failure if `channel_id` is left as a placeholder or invalid format.
  - **Read channel feed**
    - *Type and role:* RSS Feed Read node that fetches the public video feed for the specified YouTube channel.
    - *Configuration choices:* URL constructed dynamically via expressions.
    - *Key expressions:* `={{ 'https://www.youtube.com/feeds/videos.xml?channel_id=' + $json.channel_id }}`
    - *Input/Output:* Input from `Settings`; output to `Video details`.
    - *Edge cases:* RSS feed downtime, invalid channel ID, or rate-limiting by YouTube.
  - **Video details**
    - *Type and role:* Set node that extracts and cleans raw RSS item properties into structured video parameters.
    - *Configuration choices:* Field assignments mapping raw feed attributes.
    - *Key expressions:* 
      - `video_id`: `={{ $json.id.replace('yt:video:', '') }}`
      - `title`: `={{ $json.title }}`
      - `url`: `={{ $json.link }}`
      - `published_at`: `={{ $json.isoDate }}`
    - *Input/Output:* Input from `Read channel feed`; output to `Skip videos already saved`.
    - *Edge cases:* Unexpected RSS schema changes from YouTube altering property names.
  - **Skip videos already saved**
    - *Type and role:* Data Table node that queries storage to filter out items that already exist in the database.
    - *Configuration choices:* Row-not-exists operation filtering by `video_id`.
    - *Key expressions:* `={{ $json.video_id }}`
    - *Input/Output:* Input from `Video details`; output to `Keep newest videos`.
    - *Edge cases:* Data Table instance unselected or misconfigured table schema.
  - **Keep newest videos**
    - *Type and role:* Limit node that caps the number of processed video items per execution run.
    - *Configuration choices:* Maximum items set dynamically.
    - *Key expressions:* `={{ $('Settings').first().json.max_videos_per_run }}`
    - *Input/Output:* Input from `Skip videos already saved`; output to `Get transcript`.
    - *Edge cases:* Returns fewer items than max if fewer new videos exist.

---

#### 2.2 Block 2: Transcript Extraction & Error Routing

- **Overview:** Requests transcript data from the external yTranscript API for each video item, using error output routing to branch execution depending on API success or specific failure conditions.
- **Nodes Involved:** 
  - `Get transcript`
  - `What went wrong?`

- **Node Details:**
  - **Get transcript**
    - *Type and role:* HTTP Request node that calls the yTranscript API to fetch captions or initiate AI speech-to-text transcription.
    - *Configuration choices:* Generic Header Authentication, 300-second timeout, batching enabled (batch size: 1, interval: 1000ms), and error continuation enabled (`onError: continueErrorOutput`).
    - *Key expressions:* `={{ 'https://ytranscript.com/api/v1/transcript?videoId=' + $json.video_id + ($('Settings').first().json.language ? '&lang=' + $('Settings').first().json.language : '') }}`
    - *Input/Output:* Input from `Keep newest videos`; outputs main success branch to `Format transcript` and error branch to `What went wrong?`.
    - *Edge cases:* API timeouts on long videos, missing authentication credentials, or rate limits.
  - **What went wrong?**
    - *Type and role:* Switch node that inspects error messages from the HTTP request failure branch to determine downstream handling.
    - *Configuration choices:* Case-sensitive string matching rules with a fallback output.
    - *Key expressions:* Evaluates `={{ $json.error.message }}` against rules (`no_transcript`, `unauthorized`, `quota_exceeded`, and fallback for temporary errors).
    - *Input/Output:* Input from `Get transcript` error output; outputs to `Record video without transcript`, `Stop: check API key or quota`, or `Retry on next run`.
    - *Edge cases:* Unhandled error message formats from the API.

---

#### 2.3 Block 3: Persistence & Error Handling

- **Overview:** Formats successful transcripts, structures placeholder entries for videos lacking transcripts, halts execution on authentication/quota failures, allows temporary errors to bypass processing for future retries, and saves all finalized records to the Data Table.
- **Nodes Involved:** 
  - `Format transcript`
  - `Record video without transcript`
  - `Stop: check API key or quota`
  - `Retry on next run`
  - `Save transcript`

- **Node Details:**
  - **Format transcript**
    - *Type and role:* Set node that processes successful API responses into a clean schema ready for database insertion.
    - *Configuration choices:* Field assignments mapping transcript segments and metadata.
    - *Key expressions:*
      - `video_id`: `={{ $('Keep newest videos').item.json.video_id }}`
      - `title`: `={{ $('Keep newest videos').item.json.title }}`
      - `url`: `={{ $('Keep newest videos').item.json.url }}`
      - `published_at`: `={{ $('Keep newest videos').item.json.published_at }}`
      - `status`: `ok`
      - `language`: `={{ $json.lang }}`
      - `source`: `={{ $json.whisper ? 'ai-transcription' : 'captions' }}`
      - `transcript`: `={{ $json.segments.map(s => s.text).join(' ') }}`
    - *Input/Output:* Input from `Get transcript` (success); output to `Save transcript`.
    - *Edge cases:* Missing expected properties (`segments` or `lang`) in API response.
  - **Record video without transcript**
    - *Type and role:* Set node that structures a placeholder record when a video contains no extractable speech or captions.
    - *Configuration choices:* Field assignments marking the status explicitly.
    - *Key expressions:* Pulls metadata from parent items and sets `status` to `no_transcript`.
    - *Input/Output:* Input from `What went wrong?` (No transcript branch); output to `Save transcript`.
    - *Edge cases:* Broken node references if parent items change.
  - **Stop: check API key or quota**
    - *Type and role:* Stop and Error node that halts execution when critical authentication or quota issues occur.
    - *Configuration choices:* Custom error message configured.
    - *Key expressions:* `={{ yTranscript refused the request: ' + $json.error.message + '. Check API key or quota. }}`
    - *Input/Output:* Input from `What went wrong?` (Key or quota problem branch); no outputs.
    - *Edge cases:* Halts the entire workflow run, requiring manual intervention.
  - **Retry on next run**
    - *Type and role:* No-Op (No Operation) node that acts as an endpoint for transient errors, allowing them to pass without saving so subsequent runs can retry.
    - *Configuration choices:* Default settings.
    - *Input/Output:* Input from `What went wrong?` (Temporary error fallback branch); no further execution outputs.
    - *Edge cases:* None.
  - **Save transcript**
    - *Type and role:* Data Table node that inserts finalized records (`ok` transcripts and `no_transcript` markers) into storage.
    - *Configuration choices:* Operation set to automatic mapping of input data.
    - *Input/Output:* Inputs from `Format transcript` and `Record video without transcript`; no downstream outputs.
    - *Edge cases:* Schema mismatches between incoming data fields and Data Table columns.

---

### 3. Summary Table

| Node Name | Node Type | Functional Role | Input Node(s) | Output Node(s) | Sticky Note |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Overview | n8n-nodes-base.stickyNote | Documentation overview and setup instructions | None | None | ## Save transcripts of new YouTube videos, including videos without captions<br><br>Watches a YouTube channel and saves a transcript of every new video to an n8n Data Table. Videos that have no captions are transcribed with AI speech-to-text, so Shorts, podcasts and uploads without subtitles aren't skipped. Works on n8n Cloud, where requests straight to YouTube are usually blocked.<br><br>### How it works<br>1. Every hour, reads the channel's public feed (its 15 latest videos).<br>2. Skips videos already in the table and keeps the newest few.<br>3. Gets each transcript from the yTranscript API, in the language spoken.<br>4. Saves it. Videos with no speech or that are private are saved as `no_transcript`; temporary errors are retried on the next run; a wrong key or used-up quota stops the run with an error.<br><br>### Setup<br>1. Get a free API key at [ytranscript.com/developers](https://ytranscript.com/developers) (no card).<br>2. Create a **Header Auth** credential with the name `Authorization` and, as the value, the word `Bearer`, a space, then your API key. Select it in **Get transcript**.<br>3. Create a Data Table named `YouTube transcripts` with string columns `video_id`, `title`, `url`, `status`, `language`, `source`, `transcript` and a date column `published_at`. Select it in **Skip videos already saved** and **Save transcript**.<br>4. In **Settings**, set `channel_id` (starts with `UC`) and `max_videos_per_run`.<br><br>### Cost<br>Captions cost 1 unit per video; AI transcription about 1 unit per minute of audio. |
| Find new videos | n8n-nodes-base.stickyNote | Visual grouping note for feed ingestion and deduplication | None | None | ### 1. Find new videos<br>Reads the channel feed, skips videos already saved and keeps the newest `max_videos_per_run`. |
| Get transcripts | n8n-nodes-base.stickyNote | Visual grouping note for transcript fetching | None | None | ### 2. Get transcripts<br>Captions when the video has them, AI speech-to-text when it doesn't. One request at a time; AI can take a minute or two. |
| Save results | n8n-nodes-base.stickyNote | Visual grouping note for data persistence and error routing | None | None | ### 3. Save results<br>Saves each transcript. A video with no transcript is saved with status `no_transcript`; temporary errors aren't saved, so the next run retries them. |
| Every hour | n8n-nodes-base.scheduleTrigger | Triggers the workflow hourly | None | Settings | |
| Settings | n8n-nodes-base.set | Defines configuration variables (channel ID, max videos, language) | Every hour | Read channel feed | |
| Read channel feed | n8n-nodes-base.rssFeedRead | Reads the YouTube RSS feed using the configured channel ID | Settings | Video details | |
| Video details | n8n-nodes-base.set | Extracts and normalizes video metadata from feed items | Read channel feed | Skip videos already saved | |
| Skip videos already saved | n8n-nodes-base.dataTable | Filters out video IDs that already exist in the Data Table | Video details | Keep newest videos | |
| Keep newest videos | n8n-nodes-base.limit | Limits the batch size to the configured maximum per run | Skip videos already saved | Get transcript | |
| Get transcript | n8n-nodes-base.httpRequest | Requests video transcript from yTranscript API | Keep newest videos | Format transcript, What went wrong? | |
| Format transcript | n8n-nodes-base.set | Formats successful API payload into database-ready schema | Get transcript | Save transcript | |
| What went wrong? | n8n-nodes-base.switch | Routes HTTP error responses based on error message content | Get transcript | Record video without transcript, Stop: check API key or quota, Retry on next run | |
| Record video without transcript | n8n-nodes-base.set | Structures placeholder records for videos lacking transcripts | What went wrong? | Save transcript | |
| Stop: check API key or quota | n8n-nodes-base.stopAndError | Halts execution when authentication or quota limits are hit | What went wrong? | None | |
| Retry on next run | n8n-nodes-base.noOp | Endpoint for transient errors to ensure retry on next execution | What went wrong? | None | |
| Save transcript | n8n-nodes-base.dataTable | Persists finalized transcript records to the Data Table | Format transcript, Record video without transcript | None | |

---

### 4. Reproducing the Workflow from Scratch

1. **Create the Trigger & Configuration Nodes:**
   - Add a **Schedule Trigger** node named `Every hour` and configure its rule interval to `hours`.
   - Add a **Set** node named `Settings`. Configure assignments:
     - `channel_id` (Type: String, Value: `UCxxxxxxxxxxxxxxxxxxxxxx`)
     - `language` (Type: String, Value: `""`)
     - `max_videos_per_run` (Type: Number, Value: `5`)
   - Connect `Every hour` -> `Settings`.

2. **Set Up Feed Ingestion & Filtering:**
   - Add an **RSS Feed Read** node named `Read channel feed`. Set URL to `={{ 'https://www.youtube.com/feeds/videos.xml?channel_id=' + $json.channel_id }}`. Connect `Settings` -> `Read channel feed`.
   - Add a **Set** node named `Video details`. Configure assignments:
     - `video_id`: `={{ $json.id.replace('yt:video:', '') }}`
     - `title`: `={{ $json.title }}`
     - `url`: `={{ $json.link }}`
     - `published_at`: `={{ $json.isoDate }}`
   - Connect `Read channel feed` -> `Video details`.
   - Add a **Data Table** node named `Skip videos already saved`. Set operation to `rowNotExists`, add a filter condition where key name `video_id` equals `={{ $json.video_id }}`, and link your target Data Table instance. Connect `Video details` -> `Skip videos already saved`.
   - Add a **Limit** node named `Keep newest videos`. Set maximum items to `={{ $('Settings').first().json.max_videos_per_run }}`. Connect `Skip videos already saved` -> `Keep newest videos`.

3. **Configure Transcript Requests & Error Routing:**
   - Add an **HTTP Request** node named `Get transcript`. 
     - Set URL to `={{ 'https://ytranscript.com/api/v1/transcript?videoId=' + $json.video_id + ($('Settings').first().json.language ? '&lang=' + $('Settings').first().json.language : '') }}`.
     - Configure authentication: Generic Credential Type -> Header Auth (`Authorization: Bearer <API_KEY>`).
     - Set request options: Timeout `300000ms`, batching enabled (Batch Size: 1, Interval: 1000ms).
     - Enable error continuation: Set error output behavior to continue on error (`onError: continueErrorOutput`).
   - Connect `Keep newest videos` -> `Get transcript`.
   - Add a **Switch** node named `What went wrong?`. Configure two rules checking `={{ $json.error.message }}`:
     - Rule 1 (Output: `No transcript`): Operator `contains` value `no_transcript`.
     - Rule 2 (Output: `Key or quota problem`): Operator `contains` value `unauthorized` or `quota_exceeded` (combinator: `or`).
     - Fallback Output: `Temporary error`.
   - Connect `Get transcript` error output to `What went wrong?`.

4. **Build Persistence & Handling Branches:**
   - Add a **Set** node named `Format transcript`. Configure assignments:
     - `video_id`: `={{ $('Keep newest videos').item.json.video_id }}`
     - `title`: `={{ $('Keep newest videos').item.json.title }}`
     - `url`: `={{ $('Keep newest videos').item.json.url }}`
     - `published_at`: `={{ $('Keep newest videos').item.json.published_at }}`
     - `status`: `ok`
     - `language`: `={{ $json.lang }}`
     - `source`: `={{ $json.whisper ? 'ai-transcription' : 'captions' }}`
     - `transcript`: `={{ $json.segments.map(s => s.text).join(' ') }}`
   - Connect `Get transcript` (main success output) -> `Format transcript`.
   - Add a **Set** node named `Record video without transcript`. Configure assignments mapping metadata similarly to `Format transcript`, with `status` set to `no_transcript`.
   - Connect `What went wrong?` (`No transcript` output) -> `Record video without transcript`.
   - Add a **Stop and Error** node named `Stop: check API key or quota`. Configure error message: `=yTranscript refused the request: {{ $json.error.message }}. Check the API key in the Header Auth credential or your remaining units at ytranscript.com/developers.`
   - Connect `What went wrong?` (`Key or quota problem` output) -> `Stop: check API key or quota`.
   - Add a **No-Op** node named `Retry on next run`.
   - Connect `What went wrong?` (`Temporary error` fallback output) -> `Retry on next run`.
   - Add a **Data Table** node named `Save transcript`. Select your target Data Table and configure mapping mode to auto-map input data.
   - Connect `Format transcript` -> `Save transcript` and `Record video without transcript` -> `Save transcript`.

---

### 5. General Notes & Resources

| Note Content | Context or Link |
| :--- | :--- |
| Get a free yTranscript API key (no credit card required) | [ytranscript.com/developers](https://ytranscript.com/developers) |
| Data Table schema requirements | Create an n8n Data Table with string columns: `video_id`, `title`, `url`, `status`, `language`, `source`, `transcript`, and date column `published_at`. |
| Cost structure reference | Captions cost 1 unit per video; AI speech-to-text transcription costs approximately 1 unit per minute of audio. Failed requests incur no charges. |
| Tested n8n Environment | Tested on n8n version 2.48.6. |