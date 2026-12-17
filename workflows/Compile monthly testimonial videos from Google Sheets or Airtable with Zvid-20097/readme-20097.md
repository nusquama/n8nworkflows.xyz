Compile monthly testimonial videos from Google Sheets or Airtable with Zvid

https://n8nworkflows.xyz/workflows/compile-monthly-testimonial-videos-from-google-sheets-or-airtable-with-zvid-20097


# Compile monthly testimonial videos from Google Sheets or Airtable with Zvid

### 1. Workflow Overview

The **Compile monthly testimonial videos from Google Sheets or Airtable with Zvid** workflow automates the creation of branded square video testimonial reels. Designed for marketing and customer success teams, it gathers featured customer reviews from either Google Sheets or Airtable, processes and validates them using the Zvid video generation API, and either saves a preview draft or renders a final MP4 video file—updating source tracking columns upon completion.

The workflow logic is categorized into six functional blocks:
- **1.1 Input Reception & Configuration:** Manages manual or scheduled triggers and defines global parameters (branding, source type, styling, and limits).
- **1.2 Data Sourcing & Filtering:** Evaluates the selected data source (Google Sheets or Airtable), filters out unfeatured or already compiled rows, and validates minimum quote counts.
- **1.3 Asset Preparation & Project Construction:** Appends date identifiers, verifies optional background music availability, and compiles a complete JSON template structure containing animated scenes.
- **1.4 Validation & Preview/Render Routing:** Validates the project payload via the Zvid API and branches based on the `dryRun` configuration flag (generating an editor draft preview or initiating a paid video render).
- **1.5 Render Polling Loop:** Submits the render request and polls the job status at fixed intervals until completion or timeout.
- **1.6 Post-Processing, Status Update & File Retrieval:** Stamps processed Google Sheets rows with the compiled status and video URL, generates a final execution report, and optionally retrieves the binary video file.

---

### 2. Block-by-Block Analysis

#### 2.1 Input Reception & Configuration
- **Overview:** Initiates the workflow via manual execution or a monthly schedule, then injects global configuration variables that control visual styling, limits, and operational flags.
- **Nodes Involved:** 
  - `Test manually`
  - `On the 1st of each month`
  - `Config`
  - `Source?`

- **Node Details:**
  - **Test manually**
    - *Type & Role:* `n8n-nodes-base.manualTrigger` — Entry point for manual testing.
    - *Configuration:* Default parameters.
    - *Connections:* Input: None | Output: `Config`
  - **On the 1st of each month**
    - *Type & Role:* `n8n-nodes-base.scheduleTrigger` — Cron-like trigger executing on the 1st day of every month at 09:00.
    - *Configuration:* Rule interval set to months (hour: 9, day: 1).
    - *Connections:* Input: None | Output: `Config`
  - **Config**
    - *Type & Role:* `n8n-nodes-base.set` — Houses all global parameters (API keys URLs, Airtable IDs, min/max quotes, styling colors, music URLs, timeout thresholds, and `dryRun`).
    - *Configuration:* Mode set to `raw`, outputting a comprehensive JSON configuration object.
    - *Connections:* Input: `Test manually`, `On the 1st of each month` | Output: `Source?`
  - **Source?**
    - *Type & Role:* `n8n-nodes-base.if` — Evaluates whether the configured source is Google Sheets or Airtable.
    - *Configuration:* Condition checks if `$('Config').first().json.source` (case-insensitive) equals `sheet`.
    - *Connections:* Input: `Config` | Output: `Read testimonials sheet` (True branch), `Fetch Airtable records` (False branch)

---

#### 2.2 Data Sourcing & Filtering
- **Overview:** Retrieves records from the designated backend (Google Sheets or Airtable), filters out unfeatured or completed entries, and asserts that enough valid testimonials exist to proceed.
- **Nodes Involved:**
  - `Read testimonials sheet`
  - `Pick this month's`
  - `Fetch Airtable records`
  - `Pick Airtable records`
  - `Enough testimonials?`
  - `Nothing to compile`

