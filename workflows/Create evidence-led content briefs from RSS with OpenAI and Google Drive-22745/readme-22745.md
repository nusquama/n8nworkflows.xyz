Create evidence-led content briefs from RSS with OpenAI and Google Drive

https://n8nworkflows.xyz/workflows/create-evidence-led-content-briefs-from-rss-with-openai-and-google-drive-22745


# Create evidence-led content briefs from RSS with OpenAI and Google Drive

### 1. Workflow Overview

The **Create Evidence-Led Content Briefs with RSS + Google Drive + AI** workflow automates the ingestion, analysis, scoring, and approval routing of fresh business signals from RSS feeds. Its primary purpose is to filter out duplicate industry angles, generate factual structured content briefs via OpenAI, apply deterministic policy safety rules, and request human sign-off via Gmail before logging outcomes to Google Drive and notifying a Telegram channel.

The execution logic is structured into the following functional blocks:
- **1.1 Input Reception & Normalization:** Ingests raw RSS items, normalizes payload fields, and generates a unique state fingerprint.
- **1.2 State Verification:** Queries Google Drive to check if an identical signal fingerprint has already been processed or actioned.
- **1.3 AI Analysis & Deterministic Scoring:** Leverages OpenAI LLM models to analyze the signal text and applies code-based business rules to determine priority tiers and policy safety flags.
- **1.4 Approval Routing & Notification:** Structures action assets, sends an interactive approval email via Gmail (using a send-and-wait flow), and routes approved items to Google Drive and Telegram.
- **1.5 Audit & Escalation:** Waits for external consistency, writes completion audit records to Google Drive, and handles fallback escalations via Gmail.

---

### 2. Block-by-Block Analysis

---

#### Block 1.1: Input Reception & Normalization
**Overview:** This block pulls raw business signals from a target RSS feed endpoint, standardizes the payload structure, and computes a unique content fingerprint to prevent duplicate processing.

**Nodes Involved:**
- `Receive Business Signal` (`n8n-nodes-base.rssFeedRead`)
- `Normalise Input` (`n8n-nodes-base.set`)
- `Create State Fingerprint` (`n8n-nodes-base.code`)

**Node Details:**

- **Receive Business Signal**
  - *Type & Role:* RSS Feed Read node acting as the workflow trigger.
  - *Configuration:* Reads items from `YOUR_TRIGGER_PATH`. Configured with `onError: continueRegularOutput`, `retryOnFail: true`, `maxTries: 3`, and `waitBetweenTries: 2000`ms.
  - *Inputs / Outputs:* Inputs: None (Trigger). Outputs: Connects to `Normalise Input`.
  - *Edge Cases:* Network timeouts or invalid RSS endpoints. Retries up to 3 times before continuing regular output.

- **Normalise Input**
  - *Type & Role:* Set node used to extract and standardize fields from incoming JSON payloads.
  - *Configuration:* Assigns `source_id` (`={{ $json.id || $json.event || $now }}`) and `source_text` (`={{ JSON.stringify($json) }}`).
  - *Inputs / Outputs:* Inputs: `Receive Business Signal`. Outputs: Connects to `Create State Fingerprint`.
  - *Edge Cases:* Missing payload attributes handled via fallback expressions (`$now`).

- **Create State Fingerprint**
  - *Type & Role:* Code node (JavaScript) to generate a unique text fingerprint.
  - *Configuration:* Combines `source_id` and `source_text` with a pipe (`|`), converts to lowercase, and slices the string to a maximum of 240 characters.
  - *Inputs / Outputs:* Inputs: `Normalise Input`. Outputs: Connects to `Load Previous State`.
  - *Edge Cases:* Empty or null strings in source properties.

---

#### Block 1.2: State Verification
**Overview:** Queries external storage to verify whether the incoming signal has already been evaluated or actioned.

**Nodes Involved:**
- `Load Previous State` (`n8n-nodes-base.googleDrive`)
- `Already Actioned?` (`n8n-nodes-base.if`)

**Node Details:**

