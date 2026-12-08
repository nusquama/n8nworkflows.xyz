Remove burned-in subtitles from MP4 videos with Weydub trial API

https://n8nworkflows.xyz/workflows/remove-burned-in-subtitles-from-mp4-videos-with-weydub-trial-api-23415


# Remove burned-in subtitles from MP4 videos with Weydub trial API

### 1. Workflow Overview

This workflow provides a private, secure interface via an n8n Form trigger to remove burned-in captions from short H.264 MP4 videos using the Weydub Pro trial API. It acts as an intermediary layer, allowing users to generate localized tracking receipts, upload video files for processing without exposing API keys, and poll for completion status to download the cleaned video.

The execution logic is divided into the following functional blocks:
- **1.1 Input Reception & Validation:** Captures user form submissions (actions, receipts, files) and validates input parameters before routing.
- **1.2 Receipt Generation:** Creates a unique 64-character hexadecimal tracking token for users starting a new workflow session.
- **1.3 API Communication (Upload & Status Check):** Interfaces with the Weydub trial endpoint to submit video binaries or query processing states using custom receipt headers.
- **1.4 Status Interpretation & Delivery:** Evaluates API response codes and processing states, directing users either to the final video download or displaying status/error messages.

---

### 2. Block-by-Block Analysis

#### 2.1 Input Reception & Validation
- **Overview:** Receives raw inputs from the user interface, verifies constraints (file formats, receipt format, selected action rules), and assigns a routing index.
- **Nodes Involved:** `Try subtitle removal`, `Check the form`, `Choose action`.
- **Node Details:**
  - **Try subtitle removal** (`n8n-nodes-base.formTrigger`):
    - *Role:* Entry point for the workflow. Renders a secure web form with fields for action selection (`dropdown`), private receipt (`password`), and MP4 clip (`file`).
    - *Configuration:* Secured with Basic Authentication. Uses `lastNode` response mode.
    - *Inputs:* None (Webhook).
    - *Outputs:* `Check the form`.
    - *Edge Cases:* Unauthenticated access attempts, uploading non-MP4 files, or exceeding size limitations (handled downstream).
  - **Check the form** (`n8n-nodes-base.code`):
    - *Role:* JavaScript execution node that validates user input consistency based on the requested action.
    - *Configuration:* Runs once per item. Validates 64-character hex receipt strings for status checks/uploads, checks file binary presence, and maps outputs to a `route` index (0, 1, 2, or 3).
    - *Inputs:* `Try subtitle removal`.
    - *Outputs:* `Choose action`.
    - *Edge Cases:* Missing files during uploads, invalid receipt lengths, or conflicting field inputs return routing index 3 (error message).
  - **Choose action** (`n8n-nodes-base.switch`):
    - *Role:* Routes execution to one of four parallel branches based on the evaluated `route` index.
    - *Configuration:* Expression-based switch targeting `{{ $json.route }}` with 4 outputs.
    - *Inputs:* `Check the form`.
    - *Outputs:* 
      - Index 0: `Generate receipt locally`
      - Index 1: `Upload authorized clip`
      - Index 2: `Check saved receipt`
      - Index 3: `Show next step`

#### 2.2 Receipt Generation
- **Overview:** Automatically generates a secure, randomized 64-character hex string used as a private tracking key for subsequent interactions.
- **Nodes Involved:** `Generate receipt locally`, `Save your receipt`.
- **Node Details:**
  - **Generate receipt locally** (`n8n-nodes-base.crypto`):
    - *Role:* Generates cryptographic random data.
    - *Configuration:* Action set to `generate`, encoding type set to `hex`, string length set to 64, assigned to data property `receipt`.
    - *Inputs:* `Choose action` (Route 0).
    - *Outputs:* `Save your receipt`.
    - *Edge Cases:* System entropy limitations (rare).
  - **Save your receipt** (`n8n-nodes-base.form`):
    - *Role:* Form completion node displaying the generated receipt to the user.
    - *Configuration:* Operation set to `completion`, response text mode, featuring dynamic string concatenation instructing the user to copy the receipt.
    - *Inputs:* `Generate receipt locally`.
    - *Outputs:* None (Terminal node).