- **Node Details:**
  - **Read testimonials sheet**
    - *Type & Role:* `n8n-nodes-base.googleSheets` — Reads all rows from the configured Google Sheet.
    - *Configuration:* Resource: `sheet`, Operation: `read`. Retries up to 3 times on failure.
    - *Connections:* Input: `Source?` (True) | Output: `Pick this month's`
  - **Pick this month's**
    - *Type & Role:* `n8n-nodes-base.code` — Filters Google Sheets rows where `Featured` is truthy and `Status` is empty, capping output at `maxQuotes`.
    - *Configuration:* Custom JavaScript filtering and validation logic.
    - *Connections:* Input: `Read testimonials sheet` | Output: `Enough testimonials?`
  - **Fetch Airtable records**
    - *Type & Role:* `n8n-nodes-base.httpRequest` — Queries the Airtable API for records using a Bearer token.
    - *Configuration:* HTTP GET request to `https://api.airtable.com/v0/...`. Authentication via generic HTTP Bearer Auth. Retries on failure.
    - *Connections:* Input: `Source?` (False) | Output: `Pick Airtable records`
  - **Pick Airtable records**
    - *Type & Role:* `n8n-nodes-base.code` — Filters Airtable records matching the criteria (`Featured=true`, empty `Status`, non-empty quote).
    - *Configuration:* Custom JavaScript data parsing and transformation logic.
    - *Connections:* Input: `Fetch Airtable records` | Output: `Enough testimonials?`
  - **Enough testimonials?**
    - *Type & Role:* `n8n-nodes-base.if` — Checks if the filtered payload meets the `minQuotes` requirement (`$json.found`).
    - *Configuration:* Evaluates `found` boolean property.
    - *Connections:* Input: `Pick this month's`, `Pick Airtable records` | Output: `Prepare compilation` (True), `Nothing to compile` (False)
  - **Nothing to compile**
    - *Type & Role:* `n8n-nodes-base.code` — Generates a successful termination payload explaining why compilation was skipped due to insufficient quotes.
    - *Configuration:* Custom JavaScript summary generator.
    - *Connections:* Input: `Enough testimonials?` (False) | Output: None (Terminal node)

---

#### 2.3 Asset Preparation & Project Construction
- **Overview:** Formats month labels, verifies the availability and size of the background music file, and builds a comprehensive Zvid template JSON object with dynamic scenes and styling variables.
- **Nodes Involved:**
  - `Prepare compilation`
  - `Check music`
  - `Music guard`
  - `Build project JSON`

- **Node Details:**
  - **Prepare compilation**
    - *Type & Role:* `n8n-nodes-base.code` — Calculates the active month label (current or previous) and structures testimonial items.
    - *Configuration:* Custom JavaScript date and array mapping.
    - *Connections:* Input: `Enough testimonials?` (True) | Output: `Check music`
  - **Check music**
    - *Type & Role:* `n8n-nodes-base.httpRequest` — Performs an HTTP HEAD request to verify the accessibility of the background music track.
    - *Configuration:* Method: `HEAD`, timeout: 15000ms.
    - *Connections:* Input: `Prepare compilation` | Output: `Music guard`
  - **Music guard**
    - *Type & Role:* `n8n-nodes-base.code` — Validates music file reachability and file size against `maxMusicBytes`. Fallbacks gracefully to silent video if checks fail.
    - *Configuration:* Custom JavaScript validation logic.
    - *Connections:* Input: `Check music` | Output: `Build project JSON`
  - **Build project JSON**
    - *Type & Role:* `n8n-nodes-base.code` — Assembles the complete Zvid template project JSON including intro, iterative testimonial scenes, and outro scenes along with geometry calculations.
    - *Configuration:* Large JavaScript function executing layout math, string sanitization, SVG generation, and variable binding.
    - *Connections:* Input: `Music guard` | Output: `Validate project (free)`

---

#### 2.4 Validation & Preview/Render Routing
- **Overview:** Validates the constructed project JSON against the Zvid API and routes the workflow either to a draft preview (dry run) or a live video render submission.
- **Nodes Involved:**
  - `Validate project (free)`
  - `Check validation`
  - `Dry run?`
  - `Save draft to editor`
  - `Dry run summary`

