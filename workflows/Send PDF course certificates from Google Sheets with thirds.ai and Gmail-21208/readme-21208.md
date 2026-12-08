Send PDF course certificates from Google Sheets with thirds.ai and Gmail

https://n8nworkflows.xyz/workflows/send-pdf-course-certificates-from-google-sheets-with-thirds-ai-and-gmail-21208


# Send PDF course certificates from Google Sheets with thirds.ai and Gmail

### 1. Workflow Overview

This workflow automates the process of generating personalized course completion certificates as PDFs and delivering them via email whenever a new row is added to a Google Sheet. It uses the thirds.ai API to render certificates using predefined templates, includes an asynchronous polling mechanism to check rendering progress, and distributes the final file via Gmail.

The architecture breaks down into four functional blocks:
- **1.1 Trigger & Initiation:** Monitors Google Sheets for new learner entries and initiates the remote PDF generation job via the thirds.ai API with idempotency controls.
- **1.2 Polling & Status Verification:** Evaluates the rendering status returned by thirds.ai, implementing a wait-and-retry loop for queued or running jobs.
- **1.3 File Retrieval & Distribution:** Downloads the finalized PDF binary asset and sends it as an email attachment to the recipient via Gmail.
- **1.4 Error Handling:** Catches failed rendering states and halts execution with a descriptive error message.

---

### 2. Block-by-Block Analysis

#### 1.1 Trigger & Initiation
- **Overview:** This block detects new additions to a tracking spreadsheet and dispatches a certificate rendering request to the thirds.ai API service.
- **Nodes Involved:** `New learner row`, `Make certificate PDF`
- **Node Details:**
  - **New learner row**
    - *Type and Role:* `n8n-nodes-base.googleSheetsTrigger`. Triggers the workflow when a new row is added.
    - *Configuration:* Event configured to `rowAdded`, polling interval set to every minute. Document and sheet names must be bound to specific user resources.
    - *Expressions:* None.
    - *Connections:* Output connects to `Make certificate PDF`.
    - *Version:* 1
    - *Edge Cases:* Spreadsheet permission issues or API rate limits during polling.
  - **Make certificate PDF**
    - *Type and Role:* `n8n-nodes-base.httpRequest`. Sends learner data to the thirds.ai API to start rendering a certificate.
    - *Configuration:* HTTP Method `POST`, URL `https://thirds.ai/v1/pdf`. Sends JSON body containing `template_id`, and data fields (`issuer`, `learner`, `course`, `date`). Uses `httpHeaderAuth` credential with an `Idempotency-Key` header.
    - *Expressions:* 
      - Body values: `{{ JSON.stringify($json.learner) }}`, `{{ JSON.stringify($json.course) }}`, `{{ JSON.stringify($json.date) }}`
      - Header `Idempotency-Key`: `=cert-{{ $json.row_number }}-{{ $json.email }}`
    - *Connections:* Input from `New learner row`; output connects to `PDF ready?`.
    - *Version:* 4.2
    - *Edge Cases:* Invalid template ID format, authentication failure, or malformed JSON payloads.

---

#### 1.2 Polling & Status Verification
- **Overview:** This block checks if the remote PDF
 generation job has finished, looping through a delay and re-check cycle if the file is still processing.
- **Nodes Involved:** `PDF ready?`, `Wait 3s`, `Check PDF status`, `Still rendering?`
- **Node Details:**
  - **PDF ready?**
    - *Type and Role:* `n8n-nodes-base.if`. Evaluates if the API job status is successful.
    - *Configuration:* Condition checks if `$json.status` equals `succeeded`.
    - *Expressions:* Left Value: `={{ $json.status }}`
    - *Connections:* Input from `Make certificate PDF` or `Check PDF status`. True branch outputs to `Download PDF`; false branch outputs to `Still rendering?`.
    - *Version:* 2
    - *Edge Cases:* Unexpected status strings from the upstream API.
  - **Wait 3s**
    - *Type and Role:* `n8n-nodes-base.wait`. Introduces a pause between status check attempts.
    - *Configuration:* Unit set to seconds, amount set to `3`.
    - *Expressions:* None.
    - *Connections:* Input from `Still rendering?`; output connects to `Check PDF status`.
    - *Version:* 1.1
    - *Edge Cases:* None.
  - **Check PDF status**
    - *Type and Role:* `n8n-nodes-base.httpRequest`. Queries the thirds.ai API for the current job status.
    - *Configuration:* HTTP Method `GET`, URL constructed dynamically. Uses `httpHeaderAuth`.
    - *Expressions:* URL: `=https://thirds.ai/v1/pdf/{{ $json.id }}`
    - *Connections:* Input from `Wait 3s`; output connects back to `PDF ready?`.
    - *Version:* 4.2
    - *Edge Cases:* Network timeouts or referencing expired job IDs.
  - **Still rendering?**
    - *Type and Role:* `n8n-nodes-base.if`. Determines if a non-successful job is still processing or has failed outright.
    - *Configuration:* Combinator set to `or`, checking if status equals `queued` or `running`.
    - *Expressions:* Left Value: `={{ $json.status }}`
    - *Connections:* Input from `PDF ready?` (false branch). True branch outputs to `Wait 3s`; false branch outputs to `Stop: PDF failed`.
    - *Version:* 2
    - *Edge Cases:* Unhandled API error states falling through to failure handling.

