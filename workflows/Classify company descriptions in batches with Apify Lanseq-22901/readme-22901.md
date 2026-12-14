Classify company descriptions in batches with Apify Lanseq

https://n8nworkflows.xyz/workflows/classify-company-descriptions-in-batches-with-apify-lanseq-22901


# Classify company descriptions in batches with Apify Lanseq

### 1. Workflow Overview

This workflow is designed to classify existing company descriptions in batches using the Lanseq Apify Actor, ensuring data integrity, budget enforcement, and robust error handling. It targets business scenarios where large sets of company records need categorical tagging (e.g., lead segmentation) using custom user-defined labels without relying on local LLM infrastructure.

The workflow logic is categorized into four distinct functional blocks:
- **1.1 Input Reception & Planning:** Initializes synthetic records, sets classification parameters, enforces strict structural validations (ID uniqueness, byte limits, budget constraints), and chunks input records into batches of up to 20 items.
- **1.2 Execution & State Initialization:** Prepares the current batch payload and submits it exactly once to the Apify Lanseq Actor via an HTTP POST request, safely recording the returned run and dataset identifiers.
- **1.3 Status Polling Loop:** Periodically checks the remote run status every 10 seconds until a terminal state (`SUCCEEDED`, `FAILED`, `TIMED-OUT`, `ABORTED`) is reached or a 5-minute deadline expires.
- **1.4 Reconciliation & Reporting:** Reads the resulting dataset items from Apify, joins them back to the original input IDs, validates structural correctness, decides whether to process subsequent batches, and compiles a comprehensive final report.

---

### 2. Block-by-Block Analysis

#### 2.1 Input Reception & Planning
- **Overview:** Initializes the workflow inputs, budget parameters, and classification labels, then validates and chunks the dataset into manageable segments for batch processing.
- **Nodes Involved:** 
  - `Manual start`
  - `Input and budget`
  - `Validate and plan`
- **Node Details:**
  - **Manual start**
    - *Type and Technical Role:* `n8n-nodes-base.manualTrigger` (v1) — Serves as the manual entry point to trigger the workflow execution.
    - *Configuration Choices:* Default configuration.
    - *Key Expressions or Variables:* None.
    - *Input/Output Connections:* Output connects to `Input and budget`.
    - *Version-specific Requirements:* v1.
    - *Edge Cases/Failure Types:* None.
  - **Input and budget**
    - *Type and Technical Role:* `n8n-nodes-base.code` (v2) — JavaScript execution node that provides the raw data structure, including execution opt-ins, version markers, budget limits, labels, and company records.
    - *Configuration Choices:* Runs once for all items using a custom JavaScript code block containing synthetic sample data.
    - *Key Expressions or Variables:* Returns a JSON object with properties `executeModelCalls`, `build`, `perRunCapUsd`, `totalCapUsd`, `labels`, `fields`, and `records`.
    - *Input/Output Connections:* Input from `Manual start`; output connects to `Validate and plan`.
    - *Version-specific Requirements:* v2.
    - *Edge Cases/Failure Types:* Providing invalid data formats or failing to set `executeModelCalls` to `true` will trigger validation exceptions downstream.
  - **Validate and plan**
    - *Type and Technical Role:* `n8n-nodes-base.code` (v2) — JavaScript execution node that performs strict pre-flight validation (e.g., checking ID uniqueness, byte sizes, budget constraints) and divides records into chunks of 20 items.
    - *Configuration Choices:* Runs once for all items with pure adapter logic.
    - *Key Expressions or Variables:* Evaluates `$input.first().json`.
    - *Input/Output Connections:* Input from `Input and budget`; output connects to `Current batch`.
    - *Version-specific Requirements:* v2.
    - *Edge Cases/Failure Types:* Throws explicit error codes if validation fails (e.g., `EXECUTION_DISABLED`, `RECORD_LIMIT_1_TO_1000`, `DUPLICATE_ID`, `INVALID_BUDGET`).

