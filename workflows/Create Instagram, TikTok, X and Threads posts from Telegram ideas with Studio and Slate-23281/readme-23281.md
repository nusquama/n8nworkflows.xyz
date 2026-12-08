Create Instagram, TikTok, X and Threads posts from Telegram ideas with Studio and Slate

https://n8nworkflows.xyz/workflows/create-instagram--tiktok--x-and-threads-posts-from-telegram-ideas-with-studio-and-slate-23281


# Create Instagram, TikTok, X and Threads posts from Telegram ideas with Studio and Slate

### 1. Workflow Overview

This workflow automates multi-platform social media publishing (Instagram, TikTok, X, Threads, and Bluesky) from a single idea sent to a Telegram bot. Utilizing Never Manual Studio (for GPU-powered generation) and Slate (for queueing and posting), the system plans, generates, formats, reviews, and publishes visual and video content across multiple networks while keeping the user informed via Telegram.

The functional logic is grouped into the following blocks:
- **1.1 Input Reception & Configuration:** Ingests incoming Telegram ideas, Slate publication updates, and workflow error triggers, establishing runtime configuration variables.
- **1.2 AI Content Planning:** Evaluates incoming ideas against character profiles using an OpenAI-backed agent and structured output parser to generate asset prompts and copy.
- **1.3 Studio Generation (Photo & Carousel):** Creates the primary image using a customized ComfyUI workflow and generates three carousel alternative shots using an image-editing model.
- **1.4 Studio Generation (Story & Reel):** Renders a vertical Instagram story graphic and kicks off a video generation pipeline (LTX-2.3) that calls the workflow back via webhook upon completion.
- **1.5 Telegram Review & Approval:** Sends the generated media bundle to Telegram, handling video readiness checks and presenting an interactive approval form (Post everywhere, New photo, New video).
- **1.6 Slate Multi-Platform Queueing:** Dispatches approved assets to Slate queues for Instagram, TikTok, X, Threads, and Bluesky, aggregating the results to notify the user.
- **1.7 Post Reporting & Error Handling:** Listens for publication updates or step failures from Slate and Never Manual, validating account settings and transmitting status alerts/screenshots to Telegram.

---

### 2. Block-by-Block Analysis

#### 2.1 Input Reception & Configuration
- **Overview:** Serves as the multi-source entry point for the workflow, capturing Telegram text messages, post publication/failure events from Slate, and workflow execution errors. It centralizes variables via a configuration set node and routes events based on their type.
- **Nodes Involved:** 
  - `When Idea Arrives in Telegram`
  - `When Post Is Published or Fails`
  - `When a Step Fails`
  - `Set Workflow Settings`
  - `Route by Event Type`

- **Node Details:**
  - **When Idea Arrives in Telegram**
    - *Type & Role:* `n8n-nodes-base.telegramTrigger` (Trigger). Listens for incoming chat messages.
    - *Configuration:* Watches update type `message`. Restricts incoming events to a designated chat ID variable (`YOUR_TELEGRAM_CHAT_ID`).
    - *Input/Output:* Inputs: None (Webhook). Outputs: Connects to `Set Workflow Settings`.
    - *Edge Cases/Failures:* Invalid Telegram Bot Token credentials or unauthenticated webhook URLs.
  - **When Post Is Published or Fails**
    - *Type & Role:* `n8n-nodes-nevermanual.neverManualTrigger` (Trigger). Listens for Slate platform events.
    - *Configuration:* Subscribes to events `post.published` and `post.failed`.
    - *Input/Output:* Inputs: None (Webhook). Outputs: Connects to `Set Workflow Settings`.
    - *Edge Cases/Failures:* Never Manual API credential mismatch.
  - **When a Step Fails**
    - *Type & Role:* `n8n-nodes-base.errorTrigger` (Error Trigger). Captures unhandled exceptions across the workflow.
    - *Configuration:* Default error handling scope.
    - *Input/Output:* Inputs: None. Outputs: Connects to `Set Workflow Settings`.
  - **Set Workflow Settings**
    - *Type & Role:* `n8n-nodes-base.set` (Data Transformation). Injects global runtime parameters and environment constants.
    - *Configuration:* Assigns default configuration variables: `telegram_chat_id`, `photo_workflow`, `photo_prompt_start`, `photo_prompt_end`, `character`, individual platform account IDs (Instagram, TikTok, X, Threads, Bluesky), and `video_seconds` (set to 5).
    - *Input/Output:* Inputs: Receives execution payloads from all three triggers. Outputs: Connects to `Route by Event Type`.
    - *Edge Cases/Failures:* Missing or unassigned ID strings will cause downstream API calls to fail.
  - **Route by Event Type**
    - *Type & Role:* `n8n-nodes-base.switch` (Flow Control). Directs execution based on the source payload.
    - *Configuration:* Three evaluation rules:
      1. Output key `Idea`: `message.text` is not empty and does not start with `/`.
      2. Output key `Post`: `type` starts with `post.`.
      3. Output key `Failure`: `execution.error.message` is not empty.
    - *Input/Output:* Inputs: `Set Workflow Settings`. Outputs: Connects respectively to `Confirm Idea in Telegram`, `If Account Is in Settings`, and `Report Failed Step`.

