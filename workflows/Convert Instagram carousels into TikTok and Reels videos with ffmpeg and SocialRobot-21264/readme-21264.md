Convert Instagram carousels into TikTok and Reels videos with ffmpeg and SocialRobot

https://n8nworkflows.xyz/workflows/convert-instagram-carousels-into-tiktok-and-reels-videos-with-ffmpeg-and-socialrobot-21264


# Convert Instagram carousels into TikTok and Reels videos with ffmpeg and SocialRobot

### 1. Workflow Overview

This workflow automates the transformation of uploaded Instagram or social media carousel slide images into vertical pan-and-zoom slideshow videos (`1080x1920` MP4) using local server execution via `ffmpeg`. It subsequently publishes or saves drafts of the generated video and optional photo slideshows across multiple social platforms using the SocialRobot integration.

The logical flow is organized into the following functional blocks:
- **1.1 Input Reception & Settings:** Collects user-uploaded slide files, captions, duration preferences, and rendering parameters through an interactive web form.
- **1.2 Preflight Validation:** Validates host environment dependencies (`ffmpeg` availability) and checks user input boundaries (slide counts).
- **1.3 Staging & File Management:** Dynamically provisions an execution-specific temporary directory and writes input images locally in sequential order.
- **1.4 Video Rendering (ffmpeg):** Generates and executes a complex `ffmpeg` filter graph combining scale-to-fit background blurring, dynamic pan/zoom movements, crossfade transitions, and optional audio track mixing.
- **1.5 Post-Render Validation:** Inspects the compiled MP4 file headers to verify file size limits and media duration constraints.
- **1.6 Publishing & Social Distribution:** Routes the verified video to TikTok as an inbox draft, optionally builds a native TikTok photo slideshow, and provides disabled-by-default pathways for Instagram Reels, Facebook Reels, and Threads.
- **1.7 Error Handling & Cleanup:** Catches execution failures anywhere in the graph, purges lingering temporary artifacts, and terminates the execution with a structured error message.

---

### 2. Block-by-Block Analysis

#### 2.1 Input Reception & Settings
- **Overview:** Captures multi-file uploads, textual captions, timing options, and audio configuration via an n8n form interface, then establishes global configuration variables for the render engine.
- **Nodes Involved:** 
  - `When Carousel Submitted`
  - `Set Video Render Settings`
- **Node Details:**
  - **When Carousel Submitted** (`n8n-nodes-base.formTrigger`)
    - *Technical Role:* Webhook-driven form entry point.
    - *Configuration:* Accepts image files (`.jpg`, `.jpeg`, `.png`, `.webp`), multi-line caption, seconds-per-slide, optional music URL, and photo slideshow preferences. Returns a custom submission response text.
    - *Input/Output:* Triggers on form submission; outputs binary image files and JSON form parameters.
  - **Set Video Render Settings** (`n8n-nodes-base.set`)
    - *Technical Role:* Sets execution constants and variables.
    - *Configuration:* Sets `temp_dir` to `/home/node/.n8n-files/carousel-to-reel/{{ $execution.id }}`, clamps `seconds_per_slide` between `1.5` and `6`, and defines canvas sizing (`1080x1920`), frame rate (`30`), and file limits (`250 MB`, `3–90 seconds`).
    - *Input/Output:* Input from `When Carousel Submitted`; outputs configuration variables.

#### 2.2 Preflight Validation
- **Overview:** Verifies that `ffmpeg` is available on the hosting node server and ensures the submitted image count complies with system limits.
- **Nodes Involved:**
  - `Verify ffmpeg Installation`
  - `If ffmpeg Available`
  - `Check Slide Count`
- **Node Details:**
  - **Verify ffmpeg Installation** (`n8n-nodes-base.executeCommand`)
    - *Technical Role:* Executes a shell check for the `ffmpeg` binary.
    - *Configuration:* Runs `command -v ffmpeg >/dev/null 2>&1 && ffmpeg -hide_banner -version | head -n 1 || echo FFMPEG_MISSING`. Executes once per run.
    - *Edge Cases:* Fails if `ffmpeg` is missing from the container image or path, returning the fallback string.
  - **If ffmpeg Available** (`n8n-nodes-base.if`)
    - *Technical Role:* Conditional branch validator.
    - *Configuration:* Checks if `stdout` starts with `ffmpeg version`.
  - **Check Slide Count** (`n8n-nodes-base.if`)
    - *Technical Role:* Validates input array boundaries.
    - *Configuration:* Evaluates whether the number of valid uploaded image binary properties falls between `min_slides` (2) and `max_slides` (10).