#### 2.2 Execution & State Initialization
- **Overview:** Extracts the active batch from the execution plan and submits it to Apify via an HTTP POST request, capturing the run state and identifiers.
- **Nodes Involved:**
  - `Current batch`
  - `Start Actor once`
  - `Remember run`
- **Node Details:**
  - **Current batch**
    - *Type and Technical Role:* `n8n-nodes-base.code` (v2) — Extracts and forwards the current batch state from the planning object.
    - *Configuration Choices:* Runs once for all items.
    - *Key Expressions or Variables:* Uses `$input.first().json`.
    - *Input/Output Connections:* Input from `Validate and plan`; output connects to `Start Actor once`.
    - *Version-specific Requirements:* v2.
    - *Edge Cases/Failure Types:* Payload corruption if upstream state is invalid.
  - **Start Actor once**
    - *Type and Technical Role:* `n8n-nodes-base.httpRequest` (v4.2) — Makes an HTTP POST request to the Apify API to initiate a run of the Lanseq Actor.
    - *Configuration Choices:* Uses generic HTTP Header Authentication, JSON body input (`={{ $json.input }}`), and query parameters for build version, memory, timeout, restart policy, and cost caps. Configured with `onError: stopWorkflow` and `retryOnFail: false`.
    - *Key Expressions or Variables:* 
      - URL: `https://api.apify.com/v2/acts/naa8BJzWLGzmD1dQP/runs`
      - Body: `={{ $json.input }}`
      - Query Parameters: `build`, `memory` (128), `timeout` (180), `restartOnError` (false), `maxTotalChargeUsd` (`={{ $json.perRunCapUsd }}`)
    - *Input/Output Connections:* Input from `Current batch`; output connects to `Remember run`.
    - *Version-specific Requirements:* v4.2.
    - *Edge Cases/Failure Types:* Network timeouts (75s limit), authentication errors, or HTTP 4xx/5xx responses. Transport failures will halt the workflow to prevent accidental duplicate charged runs.
  - **Remember run**
    - *Type and Technical Role:* `n8n-nodes-base.code` (v2) — JavaScript execution node that parses the response from the Apify Actor initiation and registers the `runId`, `datasetId`, and polling deadline.
    - *Configuration Choices:* Runs once for all items.
    - *Key Expressions or Variables:* References `$("Current batch").item.json` and `$input.first().json`.
    - *Input/Output Connections:* Input from `Start Actor once`; output connects to `Poll context`.
    - *Version-specific Requirements:* v2.
    - *Edge Cases/Failure Types:* Throws `RUN_RESPONSE_INVALID` if the Apify response payload lacks valid run or dataset IDs.

#### 2.3 Status Polling Loop
- **Overview:** Periodically queries the remote Apify run status until it hits a terminal state or times out, using a delay loop to avoid excessive request rates.
- **Nodes Involved:**
  - `Poll context`
  - `Read run`
  - `Inspect run`
  - `Run terminal`
  - `Wait 10 seconds`