---

### 2.2 AI Content Planning
- **Overview:** Acknowledges the user's idea in Telegram and employs an OpenAI language model configured with a structured output parser to plan social media asset descriptions, camera angles, motion cues, and story text.
- **Nodes Involved:**
  - `Confirm Idea in Telegram`
  - `Content Planner Agent`
  - `OpenAI Chat Model`
  - `Structured Plan Parser`

- **Node Details:**
  - **Confirm Idea in Telegram**
    - *Type & Role:* `n8n-nodes-base.telegram` (Action). Sends an instant acknowledgement message.
    - *Configuration:* Sanitizes and injects incoming text using HTML parse mode. References target chat ID from `Set Workflow Settings`.
    - *Input/Output:* Inputs: `Route by Event Type` (Idea). Outputs: Connects to `Content Planner Agent`.
  - **Content Planner Agent**
    - *Type & Role:* `@n8n/n8n-nodes-langchain.agent` (AI Agent). Orchestrates content strategy generation.
    - *Configuration:* System prompt establishes persona constraints for character description, multi-asset coordination (scene description, 3 carousel edit instructions, 5-second video motion prompt, 3–6 word story copy, and a summary).
    - *Input/Output:* Inputs: Receives idea text and LLM bindings. Outputs: Connects to `Generate Main Photo in Studio`.
    - *Edge Cases/Failures:* OpenAI rate limits, token exhaustion, or LLM output deviations failing the strict schema.
  - **OpenAI Chat Model**
    - *Type & Role:* `@n8n/n8n-nodes-langchain.lmChatOpenAi` (AI Model Binding). Connects the agent to the LLM backend.
    - *Configuration:* Uses model `gpt-4.1-mini` with a temperature setting of `0.8`.
    - *Input/Output:* Inputs: None. Outputs: Connects to `Content Planner Agent`.
    - *Edge Cases/Failures:* Invalid OpenAI API keys.
  - **Structured Plan Parser**
    - *Type & Role:* `@n8n/n8n-nodes-langchain.outputParserStructured` (Output Parser). Enforces strict JSON formatting on LLM outputs.
    - *Configuration:* Manual schema mapping enforcing string properties (`scene`, `motion`, `story_text`, `summary`) and a fixed 3-item array (`carousel_edits`).
    - *Input/Output:* Inputs: None. Outputs: Connects to `Content Planner Agent`.

---

### 2.3 Studio Generation (Photo & Carousel)
- **Overview:** Leverages Never Manual Studio to generate the base image using a ComfyUI workflow template, extracts its output media ID, prepares iteration arrays, and generates three contextual carousel variations via an image-editing model.
- **Nodes Involved:**
  - `Generate Main Photo in Studio`
  - `Prepare Carousel Edits`
  - `Split Carousel Edits`
  - `Edit Photo With Nano Banana`
  - `Merge Carousel Photos`

- **Node Details:**
  - **Generate Main Photo in Studio**
    - *Type & Role:* `n8n-nodes-nevermanual.neverManual` (Never Manual Integration). Triggers remote GPU image generation.
    - *Configuration:* Resource `studioRun`, operation `start`. Combines prompt start strings, agent scene plans, optional user correction notes, and prompt end specifications into a JSON payload. Configured with a 20-minute timeout and a 10-second poll interval (`waitForCompletion: true`).
    - *Input/Output:* Inputs: `Content Planner Agent` (and `Route by Answer` if looping). Outputs: Connects to `Prepare Carousel Edits`.
    - *Edge Cases/Failures:* Insufficient Studio balance, workflow ID mismatch, or timeout expiration.
  - **Prepare Carousel Edits**
    - *Type & Role:* `n8n-nodes-base.set` (Data Transformation). Extracts media identifiers and arrays.
    - *Configuration:* Maps `main` media ID from studio image output and extracts `edits` array from the planner agent's output.
    - *Input/Output:* Inputs: `Generate Main Photo in Studio`. Outputs: Connects to `Split Carousel Edits`.
  - **Split Carousel Edits**
    - *Type & Role:* `n8n-nodes-base.splitOut` (Data Transformation). Expands arrays into discrete items.
    - *Configuration:* Splits field `edits` while including the `main` reference field.
    - *Input/Output:* Inputs: `Prepare Carousel Edits`. Outputs: Connects to `Edit Photo With Nano Banana`.
  - **Edit Photo With Nano Banana**
    - *Type & Role:* `n8n-nodes-nevermanual.neverManual` (Never Manual Integration). Executes iterative image modifications.
    - *Configuration:* Resource `studioRun`, operation `start`. Uses native model `google/nano-banana-edit` with inputs mapped to individual edit prompts, reference image IDs, and a `3:4` aspect ratio.
    - *Input/Output:* Inputs: `Split Carousel Edits`. Outputs: Connects to `Merge Carousel Photos`.
  - **Merge Carousel Photos**
    - *Type & Role:* `n8n-nodes-base.aggregate` (Data Transformation). Recombines split iteration items back into a single array structure.
    - *Configuration:* Aggregates all item data into a destination field named `edits`.
    - *Input/Output:* Inputs: `Edit Photo With Nano Banana`. Outputs: Connects to `Make Story in Studio`.

