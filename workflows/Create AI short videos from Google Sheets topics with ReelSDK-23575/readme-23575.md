Create AI short videos from Google Sheets topics with ReelSDK

https://n8nworkflows.xyz/workflows/create-ai-short-videos-from-google-sheets-topics-with-reelsdk-23575


# Create AI short videos from Google Sheets topics with ReelSDK

### 1. Workflow Overview

This workflow automates the generation of narrated, vertical AI short videos (suitable for TikTok, Instagram Reels, and YouTube Shorts) using data from a Google Sheet and the ReelSDK API. It processes rows containing topics, creates custom videos with AI visuals, voiceovers, karaoke captions, and background music, and then updates the source spreadsheet with the resulting video links, metadata, and job statuses.

The architecture is divided into the following functional blocks:
- **1.1 Input Reception & Configuration:** Triggers the workflow (manually or on a 15-minute schedule) and establishes global default rendering parameters (duration, aspect ratio, caption style, default visual style).
- **1.2 Row Selection & Filtering:** Reads the Google Sheet, filters out rows that require processing (valid topic and empty/retry status), and caps the execution volume to a maximum of 9 items per run.
- **1.3 AI Video Rendering & Polling:** Batches requests (3 at a time) to respect API concurrency limits, sends payload requests to ReelSDK, and polls unfinished jobs until completion.
- **1.4 Result Persistence & Optional Publishing:** Writes job outcomes (success, failure codes, or retry flags) back to the corresponding spreadsheet row, with optional logic to download the completed MP4 and publish it directly to YouTube Shorts.

---

### 2. Block-by-Block Analysis

#### 2.1 Input Reception & Configuration
- **Overview:** Initializes the execution flow through manual or time-based triggers and injects default rendering parameters used across all subsequent API calls.
- **Nodes Involved:** `Run now`, `Every 15 minutes`, `Video settings`
- **Node Details:**
  - **Run now**
    - *Type and Technical Role:* `n8n-nodes-base.manualTrigger` — Manual entry point.
    - *Configuration Choices:* Standard manual trigger with no parameters.
    - *Input/Output:* No inputs; outputs to `Video settings`.
  - **Every 15 minutes**
    - *Type and Technical Role:* `n8n-nodes-base.scheduleTrigger` — Cron-like recurring interval trigger.
    - *Configuration Choices:* Set to trigger every 15 minutes.
    - *Input/Output:* No inputs; outputs to `Video settings`.
  - **Video settings**
    - *Type and Technical Role:* `n8n-nodes-base.set` — Data assignment node to define global workflow variables.
    - *Configuration Choices:* Assigns `duration_s` (number: 30), `aspect` (string: "9:16"), `captions` (string: "karaoke"), and `default_style` (string: "cinematic").
    - *Input/Output:* Inputs from `Run now` and `Every 15 minutes`; outputs to `Read rows`.
    - *Edge Cases:* Missing configuration defaults could cause API validation failures downstream if variables are unassigned.

#### 2.2 Row Selection & Filtering
- **Overview:** Fetches rows from Google Sheets, filters items that contain a topic and require rendering, and limits the batch volume to a maximum of 9 items per execution.
- **Nodes Involved:** `Read rows`, `Rows to render`, `Max 9 per run`
- **Node Details:**
  - **Read rows**
    - *Type and Technical Role:* `n8n-nodes-base.googleSheets` — Retrieves rows from a target spreadsheet.
    - *Configuration Choices:* Uses List mode for Document ID and Sheet Name selection (dynamically linked during setup).
    - *Input/Output:* Inputs from `Video settings`; outputs to `Rows to render`.
    - *Edge Cases/Auth Errors:* Requires valid Google OAuth2 credentials; mismatched sheet headers will break subsequent filtering expressions.
  - **Rows to render**
    - *Type and Technical Role:* `n8n-nodes-base.filter` — Evaluates rows based on specific conditional logic.
    - *Configuration Choices:* Combines conditions: `Topic` must not be empty, and `Status` must either be empty or start with the string "retry".
    - *Input/Output:* Inputs from `Read rows`; outputs to `Max 9 per run`.
  - **Max 9 per run**
    - *Type and Technical Role:* `n8n-nodes-base.limit` — Restricts the maximum number of items allowed to pass through.
    - *Configuration Choices:* `maxItems` set to `9`.
    - *Input/Output:* Inputs from `Rows to render`; outputs to `3 at a time`.