- **Load Previous State**
  - *Type & Role:* Google Drive integration node used to search existing records.
  - *Configuration:* Operation set to `search` with query parameter `={{ $json.fingerprint }}`. Configured with error handling (`continueRegularOutput`, `maxTries: 3`).
  - *Credentials:* `googleDriveOAuth2Api` (“Google Drive account”).
  - *Inputs / Outputs:* Inputs: `Create State Fingerprint`. Outputs: Connects to `Already Actioned?`.
  - *Edge Cases:* API authentication failures or rate limits (mitigated by 3 retry attempts).

- **Already Actioned?**
  - *Type & Role:* IF condition node.
  - *Configuration:* Checks if `$json.id` exists (`operator: exists`).
  - *Inputs / Outputs:* Inputs: `Load Previous State`. Outputs: Connects to `AI Business Analysis`.
  - *Edge Cases:* Unmatched search results routing logic.

---

#### Block 1.3: AI Analysis & Deterministic Scoring
**Overview:** Sends the business signal text to OpenAI to generate a structured analysis, then applies rule-based scoring to assign priority tiers and policy safety flags.

**Nodes Involved:**
- `AI Business Analysis` (`@n8n/n8n-nodes-langchain.chainLlm`)
- `OpenAI Chat Model` (`@n8n/n8n-nodes-langchain.openAiChatModel`)
- `Apply Deterministic Rules` (`n8n-nodes-base.code`)
- `Policy Safe?` (`n8n-nodes-base.if`)

**Node Details:**

- **AI Business Analysis**
  - *Type & Role:* Advanced AI LangChain Chain LLM node for text analysis.
  - *Configuration:* Input text mapped to `={{ $json.source_text }}` with prompt: *"Return factual structured analysis only. Do not invent facts."*
  - *Inputs / Outputs:* Inputs: `Already Actioned?` (main data), `OpenAI Chat Model` (AI model binding). Outputs: Connects to `Apply Deterministic Rules`.
  - *Edge Cases:* Malformed LLM outputs or API quota limits.

- **OpenAI Chat Model**
  - *Type & Role:* LangChain sub-node providing the underlying language model configuration.
  - *Configuration:* Model set to `gpt-4o-mini` with `temperature: 0.2`. Error handling configured with retries (`maxTries: 3`).
  - *Credentials:* `openAiApi` (“OpenAI account”).
  - *Inputs / Outputs:* Inputs: None. Outputs: Connects via `ai_languageModel` to `AI Business Analysis`.

- **Apply Deterministic Rules**
  - *Type & Role:* Code node (JavaScript) for rule-based scoring and tier assignment.
  - *Configuration:* Calculates score (defaults to 50 if missing), assigns `PRIORITY` (score >= 80), `REVIEW` (score >= 50), or `STANDARD` (< 50), and evaluates `policy_safe` (score >= 35).
  - *Inputs / Outputs:* Inputs: `AI Business Analysis`. Outputs: Connects to `Policy Safe?`.

- **Policy Safe?**
  - *Type & Role:* IF condition node.
  - *Configuration:* Evaluates whether `$json.policy_safe` equals `true`.
  - *Inputs / Outputs:* Inputs: `Apply Deterministic Rules`. Outputs: Connects to `Shape Action Record`.

---

#### Block 1.4: Approval Routing & Notification
**Overview:** Prepares action payloads, aggregates decision data, requests manual approval via Gmail, and triggers downstream notifications if approved.

**Nodes Involved:**
- `Shape Action Record` (`n8n-nodes-base.set`)
- `Split Action Assets` (`n8n-nodes-base.splitOut`)
- `Create Decision Digest` (`n8n-nodes-base.aggregate`)
- `Send Approval Request` (`n8n-nodes-base.gmail`)
- `Approved?` (`n8n-nodes-base.if`)
- `Write Approved Record` (`n8n-nodes-base.googleDrive`)
- `Send Team Notification` (`n8n-nodes-base.telegram`)

**Node Details:**

- **Shape Action Record**
  - *Type & Role:* Set node to format the database record schema.
  - *Configuration:* Assigns `fingerprint`, `tier`, `summary` (with fallback to `source_text`), and sets `status` to `awaiting_approval`.
  - *Inputs / Outputs:* Inputs: `Policy Safe?`. Outputs: Connects to `Split Action Assets`.