---

### 2.4 Studio Generation (Story & Reel)
- **Overview:** Generates a vertical Instagram story asset using a built-in Studio pipeline, then initiates a separate asynchronous video generation pipeline (Reel) which executes a webhook callback upon completion.
- **Nodes Involved:**
  - `Make Story in Studio`
  - `Start Reel in Studio`
  - `Wait for Reel Callback`
  - `If Reel Succeeded`
  - `Report Reel Failure`

- **Node Details:**
  - **Make Story in Studio**
    - *Type & Role:* `n8n-nodes-nevermanual.neverManual` (Never Manual Integration). Renders story graphics.
    - *Configuration:* Resource `studioRun`, operation `start`. Uses workflow pipeline `pipeline/nm-story-from-photo`, mapping source `Photo` ID and `Words on it` copy.
    - *Input/Output:* Inputs: `Merge Carousel Photos`. Outputs: Connects to `Start Reel in Studio`.
  - **Start Reel in Studio**
    - *Type & Role:* `n8n-nodes-nevermanual.neverManual` (Never Manual Integration). Initiates asynchronous video generation.
    - *Configuration:* Resource `studioRun`, operation `start`. Uses workflow pipeline `pipeline/nm-reel-from-photo`. Sets `waitForCompletion: false`, passes execution resume URL as webhook callback, and assigns advanced JSON parameters for video duration (`video_seconds`).
    - *Input/Output:* Inputs: `Make Story in Studio` (and `Route by Answer` if looping). Outputs: Connects to `Wait for Reel Callback`.
  - **Wait for Reel Callback**
    - *Type & Role:* `n8n-nodes-base.wait` (Flow Control). Pauses workflow execution awaiting asynchronous pipeline webhook notifications.
    - *Configuration:* Resume configured for `webhook` (POST), with a maximum timeout limit of 45 minutes.
    - *Input/Output:* Inputs: `Start Reel in Studio`. Outputs: Connects to `If Reel Succeeded`.
    - *Edge Cases/Failures:* Webhook timeout if Studio generation exceeds 45 minutes.
  - **If Reel Succeeded**
    - *Type & Role:* `n8n-nodes-base.if` (Flow Control). Evaluates video generation success status.
    - *Configuration:* Condition verifies whether incoming body type equals `run.completed`.
    - *Input/Output:* Inputs: `Wait for Reel Callback`. Outputs: True branch connects to `Send Photos to Telegram`; False branch connects to `Report Reel Failure`.
  - **Report Reel Failure**
    - *Type & Role:* `n8n-nodes-base.telegram` (Action). Alerts user of video generation failures.
    - *Configuration:* Transmits error details via HTML parse mode to chat ID.
    - *Input/Output:* Inputs: `If Reel Succeeded` (False). Outputs: None.

---

### 2.5 Telegram Review & Approval
- **Overview:** Transmits generated static image assets to Telegram, polls for the Reel MP4 file readiness, streams the video payload, and prompts the user with an interactive Telegram decision form (Post everywhere, New photo, New video).
- **Nodes Involved:**
  - `Send Photos to Telegram`
  - `Wait 20 Seconds for MP4`
  - `Get Reel From Media`
  - `Check Reel MP4 Link`
  - `If Reel MP4 Plays`
  - `Send Reel to Telegram`
  - `Ask to Post or Redo`
  - `Route by Answer`