#### 2.3 AI Video Rendering & Polling
- **Overview:** Splits filtered rows into controlled batches of 3, dispatches generation requests to the ReelSDK API with idempotency protection, and polls running jobs until processing finishes.
- **Nodes Involved:** `3 at a time`, `Render short`, `Still rendering?`, `Check job`
- **Node Details:**
  - **3 at a time**
    - *Type and Technical Role:* `n8n-nodes-base.splitInBatches` — Controls concurrency by splitting items into smaller chunks.
    - *Configuration Choices:* `batchSize` set to `3`.
    - *Input/Output:* Inputs from `Max 9 per run` (and loop-back from `Post to YouTube Shorts` / `Rendered?`); outputs to `Render short`.
  - **Render short**
    - *Type and Technical Role:* `n8n-nodes-base.httpRequest` — Makes a POST request to initiate video generation.
    - *Configuration Choices:* URL: `https://api.reelsdk.com/v1/shorts`, Method: POST, Timeout: 135000ms. Sends an Idempotency-Key header (`n8n-{{ $execution.id }}-row-{{ $json.row_number }}`) and a query parameter `wait=120`. Uses Generic Credential Type (`httpBearerAuth`).
    - *Key Expressions:* JSON body dynamically maps topic, style (falling back to workflow defaults), duration, aspect ratio, and caption style.
    - *Edge Cases:* API timeouts or network errors; handled via `retryOnFail` (max 3 tries, 5000ms interval) and `onError: continueRegularOutput` with `neverError: true`.
  - **Still rendering?**
    - *Type and Technical Role:* `n8n-nodes-base.if` — Evaluates whether the background job status requires additional polling.
    - *Configuration Choices:* Checks if `$json.job?.status` is included in `['queued', 'running']`.
    - *Input/Output:* Inputs from `Render short` and `Check job`; outputs true path to `Check job` and false path to `Write result`.
  - **Check job**
    - *Type and Technical Role:* `n8n-nodes-base.httpRequest` — Long-poll request to check asynchronous job progress.
    - *Configuration Choices:* Uses dynamic URL (`$json.job.poll_url`), GET method, query parameter `wait=120`, Bearer Auth.
    - *Input/Output:* Inputs from `Still rendering?`; outputs back to `Still rendering?`.
    - *Edge Cases:* Retries up to 3 times on failure with a 5-second interval.

#### 2.4 Result Persistence & Optional Publishing
- **Overview:** Captures final job outputs or error codes, updates the Google Sheet row status, and optionally downloads the generated asset for YouTube publishing.
- **Nodes Involved:** `Write result`, `Rendered?`, `Download video`, `Post to YouTube Shorts`
- **Node Details:**
  - **Write result**
    - *Type and Technical Role:* `n8n-nodes-base.googleSheets` — Updates an existing row in the spreadsheet.
    - *Configuration Choices:* Operation set to `update`, matching by `row_number`.
    - *Key Expressions:* Maps Job ID, Title, Video URL, Caption, and dynamically evaluates the `Status` field (setting it to `succeeded`, `failed: CODE`, or `retry: CODE` depending on error categories).
    - *Input/Output:* Inputs from `Still rendering?`; outputs to `Rendered?`.
  - **Rendered?**
    - *Type and Technical Role:* `n8n-nodes-base.if` — Checks if the video successfully rendered before triggering post-processing actions.
    - *Configuration Choices:* Evaluates if `$json.Status === 'succeeded'`.
    - *Input/Output:* Inputs from `Write result`; outputs true path to `Download video` (when enabled) and loops false path back to `3 at a time`.
  - **Download video** *(Disabled by default)*
    - *Type and Technical Role:* `n8n-nodes-base.httpRequest` — Fetches the binary MP4 file from the generated video link.
    - *Configuration Choices:* URL mapped to `$json.Video`, response format set to `file`.
    - *Input/Output:* Inputs from `Rendered?`; outputs to `Post to YouTube Shorts`.
  - **Post to YouTube Shorts** *(Disabled by default)*
    - *Type and Technical Role:* `n8n-nodes-base.youTube` — Uploads video content to a YouTube channel.
    - *Configuration Choices:* Resource: video, Operation: upload, Category ID: 22, Region Code: US. Title and description mapped from the upstream `Write result` node.
    - *Input/Output:* Inputs from `Download video`; outputs back to `3 at a time`.

---

### 3. Summary Table