#### 2.3 Staging & File Management
- **Overview:** Creates a unique temporary directory for the execution session and writes individual slide files to disk in their correct sequence.
- **Nodes Involved:**
  - `Initialize Temp Folder`
  - `Arrange Slides`
  - `Save Slide to Disk`
- **Node Details:**
  - **Initialize Temp Folder** (`n8n-nodes-base.executeCommand`)
    - *Technical Role:* Creates a directory on disk.
    - *Configuration:* Runs `mkdir -p '{{ temp_dir }}' && echo OK` with `onError: continueErrorOutput`.
  - **Arrange Slides** (`n8n-nodes-base.code`)
    - *Technical Role:* JavaScript iteration and remapping utility.
    - *Configuration:* Filters valid image binary properties, maps correct file extensions (`png`, `webp`, `jpg`), and formats file paths matching `slide_01.jpg`.
  - **Save Slide to Disk** (`n8n-nodes-base.readWriteFile`)
    - *Technical Role:* Binary-to-disk persistence writer.
    - *Configuration:* Operation set to `write`, reading from the binary data property `image` into the evaluated dynamic path.

#### 2.4 Video Rendering (ffmpeg)
- **Overview:** Constructs a complex `ffmpeg` filter graph scaling inputs against blurred backgrounds, applying pan/zoom coordinate expressions, stitching via crossfades, and muxing optional background audio.
- **Nodes Involved:**
  - `Compose ffmpeg Command`
  - `Execute ffmpeg Render`
  - `If Render Successful`
- **Node Details:**
  - **Compose ffmpeg Command** (`n8n-nodes-base.code`)
    - *Technical Role:* Dynamic command-line builder.
    - *Configuration:* Generates a complex multi-input filter script handling aspect-ratio scaling, background duplication with a `boxblur=30:5` filter, calculated `zoompan` vectors (`zoomIn`, `zoomOut`, `panLeft`, `panRight`, `panUp`), slide crossfades (`xfade`), and optional streamed audio truncation. Outputs shell command strings and render metadata.
  - **Execute ffmpeg Render** (`n8n-nodes-base.executeCommand`)
    - *Technical Role:* Shell execution node.
    - *Configuration:* Runs the dynamically generated `ffmpeg` command, piping standard error streams to a log file (`ffmpeg.log`) for debugging.
    - *Edge Cases:* Timeouts or memory allocation limits on large input sizes; malformed audio streams.
  - **If Render Successful** (`n8n-nodes-base.if`)
    - *Technical Role:* Conditional status check.
    - *Configuration:* Verifies if `stdout` includes the `RENDER_OK` flag.

#### 2.5 Post-Render Validation
- **Overview:** Reads the rendered MP4 file back into binary memory and inspects binary headers to verify duration and file size constraints.
- **Nodes Involved:**
  - `Load Reel from Disk`
  - `Validate Size and Duration`
  - `If Video Verified`
- **Node Details:**
  - **Load Reel from Disk** (`n8n-nodes-base.readWriteFile`)
    - *Technical Role:* Binary reader.
    - *Configuration:* Operation set to `read`, targeting `reel.mp4` within the execution temp folder.
  - **Validate Size and Duration** (`n8n-nodes-base.code`)
    - *Technical Role:* Header parser and validator.
    - *Configuration:* Inspects the MP4 buffer for the `mvhd` box to calculate real container duration. Compares file size (MB) and duration limits against threshold rules from `Set Video Render Settings`.
  - **If Video Verified** (`n8n-nodes-base.if`)
    - *Technical Role:* Boolean validation gate.
    - *Configuration:* Checks if the validation payload returns `ok: true`.