- **Node Details:**
  - **Send Photos to Telegram**
    - *Type & Role:* `n8n-nodes-base.telegram` (Action). Sends a media group album containing the main photo, three carousel edits, and the story graphic.
    - *Configuration:* Operation `sendMediaGroup`. Maps download URLs and captions.
    - *Input/Output:* Inputs: `If Reel Succeeded` (True). Outputs: Connects to `Wait 20 Seconds for MP4`.
  - **Wait 20 Seconds for MP4**
    - *Type & Role:* `n8n-nodes-base.wait` (Flow Control). Imposes a buffer delay for video encoding propagation.
    - *Configuration:* Resume unit set to `seconds`, amount `20`.
    - *Input/Output:* Inputs: `Send Photos to Telegram` (or `If Reel MP4 Plays` false branch). Outputs: Connects to `Get Reel From Media`.
  - **Get Reel From Media**
    - *Type & Role:* `n8n-nodes-nevermanual.neverManual` (Never Manual Integration). Retrieves media object metadata.
    - *Configuration:* Resource `media`, operation `get`. Extracts media ID from the reel callback payload.
    - *Input/Output:* Inputs: `Wait 20 Seconds for MP4`. Outputs: Connects to `Check Reel MP4 Link`.
  - **Check Reel MP4 Link**
    - *Type & Role:* `n8n-nodes-base.httpRequest` (HTTP Request). Validates remote media URL accessibility.
    - *Configuration:* Method `HEAD`, targets preview or download URL. Configured with error suppression (`neverError: true`, `fullResponse: true`).
    - *Input/Output:* Inputs: `Get Reel From Media`. Outputs: Connects to `If Reel MP4 Plays`.
  - **If Reel MP4 Plays**
    - *Type & Role:* `n8n-nodes-base.if` (Flow Control). Evaluates HTTP status code readiness.
    - *Configuration:* Evaluates whether status code equals `200` with a valid preview URL, or if run index exceeds 9 (fallback breaker).
    - *Input/Output:* Inputs: `Check Reel MP4 Link`. Outputs: True branch connects to `Send Reel to Telegram`; False branch loops back to `Wait 20 Seconds for MP4`.
  - **Send Reel to Telegram**
    - *Type & Role:* `n8n-nodes-base.telegram` (Action). Sends the final Reel video file.
    - *Configuration:* Operation `sendVideo`. Uses file URL, caption, and HTML parse mode.
    - *Input/Output:* Inputs: `If Reel MP4 Plays` (True). Outputs: Connects to `Ask to Post or Redo`.
  - **Ask to Post or Redo**
    - *Type & Role:* `n8n-nodes-base.telegram` (Action/Form). Displays an interactive review form with inline action buttons.
    - *Configuration:* Operation `sendAndWait`, response type `customForm`. Form fields include a dropdown (`What next?`: "Post everywhere", "New photo", "New video") and a text input (`What to change`). Timeout limit set to 12 hours.
    - *Input/Output:* Inputs: `Send Reel to Telegram`. Outputs: Connects to `Route by Answer`.
  - **Route by Answer**
    - *Type & Role:* `n8n-nodes-base.switch` (Flow Control). Directs execution based on the user's form submission.
    - *Configuration:* Three evaluation paths matching selected dropdown options:
      1. `Post everywhere` -> Dispatches to queue nodes.
      2. `New photo` -> Loops back to `Generate Main Photo in Studio`.
      3. `New video` -> Loops back to `Start Reel in Studio`.
    - *Input/Output:* Inputs: `Ask to Post or Redo`. Outputs: Connects to respective generation or queue blocks.

---

### 2.6 Slate Multi-Platform Queueing
- **Overview:** Queues approved assets across designated social networks via Slate API integrations or automated cloud phone agents, consolidating the queue outputs into a single confirmation report.
- **Nodes Involved:**
  - `Queue Instagram Carousel`
  - `Queue Instagram Reel`
  - `Queue Instagram Story`
  - `Queue TikTok Video`
  - `Queue X Post`
  - `Queue Threads Post`
  - `Queue Bluesky Post on Phone`
  - `Merge Queued Posts`
  - `Report Queued Posts`