| Node Name | Node Type | Functional Role | Input Node(s) | Output Node(s) | Sticky Note |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Run now** | manualTrigger | Manual execution entry point | None | Video settings | ## Google Sheets rows to AI short videos<br><br>### How it works<br>This workflow turns topics in a Google Sheet into narrated vertical videos for TikTok, Reels and YouTube Shorts. Every 15 minutes, or when you click Execute workflow, it reads the sheet and picks rows with a **Topic** and an empty **Status**, up to 9 per run. ReelSDK writes a script for each topic, generates the images, voiceover, karaoke captions and music, and renders a 1080x1920 MP4, usually in 1 to 2 minutes. The video link, title and post caption go back into the row. **Status** reads succeeded, failed: CODE when the API refuses a topic, or retry: CODE when the next run should try again.<br><br>### Setup<br>1. Put these columns in row 1 of your sheet: `Topic \| Style \| Status \| Video \| Title \| Caption \| Job`<br>2. Get an API key at [reelsdk.com](https://reelsdk.com/dashboard/sign-up?utm_source=n8n&utm_medium=template); new accounts start with $0.50 of credit. Add it as a **Bearer Auth** credential on **Render short** and **Check job**.<br>3. Connect Google Sheets and pick your sheet in **Read rows** and **Write result**.<br>4. Add a topic, click Execute workflow and check the row, then publish the workflow.<br><br>### Customization<br>Change the length, aspect ratio, captions or default style in **Video settings**. A row's **Style** can be cinematic, photoreal, anime, 3d-cartoon, watercolor, comic, dark-documentary or oil-painting. To post somewhere other than YouTube, swap the YouTube node for any node that uploads a video file.<br><br>A short costs $0.30 up to 60 s and failed renders are free. Video links last 7 days. Tested on n8n 2.49.5. |
| **Every 15 minutes** | scheduleTrigger | Time-based recurring trigger | None | Video settings | ## Google Sheets rows to AI short videos<br><br>### How it works<br>This workflow turns topics in a Google Sheet into narrated vertical videos for TikTok, Reels and YouTube Shorts. Every 15 minutes, or when you click Execute workflow, it reads the sheet and picks rows with a **Topic** and an empty **Status**, up to 9 per run. ReelSDK writes a script for each topic, generates the images, voiceover, karaoke captions and music, and renders a 1080x1920 MP4, usually in 1 to 2 minutes. The video link, title and post caption go back into the row. **Status** reads succeeded, failed: CODE when the API refuses a topic, or retry: CODE when the next run should try again.<br><br>### Setup<br>1. Put these columns in row 1 of your sheet: `Topic \| Style \| Status \| Video \| Title \| Caption \| Job`<br>2. Get an API key at [reelsdk.com](https://reelsdk.com/dashboard/sign-up?utm_source=n8n&utm_medium=template); new accounts start with $0.50 of credit. Add it as a **Bearer Auth** credential on **Render short** and **Check job**.<br>3. Connect Google Sheets and pick your sheet in **Read rows** and **Write result**.<br>4. Add a topic, click Execute workflow and check the row, then publish the workflow.<br><br>### Customization<br>Change the length, aspect ratio, captions or default style in **Video settings**. A row's **Style** can be cinematic, photoreal, anime, 3d-cartoon, watercolor, comic, dark-documentary or oil-painting. To post somewhere other than YouTube, swap the YouTube node for any node that uploads a video file.<br><br>A short costs $0.30 up to 60 s and failed renders are free. Video links last 7 days. Tested on n8n 2.49.5. |
| **Video settings** | set | Sets global default rendering variables | Run now, Every 15 minutes | Read rows | ## Google Sheets rows to AI short videos<br><br>### How it works<br>This workflow turns topics in a Google Sheet into narrated vertical videos for TikTok, Reels and YouTube Shorts. Every 15 minutes, or when you click Execute workflow, it reads the sheet and picks rows with a **Topic** and an empty **Status**, up to 9 per run. ReelSDK writes a script for each topic, generates the images, voiceover, karaoke captions and music, and renders a 1080x1920 MP4, usually in 1 to 2 minutes. The video link, title and post caption go back into the row. **Status** reads succeeded, failed: CODE when the API refuses a topic, or retry: CODE when the next run should try again.<br><br>### Setup<br>1. Put these columns in row 1 of your sheet: `Topic \| Style \| Status \| Video \| Title \| Caption \| Job`<br>2. Get an API key at [reelsdk.com](https://reelsdk.com/dashboard/sign-up?utm_source=n8n&utm_medium=template); new accounts start with $0.50 of credit. Add it as a **Bearer Auth** credential on **Render short** and **Check job**.<br>3. Connect Google Sheets and pick your sheet in **Read rows** and **Write result**.<br>4. Add a topic, click Execute workflow and check the row, then publish the workflow.<br><br>### Customization<br>Change the length, aspect ratio, captions or default style in **Video settings**. A row's **Style** can be cinematic, photoreal, anime, 3d-cartoon, watercolor, comic, dark-documentary or oil-painting. To post somewhere other than YouTube, swap the YouTube node for any node that uploads a video file.<br><br>A short costs $0.30 up to 60 s and failed renders are free. Video links last 7 days. Tested on n8n 2.49.5.<br>## Pick rows to render<br>**Video settings** holds the defaults. Rows need a Topic and an empty or retry Status, 9 per run at most. |
| **Read rows** | googleSheets | Retrieves rows from the Google Sheet | Video settings | Rows to render | ## Pick rows to render<br>**Video settings** holds the defaults. Rows need a Topic and an empty or retry Status, 9 per run at most. |
| **Rows to render** | filter | Filters rows matching processing criteria | Read rows | Max 9 per run | ## Pick rows to render<br>**Video settings** holds the defaults. Rows need a Topic and an empty or retry Status, 9 per run at most. |
| **Max 9 per run** | limit | Caps the number of rows processed per execution | Rows to render | 3 at a time | ## Pick rows to render<br>**Video settings** holds the defaults. Rows need a Topic and an empty or retry Status, 9 per run at most. |
| **3 at a time** | splitInBatches | Batches requests to control concurrency | Max 9 per run, Rendered?, Post to YouTube Shorts | Render short (loop) | ## Render with ReelSDK<br>3 renders at a time, the key's concurrent limit. Each call waits up to 120 s, then **Check job** long-polls until the video is ready. |
| **Render short** | httpRequest | Sends video generation payload to ReelSDK API | 3 at a time | Still rendering? | ## Render with ReelSDK<br>3 renders at a time, the key's concurrent limit. Each call waits up to 120 s, then **Check job** long-polls until the video is ready. |
| **Still rendering?** | if | Evaluates if the render job is still queued or running | Render short, Check job | Check job, Write result | ## Render with ReelSDK<br>3 renders at a time, the key's concurrent limit. Each call waits up to 120 s, then **Check job** long-polls until the video is ready. |
| **Check job** | httpRequest | Long-polls the ReelSDK API for job status | Still rendering? | Still rendering? | ## Render with ReelSDK<br>3 renders at a time, the key's concurrent limit. Each call waits up to 120 s, then **Check job** long-polls until the video is ready. |
| **Write result** | googleSheets | Writes job results and statuses back to the sheet | Still rendering? | Rendered? | ## Save and post<br>**Write result** fills Status, Video, Title, Caption and Job. To post, enable **Download video** and **Post to YouTube Shorts** and connect YouTube. |
| **Rendered?** | if | Checks if video successfully completed | Write result | Download video, 3 at a time | ## Save and post<br>**Write result** fills Status, Video, Title, Caption and Job. To post, enable **Download video** and **Post to YouTube Shorts** and connect YouTube. |
| **Download video** | httpRequest | Downloads generated MP4 file asset | Rendered? | Post to YouTube Shorts | ## Save and post<br>**Write result** fills Status, Video, Title, Caption and Job. To post, enable **Download video** and **Post to YouTube Shorts** and connect YouTube. |
| **Post to YouTube Shorts** | youTube | Uploads video file to YouTube channel | Download video | 3 at a time | ## Save and post<br>**Write result** fills Status, Video, Title, Caption and Job. To post, enable **Download video** and **Post to YouTube Shorts** and connect YouTube. |