- **Split Action Assets**
  - *Type & Role:* Split Out node to separate action items.
  - *Configuration:* Field to split out set to `summary`.
  - *Inputs / Outputs:* Inputs: `Shape Action Record`. Outputs: Connects to `Create Decision Digest`.

- **Create Decision Digest**
  - *Type & Role:* Aggregate node to compile item data.
  - *Configuration:* Aggregation mode set to `aggregateAllItemData`.
  - *Inputs / Outputs:* Inputs: `Split Action Assets`. Outputs: Connects to `Send Approval Request`.

- **Send Approval Request**
  - *Type & Role:* Gmail integration node using an interactive approval pattern.
  - *Configuration:* Operation set to `sendAndWait`. Sends email to `YOUR_APPROVER_EMAIL` with subject `Approval: {{$json.tier}} business action`.
  - *Credentials:* `gmailOAuth2` (“Gmail account”).
  - *Inputs / Outputs:* Inputs: `Create Decision Digest`. Outputs: Connects to `Approved?`.
  - *Edge Cases:* Approver timeout or email delivery failure.

- **Approved?**
  - *Type & Role:* IF condition node.
  - *Configuration:* Checks if `$json.approved` equals `true`.
  - *Inputs / Outputs:* Inputs: `Send Approval Request`. Outputs: Connects to `Write Approved Record`.

- **Write Approved Record**
  - *Type & Role:* Google Drive integration node to create system records.
  - *Configuration:* Resource set to `record`, operation set to `create`.
  - *Credentials:* `googleDriveOAuth2Api` (“Google Drive account”).
  - *Inputs / Outputs:* Inputs: `Approved?`. Outputs: Connects to `Send Team Notification`.

- **Send Team Notification**
  - *Type & Role:* Telegram integration node for team alerts.
  - *Configuration:* Operation set to `send`. Message text: `={{ $json.tier + ": " + $json.summary }}` targeted to `YOUR_CHANNEL_OR_RECIPIENT`.
  - *Credentials:* `telegramApi` (“Telegram account”).
  - *Inputs / Outputs:* Inputs: `Write Approved Record`. Outputs: Connects to `Wait for External Consistency`.

---

#### Block 1.5: Audit & Escalation
**Overview:** Ensures database consistency, records completion audits in Google Drive, and sends escalation notices for rejected or failed actions.

**Nodes Involved:**
- `Wait for External Consistency` (`n8n-nodes-base.wait`)
- `Shape Completion Audit` (`n8n-nodes-base.set`)
- `Write Completion Audit` (`n8n-nodes-base.googleDrive`)
- `Escalate Rejected or Failed` (`n8n-nodes-base.gmail`)

**Node Details:**

- **Wait for External Consistency**
  - *Type & Role:* Wait node to introduce a short processing delay.
  - *Configuration:* Amount set to `2` seconds.
  - *Inputs / Outputs:* Inputs: `Send Team Notification`. Outputs: Connects to `Shape Completion Audit`.

- **Shape Completion Audit**
  - *Type & Role:* Set node to prepare audit log metadata.
  - *Configuration:* Assigns `status` to `completed` and `completed_at` to `={{ $now }}`.
  - *Inputs / Outputs:* Inputs: `Wait for External Consistency`. Outputs: Connects to `Write Completion Audit`.

- **Write Completion Audit**
  - *Type & Role:* Google Drive integration node to persist audit records.
  - *Configuration:* Resource set to `record`, operation set to `create`.
  - *Credentials:* `googleDriveOAuth2Api` (“Google Drive account”).
  - *Inputs / Outputs:* Inputs: `Shape Completion Audit`. Outputs: Connects to `Escalate Rejected or Failed`.

- **Escalate Rejected or Failed**
  - *Type & Role:* Gmail integration node for fallback notifications.
  - *Configuration:* Operation set to `send`. Sends email to `YOUR_APPROVER_EMAIL` with subject `Review required: business workflow action`.
  - *Credentials:* `gmailOAuth2` (“Gmail account”).
  - *Inputs / Outputs:* Inputs: `Write Completion Audit`. Outputs: None (Workflow terminal node).

---

### 3. Summary Table