#### 2.3 API Communication (Upload & Status Check)
- **Overview:** Manages HTTP communication with the Weydub Pro trial API, handling video uploads and asynchronous job status polling.
- **Nodes Involved:** `Upload authorized clip`, `Check saved receipt`, `Read processing status`.
- **Node Details:**
  - **Upload authorized clip** (`n8n-nodes-base.httpRequest`):
    - *Role:* Sends the authorized MP4 binary to the Weydub trial removal endpoint.
    - *Configuration:* POST request to `https://api.weydub.com/agent-trial/v1/removal`. Timeout set to 90,000ms. Disables automatic redirects (`followRedirects: false`) and catches error statuses (`neverError: true`, `fullResponse: true`). Sends binary data (`clip`) with headers `X-Trial-Receipt` and `Content-Type: video/mp4`.
    - *Inputs:* `Choose action` (Route 1).
    - *Outputs:* `Read processing status`.
    - *Edge Cases:* Network timeouts, 429 rate limits, 413 payload size errors, or 415/422 unsupported media errors.
  - **Check saved receipt** (`n8n-nodes-base.httpRequest`):
    - *Role:* Queries the Weydub trial endpoint to check processing progress for an existing receipt.
    - *Configuration:* GET request to `https://api.weydub.com/agent-trial/v1/removal` with a 90,000ms timeout. Includes the `X-Trial-Receipt` header. Configured to capture full responses without throwing workflow-halting errors.
    - *Inputs:* `Choose action` (Route 2).
    - *Outputs:* `Read processing status`.
    - *Edge Cases:* 404 (receipt not found), 409 (receipt mismatch), or network interruptions.
  - **Read processing status** (`n8n-nodes-base.code`):
    - *Role:* Interprets HTTP status codes and JSON response bodies from Weydub API calls.
    - *Configuration:* JavaScript execution node. Evaluates HTTP response codes (200, 202, 404, 413, 415, 422, 429) and checks processing states (`queued`, `submitting`, `processing`, `ready`). Sets a boolean `ready` flag.
    - *Inputs:* `Upload authorized clip`, `Check saved receipt`.
    - *Outputs:* `Ready to download?`.
    - *Edge Cases:* Malformed API payloads or expired download URLs.

#### 2.4 Status Interpretation & Delivery
- **Overview:** Directs the user to the cleaned video file via browser redirection or displays relevant operational messages.
- **Nodes Involved:** `Ready to download?`, `Open cleaned MP4`, `Show next step`.
- **Node Details:**
  - **Ready to download?** (`n8n-nodes-base.switch`):
    - *Role:* Branches workflow execution depending on whether the processed video is ready for download.
    - *Configuration:* Expression-based switch evaluating `{{ $json.ready ? 0 : 1 }}` across 2 outputs.
    - *Inputs:* `Read processing status`.
    - *Outputs:* 
      - Index 0: `Open cleaned MP4`
      - Index 1: `Show next step`
  - **Open cleaned MP4** (`n8n-nodes-base.form`):
    - *Role:* Delivers the final processed asset via HTTP redirect.
    - *Configuration:* Operation set to `completion`, response set to `redirect`, with `redirectUrl` mapped to `{{ $json.url }}`.
    - *Inputs:* `Ready to download?` (Index 0).
    - *Outputs:* None (Terminal node).
  - **Show next step** (`n8n-nodes-base.form`):
    - *Role:* Displays dynamic informational text, instructions, or error messages to the user.
    - *Configuration:* Operation set to `completion`, response text mode, mapping `completionTitle` and `completionMessage` to dynamic JSON payload properties.
    - *Inputs:* `Choose action` (Route 3), `Ready to download?` (Index 1).
    - *Outputs:* None (Terminal node).

---

### 3. Summary Table