---

#### 1.3 File Retrieval & Distribution
- **Overview:** Downloads the compiled PDF file binary from the provided URL and delivers it to the learner via email.
- **Nodes Involved:** `Download PDF`, `Email certificate`
- **Node Details:**
  - **Download PDF**
    - *Type and Role:* `n8n-nodes-base.httpRequest`. Fetches the final PDF binary from the hosting endpoint.
    - *Configuration:* HTTP Method `GET`, response format configured to return a file binary.
    - *Expressions:* URL: `=https://thirds.ai{{ $json.download.url }}`
    - *Connections:* Input from `PDF ready?` (true branch); output connects to `Email certificate`.
    - *Version:* 4.2
    - *Edge Cases:* Broken download URLs or expired asset links.
  - **Email certificate**
    - *Type and Role:* `n8n-nodes-base.gmail`. Sends an email with the downloaded PDF attached.
    - *Configuration:* Plain text email type, attaches binary property `data`.
    - *Expressions:*
      - Send To: `={{ $('New learner row').item.json.email }}`
      - Subject: `=Your certificate for {{ $('New learner row').item.json.course }}`
      - Message: `=Hi {{ $('New learner row').item.json.learner }},\n\nWell done on finishing the course. Your certificate is attached.`
    - *Connections:* Input from `Download PDF`; terminal node.
    - *Version:* 2.1
    - *Edge Cases:* Invalid recipient email addresses, attachment size limits, or Gmail OAuth token expiration.

---

#### 1.4 Error Handling
- **Overview:** Terminates execution cleanly when the generation job encounters an unrecoverable failure state.
- **Nodes Involved:** `Stop: PDF failed`
- **Node Details:**
  - **Stop: PDF failed**
    - *Type and Role:* `n8n-nodes-base.stopAndError`. Halts the workflow execution and registers an explicit error.
    - *Configuration:* Custom error message evaluation.
    - *Expressions:* Error Message: `={{ 'PDF ' + $json.status + ': ' + JSON.stringify($json.error) }}`
    - *Connections:* Input from `Still rendering?` (false branch); terminal node.
    - *Version:* 1
    - *Edge Cases:* None.

---

### 3. Summary Table