- **Node Details:**
  - **Validate project (free)**
    - *Type & Role:* `@zvid/n8n-nodes-zvid.zvid` — Free validation endpoint testing schema correctness, variable resolution, and credit estimates.
    - *Configuration:* Resource: `render`, Operation: `validate`.
    - *Connections:* Input: `Build project JSON` | Output: `Check validation`
  - **Check validation**
    - *Type & Role:* `n8n-nodes-base.code` — Inspects validation results and throws descriptive errors if Zvid rejects the payload.
    - *Configuration:* Custom JavaScript status verification.
    - *Connections:* Input: `Validate project (free)` | Output: `Dry run?`
  - **Dry run?**
    - *Type & Role:* `n8n-nodes-base.if` — Evaluates the `dryRun` configuration flag.
    - *Configuration:* Checks `$('Config').first().json.dryRun`.
    - *Connections:* Input: `Check validation` | Output: `Save draft to editor` (True), `Submit render` (False)
  - **Save draft to editor**
    - *Type & Role:* `@zvid/n8n-nodes-zvid.zvid` — Creates an editor draft project in Zvid without rendering or charging paid credits.
    - *Configuration:* Resource: `project`, Operation: `create`.
    - *Connections:* Input: `Dry run?` (True) | Output: `Dry run summary`
  - **Dry run summary**
    - *Type & Role:* `n8n-nodes-base.code` — Formats a detailed report and generates a web editor link for reviewing the draft.
    - *Configuration:* Custom JavaScript summary builder.
    - *Connections:* Input: `Save draft to editor` | Output: None (Terminal node)

---

#### 2.5 Render Polling Loop
- **Overview:** Submits the project for video rendering and polls the job status asynchronously until the render finishes, fails, or times out.
- **Nodes Involved:**
  - `Submit render`
  - `Wait`
  - `Get render status`
  - `Render finished?`
  - `Still rendering?`

- **Node Details:**
  - **Submit render**
    - *Type & Role:* `@zvid/n8n-nodes-zvid.zvid` — Submits the video render job asynchronously.
    - *Configuration:* Resource: `render`, Operation: `create`, Render Type: `video`, `waitForCompletion: false`.
    - *Connections:* Input: `Dry run?` (False) | Output: `Wait`
  - **Wait**
    - *Type & Role:* `n8n-nodes-base.wait` — Pauses execution between polling attempts.
    - *Configuration:* Unit: seconds, Amount derived from `pollSeconds` config value.
    - *Connections:* Input: `Submit render`, `Still rendering?` | Output: `Get render status`
  - **Get render status**
    - *Type & Role:* `@zvid/n8n-nodes-zvid.zvid` — Fetches current render job status from Zvid.
    - *Configuration:* Resource: `render`, Operation: `get`, Job ID mapped from previous submission.
    - *Connections:* Input: `Wait` | Output: `Render finished?`
  - **Render finished?**
    - *Type & Role:* `n8n-nodes-base.if` — Checks if `$json.state === 'completed'`.
    - *Configuration:* Evaluates render job state.
    - *Connections:* Input: `Get render status` | Output: `Rows to mark` (True), `Still rendering?` (False)
  - **Still rendering?**
    - *Type & Role:* `n8n-nodes-base.code` — Evaluates failure states and enforces maximum timeout limits before throwing an error.
    - *Configuration:* Custom JavaScript timeout and error handler.
    - *Connections:* Input: `Render finished?` (False) | Output: `Wait` (Loops back)

---

#### 2.6 Post-Processing, Status Update & File Retrieval
- **Overview:** Prepares row updates, writes compilation statuses back to Google Sheets, summarizes execution metrics, and retrieves the final video file binary.
- **Nodes Involved:**
  - `Rows to mark`
  - `Sheet mode?`
  - `Mark rows compiled`
  - `Run summary`
  - `Video ready to watch?`
  - `▶ Watch video`