- **Node Details:**
  - **Poll context**
    - *Type and Technical Role:* `n8n-nodes-base.code` (v2) — Passes the current polling state context forward.
    - *Configuration Choices:* Runs once for all items.
    - *Key Expressions or Variables:* Uses `$input.first().json`.
    - *Input/Output Connections:* Input from `Remember run` (and `Wait 10 seconds`); output connects to `Read run`.
    - *Version-specific Requirements:* v2.
    - *Edge Cases/Failure Types:* State loss if context is unlinked.
  - **Read run**
    - *Type and Technical Role:* `n8n-nodes-base.httpRequest` (v4.2) — Performs an HTTP GET request to check the status of the ongoing Apify actor run.
    - *Configuration Choices:* Uses generic HTTP Header Authentication, 75-second timeout, and disables follow redirects and automatic retries.
    - *Key Expressions or Variables:* 
      - URL: `={{ 'https://api.apify.com/v2/actor-runs/' + $json.runId }}`
    - *Input/Output Connections:* Input from `Poll context`; output connects to `Inspect run`.
    - *Version-specific Requirements:* v4.2.
    - *Edge Cases/Failure Types:* API rate limits, network drops, or invalid run IDs.
  - **Inspect run**
    - *Type and Technical Role:* `n8n-nodes-base.code` (v2) — Evaluates the retrieved run status against terminal states and polling deadlines.
    - *Configuration Choices:* Runs once for all items.
    - *Key Expressions or Variables:* References `$("Poll context").item.json` and `$input.first().json`.
    - *Input/Output Connections:* Input from `Read run`; output connects to `Run terminal`.
    - *Version-specific Requirements:* v2.
    - *Edge Cases/Failure Types:* Throws `POLL_DEADLINE` if execution exceeds the 5-minute timeout window without reaching a terminal status.
  - **Run terminal**
    - *Type and Technical Role:* `n8n-nodes-base.if` (v2.2) — Conditional branch evaluating whether the actor run has reached a terminal status.
    - *Configuration Choices:* Evaluates `={{ $json.terminal }}` as a strict boolean condition.
    - *Key Expressions or Variables:* `={{ $json.terminal }}`
    - *Input/Output Connections:* Input from `Inspect run`; true output connects to `Read results`, false output connects to `Wait 10 seconds`.
    - *Version-specific Requirements:* v2.2.
    - *Edge Cases/Failure Types:* None.
  - **Wait 10 seconds**
    - *Type and Technical Role:* `n8n-nodes-base.wait` (v1.1) — Pauses execution for 10 seconds before re-checking the actor run status.
    - *Configuration Choices:* Configured to wait for 10 seconds.
    - *Key Expressions or Variables:* None.
    - *Input/Output Connections:* Input from false branch of `Run terminal`; output loops back to `Poll context`.
    - *Version-specific Requirements:* v1.1.
    - *Edge Cases/Failure Types:* None.

#### 2.4 Reconciliation & Reporting
- **Overview:** Retrieves dataset items from completed Apify runs, validates and reconciles record IDs, determines if additional batches should be processed, and outputs a final report.
- **Nodes Involved:**
  - `Read results`
  - `Reconcile batch`
  - `Continue batches`
  - `Final report`
- **Node Details:**
  - **Read results**
    - *Type and Technical Role:* `n8n-nodes-base.httpRequest` (v4.2) — Fetches the JSON dataset items produced by the completed Apify run.
    - *Configuration Choices:* Uses generic HTTP Header Authentication and query parameters specifying JSON format, clean data, and record limits.
    - *Key Expressions or Variables:* 
      - URL: `={{ 'https://api.apify.com/v2/datasets/' + $json.datasetId + '/items' }}`
      - Query Parameters: `format=json`, `clean=false`, `limit=21`
    - *Input/Output Connections:* Input from true branch of `Run terminal`; output connects to `Reconcile batch`.
    - *Version-specific Requirements:* v4.2.
    - *Edge Cases/Failure Types:* Large dataset timeouts or malformed dataset responses.
  - **Reconcile batch**
    - *Type and Technical Role:* `n8n-nodes-base.code` (v2) — Reconciles received dataset rows against the expected input items, checking for missing outputs, duplicate IDs, or unexpected results.
    - *Configuration Choices:* Runs once for all items using custom JavaScript.
    - *Key Expressions or Variables:* References `$("Inspect run").item.json` and `$input.first().json`.
    - *Input/Output Connections:* Input from `Read results`; output connects to `Continue batches`.
    - *Version-specific Requirements:* v2.
    - *Edge Cases/Failure Types:* Throws `NONTERMINAL_DATASET_READ` or `DATASET_NOT_ARRAY` if data integrity checks fail.
  - **Continue batches**
    - *Type and Technical Role:* `n8n-nodes-base.if` (v2.2) — Determines whether there are remaining record chunks to process.
    - *Configuration Choices:* Evaluates `={{ $json.canContinue }}` as a strict boolean.
    - *Key Expressions or Variables:* `={{ $json.canContinue }}`
    - *Input/Output Connections:* Input from `Reconcile batch`; true branch loops back to `Current batch`, false branch connects to `Final report`.
    - *Version-specific Requirements:* v2.2.
    - *Edge Cases/Failure Types:* None.
  - **Final report**
    - *Type and Technical Role:* `n8n-nodes-base.code` (v2) — Aggregates all batch reports, identifies unsubmitted records, and formats the definitive execution status summary.
    - *Configuration Choices:* Runs once for all items.
    - *Key Expressions or Variables:* References `$input.first().json`.
    - *Input/Output Connections:* Input from false branch of `Continue batches`; terminal node of the workflow.
    - *Version-specific Requirements:* v2.2.
    - *Edge Cases/Failure Types:* None.

