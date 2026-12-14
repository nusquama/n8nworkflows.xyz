Announce new YouTube videos on social channels with Socialync

https://n8nworkflows.xyz/workflows/announce-new-youtube-videos-on-social-channels-with-socialync-23420


# Announce new YouTube videos on social channels with Socialync

### 1. Workflow Overview

This workflow automates the process of announcing newly published YouTube videos across multiple social media platforms using Socialync. It polls a YouTube channel's RSS feed, verifies thumbnail availability, formats platform-specific captions, validates the post through Socialync, and schedules valid posts while omitting platforms that fail validation or require video formats.

The workflow logic is grouped into three main functional blocks:
- **1.1 Input Reception & Configuration:** Polls the YouTube RSS feed at regular intervals and structures the base parameters (target platforms, scheduling delays, and metadata extraction).
- **1.2 Asset Verification & Payload Construction:** Determines whether an HD thumbnail exists and compiles the post payload with optimized character lengths for different social networks.
- **1.3 Validation, Scheduling, & Error Handling:** Validates the post via Socialync, filters out failing platforms, schedules the announcement if at least one platform passes, and handles error branches.

---

### 2. Block-by-Block Analysis

#### 2.1 Input Reception & Configuration
- **Overview:** This block triggers the workflow whenever a new video appears in the YouTube RSS feed and initializes configuration variables such as target platforms, scheduling delay, and intro text.
- **Nodes Involved:** `YouTube Feed Trigger`, `Settings`
- **Node Details:**
  - **YouTube Feed Trigger**
    - *Type and Technical Role:* `n8n-nodes-base.rssFeedReadTrigger` (RSS Feed Read Trigger). Polls the specified YouTube RSS URL.
    - *Configuration Choices:* Polls every 30 minutes. Feed URL requires manual replacement of the placeholder channel ID (`REPLACE_WITH_YOUR_CHANNEL_ID`).
    - *Input/Output Connections:* Output connects to `Settings`.
    - *Edge Cases/Failure Types:* Network timeouts or invalid channel IDs will prevent fetching new feed entries.
  - **Settings**
    - *Type and Technical Role:* `n8n-nodes-base.set` (Edit Fields / Set node). Maps incoming RSS item fields and sets global configuration values.
    - *Configuration Choices:* Assigns `profileId`, `platforms` (`linkedin,facebook,instagram,threads,bluesky`), `publishDelayMinutes` (30), `introLine`, `instagramLinkLine`, `videoTitle`, `videoLink`, and extracts `videoId` using regex replacement.
    - *Key Expressions:* 
      - `videoId`: `={{ ($json.id || '').replace('yt:video:', '') || (($json.link || '').split('v=')[1] || '').split('&')[0] }}`
    - *Input/Output Connections:* Input from `YouTube Feed Trigger`; output connects to `Check for an HD thumbnail`.

#### 2.2 Asset Verification & Payload Construction
- **Overview:** This block checks for the existence of an HD thumbnail image on YouTube and builds the structured Socialync post payload, applying custom character limits and formatting rules for each target platform.
- **Nodes Involved:** `Check for an HD thumbnail`, `Build the post`
- **Node Details:**
  - **Check for an HD thumbnail**
    - *Type and Technical Role:* `n8n-nodes-base.httpRequest` (HTTP Request). Performs a `HEAD` request to test if the maximum resolution thumbnail (`maxresdefault.jpg`) is accessible.
    - *Configuration Choices:* URL uses expression `https://i.ytimg.com/vi/{{ $json.videoId }}/maxresdefault.jpg`. Configured never to error on failure (`neverError: true`) and returns the full response object.
    - *Input/Output Connections:* Input from `Settings`; output connects to `Build the post`.
    - *Edge Cases/Failure Types:* HTTP status codes other than 200 are handled gracefully by falling back to standard HQ thumbnails in the subsequent node.
  - **Build the post**
    - *Type and Technical Role:* `n8n-nodes-base.code` (Code node). Executes JavaScript to parse platforms, truncate text to platform-specific length constraints, handle image fallbacks, and generate an idempotency key.
    - *Configuration Choices:* Runs once for each item. Validates allowed platforms (omitting TikTok and YouTube for image posts) and assigns custom captions for Bluesky (300 chars), Threads (500 chars), X/Twitter (280 chars), and Instagram (2000 chars plus link line).
    - *Input/Output Connections:* Input from `Check for an HD thumbnail`; output connects to `Check the post with Socialync`.
    - *Edge Cases/Failure Types:* Throws an error if no valid platform is selected or if the video ID cannot be found.

