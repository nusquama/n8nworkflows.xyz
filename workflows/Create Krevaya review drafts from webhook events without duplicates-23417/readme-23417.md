Create Krevaya review drafts from webhook events without duplicates

https://n8nworkflows.xyz/workflows/create-krevaya-review-drafts-from-webhook-events-without-duplicates-23417


# Create Krevaya review drafts from webhook events without duplicates

### 1. Workflow Overview

This workflow is designed to receive authenticated webhook events from a CRM, CMS, or internal application and generate one Krevaya "draft for review" per requested social platform. It guarantees idempotent execution using an **Idempotency-Key**, preventing duplicate drafts if the same event is submitted multiple times.

The logical flow is grouped into the following blocks:
- **1.1 Input Reception & Configuration:** Receives the secure webhook POST request, applies local workflow settings (brand name, allowed platforms), and prepares the execution context.
- **1.2 Validation & Brand Resolution:** Inspects the incoming payload fields against rigorous validation rules, rejects malformed requests with an HTTP 422 error, and queries the Krevaya Automation API to resolve the target brand identifier.
- **1.3 Draft Generation & Idempotency:** Constructs individual per-platform payloads combined with a stable idempotency key, then submits them to the Krevaya Automation API.
- **1.4 Response & Error Handling:** Aggregates platform outcomes, maps them to appropriate HTTP status codes (201, 200, 422, 503, or 502), returns a comprehensive JSON status report to the caller, and handles critical workflow configuration errors.

---

### 2. Block-by-Block Analysis

#### 2.1 Input Reception & Configuration
This block securely captures the incoming HTTP POST request, enforces header-based authentication, and initializes the operational parameters required for validation and platform routing.

- **Receive content event**
  - **Type and Technical Role:** `n8n-nodes-base.webhook` (Version 2). Acts as the primary workflow entry point, listening for inbound HTTP POST requests.
  - **Configuration Choices:** Uses a relative webhook path (`krevaya-content-event`), enforces `POST` requests, responds via a downstream response node, and mandates header-based authentication (`headerAuth`).
  - **Key Expressions or Variables:** None (relies on inbound HTTP headers and body).
  - **Input and Output Connections:** Input: External HTTP caller. Output: Triggers *Set workflow configuration*.
  - **Version-Specific Requirements:** Requires n8n v2+ webhook routing.
  - **Edge Cases / Potential Failures:** Unauthorized requests missing the correct header secret will fail authentication at the webhook layer before triggering nodes.

- **Set workflow configuration**
  - **Type and Technical Role:** `n8n-nodes-base.set` (Version 3.4). Establishes environment and routing constants for the execution.
  - **Configuration Choices:** Sets string assignments for `brand` (`REPLACE_WITH_BRAND_NAME_OR_ID`), `allowed_platforms` (`linkedin, facebook, instagram`), and `default_platforms` (`linkedin`).
  - **Key Expressions or Variables:** Static string values.
  - **Input and Output Connections:** Input: *Receive content event*. Output: *Validate event*.
  - **Edge Cases / Potential Failures:** Leaving `brand` set to the default placeholder string will trigger an upstream validation error during brand resolution.

---

#### 2.2 Validation & Brand Resolution
This block validates the structure and contents of the incoming JSON payload, ensures platforms adhere to allowed parameters, checks for syntax conformity, and retrieves the target brand ID from the Krevaya API.

- **Validate event**
  - **Type and Technical Role:** `n8n-nodes-base.code` (Version 2). Executes a custom JavaScript validation routine checking payloads, allowed types, character limits, and platform slugs.
  - **Configuration Choices:** Configured with `onError: continueErrorOutput` to route invalid events to an error branch.
  - **Key Expressions or Variables:** Reads from `$('Set workflow configuration')` and `$('Receive content event')`.
  - **Input and Output Connections:** Input: *Set workflow configuration*. Output 0: *Is the event valid?* (Success). Output 1: *Report configuration problem* (via error routing).
  - **Edge Cases / Potential Failures:** Throws an error if `allowed_platforms` is misconfigured or encounters payload schemas failing validation (resulting in an HTTP 422 response).

- **Is the event valid?**
  - **Type and Technical Role:** `n8n-nodes-base.if` (Version 2.2). Evaluates whether the validation code block passed the payload without integrity issues.
  - **Configuration Choices:** Strict boolean evaluation of `{{ $json.valid }}`.
  - **Key Expressions or Variables:** `{{ $json.valid }}`
  - **Input and Output Connections:** Input: *Validate event*. Output 0: *Find Krevaya brand*. Output 1: *Reject invalid event*.