- **Node Details:**
  - **Rows to mark**
    - *Type & Role:* `n8n-nodes-base.code` — Maps included testimonials to individual write-back items containing the video URL and status value.
    - *Configuration:* Custom JavaScript data mapping.
    - *Connections:* Input: `Render finished?` (True) | Output: `Sheet mode?`
  - **Sheet mode?**
    - *Type & Role:* `n8n-nodes-base.if` — Determines if the source is Google Sheets to execute row updates.
    - *Configuration:* Checks source configuration value.
    - *Connections:* Input: `Rows to mark` | Output: `Mark rows compiled` (True), `Run summary` (False)
  - **Mark rows compiled**
    - *Type & Role:* `n8n-nodes-base.googleSheets` — Updates Google Sheets rows with `Status` and `VideoUrl`.
    - *Configuration:* Resource: `sheet`, Operation: `update`, Matching column: `row_number`.
    - *Connections:* Input: `Sheet mode?` (True) | Output: `Run summary`
  - **Run summary**
    - *Type & Role:* `n8n-nodes-base.code` — Generates a final execution report detailing credits charged, video duration, and author lists.
    - *Configuration:* Custom JavaScript report generator.
    - *Connections:* Input: `Sheet mode?` (False), `Mark rows compiled` | Output: `Video ready to watch?`
  - **Video ready to watch?**
    - *Type & Role:* `n8n-nodes-base.if` — Verifies that `dryRun` is false and a valid HTTP video URL exists.
    - *Configuration:* Regular expression validation on `videoUrl`.
    - *Connections:* Input: `Run summary` | Output: `▶ Watch video` (True), None (False)
  - **▶ Watch video**
    - *Type & Role:* `n8n-nodes-base.httpRequest` — Downloads the rendered MP4 file into n8n binary data for inspection or downstream usage.
    - *Configuration:* Method: `GET`, Response format: `file`, Property: `data`.
    - *Connections:* Input: `Video ready to watch?` (True) | Output: None (Terminal node)

---

### 3. Summary Table