| Node Name | Node Type | Functional Role | Input Node(s) | Output Node(s) | Sticky Note |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Try subtitle removal** | `n8n-nodes-base.formTrigger` | Triggers the workflow via secure web form submission | None (Webhook) | Check the form | Open your private form: In Try subtitle removal, set a Basic Auth username and password just for this form. No Weydub key is needed. Choose Execute Workflow to open the test form. Restart it for each visit, or use the production form in a private, published workflow. |
| **Check the form** | `n8n-nodes-base.code` | Validates user inputs, actions, and file constraints | Try subtitle removal | Choose action | |
| **Choose action** | `n8n-nodes-base.switch` | Routes execution based on form selection | Check the form | Generate receipt locally, Upload authorized clip, Check saved receipt, Show next step | |
| **Generate receipt locally** | `n8n-nodes-base.crypto` | Generates a 64-character hex string token | Choose action | Save your receipt | |
| **Save your receipt** | `n8n-nodes-base.form` | Displays the generated receipt to the user | Generate receipt locally | None | |
| **Upload authorized clip** | `n8n-nodes-base.httpRequest` | Uploads MP4 file to Weydub trial endpoint | Choose action | Read processing status | Save a receipt first: Choose Create a private receipt with both fields empty. No video is sent and no trial slot is used. Next, reopen the form and choose Upload my authorized MP4. Only this action sends video to Weydub: H.264 MP4, up to 60 seconds and 16 MiB. Full-frame removal may also erase signs or prices. |
| **Check saved receipt** | `n8n-nodes-base.httpRequest` | Queries Weydub for current receipt status | Choose action | Read processing status | |
| **Read processing status** | `n8n-nodes-base.code` | Parses API status codes and responses | Upload authorized clip, Check saved receipt | Ready to download? | |
| **Ready to download?** | `n8n-nodes-base.switch` | Branches execution depending on download readiness | Read processing status | Open cleaned MP4, Show next step | |
| **Open cleaned MP4** | `n8n-nodes-base.form` | Redirects user to the finished video download URL | Ready to download? | None | Get the finished video: Check back with the same receipt. Choose Check my result and leave the file field empty. A ready result opens in your browser; use the player to download it. If an upload was interrupted, check before starting over. Keep the receipt private: anyone who has it can retrieve the video. |
| **Show next step** | `n8n-nodes-base.form` | Renders operational messages, wait cues, or errors | Choose action, Ready to download? | None | No download yet?: Queued or processing: reopen the form, choose Check my result, and paste the same receipt. Leave the file empty; there is no need to upload again. Trial capacity reached: anonymous tools share 100 sponsored uploads per UTC month. The form stops here. It will not switch to paid processing. |
| **Start here** | `n8n-nodes-base.stickyNote` | Sticky note documentation | None | None | Open your private form: In Try subtitle removal, set a Basic Auth username and password just for this form. No Weydub key is needed. Choose Execute Workflow to open the test form. Restart it for each visit, or use the production form in a private, published workflow. |
| **Before sending a clip** | `n8n-nodes-base.stickyNote` | Sticky note documentation | None | None | Save a receipt first: Choose Create a private receipt with both fields empty. No video is sent and no trial slot is used. Next, reopen the form and choose Upload my authorized MP4. Only this action sends video to Weydub: H.264 MP4, up to 60 seconds and 16 MiB. Full-frame removal may also erase signs or prices. |
| **Get the finished video** | `n8n-nodes-base.stickyNote` | Sticky note documentation | None | None | Check back with the same receipt: Choose Check my result and leave the file field empty. A ready result opens in your browser; use the player to download it. If an upload was interrupted, check before starting over. Keep the receipt private: anyone who has it can retrieve the video. |
| **When the download is not ready** | `n8n-nodes-base.stickyNote` | Sticky note documentation | None | None | No download yet?: Queued or processing: reopen the form, choose Check my result, and paste the same receipt. Leave the file empty; there is no need to upload again. Trial capacity reached: anonymous tools share 100 sponsored uploads per UTC month. The form stops here. It will not switch to paid processing. |

---

### 4. Reproducing the Workflow from Scratch

To rebuild this workflow manually in n8n, follow these sequential steps:

1. **Create the Form Trigger Node:**
   - Add a **Form Trigger** node named `Try subtitle removal`.
   - Configure authentication to use `Basic Auth` and assign a username and password.
   - Add three form fields:
     1. Dropdown field (`action`): Options include `Create a private receipt`, `Upload my authorized MP4`, and `Check my result`. Set as required.
     2. Password field (`receipt`): Labeled `Private receipt`.
     3. File field (`clip`): Labeled `Your MP4 (upload only)`, accepting file types `.mp4`, single file.
   - Set Response Mode to `Last Node`.