---

### 3. Summary Table

| Node Name | Node Type | Functional Role | Input Node(s) | Output Node(s) | Sticky Note |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `Manual start` | `n8n-nodes-base.manualTrigger` | Triggers the workflow execution manually. | None | `Input and budget` | # Classify company descriptions with Apify... |
| `Input and budget` | `n8n-nodes-base.code` | Provides initial records, labels, and budget configurations. | `Manual start` | `Validate and plan` | # Classify company descriptions with Apify... |
| `Validate and plan` | `n8n-nodes-base.code` | Validates constraints and chunks records into batches of 20. | `Input and budget` | `Current batch` | ## 1. Prepare the batch plan... |
| `Current batch` | `n8n-nodes-base.code` | Prepares the current batch payload for submission. | `Validate and plan` | `Start Actor once` | ## 1. Prepare the batch plan... |
| `Start Actor once` | `n8n-nodes-base.httpRequest` | Submits the current batch to the Apify Lanseq Actor. | `Current batch` | `Remember run` | ## 2. Create one Actor run... |
| `Remember run` | `n8n-nodes-base.code` | Captures run ID, dataset ID, and sets polling deadline. | `Start Actor once` | `Poll context` | ## 2. Create one Actor run... |
| `Poll context` | `n8n-nodes-base.code` | Maintains context during status polling. | `Remember run`, `Wait 10 seconds` | `Read run` | ## 3. Poll without restarting... |
| `Read run` | `n8n-nodes-base.httpRequest` | Checks the remote status of the Apify Actor run. | `Poll context` | `Inspect run` | ## 3. Poll without restarting... |
| `Inspect run` | `n8n-nodes-base.code` | Evaluates run status and enforces polling deadlines. | `Read run` | `Run terminal` | ## 3. Poll without restarting... |
| `Run terminal` | `n8n-nodes-base.if` | Branches based on whether the run has reached a terminal state. | `Inspect run` | `Read results`, `Wait 10 seconds` | ## 3. Poll without restarting... |
| `Wait 10 seconds` | `n8n-nodes-base.wait` | Pauses execution for 10 seconds between status checks. | `Run terminal` | `Poll context` | ## 3. Poll without restarting... |
| `Read results` | `n8n-nodes-base.httpRequest` | Retrieves dataset items from the completed Apify run. | `Run terminal` | `Reconcile batch` | ## 4. Inspect the final report... |
| `Reconcile batch` | `n8n-nodes-base.code` | Reconciles dataset rows against input records and validates structure. | `Read results` | `Continue batches` | ## 4. Inspect the final report... |
| `Continue batches` | `n8n-nodes-base.if` | Decides whether to process the next batch or finish. | `Reconcile batch` | `Current batch`, `Final report` | ## 4. Inspect the final report... |
| `Final report` | `n8n-nodes-base.code` | Compiles results and generates the final execution summary report. | `Continue batches` | None | ## 4. Inspect the final report... |

---

### 4. Reproducing the Workflow from Scratch

Follow these step-by-step instructions to rebuild the workflow in n8n:

1. **Create the Entry Point:**
   - Add a **Manual Trigger** node (`n8n-nodes-base.manualTrigger`). Name it `Manual start`.

2. **Add Input and Budget Data:**
   - Create a **Code** node (`n8n-nodes-base.code`) named `Input and budget`.
   - Set mode to *Run Once for All Items*.
   - Populate the JavaScript code to return a JSON array containing your configuration (`executeModelCalls`, `build`, `perRunCapUsd`, `totalCapUsd`, `labels`, `fields`, and `records`). Connect `Manual start` to this node.