| Node Name | Node Type | Functional Role | Input Node(s) | Output Node(s) | Sticky Note |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Workflow Details | `n8n-nodes-base.stickyNote` | Documentation note | None | None | <b>Workflow Details</b><br/>Compares fresh industry signals, rejects duplicate angles, and delivers approved source-linked content briefs. Who it is for: Content marketers, agencies, founders, and SEO teams. Tools: RSS, Google Drive, OpenAI, Telegram. Business outcome: faster, safer, auditable execution. |
| Setup Guide | `n8n-nodes-base.stickyNote` | Documentation note | None | None | <b>Setup Guide</b><br/>1. Connect the named credentials. 2. Replace YOUR_TRIGGER_PATH, YOUR_APPROVER_EMAIL, and channel placeholders. 3. Configure target database IDs. 4. Run a test event before activating. |
| Customisation | `n8n-nodes-base.stickyNote` | Documentation note | None | None | <b>Customisation</b><br/>Adjust the AI prompt, deterministic thresholds, approval recipient, notification message, and system-of-record fields to match your policies. |
| Additional Information | `n8n-nodes-base.stickyNote` | Documentation note | None | None | <b>Additional Information</b><br/>External API nodes retry three times. Inspect the execution log if a call fails. Unverified offline parameter shapes: system-of-record search/create operations. Swapnil AI Labs - swapnil.mandloi7@gmail.com - swapnilailabs.netlify.app |
| Receive Business Signal | `n8n-nodes-base.rssFeedRead` | RSS Trigger | None | Normalise Input | <b>Receive Business Signal</b><br/>A documented business step that keeps the data controlled, explainable, and ready for the next decision. |
| Normalise Input | `n8n-nodes-base.set` | Data Normalization | Receive Business Signal | Create State Fingerprint | <b>Normalise Input</b><br/>A documented business step that keeps the data controlled, explainable, and ready for the next decision. |
| Create State Fingerprint | `n8n-nodes-base.code` | Fingerprint Generation | Normalise Input | Load Previous State | <b>Create State Fingerprint</b><br/>A documented business step that keeps the data controlled, explainable, and ready for the next decision. |
| Load Previous State | `n8n-nodes-base.googleDrive` | Database Search | Create State Fingerprint | Already Actioned? | <b>Load Previous State</b><br/>A documented business step that keeps the data controlled, explainable, and ready for the next decision. |
| Already Actioned? | `n8n-nodes-base.if` | Condition Check | Load Previous State | AI Business Analysis | <b>Already Actioned?</b><br/>A documented business step that keeps the data controlled, explainable, and ready for the next decision. |
| AI Business Analysis | `@n8n/n8n-nodes-langchain.chainLlm` | LLM Chain Analysis | Already Actioned?, OpenAI Chat Model | Apply Deterministic Rules | <b>AI Business Analysis</b><br/>A documented business step that keeps the data controlled, explainable, and ready for the next decision. |
| OpenAI Chat Model | `@n8n/n8n-nodes-langchain.openAiChatModel` | LLM Model Provider | None | AI Business Analysis | <b>OpenAI Chat Model</b><br/>A documented business step that keeps the data controlled, explainable, and ready for the next decision. |
| Apply Deterministic Rules | `n8n-nodes-base.code` | Rule Scoring | AI Business Analysis | Policy Safe? | <b>Apply Deterministic Rules</b><br/>A documented business step that keeps the data controlled, explainable, and ready for the next decision. |
| Policy Safe? | `n8n-nodes-base.if` | Policy Condition Check | Apply Deterministic Rules | Shape Action Record | <b>Policy Safe?</b><br/>A documented business step that keeps the data controlled, explainable, and ready for the next decision. |
| Shape Action Record | `n8n-nodes-base.set` | Record Formatting | Policy Safe? | Split Action Assets | <b>Shape Action Record</b><br/>A documented business step that keeps the data controlled, explainable, and ready for the next decision. |
| Split Action Assets | `n8n-nodes-base.splitOut` | Asset Splitting | Shape Action Record | Create Decision Digest | <b>Split Action Assets</b><br/>A documented business step that keeps the data controlled, explainable, and ready for the next decision. |
| Create Decision Digest | `n8n-nodes-base.aggregate` | Data Aggregation | Split Action Assets | Send Approval Request | <b>Create Decision Digest</b><br/>A documented business step that keeps the data controlled, explainable, and ready for the next decision. |
| Send Approval Request | `n8n-nodes-base.gmail` | Interactive Approval | Create Decision Digest | Approved? | <b>Send Approval Request</b><br/>A documented business step that keeps the data controlled, explainable, and ready for the next decision. |
| Approved? | `n8n-nodes-base.if` | Approval Condition | Send Approval Request | Write Approved Record | <b>Approved?</b><br/>A documented business step that keeps the data controlled, explainable, and ready for the next decision. |
| Write Approved Record | `n8n-nodes-base.googleDrive` | Database Creation | Approved? | Send Team Notification | <b>Write Approved Record</b><br/>A documented business step that keeps the data controlled, explainable, and ready for the next decision. |
| Send Team Notification | `n8n-nodes-base.telegram` | Team Alert | Write Approved Record | Wait for External Consistency | <b>Send Team Notification</b><br/>A documented business step that keeps the data controlled, explainable, and ready for the next decision. |
| Wait for External Consistency | `n8n-nodes-base.wait` | Processing Delay | Send Team Notification | Shape Completion Audit | <b>Wait for External Consistency</b><br/>A documented business step that keeps the data controlled, explainable, and ready for the next decision. |
| Shape Completion Audit | `n8n-nodes-base.set` | Audit Formatting | Wait for External Consistency | Write Completion Audit | <b>Shape Completion Audit</b><br/>A documented business step that keeps the data controlled, explainable, and ready for the next decision. |
| Write Completion Audit | `n8n-nodes-base.googleDrive` | Audit Record Creation | Shape Completion Audit | Escalate Rejected or Failed | <b>Write Completion Audit</b><br/>A documented business step that keeps the data controlled, explainable, and ready for the next decision. |
| Escalate Rejected or Failed | `n8n-nodes-base.gmail` | Escalation Email | Write Completion Audit | None | <b>Escalate Rejected or Failed</b><br/>A documented business step that keeps the data controlled, explainable, and ready for the next decision. |