- **Node Details:**
  - **Queue Instagram Carousel**
    - *Type & Role:* `n8n-nodes-nevermanual.neverManual` (Never Manual Integration). Queues multi-image carousels.
    - *Configuration:* Resource `slatePost`, operation `create`. Kind `carousel`, operation mode `queue`. Maps aggregated image IDs and account settings.
    - *Input/Output:* Inputs: `Route by Answer` (Post everywhere). Outputs: Connects to input 0 of `Merge Queued Posts`.
  - **Queue Instagram Reel**
    - *Type & Role:* `n8n-nodes-nevermanual.neverManual` (Never Manual Integration). Queues video feed posts.
    - *Configuration:* Resource `slatePost`, operation `create`. Kind `feed`, mode `queue`. Maps reel media ID.
    - *Input/Output:* Inputs: `Route by Answer`. Outputs: Connects to input 1 of `Merge Queued Posts`.
  - **Queue Instagram Story**
    - *Type & Role:* `n8n-nodes-nevermanual.neverManual` (Never Manual Integration). Queues story assets.
    - *Configuration:* Resource `slatePost`, operation `create`. Kind `story`, mode `queue`. Maps story image ID.
    - *Input/Output:* Inputs: `Route by Answer`. Outputs: Connects to input 2 of `Merge Queued Posts`.
  - **Queue TikTok Video**
    - *Type & Role:* `n8n-nodes-nevermanual.neverManual` (Never Manual Integration). Queues video content.
    - *Configuration:* Resource `slatePost`, operation `create`. Kind `feed`, mode `queue`. Maps reel media ID.
    - *Input/Output:* Inputs: `Route by Answer`. Outputs: Connects to input 3 of `Merge Queued Posts`.
  - **Queue X Post**
    - *Type & Role:* `n8n-nodes-nevermanual.neverManual` (Never Manual Integration). Queues microblogging posts.
    - *Configuration:* Resource `slatePost`, operation `create`. Kind `feed`, mode `queue`. Maps main photo ID.
    - *Input/Output:* Inputs: `Route by Answer`. Outputs: Connects to input 4 of `Merge Queued Posts`.
  - **Queue Threads Post**
    - *Type & Role:* `n8n-nodes-nevermanual.neverManual` (Never Manual Integration). Queues threads carousels.
    - *Configuration:* Resource `slatePost`, operation `create`. Kind `carousel`, mode `queue`. Maps main photo and carousel image IDs.
    - *Input/Output:* Inputs: `Route by Answer`. Outputs: Connects to input 5 of `Merge Queued Posts`.
  - **Queue Bluesky Post on Phone**
    - *Type & Role:* `n8n-nodes-nevermanual.neverManual` (Never Manual Integration). Queues cloud-phone-automated posts.
    - *Configuration:* Resource `slatePost`, operation `create`. Kind `feed`, mode `queue`. Maps main photo ID.
    - *Input/Output:* Inputs: `Route by Answer`. Outputs: Connects to input 6 of `Merge Queued Posts`.
  - **Merge Queued Posts**
    - *Type & Role:* `n8n-nodes-base.merge` (Data Transformation). Synchronizes parallel queue dispatches.
    - *Configuration:* Mode set to combine `7` number inputs.
    - *Input/Output:* Inputs: All seven queue nodes. Outputs: Connects to `Report Queued Posts`.
  - **Report Queued Posts**
    - *Type & Role:* `n8n-nodes-base.telegram` (Action). Confirms queue batch submission.
    - *Configuration:* Sends item count confirmation message using `executeOnce: true`.
    - *Input/Output:* Inputs: `Merge Queued Posts`. Outputs: None.

---

### 2.7 Post Reporting & Error Handling
- **Overview:** Evaluates incoming publication success/failure webhooks from Slate against configured account IDs, retrieves optional cloud-phone screenshots, and reports execution failures or publishing outcomes to Telegram.
- **Nodes Involved:**
  - `If Account Is in Settings`
  - `If Post Has Screenshot`
  - `Send Phone Screenshot`
  - `Report Post Result`
  - `Report Failed Step`

- **Node Details:**
  - **If Account Is in Settings**
    - *Type & Role:* `n8n-nodes-base.if` (Flow Control). Validates webhook event relevance.
    - *Configuration:* Checks if incoming event account ID matches any account identifier defined in workflow settings.
    - *Input/Output:* Inputs: `Route by Event Type` (Post). Outputs: Connects to `If Post Has Screenshot`.
  - **If Post Has Screenshot**
    - *Type & Role:* `n8n-nodes-base.if` (Flow Control). Checks for visual audit trails from cloud phone agents.
    - *Configuration:* Evaluates whether `$json.data.screenshot` is not empty.
    - *Input/Output:* Inputs: `If Account Is in Settings`. Outputs: True branch connects to `Send Phone Screenshot`; False branch connects to `Report Post Result`.
  - **Send Phone Screenshot**
    - *Type & Role:* `n8n-nodes-base.telegram` (Action). Sends audit screenshots and status captions.
    - *Configuration:* Operation `sendPhoto`. Formats multi-line HTML captions detailing publication platform, status, URLs, and automated comment replies.
    - *Input/Output:* Inputs: `If Post Has Screenshot` (True). Outputs: None.
  - **Report Post Result**
    - *Type & Role:* `n8n-nodes-base.telegram` (Action). Sends text-only publication reports.
    - *Configuration:* Transmits formatted HTML status messages regarding publication outcomes.
    - *Input/Output:* Inputs: `If Post Has Screenshot` (False). Outputs: None.
  - **Report Failed Step**
    - *Type & Role:* `n8n-nodes-base.telegram` (Action). Global error handler notification.
    - *Configuration:* Formats error messages capturing the failing node name and exception description.
    - *Input/Output:* Inputs: `Route by Event Type` (Failure). Outputs: None.