2. **Add the Input Validation Code Node:**
   - Add a **Code** node named `Check the form`. Connect it to the output of `Try subtitle removal`.
   - Set mode to `Run Once for Each Item` and paste the JavaScript logic that validates actions against provided binaries and regex patterns for 64-character receipt hex strings, outputting a routing index (`route`).

3. **Configure the Action Switch Node:**
   - Add a **Switch** node named `Choose action`. Connect the input from `Check the form`.
   - Set Mode to `Expression`, output evaluated expression `{{ $json.route }}`, and configure the number of outputs to `4`.

4. **Build Branch 0 (Receipt Generation):**
   - Add a **Crypto** node named `Generate receipt locally`. Connect Switch output index `0` to this node.
   - Set Action to `Generate`, Encoding Type to `hex`, String Length to `64`, and Data Property Name to `receipt`.
   - Add a **Form** (Completion) node named `Save your receipt`. Connect it to `Generate receipt locally`.
   - Set Operation to `Completion`, respond with `Text`, and add a completion message rendering the generated receipt variable.

5. **Build Branch 1 (Video Upload):**
   - Add an **HTTP Request** node named `Upload authorized clip`. Connect Switch output index `1` to this node.
   - Set Method to `POST`, URL to `https://api.weydub.com/agent-trial/v1/removal`.
   - Set Options: Timeout to `90000`, Follow Redirects to `false`, Never Error to `true`, Full Response to `true`, Response Format to `JSON`.
   - Configure Headers: `X-Trial-Receipt` set to `{{ $json.receipt }}` and `Content-Type` set to `video/mp4`.
   - Set Input Data Field Name to `clip`.
   - Enable `Continue on Fail` (`onError: continueRegularOutput`).

6. **Build Branch 2 (Status Check):**
   - Add an **HTTP Request** node named `Check saved receipt`. Connect Switch output index `2` to this node.
   - Set Method to `GET`, URL to `https://api.weydub.com/agent-trial/v1/removal`.
   - Set Options: Timeout to `90000`, Follow Redirects to `false`, Never Error to `true`, Full Response to `true`, Response Format to `JSON`.
   - Configure Header: `X-Trial-Receipt` set to `{{ $json.receipt }}`.
   - Enable `Continue on Fail` (`onError: continueRegularOutput`).

7. **Add the Status Interpretation Code Node:**
   - Add a **Code** node named `Read processing status`. Connect both `Upload authorized clip` and `Check saved receipt` outputs to this node.
   - Set mode to `Run Once for Each Item` using the status-parsing JavaScript snippet to evaluate HTTP codes (e.g., 429, 404, 409, 413, 200) and return a structured JSON containing `ready` status flags and messages.

8. **Configure the Readiness Switch Node:**
   - Add a **Switch** node named `Ready to download?`. Connect the input from `Read processing status`.
   - Set Mode to `Expression`, evaluate expression `{{ $json.ready ? 0 : 1 }}`, with `2` outputs.

9. **Build Success Branch (Download Redirection):**
   - Add a **Form** (Completion) node named `Open cleaned MP4`. Connect Switch output index `0` to this node.
   - Set Operation to `Completion`, respond with `Redirect`, and set `RedirectUrl` to `{{ $json.url }}`.

10. **Build Alternative Branch (Errors / Processing Status):**
    - Add a **Form** (Completion) node named `Show next step`. Connect Switch output index `1` (from `Ready to download?`) as well as Switch output index `3` (from `Choose action`) to this node.
    - Set Operation to `Completion`, respond with `Text`, setting `CompletionTitle` to `{{ $json.title }}` and `CompletionMessage` to `{{ $json.message }}`.

11. **Finalize Documentation Sticky Notes:**
    - Add visual **Sticky Notes** around the respective node blocks detailing the usage instructions, receipt management guidelines, and trial capacity limits as specified in the workflow summary.

---

### 5. General Notes & Resources

| Note Content | Context or Link |
| :--- | :--- |
| Pro scans the whole frame, including signs and prices. Use the area selector to protect text you need to keep. | [Weydub Subtitle Removal Area Selector](https://weydub.com/subtitle-removal/) |
| Anonymous integrations share 100 sponsored uploads per UTC month; reaching the limit does not start paid processing. | Weydub Trial API Limitations |