#### 2.6 Publishing & Social Distribution
- **Overview:** Sends the validated MP4 video to TikTok as an inbox draft, optionally triggers native TikTok photo slideshow creation, and provides dormant connectors for other social networks.
- **Nodes Involved:**
  - `Draft TikTok Video`
  - `Summarize Video Results`
  - `If Slideshow Required`
  - `Collect Slides for Slideshow`
  - `Draft TikTok Slideshow`
  - `Draft Instagram Reel`
  - `Draft Facebook Reel`
  - `Draft Threads Video`
- **Node Details:**
  - **Draft TikTok Video** (`@socialrobot-io/n8n-nodes-socialrobot.socialRobot`)
    - *Technical Role:* Social media platform connector.
    - *Configuration:* Resource: `tiktok`, Operation: `create`, Post Mode: `UPLOAD` (Send to Inbox / Draft), using binary property `data`.
    - *Credentials:* Requires configured SocialRobot API key and selected TikTok account ID.
  - **Summarize Video Results** (`n8n-nodes-base.set`)
    - *Technical Role:* Response data consolidation.
    - *Configuration:* Maps response post ID, status, and metadata for cleanup and reporting.
  - **If Slideshow Required** (`n8n-nodes-base.if`)
    - *Technical Role:* Conditional branch for secondary output format.
    - *Configuration:* Checks if form input `Also Send TikTok Photo Slideshow` equals `Yes`.
  - **Collect Slides for Slideshow** (`n8n-nodes-base.code`)
    - *Technical Role:* Multi-binary remapping helper.
    - *Configuration:* Gathers up to 35 slides from `Arrange Slides` and maps them to discrete binary fields (`slide_1`, `slide_2`, etc.).
  - **Draft TikTok Slideshow** (`@socialrobot-io/n8n-nodes-socialrobot.socialRobot`)
    - *Technical Role:* Native carousel photo publishing connector.
    - *Configuration:* Resource: `tiktok`, Operation: `create`, mapping dynamic array items from binary slide fields.
  - **Draft Instagram Reel** / **Draft Facebook Reel** / **Draft Threads Video** (`@socialrobot-io/n8n-nodes-socialrobot.socialRobot`)
    - *Technical Role:* Optional cross-platform publishing connectors.
    - *Configuration:* Disabled by default (`disabled: true`). Configured for video reels publishing when enabled.

#### 2.7 Error Handling & Cleanup
- **Overview:** Captures execution exceptions or validation failures anywhere in the graph, purges temporary working files, and terminates the workflow with an informative error message.
- **Nodes Involved:**
  - `Remove Temp Files`
  - `Explain Process Error`
  - `Handle Error Cleanup`
  - `Terminate on Error`
- **Node Details:**
  - **Remove Temp Files** (`n8n-nodes-base.executeCommand`)
    - *Technical Role:* Successful cleanup executor.
    - *Configuration:* Runs `rm -rf -- '{{ temp_dir }}'` after successful execution.
  - **Explain Process Error** (`n8n-nodes-base.code`)
    - *Technical Role:* Diagnostic analyzer.
    - *Configuration:* Evaluates failure sources (`FFMPEG_MISSING`, `RENDER_FAILED`, validation error arrays, or SocialRobot exceptions) and compiles a user-friendly error message.
  - **Handle Error Cleanup** (`n8n-nodes-base.executeCommand`)
    - *Technical Role:* Failure cleanup executor.
    - *Configuration:* Purges the execution temp folder on error paths.
  - **Terminate on Error** (`n8n-nodes-base.stopAndError`)
    - *Technical Role:* Execution stopper.
    - *Configuration:* Halts execution and outputs the compiled error string as the failure message.

---

### 3. Summary Table