---

### 4. Reproducing the Workflow from Scratch

Follow this step-by-step procedure to rebuild the workflow in n8n manually:

1. **Create the RSS Trigger Node:**
   - Add an **RSS Feed Read** node named `Receive Business Signal`.
   - Set Path to `YOUR_TRIGGER_PATH`.
   - Enable retry settings: `retryOnFail: true`, `maxTries: 3`, `waitBetweenTries: 2000`ms, and set error handling to `continueRegularOutput`.

2. **Normalize the Payload:**
   - Add a **Set** node named `Normalise Input`.
   - Configure string assignments: `source_id` = `={{ $json.id || $json.event || $now }}` and `source_text` = `={{ JSON.stringify($json) }}`.
   - Connect `Receive Business Signal` to `Normalise Input`.

3. **Generate State Fingerprint:**
   - Add a **Code** node named `Create State Fingerprint`.
   - Insert JavaScript code: 
     ```javascript
     const j = $json; 
     return [{json: {...j, fingerprint: [j.source_id, j.source_text].join("|").toLowerCase().slice(0, 240)}}];
     ```
   - Connect `Normalise Input` to `Create State Fingerprint`.

4. **Verify Previous State in Google Drive:**
   - Add a **Google Drive** node named `Load Previous State`.
   - Set Operation to `search` with Query `={{ $json.fingerprint }}`. Configure error handling and retries.
   - Attach Google Drive OAuth2 credentials (`googleDriveOAuth2Api`).
   - Connect `Create State Fingerprint` to `Load Previous State`.

5. **Check Existing State:**
   - Add an **IF** node named `Already Actioned?`.
   - Set condition: Left Value `={{ $json.id }}` exists.
   - Connect `Load Previous State` to `Already Actioned?`.