---

### 3. Summary Table

| Node Name | Node Type | Functional Role | Input Node(s) | Output Node(s) | Sticky Note |
| :--- | :--- | :--- | :--- | :--- | :--- |
| When Idea Arrives in Telegram | `n8n-nodes-base.telegramTrigger` | Trigger for incoming Telegram messages | None | Set Workflow Settings | Receive ideas, posts and failures |
| When Post Is Published or Fails | `n8n-nodes-nevermanual.neverManualTrigger` | Trigger for Slate publishing events | None | Set Workflow Settings | Receive ideas, posts and failures |
| When a Step Fails | `n8n-nodes-base.errorTrigger` | Error handling trigger | None | Set Workflow Settings | Receive ideas, posts and failures |
| Set Workflow Settings | `n8n-nodes-base.set` | Centralizes workflow configuration and IDs | When Idea Arrives in Telegram, When Post Is Published or Fails, When a Step Fails | Route by Event Type | Fill in before the first run |
| Route by Event Type | `n8n-nodes-base.switch` | Routes execution based on event source | Set Workflow Settings | Confirm Idea in Telegram, If Account Is in Settings, Report Failed Step | Route each event |
| Confirm Idea in Telegram | `n8n-nodes-base.telegram` | Sends initial idea acknowledgement | Route by Event Type | Content Planner Agent | Plan the content with AI |
| Content Planner Agent | `@n8n/n8n-nodes-langchain.agent` | AI agent for content strategy | Confirm Idea in Telegram, OpenAI Chat Model, Structured Plan Parser | Generate Main Photo in Studio | Plan the content with AI |
| OpenAI Chat Model | `@n8n/n8n-nodes-langchain.lmChatOpenAi` | LLM model provider binding | None | Content Planner Agent | Plan the content with AI |
| Structured Plan Parser | `@n8n/n8n-nodes-langchain.outputParserStructured` | Enforces JSON output schema | None | Content Planner Agent | Plan the content with AI |
| Generate Main Photo in Studio | `n8n-nodes-nevermanual.neverManual` | Generates base image in Studio | Content Planner Agent, Route by Answer | Prepare Carousel Edits | Make the photo and carousel |
| Prepare Carousel Edits | `n8n-nodes-base.set` | Extracts IDs and carousel arrays | Generate Main Photo in Studio | Split Carousel Edits | Make the photo and carousel |
| Split Carousel Edits | `n8n-nodes-base.splitOut` | Splits carousel edits array into items | Prepare Carousel Edits | Edit Photo With Nano Banana | Make the photo and carousel |
| Edit Photo With Nano Banana | `n8n-nodes-nevermanual.neverManual` | Generates carousel variations | Split Carousel Edits | Merge Carousel Photos | Make the photo and carousel |
| Merge Carousel Photos | `n8n-nodes-base.aggregate` | Recombines carousel edits into an array | Edit Photo With Nano Banana | Make Story in Studio | Make the photo and carousel |
| Make Story in Studio | `n8n-nodes-nevermanual.neverManual` | Renders Instagram story asset | Merge Carousel Photos | Start Reel in Studio | Make the story and Reel |
| Start Reel in Studio | `n8n-nodes-nevermanual.neverManual` | Initiates asynchronous Reel generation | Make Story in Studio, Route by Answer | Wait for Reel Callback | Make the story and Reel |
| Wait for Reel Callback | `n8n-nodes-base.wait` | Waits for video generation webhook | Start Reel in Studio | If Reel Succeeded | Make the story and Reel |
| If Reel Succeeded | `n8n-nodes-base.if` | Validates Reel generation success | Wait for Reel Callback | Send Photos to Telegram, Report Reel Failure | Make the story and Reel |
| Report Reel Failure | `n8n-nodes-base.telegram` | Reports Reel generation timeout/errors | If Reel Succeeded | None | Make the story and Reel |
| Send Photos to Telegram | `n8n-nodes-base.telegram` | Sends photo and story media group | If Reel Succeeded | Wait 20 Seconds for MP4 | Send everything for review |
| Wait 20 Seconds for MP4 | `n8n-nodes-base.wait` | Buffers video file propagation | Send Photos to Telegram, If Reel MP4 Plays | Get Reel From Media | Send everything for review |
| Get Reel From Media | `n8n-nodes-nevermanual.neverManual` | Retrieves Reel media metadata | Wait 20 Seconds for MP4 | Check Reel MP4 Link | Send everything for review |
| Check Reel MP4 Link | `n8n-nodes-base.httpRequest` | Tests MP4 URL HTTP status | Get Reel From Media | If Reel MP4 Plays | Send everything for review |
| If Reel MP4 Plays | `n8n-nodes-base.if` | Evaluates MP4 file readiness | Check Reel MP4 Link | Send Reel to Telegram, Wait 20 Seconds for MP4 | Send everything for review |
| Send Reel to Telegram | `n8n-nodes-base.telegram` | Sends Reel video file | If Reel MP4 Plays | Ask to Post or Redo | Send everything for review |
| Ask to Post or Redo | `n8n-nodes-base.telegram` | Displays interactive review form | Send Reel to Telegram | Route by Answer | Ask before anything is posted |
| Route by Answer | `n8n-nodes-base.switch` | Routes based on review form selection | Ask to Post or Redo | Queue Instagram Carousel, Queue Instagram Reel, Queue Instagram Story, Queue TikTok Video, Queue X Post, Queue Threads Post, Queue Bluesky Post on Phone, Generate Main Photo in Studio, Start Reel in Studio | Ask before anything is posted |
| Queue Instagram Carousel | `n8n-nodes-nevermanual.neverManual` | Queues Instagram carousel post | Route by Answer | Merge Queued Posts | Queue a post per network |
| Queue Instagram Reel | `n8n-nodes-nevermanual.neverManual` | Queues Instagram reel video | Route by Answer | Merge Queued Posts | Queue a post per network |
| Queue Instagram Story | `n8n-nodes-nevermanual.neverManual` | Queues Instagram story asset | Route by Answer | Merge Queued Posts | Queue a post per network |
| Queue TikTok Video | `n8n-nodes-nevermanual.neverManual` | Queues TikTok video post | Route by Answer | Merge Queued Posts | Queue a post per network |
| Queue X Post | `n8n-nodes-nevermanual.neverManual` | Queues X (Twitter) post | Route by Answer | Merge Queued Posts | Queue a post per network |
| Queue Threads Post | `n8n-nodes-nevermanual.neverManual` | Queues Threads post | Route by Answer | Merge Queued Posts | Queue a post per network |
| Queue Bluesky Post on Phone | `n8n-nodes-nevermanual.neverManual` | Queues Bluesky post via cloud phone | Route by Answer | Merge Queued Posts | Queue a post per network |
| Merge Queued Posts | `n8n-nodes-base.merge` | Merges all queue confirmation items | Queue Instagram Carousel, Queue Instagram Reel, Queue Instagram Story, Queue TikTok Video, Queue X Post, Queue Threads Post, Queue Bluesky Post on Phone | Report Queued Posts | Confirm what was queued |
| Report Queued Posts | `n8n-nodes-base.telegram` | Reports successful queue batch | Merge Queued Posts | None | Confirm what was queued |
| If Account Is in Settings | `n8n-nodes-base.if` | Validates event account ID | Route by Event Type | If Post Has Screenshot | Report each published post |
| If Post Has Screenshot | `n8n-nodes-base.if` | Checks for cloud phone screenshot | If Account Is in Settings | Send Phone Screenshot, Report Post Result | Report each published post |
| Send Phone Screenshot | `n8n-nodes-base.telegram` | Sends audit screenshot and report | If Post Has Screenshot | None | Report each published post |
| Report Post Result | `n8n-nodes-base.telegram` | Sends text publication report | If Post Has Screenshot | None | Report each published post |
| Report Failed Step | `n8n-nodes-base.telegram` | Reports workflow execution error | Route by Event Type | None | Tell you what failed |