#### 2.3 Validation, Scheduling, & Error Handling
- **Overview:** This block submits the constructed post to Socialync for pre-flight validation, filters out failing platforms, schedules the announcement if viable, and routes execution to success or error branches.
- **Nodes Involved:** `Check the post with Socialync`, `Keep the platforms that passed`, `At least one platform passed?`, `Schedule the announcement with Socialync`, `Show the scheduled announcement`, `Socialync refused this post, read the error`, `No platform passed the check, nothing posted`
- **Node Details:**
  - **Check the post with Socialync**
    - *Type and Technical Role:* `n8n-nodes-socialync.socialync` (Socialync Community Node). Validates the post against connected social accounts.
    - *Configuration Choices:* Operation set to `validate`. Passes caption, image URLs, platforms, profile ID, scheduled time, and platform-specific settings.
    - *Credentials Required:* `socialyncApi` (Socialync account).
    - *Input/Output Connections:* Input from `Build the post`; output connects to `Keep the platforms that passed`.
  - **Keep the platforms that passed**
    - *Type and Technical Role:* `n8n-nodes-base.code` (Code node). Filters validation results to retain only platforms where `ok: true`, cleaning up platform-specific settings accordingly.
    - *Input/Output Connections:* Input from `Check the post with Socialync`; output connects to `At least one platform passed?`.
  - **At least one platform passed?**
    - *Type and Technical Role:* `n8n-nodes-base.if` (If node). Evaluates whether at least one platform passed validation successfully without global errors.
    - *Key Expressions:* `={{ $json.ok === true }}`
    - *Input/Output Connections:* Input from `Keep the platforms that passed`; true branch connects to `Schedule the announcement with Socialync`, false branch connects to `No platform passed the check, nothing posted`.
  - **Schedule the announcement with Socialync**
    - *Type and Technical Role:* `n8n-nodes-socialync.socialync` (Socialync Community Node). Schedules the post for publication.
    - *Configuration Choices:* Operation set to `schedule`. Uses `onError: continueErrorOutput` to handle API-level scheduling failures gracefully.
    - *Credentials Required:* `socialyncApi` (Socialync account).
    - *Input/Output Connections:* Input from `At least one platform passed?` (true branch); outputs connect to `Show the scheduled announcement` (main) and `Socialync refused this post, read the error` (error output).
  - **Show the scheduled announcement**
    - *Type and Technical Role:* `n8n-nodes-base.set` (Edit Fields / Set node). Formats the final output to display the scheduled post ID, status, and scheduled timestamp.
    - *Input/Output Connections:* Input from `Schedule the announcement with Socialync` (success output).
  - **Socialync refused this post, read the error**
    - *Type and Technical Role:* `n8n-nodes-base.noOp` (No Operation node). Terminal node serving as an endpoint for scheduling execution failures.
    - *Input/Output Connections:* Input from `Schedule the announcement with Socialync` (error output).
  - **No platform passed the check, nothing posted**
    - *Type and Technical Role:* `n8n-nodes-base.noOp` (No Operation node). Terminal node reached when validation yields no eligible platforms.
    - *Input/Output Connections:* Input from `At least one platform passed?` (false branch).

---

### 3. Summary Table