| Node Name | Node Type | Functional Role | Input Node(s) | Output Node(s) | Sticky Note |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Sticky Note** | `n8n-nodes-base.stickyNote` | Overview documentation and setup instructions | None | None | Convert Instagram carousels to Reels and TikTok slideshow videos with ffmpeg and SocialRobot... |
| **Sticky Note1** | `n8n-nodes-base.stickyNote` | Block documentation | None | None | Collect render request... |
| **Sticky Note2** | `n8n-nodes-base.stickyNote` | Block documentation | None | None | Preflight validation checks... |
| **Sticky Note3** | `n8n-nodes-base.stickyNote` | Block documentation | None | None | Stage carousel slides... |
| **Sticky Note4** | `n8n-nodes-base.stickyNote` | Block documentation | None | None | Render reel video... |
| **Sticky Note5** | `n8n-nodes-base.stickyNote` | Block documentation | None | None | Validate rendered output... |
| **Sticky Note6** | `n8n-nodes-base.stickyNote` | Block documentation | None | None | Save TikTok draft... |
| **Sticky Note7** | `n8n-nodes-base.stickyNote` | Block documentation | None | None | Clean successful render... |
| **Sticky Note8** | `n8n-nodes-base.stickyNote` | Block documentation | None | None | Create photo slideshow... |
| **Sticky Note9** | `n8n-nodes-base.stickyNote` | Block documentation | None | None | Optional social drafts... |
| **Sticky Note10** | `n8n-nodes-base.stickyNote` | Block documentation | None | None | Handle render failures... |
| **Sticky Note11** | `n8n-nodes-base.stickyNote` | Environment setup instructions | None | None | Install ffmpeg (self-hosted only)... |
| **Sticky Note12** | `n8n-nodes-base.stickyNote` | AI metadata documentation | None | None | AI label... |
| **When Carousel Submitted** | `n8n-nodes-base.formTrigger` | Webhook form input collection | None | Set Video Render Settings | |
| **Set Video Render Settings** | `n8n-nodes-base.set` | Configuration variables assignment | When Carousel Submitted | Verify ffmpeg Installation | Collect render request |
| **Verify ffmpeg Installation** | `n8n-nodes-base.executeCommand` | Shell check for ffmpeg binary | Set Video Render Settings | If ffmpeg Available | Preflight validation checks |
| **If ffmpeg Available** | `n8n-nodes-base.if` | Check if ffmpeg is installed | Verify ffmpeg Installation | Check Slide Count, Explain Process Error | Preflight validation checks |
| **Check Slide Count** | `n8n-nodes-base.if` | Validate uploaded image count boundaries | If ffmpeg Available | Initialize Temp Folder, Explain Process Error | Preflight validation checks |
| **Initialize Temp Folder** | `n8n-nodes-base.executeCommand` | Create execution-specific temporary directory | Check Slide Count | Arrange Slides, Explain Process Error | Stage carousel slides |
| **Arrange Slides** | `n8n-nodes-base.code` | Prepare slide item arrays and file naming | Initialize Temp Folder | Save Slide to Disk | Stage carousel slides |
| **Save Slide to Disk** | `n8n-nodes-base.readWriteFile` | Write binary image items to disk | Arrange Slides | Compose ffmpeg Command, Explain Process Error | Stage carousel slides |
| **Compose ffmpeg Command** | `n8n-nodes-base.code` | Build ffmpeg command-line string and filters | Save Slide to Disk | Execute ffmpeg Render | Render reel video |
| **Execute ffmpeg Render** | `n8n-nodes-base.executeCommand` | Execute ffmpeg video rendering shell command | Compose ffmpeg Command | If Render Successful, Explain Process Error | Render reel video |
| **If Render Successful** | `n8n-nodes-base.if` | Verify render success flag | Execute ffmpeg Render | Load Reel from Disk, Explain Process Error | Render reel video |
| **Load Reel from Disk** | `n8n-nodes-base.readWriteFile` | Read rendered MP4 back into binary | If Render Successful | Validate Size and Duration, Explain Process Error | Validate rendered output |
| **Validate Size and Duration** | `n8n-nodes-base.code` | Inspect MP4 header and check file constraints | Load Reel from Disk | If Video Verified | Validate rendered output |
| **If Video Verified** | `n8n-nodes-base.if` | Check if video passed size and duration validation | Validate Size and Duration | Draft TikTok Video (and optional platforms), Explain Process Error | Validate rendered output |
| **Draft TikTok Video** | `@socialrobot-io/n8n-nodes-socialrobot.socialRobot` | Send video to TikTok inbox as draft | If Video Verified | Summarize Video Results, Explain Process Error | Save TikTok draft |
| **Summarize Video Results** | `n8n-nodes-base.set` | Consolidate post metadata | Draft TikTok Video | Remove Temp Files, If Slideshow Required | Save TikTok draft |
| **Remove Temp Files** | `n8n-nodes-base.executeCommand` | Clean up temporary render folder | Summarize Video Results | None | Clean successful render |
| **If Slideshow Required** | `n8n-nodes-base.if` | Check if TikTok photo slideshow was requested | Summarize Video Results | Collect Slides for Slideshow | Create photo slideshow |
| **Collect Slides for Slideshow** | `n8n-nodes-base.code` | Map slides into discrete binary properties | If Slideshow Required | Draft TikTok Slideshow | Create photo slideshow |
| **Draft TikTok Slideshow** | `@socialrobot-io/n8n-nodes-socialrobot.socialRobot` | Create TikTok photo slideshow draft | Collect Slides for Slideshow | None | Create photo slideshow |
| **Draft Instagram Reel** | `@socialrobot-io/n8n-nodes-socialrobot.socialRobot` | Optional Instagram Reel draft creator | If Video Verified | None | Optional social drafts |
| **Draft Facebook Reel** | `@socialrobot-io/n8n-nodes-socialrobot.socialRobot` | Optional Facebook Reel draft creator | If Video Verified | None | Optional social drafts |
| **Draft Threads Video** | `@socialrobot-io/n8n-nodes-socialrobot.socialRobot` | Optional Threads video draft creator | If Video Verified | None | Optional social drafts |
| **Explain Process Error** | `n8n-nodes-base.code` | Parse error states into readable failure messages | If ffmpeg Available, Check Slide Count, Initialize Temp Folder, Save Slide to Disk, Execute ffmpeg Render, If Render Successful, Load Reel from Disk, If Video Verified, Draft TikTok Video | Handle Error Cleanup | Handle render failures |
| **Handle Error Cleanup** | `n8n-nodes-base.executeCommand` | Purge temporary files on error path | Explain Process Error | Terminate on Error | Handle render failures |
| **Terminate on Error** | `n8n-nodes-base.stopAndError` | Halt workflow execution and output failure reason | Handle Error Cleanup | None | Handle render failures |