---

### 4. Reproducing the Workflow from Scratch

To rebuild this workflow manually in n8n, follow these sequential steps:

1. **Initialize Triggers:**
   - Create a **Telegram Trigger** node named `When Idea Arrives in Telegram` (TypeVersion 1.2). Set updates to `message` and specify your chat ID in additional fields.
   - Create a **Never Manual Trigger** node named `When Post Is Published or Fails` (TypeVersion 1). Subscribe to events `post.published` and `post.failed`.
   - Create an **Error Trigger** node named `When a Step Fails` (TypeVersion 1).

2. **Configure Settings & Routing:**
   - Create a **Set** node named `Set Workflow Settings` (TypeVersion 3.4). Connect all three triggers to it. Configure string and number assignments for `telegram_chat_id`, `photo_workflow`, `photo_prompt_start`, `photo_prompt_end`, `character`, platform account IDs, and `video_seconds`.
   - Create a **Switch** node named `Route by Event Type` (TypeVersion 3.2). Set three rules to route based on message text presence, `post.` event types, and execution error messages.

3. **Set Up AI Planning:**
   - Connect the Idea output of `Route by Event Type` to a **Telegram** node named `Confirm Idea in Telegram` (TypeVersion 1.2) to send confirmation text using HTML parse mode.
   - Connect it to an **AI Agent** node named `Content Planner Agent` (TypeVersion 2.2). Provide the system prompt defining the character and required structured outputs.
   - Bind an **OpenAI Chat Model** node (`gpt-4.1-mini`, temperature `0.8`) and a **Structured Plan Parser** node (using the manual JSON schema defining `scene`, `carousel_edits`, `motion`, `story_text`, and `summary`) to the Agent.