| Node Name | Node Type | Functional Role | Input Node(s) | Output Node(s) | Sticky Note |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Test manually | n8n-nodes-base.manualTrigger | Entry point for manual execution | None | Config | 1. Configure the monthly run |
| On the 1st of each month | n8n-nodes-base.scheduleTrigger | Scheduled trigger running monthly | None | Config | 1. Configure the monthly run |
| Config | n8n-nodes-base.set | Sets global configuration variables | Test manually, On the 1st of each month | Source? | 1. Configure the monthly run |
| Source? | n8n-nodes-base.if | Branches based on source type (Sheet/Airtable) | Config | Read testimonials sheet, Fetch Airtable records | 2. Select unused featured quotes |
| Read testimonials sheet | n8n-nodes-base.googleSheets | Reads testimonial data from Google Sheets | Source? | Pick this month's | 2. Select unused featured quotes |
| Pick this month's | n8n-nodes-base.code | Filters and selects valid sheet testimonials | Read testimonials sheet | Enough testimonials? | 2. Select unused featured quotes |
| Fetch Airtable records | n8n-nodes-base.httpRequest | Fetches records from Airtable API | Source? | Pick Airtable records | 2. Select unused featured quotes |
| Pick Airtable records | n8n-nodes-base.code | Filters and selects valid Airtable testimonials | Fetch Airtable records | Enough testimonials? | 2. Select unused featured quotes |
| Enough testimonials? | n8n-nodes-base.if | Asserts minimum quote count threshold | Pick this month's, Pick Airtable records | Prepare compilation, Nothing to compile | 2. Select unused featured quotes |
| Nothing to compile | n8n-nodes-base.code | Outputs notice when insufficient quotes exist | Enough testimonials? | None | 2. Select unused featured quotes |
| Prepare compilation | n8n-nodes-base.code | Prepares month labels and structured arrays | Enough testimonials? | Check music | 3. Build and validate the compilation |
| Check music | n8n-nodes-base.httpRequest | HEAD request to check music track availability | Prepare compilation | Music guard | 3. Build and validate the compilation |
| Music guard | n8n-nodes-base.code | Validates music file size and reachability | Check music | Build project JSON | 3. Build and validate the compilation |
| Build project JSON | n8n-nodes-base.code | Generates complete Zvid project template JSON | Music guard | Validate project (free) | 3. Build and validate the compilation |
| Validate project (free) | @zvid/n8n-nodes-zvid.zvid | Validates Zvid project payload and estimates credits | Build project JSON | Check validation | 3. Build and validate the compilation |
| Check validation | n8n-nodes-base.code | Checks validation response for errors | Validate project (free) | Dry run? | 3. Build and validate the compilation |
| Dry run? | n8n-nodes-base.if | Routes workflow based on dryRun flag | Check validation | Save draft to editor, Submit render | 4. Preview or render |
| Save draft to editor | @zvid/n8n-nodes-zvid.zvid | Creates an editor draft in Zvid | Dry run? | Dry run summary | 4. Preview or render |
| Dry run summary | n8n-nodes-base.code | Generates dry run preview report and editor link | Save draft to editor | None | 4. Preview or render |
| Submit render | @zvid/n8n-nodes-zvid.zvid | Submits asynchronous video render job | Dry run? | Wait | 5. Wait for the finished video |
| Wait | n8n-nodes-base.wait | Pauses execution between polling attempts | Submit render, Still rendering? | Get render status | 5. Wait for the finished video |
| Get render status | @zvid/n8n-nodes-zvid.zvid | Fetches current render job status | Wait | Render finished? | 5. Wait for the finished video |
| Render finished? | n8n-nodes-base.if | Checks if render job state is completed | Get render status | Rows to mark, Still rendering? | 5. Wait for the finished video |
| Still rendering? | n8n-nodes-base.code | Enforces timeout and handles failed renders | Render finished? | Wait | 5. Wait for the finished video |
| Rows to mark | n8n-nodes-base.code | Prepares write-back row mapping items | Render finished? | Sheet mode? | 6. Record results and watch |
| Sheet mode? | n8n-nodes-base.if | Checks if data source is Google Sheets | Rows to mark | Mark rows compiled, Run summary | 6. Record results and watch |
| Mark rows compiled | n8n-nodes-base.googleSheets | Updates Google Sheets rows with status and video URL | Sheet mode? | Run summary | 6. Record results and watch |
| Run summary | n8n-nodes-base.code | Generates final execution summary report | Sheet mode?, Mark rows compiled | Video ready to watch? | 6. Record results and watch |
| Video ready to watch? | n8n-nodes-base.if | Verifies video URL and dryRun status | Run summary | ▶ Watch video, None | 6. Record results and watch |
| ▶ Watch video | n8n-nodes-base.httpRequest | Downloads rendered MP4 video file binary | Video ready to watch? | None | 6. Record results and watch |

---

### 4. Reproducing the Workflow from Scratch

Follow these step-by-step instructions to rebuild the workflow manually in n8n:

1. **Install Community Node:**
   - Go to **Settings → Community nodes** in your n8n instance and install `@zvid/n8n-nodes-zvid`. (Requires admin privileges).
2. **Create Triggers & Configuration:**
   - Add a **Manual Trigger** (`n8n-nodes-base.manualTrigger`).
   - Add a **Schedule Trigger** (`n8n-nodes-base.scheduleTrigger`) configured to run on the 1st of every month at 09:00.
   - Add a **Set** node (`n8n-nodes-base.set`) named `Config`. Set mode to `raw` and paste the configuration JSON containing your `apiUrl`, `source`, brand details, styling hex codes, quote limits, and operational flags (`dryRun`).
   - Connect both triggers to `Config`.
3. **Set Up Data Source Routing & Ingestion:**
   - Add an **If** node (`n8n-nodes-base.if`) named `Source?`. Configure it to check if `$('Config').first().json.source` equals `sheet`. Connect `Config` to `Source?`.
   - **Google Sheets Path:**
     - Add a **Google Sheets** node (`n8n-nodes-base.googleSheets`) named `Read testimonials sheet`. Set resource to `sheet`, operation to `read`, and link your Google Drive credential and target spreadsheet/tab.
     - Add a **Code** node (`n8n-nodes-base.code`) named `Pick this month's`. Add JavaScript logic to filter rows where `Featured` is truthy and `Status` is empty. Connect `Read testimonials sheet` here.
   - **Airtable Path:**
     - Add an **HTTP Request** node (`n8n-nodes-base.httpRequest`) named `Fetch Airtable records`. Configure GET method to Airtable API endpoints using HTTP Bearer Auth.
     - Add a **Code** node (`n8n-nodes-base.code`) named `Pick Airtable records` to parse and filter Airtable records. Connect `Fetch Airtable records` here.