| Node Name | Node Type | Functional Role | Input Node(s) | Output Node(s) | Sticky Note |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Overview | n8n-nodes-base.stickyNote | Documentation and setup instructions | None | None | How it works: When your YouTube channel publishes a video, this workflow announces it on the other platforms you use... [API reference: https://socialync.io/go/n8n-node](https://socialync.io/go/n8n-node) |
| YouTube Feed Trigger | n8n-nodes-base.rssFeedReadTrigger | Triggers workflow on new YouTube RSS items | None | Settings | Watch the channel: Each new video starts one run. Settings holds the platforms and the intro line. |
| Settings | n8n-nodes-base.set | Assigns configuration variables and extracts video ID | YouTube Feed Trigger | Check for an HD thumbnail | Watch the channel: Each new video starts one run. Settings holds the platforms and the intro line.<br>Channel ID: Replace the channel ID in the feed address before you run anything. |
| Check for an HD thumbnail | n8n-nodes-base.httpRequest | Tests if max-resolution thumbnail exists | Settings | Build the post | Build the post: The HD thumbnail and a caption for each platform. Shorter text for Bluesky, Threads and X. |
| Build the post | n8n-nodes-base.code | Generates platform payloads and truncates text | Check for an HD thumbnail | Check the post with Socialync | Build the post: The HD thumbnail and a caption for each platform. Shorter text for Bluesky, Threads and X. |
| Check the post with Socialync | n8n-nodes-socialync.socialync | Validates post parameters against Socialync API | Build the post | Keep the platforms that passed | Check, then schedule: Socialync checks the post. Platforms that pass are scheduled, the rest are named in the output. |
| Keep the platforms that passed | n8n-nodes-base.code | Filters out failing platforms from validation results | Check the post with Socialync | At least one platform passed? | Check, then schedule: Socialync checks the post. Platforms that pass are scheduled, the rest are named in the output. |
| At least one platform passed? | n8n-nodes-base.if | Checks if any target platform is valid | Keep the platforms that passed | Schedule the announcement with Socialync, No platform passed the check, nothing posted | Check, then schedule: Socialync checks the post. Platforms that pass are scheduled, the rest are named in the output. |
| Schedule the announcement with Socialync | n8n-nodes-socialync.socialync | Schedules valid posts in Socialync | At least one platform passed? | Show the scheduled announcement, Socialync refused this post, read the error | Check, then schedule: Socialync checks the post. Platforms that pass are scheduled, the rest are named in the output. |
| Show the scheduled announcement | n8n-nodes-base.set | Outputs scheduling confirmation details | Schedule the announcement with Socialync | None | Check, then schedule: Socialync checks the post. Platforms that pass are scheduled, the rest are named in the output. |
| Socialync refused this post, read the error | n8n-nodes-base.noOp | Endpoint for scheduling failures | Schedule the announcement with Socialync | None | Check, then schedule: Socialync checks the post. Platforms that pass are scheduled, the rest are named in the output. |
| No platform passed the check, nothing posted | n8n-nodes-base.noOp | Endpoint when no platforms pass validation | At least one platform passed? | None | Check, then schedule: Socialync checks the post. Platforms that pass are scheduled, the rest are named in the output. |
| Section: Watch the channel | n8n-nodes-base.stickyNote | Visual grouping note for trigger and settings | None | None | ## Watch the channel<br>Each new video starts one run. Settings holds the platforms and the intro line. |
| Section: Build the post | n8n-nodes-base.stickyNote | Visual grouping note for thumbnail check and payload build | None | None | ## Build the post<br>The HD thumbnail and a caption for each platform. Shorter text for Bluesky, Threads and X. |
| Section: Check, then schedule | n8n-nodes-base.stickyNote | Visual grouping note for validation and scheduling | None | None | ## Check, then schedule<br>Socialync checks the post. Platforms that pass are scheduled, the rest are named in the output. |
| Warning: Channel ID | n8n-nodes-base.stickyNote | Configuration warning for YouTube RSS feed | None | None | ## Channel ID<br>Replace the channel ID in the feed address before you run anything. |

---

### 4. Reproducing the Workflow from Scratch

1. **Install Prerequisites:** Ensure your self-hosted n8n instance has the `n8n-nodes-socialync` community node installed (version 0.1.1 or higher) and configure your Socialync API key credential.
2. **Create Trigger Node:**
   - Add an **RSS Feed Read Trigger** node (`n8n-nodes-base.rssFeedReadTrigger`).
   - Set the `Feed URL` to `https://www.youtube.com/feeds/videos.xml?channel_id=REPLACE_WITH_YOUR_CHANNEL_ID` (replace `REPLACE_WITH_YOUR_CHANNEL_ID` with your actual YouTube channel ID starting with `UC`).
   - Configure polling interval to run every 30 minutes.
3. **Create Settings Node:**
   - Add a **Set** node (`n8n-nodes-base.set`) connected to the trigger.
   - Create string assignments for `profileId` (leave empty if your account uses a single profile), `platforms` (`linkedin,facebook,instagram,threads,bluesky`), `introLine` ("New video:"), and `instagramLinkLine` ("Link in bio.").
   - Create a number assignment for `publishDelayMinutes` (30).
   - Create string assignments for `videoTitle` (`={{ $json.title }}`), `videoLink` (`={{ $json.link }}`), and `videoId` (`={{ ($json.id || '').replace('yt:video:', '') || (($json.link || '').split('v=')[1] || '').split('&')[0] }}`).
4. **Create Thumbnail Check Node:**
   - Add an **HTTP Request** node (`n8n-nodes-base.httpRequest`) connected to the Settings node.
   - Set Method to `HEAD` and URL to `https://i.ytimg.com/vi/{{ $json.videoId }}/maxresdefault.jpg`.
   - Under options, enable `Never Error` and request full response data.
5. **Create Payload Builder Node:**
   - Add a **Code** node (`n8n-nodes-base.code`) connected to the HTTP Request node.
   - Insert the JavaScript logic provided in the original workflow to handle thumbnail fallback, character limitations per platform, and idempotency key generation.
6. **Create Validation Node:**
   - Add a **Socialync** node (`n8n-nodes-socialync.socialync`) connected to the Code node.
   - Set Resource to `Post` and Operation to `Validate`.
   - Bind parameters to incoming expressions (`caption`, `imageUrls`, `platforms`, `profileId`, `scheduledAt`, and `platformSpecificSettings`). Select your Socialync API credential.
7. **Create Filter Node:**
   - Add a **Code** node (`n8n-nodes-base.code`) connected to the validation node to filter out platforms where `ok !== true`.
8. **Create Condition Node:**
   - Add an **If** node (`n8n-nodes-base.if`) connected to the filter node.
   - Set condition to evaluate whether `={{ $json.ok === true }}`.
9. **Create Scheduling Node (True Branch):**
   - Add a **Socialync** node (`n8n-nodes-socialync.socialync`) connected to the `true` output of the If node.
   - Set Resource to `Post` and Operation to `Schedule`.
   - Pass validated parameters and set `onError` to `continueErrorOutput`. Connect your Socialync credential.
10. **Create Output and Error Handling Nodes:**
    - Connect the success output of the scheduling node to a **Set** node (`n8n-nodes-base.set`) configured to output `postId`, `status`, and `scheduledAt`.
    - Connect the error output of the scheduling node to a **No Operation** node (`n8n-nodes-base.noOp`).
    - Connect the `false` output of the If node to another **No Operation** node (`n8n-nodes-base.noOp`).

---

### 5. General Notes & Resources

| Note Content | Context or Link |
| :--- | :--- |
| Community Node Installation Guide | [n8n Community Nodes Documentation](https://docs.n8n.io/integrations/community-nodes/installation/) |
| Socialync API Keys & Account Connection | [Socialync n8n Keys Portal](https://socialync.io/go/n8n-node-keys) |
| Socialync API Reference | [Socialync Documentation](https://socialync.io/go/n8n-node) |