| Node Name | Node Type | Functional Role | Input Node(s) | Output Node(s) | Sticky Note |
| :--- | :--- | :--- | :--- | :--- | :--- |
| About this workflow | n8n-nodes-base.stickyNote | Documentation and setup instructions | None | None | ## Email a PDF certificate for each new row in Google Sheets<br><br>When a learner is added to your sheet, this workflow fills a certificate design with their name, course and date, turns it into a PDF and emails it to them. No HTML to write.<br><br>### How it works<br>1. **New learner row** watches your sheet for new rows.<br>2. **Make certificate PDF** sends the row to a saved certificate design on thirds.ai and waits for the PDF.<br>3. **PDF ready?** checks the status. If the file is still being made, **Wait 3s** and **Check PDF status** loop until it is done.<br>4. **Download PDF** fetches the finished file.<br>5. **Email certificate** sends it as an attachment.<br><br>### Set up<br>1. Sheet columns: `learner`, `email`, `course`, `date`.<br>2. On thirds.ai, open the Portrait course certificate in the gallery (https://thirds.ai/gallery/completion-certificate?utm_source=n8n&utm_medium=community&utm_campaign=own-content&utm_content=n8n-certificate-template), click Use this template, put your logo on it, and copy the Template ID (starts with `tpl_`).<br>3. Make an API key on thirds.ai and add it in n8n as a **Header Auth** credential: name `Authorization`, value `Bearer YOUR_KEY`.<br>4. Paste your Template ID into **Make certificate PDF** and set your issuer name.<br>5. Connect Google Sheets and Gmail.<br><br>Each finished PDF uses one credit; a failed one costs nothing. A free account gets 50 credits a month. Self-hosted? You can use the thirds.ai community node instead of the HTTP Request node.<br><br>Guide: https://thirds.ai/integrations/n8n?utm_source=n8n&utm_medium=community&utm_campaign=own-content&utm_content=n8n-certificate-template<br><br>(Disclosure: I'm connected to thirds.ai.) |
| Note: retries | n8n-nodes-base.stickyNote | Explains idempotency logic | None | None | Retry key = row number + email, so a re-run never charges twice for the same learner. |
| New learner row | n8n-nodes-base.googleSheetsTrigger | Triggers on new sheet rows | None | Make certificate PDF | ## Email a PDF certificate for each new row in Google Sheets<br><br>When a learner is added to your sheet, this workflow fills a certificate design with their name, course and date, turns it into a PDF and emails it to them. No HTML to write.<br><br>### How it works<br>1. **New learner row** watches your sheet for new rows.<br>2. **Make certificate PDF** sends the row to a saved certificate design on thirds.ai and waits for the PDF.<br>3. **PDF ready?** checks the status. If the file is still being made, **Wait 3s** and **Check PDF status** loop until it is done.<br>4. **Download PDF** fetches the finished file.<br>5. **Email certificate** sends it as an attachment.<br><br>### Set up<br>1. Sheet columns: `learner`, `email`, `course`, `date`.<br>2. On thirds.ai, open the Portrait course certificate in the gallery (https://thirds.ai/gallery/completion-certificate?utm_source=n8n&utm_medium=community&utm_campaign=own-content&utm_content=n8n-certificate-template), click Use this template, put your logo on it, and copy the Template ID (starts with `tpl_`).<br>3. Make an API key on thirds.ai and add it in n8n as a **Header Auth** credential: name `Authorization`, value `Bearer YOUR_KEY`.<br>4. Paste your Template ID into **Make certificate PDF** and set your issuer name.<br>5. Connect Google Sheets and Gmail.<br><br>Each finished PDF uses one credit; a failed one costs nothing. A free account gets 50 credits a month. Self-hosted? You can use the thirds.ai community node instead of the HTTP Request node.<br><br>Guide: https://thirds.ai/integrations/n8n?utm_source=n8n&utm_medium=community&utm_campaign=own-content&utm_content=n8n-certificate-template<br><br>(Disclosure: I'm connected to thirds.ai.) |
| Make certificate PDF | n8n-nodes-base.httpRequest | Requests PDF generation from thirds.ai | New learner row | PDF ready? | ## Email a PDF certificate for each new row in Google Sheets<br><br>When a learner is added to your sheet, this workflow fills a certificate design with their name, course and date, turns it into a PDF and emails it to them. No HTML to write.<br><br>### How it works<br>1. **New learner row** watches your sheet for new rows.<br>2. **Make certificate PDF** sends the row to a saved certificate design on thirds.ai and waits for the PDF.<br>3. **PDF ready?** checks the status. If the file is still being made, **Wait 3s** and **Check PDF status** loop until it is done.<br>4. **Download PDF** fetches the finished file.<br>5. **Email certificate** sends it as an attachment.<br><br>### Set up<br>1. Sheet columns: `learner`, `email`, `course`, `date`.<br>2. On thirds.ai, open the Portrait course certificate in the gallery (https://thirds.ai/gallery/completion-certificate?utm_source=n8n&utm_medium=community&utm_campaign=own-content&utm_content=n8n-certificate-template), click Use this template, put your logo on it, and copy the Template ID (starts with `tpl_`).<br>3. Make an API key on thirds.ai and add it in n8n as a **Header Auth** credential: name `Authorization`, value `Bearer YOUR_KEY`.<br>4. Paste your Template ID into **Make certificate PDF** and set your issuer name.<br>5. Connect Google Sheets and Gmail.<br><br>Each finished PDF uses one credit; a failed one costs nothing. A free account gets 50 credits a month. Self-hosted? You can use the thirds.ai community node instead of the HTTP Request node.<br><br>Guide: https://thirds.ai/integrations/n8n?utm_source=n8n&utm_medium=community&utm_campaign=own-content&utm_content=n8n-certificate-template<br><br>(Disclosure: I'm connected to thirds.ai.) |
| PDF ready? | n8n-nodes-base.if | Evaluates if rendering succeeded | Make certificate PDF, Check PDF status | Download PDF, Still rendering? | ## Email a PDF certificate for each new row in Google Sheets<br><br>When a learner is added to your sheet, this workflow fills a certificate design with their name, course and date, turns it into a PDF and emails it to them. No HTML to write.<br><br>### How it works<br>1. **New learner row** watches your sheet for new rows.<br>2. **Make certificate PDF** sends the row to a saved certificate design on thirds.ai and waits for the PDF.<br>3. **PDF ready?** checks the status. If the file is still being made, **Wait 3s** and **Check PDF status** loop until it is done.<br>4. **Download PDF** fetches the finished file.<br>5. **Email certificate** sends it as an attachment.<br><br>### Set up<br>1. Sheet columns: `learner`, `email`, `course`, `date`.<br>2. On thirds.ai, open the Portrait course certificate in the gallery (https://thirds.ai/gallery/completion-certificate?utm_source=n8n&utm_medium=community&utm_campaign=own-content&utm_content=n8n-certificate-template), click Use this template, put your logo on it, and copy the Template ID (starts with `tpl_`).<br>3. Make an API key on thirds.ai and add it in n8n as a **Header Auth** credential: name `Authorization`, value `Bearer YOUR_KEY`.<br>4. Paste your Template ID into **Make certificate PDF** and set your issuer name.<br>5. Connect Google Sheets and Gmail.<br><br>Each finished PDF uses one credit; a failed one costs nothing. A free account gets 50 credits a month. Self-hosted? You can use the thirds.ai community node instead of the HTTP Request node.<br><br>Guide: https://thirds.ai/integrations/n8n?utm_source=n8n&utm_medium=community&utm_campaign=own-content&utm_content=n8n-certificate-template<br><br>(Disclosure: I'm connected to thirds.ai.) |
| Wait 3s | n8n-nodes-base.wait | Delays execution for 3 seconds | Still rendering? | Check PDF status | ## Email a PDF certificate for each new row in Google Sheets<br><br>When a learner is added to your sheet, this workflow fills a certificate design with their name, course and date, turns it into a PDF and emails it to them. No HTML to write.<br><br>### How it works<br>1. **New learner row** watches your sheet for new rows.<br>2. **Make certificate PDF** sends the row to a saved certificate design on thirds.ai and waits for the PDF.<br>3. **PDF ready?** checks the status. If the file is still being made, **Wait 3s** and **Check PDF status** loop until it is done.<br>4. **Download PDF** fetches the finished file.<br>5. **Email certificate** sends it as an attachment.<br><br>### Set up<br>1. Sheet columns: `learner`, `email`, `course`, `date`.<br>2. On thirds.ai, open the Portrait course certificate in the gallery (https://thirds.ai/gallery/completion-certificate?utm_source=n8n&utm_medium=community&utm_campaign=own-content&utm_content=n8n-certificate-template), click Use this template, put your logo on it, and copy the Template ID (starts with `tpl_`).<br>3. Make an API key on thirds.ai and add it in n8n as a **Header Auth** credential: name `Authorization`, value `Bearer YOUR_KEY`.<br>4. Paste your Template ID into **Make certificate PDF** and set your issuer name.<br>5. Connect Google Sheets and Gmail.<br><br>Each finished PDF uses one credit; a failed one costs nothing. A free account gets 50 credits a month. Self-hosted? You can use the thirds.ai community node instead of the HTTP Request node.<br><br>Guide: https://thirds.ai/integrations/n8n?utm_source=n8n&utm_medium=community&utm_campaign=own-content&utm_content=n8n-certificate-template<br><br>(Disclosure: I'm connected to thirds.ai.) |
| Check PDF status | n8n-nodes-base.httpRequest | Queries rendering job status | Wait 3s | PDF ready? | ## Email a PDF certificate for each new row in Google Sheets<br><br>When a learner is added to your sheet, this workflow fills a certificate design with their name, course and date, turns it into a PDF and emails it to them. No HTML to write.<br><br>### How it works<br>1. **New learner row** watches your sheet for new rows.<br>2. **Make certificate PDF** sends the row to a saved certificate design on thirds.ai and waits for the PDF.<br>3. **PDF ready?** checks the status. If the file is still being made, **Wait 3s** and **Check PDF status** loop until it is done.<br>4. **Download PDF** fetches the finished file.<br>5. **Email certificate** sends it as an attachment.<br><br>### Set up<br>1. Sheet columns: `learner`, `email`, `course`, `date`.<br>2. On thirds.ai, open the Portrait course certificate in the gallery (https://thirds.ai/gallery/completion-certificate?utm_source=n8n&utm_medium=community&utm_campaign=own-content&utm_content=n8n-certificate-template), click Use this template, put your logo on it, and copy the Template ID (starts with `tpl_`).<br>3. Make an API key on thirds.ai and add it in n8n as a **Header Auth** credential: name `Authorization`, value `Bearer YOUR_KEY`.<br>4. Paste your Template ID into **Make certificate PDF** and set your issuer name.<br>5. Connect Google Sheets and Gmail.<br><br>Each finished PDF uses one credit; a failed one costs nothing. A free account gets 50 credits a month. Self-hosted? You can use the thirds.ai community node instead of the HTTP Request node.<br><br>Guide: https://thirds.ai/integrations/n8n?utm_source=n8n&utm_medium=community&utm_campaign=own-content&utm_content=n8n-certificate-template<br><br>(Disclosure: I'm connected to thirds.ai.) |
| Download PDF | n8n-nodes-base.httpRequest | Downloads the compiled PDF binary | PDF ready? | Email certificate | ## Email a PDF certificate for each new row in Google Sheets<br><br>When a learner is added to your sheet, this workflow fills a certificate design with their name, course and date, turns it into a PDF and emails it to them. No HTML to write.<br><br>### How it works<br>1. **New learner row** watches your sheet for new rows.<br>2. **Make certificate PDF** sends the row to a saved certificate design on thirds.ai and waits for the PDF.<br>3. **PDF ready?** checks the status. If the file is still being made, **Wait 3s** and **Check PDF status** loop until it is done.<br>4. **Download PDF** fetches the finished file.<br>5. **Email certificate** sends it as an attachment.<br><br>### Set up<br>1. Sheet columns: `learner`, `email`, `course`, `date`.<br>2. On thirds.ai, open the Portrait course certificate in the gallery (https://thirds.ai/gallery/completion-certificate?utm_source=n8n&utm_medium=community&utm_campaign=own-content&utm_content=n8n-certificate-template), click Use this template, put your logo on it, and copy the Template ID (starts with `tpl_`).<br>3. Make an API key on thirds.ai and add it in n8n as a **Header Auth** credential: name `Authorization`, value `Bearer YOUR_KEY`.<br>4. Paste your Template ID into **Make certificate PDF** and set your issuer name.<br>5. Connect Google Sheets and Gmail.<br><br>Each finished PDF uses one credit; a failed one costs nothing. A free account gets 50 credits a month. Self-hosted? You can use the thirds.ai community node instead of the HTTP Request node.<br><br>Guide: https://thirds.ai/integrations/n8n?utm_source=n8n&utm_medium=community&utm_campaign=own-content&utm_content=n8n-certificate-template<br><br>(Disclosure: I'm connected to thirds.ai.) |
| Email certificate | n8n-nodes-base.gmail | Emails the PDF attachment to learner | Download PDF | None | ## Email a PDF certificate for each new row in Google Sheets<br><br>When a learner is added to your sheet, this workflow fills a certificate design with their name, course and date, turns it into a PDF and emails it to them. No HTML to write.<br><br>### How it works<br>1. **New learner row** watches your sheet for new rows.<br>2. **Make certificate PDF** sends the row to a saved certificate design on thirds.ai and waits for the PDF.<br>3. **PDF ready?** checks the status. If the file is still being made, **Wait 3s** and **Check PDF status** loop until it is done.<br>4. **Download PDF** fetches the finished file.<br>5. **Email certificate** sends it as an attachment.<br><br>### Set up<br>1. Sheet columns: `learner`, `email`, `course`, `date`.<br>2. On thirds.ai, open the Portrait course certificate in the gallery (https://thirds.ai/gallery/completion-certificate?utm_source=n8n&utm_medium=community&utm_campaign=own-content&utm_content=n8n-certificate-template), click Use this template, put your logo on it, and copy the Template ID (starts with `tpl_`).<br>3. Make an API key on thirds.ai and add it in n8n as a **Header Auth** credential: name `Authorization`, value `Bearer YOUR_KEY`.<br>4. Paste your Template ID into **Make certificate PDF** and set your issuer name.<br>5. Connect Google Sheets and Gmail.<br><br>Each finished PDF uses one credit; a failed one costs nothing. A free account gets 50 credits a month. Self-hosted? You can use the thirds.ai community node instead of the HTTP Request node.<br><br>Guide: https://thirds.ai/integrations/n8n?utm_source=n8n&utm_medium=community&utm_campaign=own-content&utm_content=n8n-certificate-template<br><br>(Disclosure: I'm connected to thirds.ai.) |
| Still rendering? | n8n-nodes-base.if | Checks if job is queued or running | PDF ready? | Wait 3s, Stop: PDF failed | ## Email a PDF certificate for each new row in Google Sheets<br><br>When a learner is added to your sheet, this workflow fills a certificate design with their name, course and date, turns it into a PDF and emails it to them. No HTML to write.<br><br>### How it works<br>1. **New learner row** watches your sheet for new rows.<br>2. **Make certificate PDF** sends the row to a saved certificate design on thirds.ai and waits for the PDF.<br>3. **PDF ready?** checks the status. If the file is still being made, **Wait 3s** and **Check PDF status** loop until it is done.<br>4. **Download PDF** fetches the finished file.<br>5. **Email certificate** sends it as an attachment.<br><br>### Set up<br>1. Sheet columns: `learner`, `email`, `course`, `date`.<br>2. On thirds.ai, open the Portrait course certificate in the gallery (https://thirds.ai/gallery/completion-certificate?utm_source=n8n&utm_medium=community&utm_campaign=own-content&utm_content=n80-certificate-template), click Use this template, put your logo on it, and copy the Template ID (starts with `tpl_`).<br>3. Make an API key on thirds.ai and add it in n8n as a **Header Auth** credential: name `Authorization`, value `Bearer YOUR_KEY`.<br>4. Paste your Template ID into **Make certificate PDF** and set your issuer name.<br>5. Connect Google Sheets and Gmail.<br><br>Each finished PDF uses one credit; a failed one costs nothing. A free account gets 50 credits a month. Self-hosted? You can use the thirds.ai community node instead of the HTTP Request node.<br><br>Guide: https://thirds.ai/integrations/n8n?utm_source=n8n&utm_medium=community&utm_campaign=own-content&utm_content=n8n-certificate-template<br><br>(Disclosure: I'm connected to thirds.ai.) |
| Stop: PDF failed | n8n-nodes-base.stopAndError | Halts execution on failure | Still rendering? | None | ## Email a PDF certificate for each new row in Google Sheets<br><br>When a learner is added to your sheet, this workflow fills a certificate design with their name, course and date, turns it into a PDF and emails it to them. No HTML to write.<br><br>### How it works<br>1. **New learner row** watches your sheet for new rows.<br>2. **Make certificate PDF** sends the row to a saved certificate design on thirds.ai and validates status.<br>3. **PDF ready?** checks the status. If the file is still being made, **Wait 3s** and **Check PDF status** loop until it is done.<br>4. **Download PDF** fetches the finished file.<br>5. **Email certificate** sends it as an attachment.<br><br>### Set up<br>1. Sheet columns: `learner`, `email`, `course`, `date`.<br>2. On thirds.ai, open the Portrait course certificate in the gallery (https://thirds.ai/gallery/completion-certificate?utm_source=n8n&utm_medium=community&utm_campaign=own-content&utm_content=n8n-certificate-template), click Use this template, put your logo on it, and copy the Template ID (starts with `tpl_`).<br>3. Make an API key on thirds.ai and add it in n8n as a **Header Auth** credential: name `Authorization`, value `Bearer YOUR_KEY`.<br>4. Paste your Template ID into **Make certificate PDF** and set your issuer name.<br>5. Connect Google Sheets and Gmail.<br><br>Each finished PDF uses one credit; a failed one costs nothing. A free account gets 50 credits a month. Self-hosted? You can use the thirds.ai community node instead of the HTTP Request node.<br><br>Guide: https://thirds.ai/integrations/n8n?utm_source=n8n&utm_medium=community&utm_campaign=own-content&utm_content=n8n-certificate-template<br><br>(Disclosure: I'm connected to thirds.ai.) |