- **Reject invalid event**
  - **Type and Technical Role:** `n8n-nodes-base.respondToWebhook` (Version 1.1). Responds immediately to the caller when the payload fails validation.
  - **Configuration Choices:** Sets response code to `422`, adds `Cache-Control: no-store` header, and responds with a JSON payload containing identified problems.
  - **Key Expressions or Variables:** `{{ JSON.stringify({ outcome: 'invalid_event', event_id: $json.event_id, problems: $json.problems }) }}`
  - **Input and Output Connections:** Input: *Is the event valid?* (False branch). Output: None (Terminal node).

- **Find Krevaya brand**
  - **Type and Technical Role:** `n8n-nodes-base.httpRequest` (Version 4.2). Queries the Krevaya API to list available brands associated with the API key.
  - **Configuration Choices:** Calls `https://api.krevaya.com/v1/automation/brands` via generic Header Authentication (`httpHeaderAuth`), executed once with a 30-second timeout. Configured with `onError: continueErrorOutput`.
  - **Key Expressions or Variables:** None.
  - **Input and Output Connections:** Input: *Is the event valid?* (True branch). Output 0: *Build draft requests*. Output 1: *Report configuration problem* (Error branch).
  - **Edge Cases / Potential Failures:** Invalid API keys, expired credentials, or network timeouts will route to configuration error handlers.

---

#### 2.3 Draft Generation & Idempotency
This block maps validated content elements to individual target platforms, constructs deterministic idempotency keys, and submits draft creation requests to the Krevaya API.

- **Build draft requests**
  - **Type and Technical Role:** `n8n-nodes-base.code` (Version 2). Matches the configured brand name/ID against fetched brands and constructs an array of platform-specific draft requests.
  - **Configuration Choices:** Configured with `onError: continueErrorOutput`.
  - **Key Expressions or Variables:** References `$('Set workflow configuration')`, `$('Validate event')`, and API brand list inputs.
  - **Input and Output Connections:** Input: *Find Krevaya brand*. Output 0: *Create review draft*. Output 1: *Report configuration problem*.
  - **Edge Cases / Potential Failures:** Throws errors if zero or multiple brand matches are found, routing execution to the configuration error handler.

- **Create review draft**
  - **Type and Technical Role:** `n8n-nodes-base.httpRequest` (Version 4.2). Sends a POST request to create review drafts in Krevaya.
  - **Configuration Choices:** Calls `https://api.krevaya.com/v1/automation/drafts` using JSON body serialization, generic Header Authentication (`httpHeaderAuth`), and passes a custom `Idempotency-Key` header. Configured to never error (`neverError: true`, `fullResponse: true`).
  - **Key Expressions or Variables:** 
    - Body: `={{ JSON.stringify($json.request) }}`
    - Header `Idempotency-Key`: `={{ $json.idempotency_key }}`
  - **Input and Output Connections:** Input: *Build draft requests*. Output: *Summarize outcomes*.
  - **Edge Cases / Potential Failures:** Handled gracefully via HTTP status code inspection in the subsequent summary node.

---

#### 2.4 Response & Error Handling
This block evaluates API responses across all target platforms, normalizes outcome states, determines overarching HTTP response codes, and handles configuration or system alerts.

- **Summarize outcomes**
  - **Type and Technical Role:** `n8n-nodes-base.code` (Version 2). Aggregates all Krevaya API responses, analyzes HTTP statuses and idempotency replay headers, and compiles a comprehensive status report.
  - **Configuration Choices:** JavaScript map/reduce logic to evaluate success, rate limits, server errors, and rejection details.
  - **Key Expressions or Variables:** Evaluates incoming HTTP status codes, headers (`retry-after`, `idempotency-replayed`), and error details.
  - **Input and Output Connections:** Input: *Create review draft*. Output: *Respond with outcome*.

- **Respond with outcome**
  - **Type and Technical Role:** `n8n-nodes-base.respondToWebhook` (Version 1.1). Returns the final aggregated JSON report and HTTP status code to the webhook caller.
  - **Configuration Choices:** Sets dynamic response code based on summary evaluation and adds a `Cache-Control: no-store` header.
  - **Key Expressions or Variables:**
    - Response Code: `={{ $json.http_status }}`
    - Response Body: `={{ JSON.stringify($json.response) }}`
  - **Input and Output Connections:** Input: *Summarize outcomes*. Output: None (Terminal node).

- **Report configuration problem**
  - **Type and Technical Role:** `n8n-nodes-base.respondToWebhook` (Version 1.1). Responds to the webhook caller when unrecoverable configuration or authentication errors occur.
  - **Configuration Choices:** Returns HTTP status `502` with a `Cache-Control: no-store` header and an administrator alert message.
  - **Key Expressions or Variables:** Static JSON response string.
  - **Input and Output Connections:** Input: Error outputs from *Validate event*, *Find Krevaya brand*, or *Build draft requests*. Output: *Fail with configuration problem*.