4. **Build Studio Image & Carousel Pipeline:**
   - Connect `Content Planner Agent` to a **Never Manual** node named `Generate Main Photo in Studio` (TypeVersion 1). Configure resource `studioRun`, operation `start`, input source JSON, workflow ID expression referencing settings, and `waitForCompletion: true`.
   - Add a **Set** node named `Prepare Carousel Edits` to extract the main image ID and carousel edits array.
   - Add a **Split Out** node named `Split Carousel Edits` to iterate over `edits`.
   - Add a **Never Manual** node named `Edit Photo With Nano Banana` (TypeVersion 1). Configure resource `studioRun`, operation `start`, model `google/nano-banana-edit`, input prompt, references, and `3:4` aspect ratio.
   - Add an **Aggregate** node named `Merge Carousel Photos` to aggregate all item data into an array named `edits`.

5. **Build Story & Reel Pipeline:**
   - Add a **Never Manual** node named `Make Story in Studio` (TypeVersion 1) using workflow pipeline `pipeline/nm-story-from-photo`.
   - Add a **Never Manual** node named `Start Reel in Studio` (TypeVersion 1) using workflow pipeline `pipeline/nm-reel-from-photo`. Set `waitForCompletion: false` and map the webhook URL to `$execution.resumeUrl`.
   - Add a **Wait** node named `Wait for Reel Callback` (TypeVersion 1.1) configured for webhook resume with a 45-minute limit.
   - Add an **If** node named `If Reel Succeeded` to check if the body type equals `run.completed`. Add a **Telegram** node named `Report Reel Failure` on the false branch.

6. **Build Telegram Review & Approval Flow:**
   - On the success branch, add a **Telegram** node named `Send Photos to Telegram` configured for media group sending.
   - Add a **Wait** node named `Wait 20 Seconds for MP4` (timeInterval, 20 seconds).
   - Add a **Never Manual** node named `Get Reel From Media` (resource `media`, operation `get`).
   - Add an **HTTP Request** node named `Check Reel MP4 Link` (Method HEAD, neverError enabled).
   - Add an **If** node named `If Reel MP4 Plays` to check status code 200 or retry limit. Loop back to wait if false.
   - Add a **Telegram** node named `Send Reel to Telegram` (`sendVideo`).
   - Add a **Telegram** node named `Ask to Post or Redo` (`sendAndWait`, customForm with dropdown values "Post everywhere", "New photo", "New video" and text input "What to change").
   - Add a **Switch** node named `Route by Answer` to direct execution to queue nodes or loop back to generation nodes.

7. **Build Slate Queueing & Reporting:**
   - Create seven **Never Manual** nodes (`Queue Instagram Carousel`, `Queue Instagram Reel`, `Queue Instagram Story`, `Queue TikTok Video`, `Queue X Post`, `Queue Threads Post`, `Queue Bluesky Post on Phone`) under resource `slatePost`, operation `create`, with mode `queue`.
   - Connect all seven queue nodes to a **Merge** node named `Merge Queued Posts` (numberInputs: 7).
   - Connect to a **Telegram** node named `Report Queued Posts`.

8. **Build Post Reporting & Error Handlers:**
   - Connect the Post output of `Route by Event Type` to an **If** node named `If Account Is in Settings`.
   - Connect to an **If** node named `If Post Has Screenshot`.
   - Add **Telegram** nodes `Send Phone Screenshot` (`sendPhoto`) and `Report Post Result` (`sendMessage`) respectively.
   - Connect the Failure output of `Route by Event Type` to a **Telegram** node named `Report Failed Step`.

9. **Configure Credentials:**
   - Attach your Never Manual API key credential to all Never Manual nodes.
   - Attach your Telegram Bot API credential to all Telegram nodes.
   - Attach your OpenAI API credential to `OpenAI Chat Model`.

---

### 5. General Notes & Resources

| Note Content | Context or Link |
| :--- | :--- |
| Official Documentation & Installation Guide for the Never Manual community node (`n8n-nodes-nevermanual`) | [Verified Install Docs](https://docs.n8n.io/integrations/community-nodes/installation/verified-install/) |
| ComfyUI workflow template files and GitHub source repository | [GitHub Repository](https://github.com/nevermanual/n8n-nodes-nevermanual/tree/main/templates/one-idea-everywhere) |
| Video walkthrough and architectural overview | [YouTube Video](https://www.youtube.com/watch?v=oBbdvOPdc-0) |