---

### 4. Reproducing the Workflow from Scratch

1. **Create the Trigger Node:**
   - Add a **Google Sheets Trigger** node named `New learner row`.
   - Set Event to `rowAdded` and polling time to every minute (`item: [{ mode: "everyMinute" }]`).
   - Configure your target Google Sheet document and worksheet name credentials.
2. **Create the Initial API Request Node:**
   - Add an **HTTP Request** node named `Make certificate PDF`.
   - Set Method to `POST` and URL to `https://thirds.ai/v1/pdf`.
   - Configure Authentication to `Generic Credential Type` -> `Header Auth` (requires a header named `Authorization` with value `Bearer YOUR_KEY`).
   - Add a header parameter `Idempotency-Key` with value `=cert-{{ $json.row_number }}-{{ $json.email }}`.
   - Set Body to JSON mode and paste:
     ```json
     ={
       "template_id": "tpl_PASTE_YOUR_TEMPLATE_ID",
       "data": {
         "issuer": "Your organisation",
         "learner": {{ JSON.stringify($json.learner) }},
         "course": {{ JSON.stringify($json.course) }},
         "date": {{ JSON.stringify($json.date) }}
       }
     }
     ```
   - Connect `New learner row` output to `Make certificate PDF`.
3. **Create the Status Evaluation IF Node:**
   - Add an **If** node named `PDF ready?`.
   - Set condition: Left Value `={{ $json.status }}` equals `succeeded`.
   - Connect `Make certificate PDF` output to `PDF ready?`.