---

### 4. Reproducing the Workflow from Scratch

Follow these steps to rebuild the workflow manually in an n8n instance:

1. **Form Trigger Setup:**
   - Create a **When Carousel Submitted** (`n8n-nodes-base.formTrigger`) node.
   - Configure form title: `Convert a carousel to a Reel`.
   - Add form fields:
     - Field 1: File type, label `Carousel Slides`, required, multiple files enabled, accepted types `.jpg, .jpeg, .png, .webp`.
     - Field 2: Textarea, label `Caption`, required.
     - Field 3: Number, label `Seconds per Slide`, placeholder `2.5`.
     - Field 4: Text, label `Music URL`, placeholder optional public MP3 link.
     - Field 5: Dropdown, label `Also Send TikTok Photo Slideshow`, options `No` and `Yes`, required.
     - Field 6: Text, label `Slideshow Title`, placeholder optional title up to 90 characters.

2. **Render Configuration:**
   - Add a **Set Video Render Settings** (`n8n-nodes-base.set`) node connected to the form trigger.
   - Add assignments for `temp_dir` (`=/home/node/.n8n-files/carousel-to-reel/{{ $execution.id }}`), `seconds_per_slide`, `crossfade_seconds` (`0.5`), `transition` (`fade`), `motions` (`zoomIn,panLeft,zoomOut,panRight,panUp`), `zoom_amount` (`0.12`), `width` (`1080`), `height` (`1920`), `fps` (`30`), `min_slides` (`2`), `max_slides` (`10`), `max_file_mb` (`250`), `min_seconds` (`3`), and `max_seconds` (`90`).

3. **Preflight Environment Validation:**
   - Add **Verify ffmpeg Installation** (`n8n-nodes-base.executeCommand`). Set command: `command -v ffmpeg >/dev/null 2>&1 && ffmpeg -hide_banner -version | head -n 1 || echo FFMPEG_MISSING`, set `Execute Once` to true.
   - Add an **If ffmpeg Available** node checking if stdout starts with `ffmpeg version`.
   - Add a **Check Slide Count** `If` node validating that uploaded image count is between 2 and 10.