4. **Validate Testimonial Count:**
   - Add an **If** node (`n8n-nodes-base.if`) named `Enough testimonials?`. Connect outputs from both `Pick this month's` and `Pick Airtable records`.
   - Add a **Code** node (`n8n-nodes-base.code`) named `Nothing to compile` connected to the false branch of `Enough testimonials?`.
5. **Prepare Assets & Project JSON:**
   - Add a **Code** node (`n8n-nodes-base.code`) named `Prepare compilation` connected to the true branch of `Enough testimonials?`.
   - Add an **HTTP Request** node (`n8n-nodes-base.httpRequest`) named `Check music` configured with method `HEAD` pointing to `musicUrl`.
   - Add a **Code** node (`n8n-nodes-base.code`) named `Music guard` to validate music reachability and size.
   - Add a **Code** node (`n8n-nodes-base.code`) named `Build project JSON` containing the full project template building function and variable mapping.
6. **Validate and Route Render:**
   - Add a **Zvid** node (`@zvid/n8n-nodes-zvid.zvid`) named `Validate project (free)`. Set resource to `render`, operation to `validate`, and configure the Zvid API credential (`https://api.zvid.io`).
   - Add a **Code** node (`n8n-nodes-base.code`) named `Check validation` to parse validation errors.
   - Add an **If** node (`n8n-nodes-base.if`) named `Dry run?` checking `$('Config').first().json.dryRun`.
   - **Dry Run Branch:** Add a **Zvid** node configured for project creation (`resource: project`, `operation: create`) named `Save draft to editor`, followed by a **Code** node named `Dry run summary`.
7. **Render Polling Loop:**
   - **Live Render Branch:** Add a **Zvid** node (`resource: render`, `operation: create`, `renderType: video`, `waitForCompletion: false`) named `Submit render`.
   - Add a **Wait** node (`n8n-nodes-base.wait`) configured in seconds based on `pollSeconds`.
   - Add a **Zvid** node (`resource: render`, `operation: get`) named `Get render status`.
   - Add an **If** node (`n8n-nodes-base.if`) named `Render finished?` checking `state === 'completed'`.
   - Add a **Code** node (`n8n-nodes-base.code`) named `Still rendering?` connected to the false branch of `Render finished?`, looping back to the `Wait` node.
8. **Post-Processing & File Retrieval:**
   - Add a **Code** node (`n8n-nodes-base.code`) named `Rows to mark` connected to the true branch of `Render finished?`.
   - Add an **If** node (`n8n-nodes-base.if`) named `Sheet mode?` checking if source is `sheet`.
   - Add a **Google Sheets** node (`n8n-nodes-base.googleSheets`) named `Mark rows compiled` (`resource: sheet`, `operation: update`, matching on `row_number`).
   - Add a **Code** node (`n8n-nodes-base.code`) named `Run summary`.
   - Add an **If** node (`n8n-nodes-base.if`) named `Video ready to watch?`.
   - Add an **HTTP Request** node (`n8n-nodes-base.httpRequest`) named `▶ Watch video` to download the binary MP4 file.

---

### 5. General Notes & Resources

| Note Content | Context or Link |
| :--- | :--- |
| Zvid API Keys Generation | Get your API key at [https://app.zvid.io/api-keys](https://app.zvid.io/api-keys) |
| Zvid API Base URL | Use `https://api.zvid.io` on all Zvid nodes |
| Community Node Installation | Install `@zvid/n8n-nodes-zvid` via n8n Settings → Community nodes |
| Full Setup Guide | Official documentation: [https://github.com/Zvid-io/zvid-n8n/blob/master/workflows/testimonial-compilation.md](https://github.com/Zvid-io/zvid-n8n/blob/master/workflows/testimonial-compilation.md) |