4. **Create the Polling and Delay Loop Nodes:**
   - Add a **Wait** node named `Wait 3s` (unit: seconds, amount: 3).
   - Add an **HTTP Request** node named `Check PDF status` (Method: `GET`, URL: `=https://thirds.ai/v1/pdf/{{ $json.id }}`, Authentication: `Header Auth`).
   - Add an **If** node named `Still rendering?` (Combinator: `or`, conditions: `$json.status` equals `queued` or `$json.status` equals `running`).
   - Add a **Stop and Error** node named `Stop: PDF failed` with expression message `={{ 'PDF ' + $json.status + ': ' + JSON.stringify($json.error) }}`.
   - Wire connections:
     - `PDF ready?` (false branch) $\rightarrow$ `Still rendering?`
     - `Still rendering?` (true branch) $\rightarrow$ `Wait 3s`
     - `Wait 3s` $\rightarrow$ `Check PDF status`
     - `Check PDF status` $\rightarrow$ `PDF ready?`
     - `Still rendering?` (false branch) $\rightarrow$ `Stop: PDF failed`
5. **Create the File Download and Distribution Nodes:**
   - Add an **HTTP Request** node named `Download PDF` (Method: `GET`, URL: `=https://thirds.ai{{ $json.download.url }}`, Response format: `file`).
   - Add a **Gmail** node named `Email certificate` (Authentication: Google OAuth2).
     - Set Send To to `={{ $('New learner row').item.json.email }}`
     - Set Subject to `=Your certificate for {{ $('New learner row').item.json.course }}`
     - Set Message to `=Hi {{ $('New learner row').item.json.learner }},\n\nWell done on finishing the course. Your certificate is attached.`
     - Enable Options $\rightarrow$ Attachments UI $\rightarrow$ Binary Property: `data`.
   - Wire connections:
     - `PDF ready?` (true branch) $\rightarrow$ `Download PDF`
     - `Download PDF` $\rightarrow$ `Email certificate`

---

### 5. General Notes & Resources

| Note Content | Context or Link |
| :--- | :--- |
| Implementation Guide | [thirds.ai n8n Integration Guide](https://thirds.ai/integrations/n8n?utm_source=n8n&utm_medium=community&utm_campaign=own-content&utm_content=n8n-certificate-template) |
| Template Gallery | [Portrait Course Certificate Template](https://thirds.ai/gallery/completion-certificate?utm_source=n8n&utm_medium=community&utm_campaign=own-content&utm_content=n8n-certificate-template) |