- **Fail with configuration problem**
  - **Type and Technical Role:** `n8n-nodes-base.stopAndError` (Version 1). Forcefully halts workflow execution with an error message to alert monitoring and error-handling workflows.
  - **Configuration Choices:** Custom error message expression parsing.
  - **Key Expressions or Variables:** `={{ typeof $json.error === 'string' ? $json.error : ($json.error?.message || $json.message || 'Check the Krevaya credential and Set workflow configuration.') }}`
  - **Input and Output Connections:** Input: *Report configuration problem*. Output: None (Terminal workflow termination).

---

### 3. Summary Table

| Node Name | Node Type | Functional Role | Input Node(s) | Output Node(s) | Sticky Note |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Overview** | `n8n-nodes-base.stickyNote` | Documentation placeholder for workflow overview, setup, and customization notes. | None | None | ## Create Krevaya review drafts from a webhook, without duplicates<br><br>### How it works<br>Your CMS, CRM or internal tool sends a content event, and this workflow creates one Krevaya draft per platform. Each draft waits in the Krevaya review queue for a person. Nothing is scheduled or published here.<br><br>1. The webhook accepts an authenticated JSON event and checks it. An invalid event gets a 422 that lists every problem.<br>2. Each platform gets a draft with an Idempotency-Key built from the event ID, revision, brand and platform, so a repeated event returns the original drafts.<br>3. The caller gets a result per platform: 201 or 200 when accepted, 422 when rejected, 503 when it is safe to retry. A key or settings problem answers 502 and fails the execution, so an n8n error workflow can alert you.<br><br>### Setup<br>1. In Krevaya, open **Settings → API keys & MCP** and create a key with the **Drafts for review** preset (paid plan).<br>2. Create a **Header Auth** credential: name `X-API-Key`, value your key. If it offers **Allowed HTTP Request Domains**, allow only `api.krevaya.com`. Select it on both Krevaya nodes.<br>3. Create a second Header Auth credential with a long random secret and select it on the webhook. Your source app sends that header.<br>4. In **Set workflow configuration**, enter your brand name or ID and your platforms.<br>5. Keep the brand on **Review** in **Settings → Publishing**. **Auto** approves drafts without a person.<br><br>### Customization<br>Change the accepted fields in **Validate event**. Increase `revision` when the content of an event changes. Tested with n8n 2.48.7. |
| **Receive and validate** | `n8n-nodes-base.stickyNote` | Documentation placeholder grouping the input reception and validation block. | None | None | ## Receive and validate<br>The webhook requires your secret header. The event must name an `event_id` and a `body`. Platforms must be on your allowed list. Nothing reaches Krevaya until the event passes. |
| **Create drafts** | `n8n-nodes-base.stickyNote` | Documentation placeholder grouping brand resolution and draft creation. | None | None | ## Create review drafts<br>Finds your brand, then creates one draft per platform. The Idempotency-Key makes a repeated event return the drafts it already created. |
| **Respond** | `n8n-nodes-base.stickyNote` | Documentation placeholder grouping response formatting and error handling. | None | None | ## Tell the caller what happened<br>Every platform gets an outcome, and the overall HTTP status tells the sender whether to fix the event or retry it unchanged. Configuration problems answer 502 and fail the run. |
| **Receive content event** | `n8n-nodes-base.webhook` | Receives inbound POST requests secured by header auth. | External HTTP Caller | Set workflow configuration | |
| **Set workflow configuration** | `n8n-nodes-base.set` | Assigns core configuration parameters (brand, platforms). | Receive content event | Validate event | |
| **Validate event** | `n8n-nodes-base.code` | Validates payload parameters against strict schema rules. | Set workflow configuration | Is the event valid? (Main)<br>Report configuration problem (Error) | |
| **Is the event valid?** | `n8n-nodes-base.if` | Routes execution based on payload validation status. | Validate event | Find Krevaya brand (True)<br>Reject invalid event (False) | |
| **Find Krevaya brand** | `n8n-nodes-base.httpRequest` | Fetches available brands from Krevaya API. | Is the event valid? | Build draft requests (Main)<br>Report configuration problem (Error) | |
| **Build draft requests** | `n8n-nodes-base.code` | Matches brand and constructs per-platform payloads with idempotency keys. | Find Krevaya brand | Create review draft (Main)<br>Report configuration problem (Error) | |
| **Create review draft** | `n8n-nodes-base.httpRequest` | Submits draft creation request to Krevaya API. | Build draft requests | Summarize outcomes | |
| **Summarize outcomes** | `n8n-nodes-base.code` | Normalizes platform outcomes and determines HTTP response status. | Create review draft | Respond with outcome | |
| **Respond with outcome** | `n8n-nodes-base.respondToWebhook` | Returns success or error report to the webhook caller. | Summarize outcomes | None | |
| **Report configuration problem** | `n8n-nodes-base.respondToWebhook` | Sends a 502 response when configuration or credentials fail. | Validate event / Find Krevaya brand / Build draft requests | Fail with configuration problem | |
| **Fail with configuration problem** | `n8n-nodes-base.stopAndError` | Halts execution with an error message to alert monitoring workflows. | Report configuration problem | None | |
| **Reject invalid event** | `n8n-nodes-base.respondToWebhook` | Returns a 422 error response detailing payload validation errors. | Is the event valid? | None | |