3. **Add Validation and Planning Logic:**
   - Create a **Code** node named `Validate and plan`.
   - Insert the pure adapter JavaScript logic to validate payload limits, check budgets, and chunk records into groups of 20. Connect `Input and budget` to `Validate and plan`.

4. **Prepare Batch Execution:**
   - Create a **Code** node named `Current batch` to pass the active chunk data. Connect `Validate and plan` to `Current batch`.

5. **Configure Actor Initiation (HTTP Request):**
   - Create an **HTTP Request** node (`n8n-nodes-base.httpRequest`) named `Start Actor once`.
   - Configure Authentication: Select **Generic Credential Type** -> **HTTP Header Auth** (requires a pre-configured Apify token credential).
   - Method: `POST`
   - URL: `https://api.apify.com/v2/acts/naa8BJzWLGzmD1dQP/runs`
   - Specify Body: `JSON`, Body Expression: `={{ $json.input }}`
   - Query Parameters:
     - `build`: `={{ $json.build }}`
     - `memory`: `128`
     - `timeout`: `180`
     - `restartOnError`: `false`
     - `maxTotalChargeUsd`: `={{ $json.perRunCapUsd }}`
   - Node Options: Set timeout to `75000ms`, disable follow redirects, enable full response format. Set Error Handling (`onError`) to *Stop Workflow* and disable retries. Connect `Current batch` to `Start Actor once`.

6. **Capture Run State:**
   - Create a **Code** node named `Remember run` to extract `runId` and `datasetId` from the HTTP response and establish a 5-minute polling deadline. Connect `Start Actor once` to `Remember run`.

7. **Build the Polling Loop:**
   - Create a **Code** node named `Poll context`. Connect `Remember run` to it.
   - Create an **HTTP Request** node named `Read run`:
     - Method: `GET`
     - URL: `={{ 'https://api.apify.com/v2/actor-runs/' + $json.runId }}`
     - Authentication: Generic HTTP Header Auth. Timeout: `75000ms`.
     - Connect `Poll context` to `Read run`.
   - Create a **Code** node named `Inspect run` to process the run status response. Connect `Read run` to `Inspect run`.
   - Create an **If** node (`n8n-nodes-base.if`) named `Run terminal`:
     - Condition: `={{ $json.terminal }}` equals `true`.
     - Connect `Inspect run` to `Run terminal`.
   - Create a **Wait** node (`n8n-nodes-base.wait`) named `Wait 10 seconds`:
     - Unit: `Seconds`, Amount: `10`.
     - Connect the `false` output of `Run terminal` to `Wait 10 seconds`, and loop its output back to `Poll context`.

8. **Reconcile Results and Manage Batch Iteration:**
   - From the `true` output of `Run terminal`, connect to an **HTTP Request** node named `Read results`:
     - Method: `GET`
     - URL: `={{ 'https://api.apify.com/v2/datasets/' + $json.datasetId + '/items' }}`
     - Query Parameters: `format=json`, `clean=false`, `limit=21`
     - Authentication: Generic HTTP Header Auth.
   - Create a **Code** node named `Reconcile batch` to cross-reference dataset items with input IDs. Connect `Read results` to `Reconcile batch`.
   - Create an **If** node named `Continue batches`:
     - Condition: `={{ $json.canContinue }}` equals `true`.
     - Connect `Reconcile batch` to `Continue batches`.
   - Connect the `true` branch of `Continue batches` back to `Current batch` to process the next chunk.
   - Connect the `false` branch to a final **Code** node named `Final report` which generates the summary report.

---

### 5. General Notes & Resources

| Note Content | Context or Link |
| :--- | :--- |
| Setup and recovery guide | [GitHub Repository Guide](https://github.com/CHYYX/Bridge-ai/blob/lanseq-apify-n8n-20261115/examples/apify-company-classification/README.md) |
| Apify Actor details | [Apify Actor page](https://apify.com/everlasting_circlet/my-actor) |