4. **Staging & Disk Operations:**
   - Add **Initialize Temp Folder** (`n8n-nodes-base.executeCommand`). Command: `=mkdir -p '{{ $('Set Video Render Settings').first().json.temp_dir }}' && echo OK`. Set `On Error` to continue error output.
   - Add **Arrange Slides** (`n8n-nodes-base.code`) using JavaScript to iterate binary slide inputs and format sequential paths (`slide_01.jpg`, etc.).
   - Add **Save Slide to Disk** (`n8n-nodes-base.readWriteFile`). Operation: `write`, File Name: `={{ $json.path }}`, Data Property: `image`. Set `On Error` to continue error output.

5. **Rendering Pipeline:**
   - Add **Compose ffmpeg Command** (`n8n-nodes-base.code`) to generate the filter graph string and output file path (`reel.mp4`).
   - Add **Execute ffmpeg Render** (`n8n-nodes-base.executeCommand`) with command `={{ $json.command }}`. Set `On Error` to continue error output.
   - Add **If Render Successful** checking if stdout includes `RENDER_OK`.

6. **Validation & Publishing:**
   - Add **Load Reel from Disk** (`n8n-nodes-base.readWriteFile`). Operation: `read`, File Selector: `={{ $('Compose ffmpeg Command').first().json.output_file }}`.
   - Add **Validate Size and Duration** (`n8n-nodes-base.code`) to parse container `mvhd` headers and enforce size/duration bounds.
   - Add **If Video Verified** checking `ok === true`.
   - Add **Draft TikTok Video** (`@socialrobot-io/n8n-nodes-socialrobot.socialRobot`). Configure resource `tiktok`, operation `create`, post mode `UPLOAD`, using binary property `data`. Configure SocialRobot credentials.
   - Add **Summarize Video Results** (`n8n-nodes-base.set`) to map response parameters.
   - Add **Remove Temp Files** (`n8n-nodes-base.executeCommand`). Command: `=rm -rf -- '{{ $('Set Video Render Settings').first().json.temp_dir }}' && echo CLEANED`.

7. **Optional Slideshow Pathway:**
   - Add **If Slideshow Required** checking form parameter `Also Send TikTok Photo Slideshow === 'Yes'`.
   - Add **Collect Slides for Slideshow** (`n8n-nodes-base.code`) mapping images to `slide_1`, `slide_2`, etc.
   - Add **Draft TikTok Slideshow** (`@socialrobot-io/n8n-nodes-socialrobot.socialRobot`). Configure resource `tiktok`, operation `create`, mapping dynamic media arrays.

8. **Error Handling Sub-Graph:**
   - Route all error outputs from validation, file writing, command execution, and API nodes into a central **Explain Process Error** (`n8n-nodes-base.code`) node.
   - Connect to **Handle Error Cleanup** (`n8n-nodes-base.executeCommand`) running `rm -rf -- '{{ temp_dir }}'`.
   - Terminate execution using **Terminate on Error** (`n8n-nodes-base.stopAndError`) with message `={{ $('Explain Process Error').first().json.message }}`.

---

### 5. General Notes & Resources

| Note Content | Context or Link |
| :--- | :--- |
| n8n Cloud cannot run this template because it lacks the Execute Command node and local `ffmpeg` binaries. | Self-hosted Docker or Debian/Ubuntu environment required. |
| Docker installation instructions: build an image on top of `docker.n8n.io/n8nio/n8n:latest` installing `ffmpeg` via Alpine APK or apt. | Dockerfile: `FROM docker.n8n.io/n8nio/n8n:latest \n USER root \n RUN apk add --no-cache ffmpeg \n USER node` |
| File access restriction: ensure `temp_dir` resides within permitted n8n file storage paths (`N8N_RESTRICT_FILE_ACCESS_TO`, default `~/.n8n-files`). | n8n file system security configuration |
| SocialRobot community node requirement: install version 3.1.1+ and supply valid API key credentials. | SocialRobot integration |