---

### 4. Reproducing the Workflow from Scratch

Follow these sequential steps to rebuild the workflow manually:

1. **Create Triggers:**
   - Add a **Manual Trigger** node (`Run now`).
   - Add a **Schedule Trigger** node (`Every 15 minutes`) and configure its interval rule to run every 15 minutes.
2. **Configure Global Settings:**
   - Add a **Set** node named `Video settings`. Connect both triggers to this node.
   - Configure assignments: `duration_s` (Number: `30`), `aspect` (String: `"9:16"`), `captions` (String: `"karaoke"`), and `default_style` (String: `"cinematic"`).
3. **Setup Data Input:**
   - Add a **Google Sheets** node named `Read rows`. Connect `Video settings` to it.
   - Set operation to `Get/Read` (or equivalent list operation) and select your target Spreadsheet ID and Sheet Name. Ensure headers (`Topic`, `Style`, `Status`, `Video`, `Title`, `Caption`, `Job`) are present in row 1. Connect a Google OAuth2 credential.
4. **Filter and Limit Rows:**
   - Add a **Filter** node named `Rows to render`. Connect `Read rows` to it.
   - Add two conditions: `Topic` is *not empty*, and custom expression `{{ !$json.Status || String($json.Status).startsWith('retry') }}` evaluates to `true`.
   - Add a **Limit** node named `Max 9 per run`. Connect `Rows to render` to it. Set `Max Items` to `9`.