6. **Configure OpenAI Language Model and LLM Chain:**
   - Add an **OpenAI Chat Model** node named `OpenAI Chat Model`. Set Model to `gpt-4o-mini`, Temperature to `0.2`, and configure OpenAI API credentials (`openAiApi`).
   - Add an **Advanced AI (Chain LLM)** node named `AI Business Analysis`. Set Prompt to *"Return factual structured analysis only. Do not invent facts."* and input text to `={{ $json.source_text }}`.
   - Connect `OpenAI Chat Model` output (`ai_languageModel`) to `AI Business Analysis`, and `Already Actioned?` output to `AI Business Analysis`.

7. **Apply Deterministic Scoring Rules:**
   - Add a **Code** node named `Apply Deterministic Rules`.
   - Insert JavaScript code:
     ```javascript
     const j = $json; 
     const score = Number(j.score || j.confidence || 50); 
     const tier = score >= 80 ? "PRIORITY" : score >= 50 ? "REVIEW" : "STANDARD"; 
     return [{json: {...j, score, tier, policy_safe: score >= 35}}];
     ```
   - Connect `AI Business Analysis` to `Apply Deterministic Rules`.

8. **Evaluate Policy Safety:**
   - Add an **IF** node named `Policy Safe?`.
   - Set condition: Left Value `={{ $json.policy_safe }}` equals boolean `true`.
   - Connect `Apply Deterministic Rules` to `Policy Safe?`.

9. **Shape Action Record:**
   - Add a **Set** node named `Shape Action Record`.
   - Assign fields: `fingerprint` (`={{ $json.fingerprint }}`), `tier` (`={{ $json.tier }}`), `summary` (`={{ $json.summary || $json.source_text }}`), and `status` (`awaiting_approval`).
   - Connect `Policy Safe?` to `Shape Action Record`.

10. **Split and Aggregate Action Assets:**
    - Add a **Split Out** node named `Split Action Assets` with field to split out set to `summary`. Connect `Shape Action Record` here.
    - Add an **Aggregate** node named `Create Decision Digest` set to `aggregateAllItemData`. Connect `Split Action Assets` to `Create Decision Digest`.

11. **Configure Approval Routing via Gmail:**
    - Add a **Gmail** node named `Send Approval Request`.
    - Set Operation to `sendAndWait`, Recipient to `YOUR_APPROVER_EMAIL`, Subject to `Approval: {{$json.tier}} business action`, and Message to `Review the recommendation and approve or reject.`. Attach Gmail OAuth2 credentials (`gmailOAuth2`).
    - Connect `Create Decision Digest` to `Send Approval Request`.

12. **Handle Approval Outcome:**
    - Add an **IF** node named `Approved?`. Set condition: Left Value `={{ $json.approved }}` equals boolean `true`. Connect `Send Approval Request` here.
    - Add a **Google Drive** node named `Write Approved Record` (Resource: `record`, Operation: `create`, with `googleDriveOAuth2Api` credentials). Connect `Approved?` here.
    - Add a **Telegram** node named `Send Team Notification`. Set Operation to `send`, Channel ID to `YOUR_CHANNEL_OR_RECIPIENT`, and Text to `={{ $json.tier + ": " + $json.summary }}`. Attach Telegram credentials (`telegramApi`). Connect `Write Approved Record` here.

13. **Finalize Audit and Escalation:**
    - Add a **Wait** node named `Wait for External Consistency` with amount `2` seconds. Connect `Send Team Notification` here.
    - Add a **Set** node named `Shape Completion Audit`. Assign `status` = `completed` and `completed_at` = `={{ $now }}`. Connect `Wait for External Consistency` here.
    - Add a **Google Drive** node named `Write Completion Audit` (Resource: `record`, Operation: `create`, with `googleDriveOAuth2Api` credentials). Connect `Shape Completion Audit` here.
    - Add a **Gmail** node named `Escalate Rejected or Failed`. Set Operation to `send`, Recipient to `YOUR_APPROVER_EMAIL`, Subject to `Review required: business workflow action`, and Message to `An action needs manual review. Check the system-of-record audit.`. Attach Gmail credentials (`gmailOAuth2`). Connect `Write Completion Audit` here to complete the workflow.

---

### 5. General Notes & Resources

| Note Content | Context or Link |
| :--- | :--- |
| Swapnil AI Labs - Creator Credit | swapnil.mandloi7@gmail.com - [swapnilailabs.netlify.app](https://swapnilailabs.netlify.app) |