---

### 4. Reproducing the Workflow from Scratch

1. **Create the Webhook Node:**
   - Add a **Webhook** node named `Receive content event`.
   - Set **HTTP Method** to `POST`, **Path** to `krevaya-content-event`, and **Authentication** to `Header Auth`.
2. **Create Configuration & Validation Nodes:**
   - Add a **Set** node named `Set workflow configuration`. Add string assignments for `brand` (`REPLACE_WITH_BRAND_NAME_OR_ID`), `allowed_platforms` (`linkedin, facebook, instagram`), and `default_platforms` (`linkedin`). Connect `Receive content event` to it.
   - Add a **Code** node named `Validate event`. Paste the provided JavaScript validation logic. Set **On Error** to `Continue Using Error Output`. Connect `Set workflow configuration` to it.
   - Add an **If** node named `Is the event valid?`. Configure a condition checking if `{{ $json.valid }}` is true. Connect `Validate event`'s main output here.
3. **Create Brand Resolution & Request Builder Nodes:**
   - Add an **HTTP Request** node named `Find Krevaya brand`. Set **Method** to `GET`, **URL** to `https://api.krevaya.com/v1/automation/brands`, **Authentication** to `Header Auth` (using your Krevaya API key), and **Execute Once** to enabled. Set **On Error** to `Continue Using Error Output`. Connect `Is the event valid?` (True branch) to it.
   - Add a **Code** node named `Build draft requests`. Paste the provided brand-matching and idempotency-key generation logic. Set **On Error** to `Continue Using Error Output`. Connect `Find Krevaya brand`'s main output to it.
4. **Create Krevaya API Submission & Summarization Nodes:**
   - Add an **HTTP Request** node named `Create review draft`. Set **Method** to `POST`, **URL** to `https://api.krevaya.com/v1/automation/drafts`, **Authentication** to `Header Auth` (Krevaya API key), specify body as **JSON**, set body expression to `={{ JSON.stringify($json.request) }}`, add header `Idempotency-Key` with value `={{ $json.idempotency_key }}`, and under options configure response to never error with full response output enabled. Connect `Build draft requests` to it.
   - Add a **Code** node named `Summarize outcomes`. Paste the outcome summarization JavaScript logic. Connect `Create review draft` to it.
5. **Create Response & Error Handling Nodes:**
   - Add a **Respond to Webhook** node named `Respond with outcome`. Configure response code as `={{ $json.http_status }}`, response body as `={{ JSON.stringify($json.response) }}`, and add header `Cache-Control: no-store`. Connect `Summarize outcomes` to it.
   - Add a **Respond to Webhook** node named `Reject invalid event`. Set response code to `422`, response body to return validation problems JSON, and add header `Cache-Control: no-store`. Connect `Is the event valid?` (False branch) to it.
   - Add a **Respond to Webhook** node named `Report configuration problem`. Set response code to `502`, response body to return workflow error JSON, and add header `Cache-Control: no-store`. Connect error outputs from `Validate event`, `Find Krevaya brand`, and `Build draft requests` to it.
   - Add a **Stop and Error** node named `Fail with configuration problem`. Set error message expression to `={{ typeof $json.error === 'string' ? $json.error : ($json.error?.message || $json.message || 'Check the Krevaya credential and Set workflow configuration.') }}`. Connect `Report configuration problem` to it.
6. **Configure Credentials:**
   - Create a Header Auth credential named with header name `X-API-Key` containing your Krevaya API key (restricted to `api.krevaya.com` if supported) and select it on `Find Krevaya brand` and `Create review draft`.
   - Create a second Header Auth credential with a secure random secret and select it on `Receive content event`.

---

### 5. General Notes & Resources

| Note Content | Context or Link |
| :--- | :--- |
| Krevaya API Documentation & Key Generation | Open Krevaya **Settings → API keys & MCP** and create a key using the **Drafts for review** preset on a paid plan. |
| Brand Publishing Settings | Ensure your Krevaya brand's publishing settings keep drafts in review (auto-approval disabled) so items wait for manual approval. |
| Tested n8n Environment | Tested and verified compatible with n8n version 2.48.7. |