5. **Establish Batch Processing & API Requests:**
   - Add a **Split In Batches** node named `3 at a time`. Connect `Max 9 per run` to it, setting `Batch Size` to `3`.
   - Add an **HTTP Request** node named `Render short`. Connect the batch output node to it.
     - Method: `POST`
     - URL: `https://api.reelsdk.com/v1/shorts`
     - Authentication: Generic Credential Type -> HTTP Bearer Auth (provide your ReelSDK API key).
     - Query Parameters: `wait` = `120`.
     - Header Parameters: `Idempotency-Key` = `=n8n-{{ $execution.id }}-row-{{ $json.row_number }}`.
     - Body: Select JSON and supply expression:
       `={{ JSON.stringify({ topic: String($json.Topic).trim(), style: String($json.Style || $('Video settings').first().json.default_style).trim().toLowerCase(), duration_s: $('Video settings').first().json.duration_s, aspect: $('Video settings').first().json.aspect, captions: $('Video settings').first().json.captions }) }}`
     - Options: Set timeout to `135000`, enable `neverError: true`, configure retry on fail (3 tries, 5000ms wait).
6. **Implement Polling Logic:**
   - Add an **If** node named `Still rendering?`. Connect `Render short` to it.
   - Condition: Expression `{{ ['queued', 'running'].includes($json.job?.status) }}` evaluates to `true`.
   - Add an **HTTP Request** node named `Check job`. Connect the `true` output of `Still rendering?` to it.
     - Method: `GET`
     - URL: `={{ $json.job.poll_url }}`
     - Query Parameters: `wait` = `120`.
     - Authentication: HTTP Bearer Auth.
     - Options: Timeout `135000`, `neverError: true`, retry on fail enabled.
     - Connect the output of `Check job` back into the input of `Still rendering?` to create the polling loop.
7. **Write Results Back:**
   - Add a **Google Sheets** node named `Write result`. Connect the `false` output of `Still rendering?` to it.
     - Operation: `Update`
     - Matching Columns: `row_number`
     - Mapping: Map `Job`, `Title`, `Video`, `Caption`, `row_number`, and `Status` using the corresponding JSON response expressions provided in the original workflow schema.
8. **Optional Publishing Setup (Post-Processing):**
   - Add an **If** node named `Rendered?`. Connect `Write result` to it.
     - Condition: `{{ $json.Status === 'succeeded' }}`.
     - Connect the `false` branch back to the loop input (`3 at a time`).
   - *(Optional)* Add an **HTTP Request** node named `Download video` connected to the `true` branch of `Rendered?`. Set URL to `={{ $json.Video }}` and response format to `file`.
   - *(Optional)* Add a **YouTube** node named `Post to YouTube Shorts` connected to `Download video`. Resource: `video`, Operation: `upload`, mapping title and description from the upstream `Write result` data. Connect its output back to `3 at a time`.

---

### 5. General Notes & Resources

| Note Content | Context or Link |
| :--- | :--- |
| ReelSDK API Documentation | [https://reelsdk.com/docs/shorts](https://reelsdk.com/docs/shorts) |
| ReelSDK Dashboard & API Key Registration | [https://reelsdk.com/dashboard/sign-up?utm_source=n8n&utm_medium=template](https://reelsdk.com/dashboard/sign-up?utm_source=n8n&utm_medium=template) |
| Pricing & Limits Information | $0.30 per short up to 60 s, $0.45 up to 90 s; failed renders cost nothing. Video links remain valid for 7 days. |
| Compatibility | Tested on n8n version 2.49.5 using exclusively built-in nodes. |