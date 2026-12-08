Orchestrate multi-system secret rotation for AWS, GitHub, databases and SaaS

https://n8nworkflows.xyz/workflows/orchestrate-multi-system-secret-rotation-for-aws--github--databases-and-saas-22925


# Orchestrate multi-system secret rotation for AWS, GitHub, databases and SaaS

### 1. Workflow Overview

This workflow automates the multi-system secret rotation lifecycle across AWS, GitHub, databases, and SaaS applications. Designed with a strict zero-secret-in-payload security model, callers only supply infrastructure references (such as secret IDs, repository names, and key identifiers) rather than raw secret values. It orchestrates a secure "create-propagate-verify-revoke/rollback" rotation path while enforcing environment concurrency locks, dependency-aware topological planning, human approval gates for production runs, audit logging, and global error handling.

The workflow logic is partitioned into five distinct functional blocks:

- **1.1 Intake, Validation & Locking:** Receives execution inputs via Webhook or Schedule Trigger, validates tokens, checks schemas and forbidden keys, enforces environment governance rules, acquires a TTL-based environment concurrency lock, and issues an immediate asynchronous `202 Accepted` response.
- **1.2 Plan & Human Approval Gate:** Builds an ordered, dependency-aware rotation plan using topological sorting (Kahn's algorithm) with priority tie-breakers, and enforces a mandatory human approval gate (with a 60-minute timeout) for non-dry-run production executions.
- **3. Execute Rotation Loop:** Iterates through targets one-by-one, routes systems via a Switch node, handles dry-run simulations, and executes the sequence of creating a new credential, waiting for propagation, updating consumer systems, verifying functionality, and conditionally revoking the old credential or rolling back the new one.
- **4. Audit, Escalate & Notify:** Aggregates individual target results into a final rotation report, releases the environment concurrency lock, posts the immutable record to an external audit endpoint, pages on-call services if failures occur, and transmits notifications to target channels (Slack, Teams, Email, PagerDuty).
- **5. Global Error Safety Net:** Acts as an execution safety net triggered by the n8n Error Trigger to capture unexpected runtime failures, format alerts, and dispatch emergency notifications.

---

### 2. Block-by-Block Analysis

#### 2.1 Intake, Validation & Locking
- **Overview:** Receives rotation inputs from manual webhooks or scheduled jobs, runs strict authorization and security checks, guards against accidental transmission of secret values, manages environment concurrency locks, and provides rapid acknowledgment back to callers.
- **Nodes Involved:** 
  - `Webhook - Rotation Request`
  - `Schedule Trigger - Weekly Rotation`
  - `Code - Scheduled Rotation Policy`
  - `Code - Validate & Normalize`
  - `IF - Request Valid?`
  - `Code - Build Invalid Response`
  - `Respond - Invalid Request`
  - `Code - Acquire Rotation Lock`
  - `IF - Lock Acquired?`
  - `Respond - Rotation Locked`
  - `Respond - Accepted (202)`

- **Node Details:**
  - **Webhook - Rotation Request**
    - *Type and technical role:* `n8n-nodes-base.webhook` (Webhook trigger)
    - *Configuration choices:* Listens for incoming `POST` requests on path `secret-rotate` using response mode `responseNode`.
    - *Key expressions or variables used:* None (entry point).
    - *Input and output connections:* Input: None; Output: `Code - Validate & Normalize`.
    - *Edge cases or potential failure types:* Rejections due to incorrect HTTP methods, unparseable payloads, or network timeouts before the workflow initializes.
  - **Schedule Trigger - Weekly Rotation**
    - *Type and technical role:* `n8n-nodes-base.scheduleTrigger` (Cron trigger)
    - *Configuration choices:* Configured with a cron expression (`0 2 * * 0`) running every Sunday at 02:00.
    - *Input and output connections:* Input: None; Output: `Code - Scheduled Rotation Policy`.
  - **Code - Scheduled Rotation Policy**
    - *Type and technical role:* `n8n-nodes-base.code` (JavaScript execution)
    - *Configuration choices:* Generates a mock payload structure matching webhook requests for scheduled testing (defaulting to staging dry runs).
    - *Input and output connections:* Input: `Schedule Trigger - Weekly Rotation`; Output: `Code - Validate & Normalize`.
  - **Code - Validate & Normalize**
    - *Type and technical role:* `n8n-nodes-base.code` (JavaScript execution)
    - *Configuration choices:* Central configuration block containing the master `CONFIG` object (tokens, allowed environments, adapters, required fields, forbidden secret keys). Scans incoming requests for token authorization headers (`X-Rotation-Token`), enforces structural type checking, validates dependency arrays, and rejects payloads containing forbidden secret keys.
    - *Key expressions or variables used:* `$input.first().json`
    - *Input and output connections:* Input: `Webhook - Rotation Request` or `Code - Scheduled Rotation Policy`; Output: `IF - Request Valid?`.
    - *Edge cases or potential failure types:* Malformed JSON structures, missing mandatory properties per system type, or unauthorized calls failing token checks.
  - **IF - Request Valid?**
    - *Type and technical role:* `n8n-nodes-base.if` (Conditional branch)
    - *Configuration choices:* Evaluates boolean `{{ $json.valid }}`.
    - *Input and output connections:* Input: `Code - Validate & Normalize`; Output: True -> `Code - Acquire Rotation Lock`, False -> `Code - Build Invalid Response`.
  - **Code - Build Invalid Response**
    - *Type and technical role:* `n8n-nodes-base.code` (JavaScript execution)
    - *Configuration choices:* Formats a structured error payload with an appropriate HTTP status code (400 or 401).
    - *Input and output connections:* Input: `IF - Request Valid?` (false); Output: `Respond - Invalid Request`.
  - **Respond - Invalid Request**
    - *Type and technical role:* `n8n-nodes-base.respondToWebhook` (Webhook response)
    - *Configuration choices:* Returns dynamic status code based on `{{ $json.httpStatus }}` and JSON body `{{ $json.body }}`.
    - *Input and output connections:* Input: `Code - Build Invalid Response`; Output: None (Terminal).
  - **Code - Acquire Rotation Lock**
    - *Type and technical role:* `n8n-nodes-base.code` (JavaScript execution)
    - *Configuration choices:* Utilizes n8n workflow static data (`$getWorkflowStaticData('global')`) to check and set a time-to-live (TTL) concurrency lock per environment. Dry runs bypass lock acquisition.
    - *Key expressions or variables used:* `$getWorkflowStaticData('global')`, `$json.context.environment`, `$json.config.lockTtlMinutes`
    - *Input and output connections:* Input: `IF - Request Valid?` (true); Output: `IF - Lock Acquired?`.
  - **IF - Lock Acquired?**
    - *Type and technical role:* `n8n-nodes-base.if` (Conditional branch)
    - *Configuration choices:* Evaluates `{{ $json.lock.acquired }}`.
    - *Input and output connections:* Input: `Code - Acquire Rotation Lock`; Output: True -> `Respond - Accepted (202)`, False -> `Respond - Rotation Locked`.
  - **Respond - Rotation Locked**
    - *Type and technical role:* `n8n-nodes-base.respondToWebhook` (Webhook response)
    - *Configuration choices:* Responds with HTTP 409 Conflict when an environment lock is already held by another active run.
    - *Key expressions or variables used:* `{{ $json.lock.environment }}`, `{{ $json.lock.heldBy }}`, `{{ $json.context.rotationId }}`
    - *Input and output connections:* Input: `IF - Lock Acquired?` (false); Output: None (Terminal).
  - **Respond - Accepted (202)**
    - *Type and technical role:* `n8n-nodes-base.respondToWebhook` (Webhook response)
    - *Configuration choices:* Returns an immediate HTTP 202 status containing custom response header `X-Rotation-Id` and a processing acknowledgment body.
    - *Key expressions or variables used:* `{{ $json.context.rotationId }}`
    - *Input and output connections:* Input: `IF - Lock Acquired?` (true); Output: `Code - Build Rotation Plan`.

---

#### 2.2 Plan & Human Approval Gate
- **Overview:** Converts normalized targets into an execution graph, enforces dependency-aware topological ordering, and routes production non-dry-run requests through a human approval gate.
- **Nodes Involved:**
  - `Code - Build Rotation Plan`
  - `IF - Approval Required?`
  - `HTTP - Request Approval`
  - `Wait - Human Approval`
  - `IF - Approved?`
  - `Code - Build Rejected Report`

- **Node Details:**
  - **Code - Build Rotation Plan**
    - *Type and technical role:* `n8n-nodes-base.code` (JavaScript execution)
    - *Configuration choices:* Implements Kahn's topological sorting algorithm combined with system priority rules (databases first, then AWS, GitHub, and SaaS) to sequence rotation steps, detecting dependency cycles if present.
    - *Key expressions or variables used:* `$input.first().json`
    - *Input and output connections:* Input: `Respond - Accepted (202)` or `Respond - Rotation Locked`; Output: `IF - Approval Required?`.
    - *Edge cases or potential failure types:* Circular dependencies triggering fallback sorting behavior.
  - **IF - Approval Required?**
    - *Type and technical role:* `n8n-nodes-base.if` (Conditional branch)
    - *Configuration choices:* Evaluates `{{ $json.context.approvalRequired }}`.
    - *Input and output connections:* Input: `Code - Build Rotation Plan`; Output: True -> `HTTP - Request Approval`, False -> `Code - Expand Targets`.
  - **HTTP - Request Approval**
    - *Type and technical role:* `n8n-nodes-base.httpRequest` (HTTP client)
    - *Configuration choices:* Sends a notification payload containing approval and rejection resume URLs generated via `$execution.resumeUrl`. Configured with up to 3 retries and continuation on error (`neverError: true`).
    - *Key expressions or variables used:* `{{ $json.urls.notify }}`, `{{ $execution.resumeUrl + '?decision=approve' }}`, `{{ $execution.resumeUrl + '?decision=reject' }}`
    - *Input and output connections:* Input: `IF - Approval Required?` (true); Output: `Wait - Human Approval`.
    - *Edge cases or potential failure types:* Notification webhook timeouts or delivery failures.
  - **Wait - Human Approval**
    - *Type and technical role:* `n8n-nodes-base.wait` (Workflow pause)
    - *Configuration choices:* Pauses execution waiting for an incoming webhook resume signal, capped with a 60-minute timeout limit after which it releases.
    - *Input and output connections:* Input: `HTTP - Request Approval`; Output: `IF - Approved?`.
    - *Edge cases or potential failure types:* Timeout expiration without user action.
  - **IF - Approved?**
    - *Type and technical role:* `n8n-nodes-base.if` (Conditional branch)
    - *Configuration choices:* Evaluates incoming webhook query parameters (`{{ $json.query?.decision }}`) to check if it equals `approve`.
    - *Input and output connections:* Input: `Wait - Human Approval`; Output: True -> `Code - Expand Targets`, False -> `Code - Build Rejected Report`.
  - **Code - Build Rejected Report**
    - *Type and technical role:* `n8n-nodes-base.code` (JavaScript execution)
    - *Configuration choices:* Constructs an audit-ready rejection summary, releases the environment concurrency lock from global static data, and skips target execution.
    - *Key expressions or variables used:* `$('Code - Build Rotation Plan').first().json`, `$getWorkflowStaticData('global')`
    - *Input and output connections:* Input: `IF - Approved?` (false); Output: `HTTP - Audit Log`.

---

#### 2.3 Execute Rotation Loop
- **Overview:** Expands the rotation plan into individual items, loops through them one target at a time using batch splitting, routes tasks to system-specific parameter adapters, and executes the complete rotation lifecycle (dry-run checks, secret creation, propagation, verification, and conditional revocation or rollback).
- **Nodes Involved:**
  - `Code - Expand Targets`
  - `Loop - Over Targets`
  - `Switch - Route by System`
  - `Set - AWS Params`
  - `Set - GitHub Params`
  - `Set - Database Params`
  - `Set - SaaS Params`
  - `IF - Dry Run?`
  - `Code - Dry Run Result`
  - `HTTP - Create New Credential`
  - `Wait - Propagation Delay`
  - `HTTP - Propagate to Consumers`
  - `HTTP - Verify New Credential`
  - `Code - Evaluate Verification`
  - `IF - Verification Passed?`
  - `HTTP - Revoke Old Credential`
  - `Code - Result Success`
  - `HTTP - Rollback New Credential`
  - `Code - Result Failed`

- **Node Details:**
  - **Code - Expand Targets**
    - *Type and technical role:* `n8n-nodes-base.code` (JavaScript execution)
    - *Configuration choices:* Transforms the plan array into individual items so that target execution failures remain isolated.
    - *Input and output connections:* Input: `IF - Approval Required?` (false) or `IF - Approved?` (true); Output: `Loop - Over Targets`.
  - **Loop - Over Targets**
    - *Type and technical role:* `n8n-nodes-base.splitInBatches` (Batch loop iterator)
    - *Configuration choices:* Configured to process items one at a time.
    - *Input and output connections:* Input: `Code - Expand Targets`, `Code - Result Success`, `Code - Result Failed`, `Code - Dry Run Result`; Output 1 (Loop finished) -> `Code - Build Rotation Report`, Output 2 (Batch item) -> `Switch - Route by System`.
  - **Switch - Route by System**
    - *Type and technical role:* `n8n-nodes-base.switch` (Routing switch)
    - *Configuration choices:* Evaluates `{{ $json.system }}` across four string match rules (`aws`, `github`, `database`, `saas`).
    - *Input and output connections:* Input: `Loop - Over Targets` (Output 2); Outputs route respectively to `Set - AWS Params`, `Set - GitHub Params`, `Set - Database Params`, and `Set - SaaS Params`.
  - **Set - AWS Params**, **Set - GitHub Params**, **Set - Database Params**, **Set - SaaS Params**
    - *Type and technical role:* `n8n-nodes-base.set` (Item list builder / Data mutator)
    - *Configuration choices:* Constructs an `adapterPayload` object tailored to the specific system type (e.g., IAM vs. Secrets Manager for AWS; repositories vs. organization secrets for GitHub; dual-user alternation for databases; token rolls for SaaS).
    - *Key expressions or variables used:* `{{ $json.type }}`, `{{ $json.target }}`
    - *Input and output connections:* Input: Respective branch from `Switch - Route by System`; Output: `IF - Dry Run?`.
  - **IF - Dry Run?**
    - *Type and technical role:* `n8n-nodes-base.if` (Conditional branch)
    - *Configuration choices:* Evaluates boolean `{{ $json.dryRun }}`.
    - *Input and output connections:* Input: Any of the Parameter Set nodes; Output: True -> `Code - Dry Run Result`, False -> `HTTP - Create New Credential`.
  - **Code - Dry Run Result**
    - *Type and technical role:* `n8n-nodes-base.code` (JavaScript execution)
    - *Configuration choices:* Simulates successful rotation steps without executing external API calls.
    - *Input and output connections:* Input: `IF - Dry Run?` (true); Output: `Loop - Over Targets`.
  - **HTTP - Create New Credential**
    - *Type and technical role:* `n8n-nodes-base.httpRequest` (HTTP client)
    - *Configuration choices:* Sends a `POST` request to the system adapter's `rotateUrl` with a dedicated idempotency key header (`X-Idempotency-Key`). Retries up to 3 times with error continuation.
    - *Key expressions or variables used:* `{{ $('IF - Dry Run?').item.json.adapterUrls.rotateUrl }}`, `{{ $('IF - Dry Run?').item.json.rotationId }}`
    - *Input and output connections:* Input: `IF - Dry Run?` (false); Output: `Wait - Propagation Delay`.
    - *Edge cases or potential failure types:* Adapter timeout, HTTP 5xx errors, or invalid authentication.
  - **Wait - Propagation Delay**
    - *Type and technical role:* `n8n-nodes-base.wait` (Delay pause)
    - *Configuration choices:* Pauses execution for 3 seconds to allow secret store replication.
    - *Input and output connections:* Input: `HTTP - Create New Credential`; Output: `HTTP - Propagate to Consumers`.
  - **HTTP - Propagate to Consumers**
    - *Type and technical role:* `n8n-nodes-base.httpRequest` (HTTP client)
    - *Configuration choices:* Updates dependent services and consumer applications with the newly generated secret reference.
    - *Key expressions or variables used:* `{{ $('IF - Dry Run?').item.json.adapterUrls.rotateUrl }}`, `{{ $('IF - Dry Run?').item.json.rotationId }}`
    - *Input and output connections:* Input: `Wait - Propagation Delay`; Output: `HTTP - Verify New Credential`.
  - **HTTP - Verify New Credential**
    - *Type and technical role:* `n8n-nodes-base.httpRequest` (HTTP client)
    - *Configuration choices:* Tests the newly created credential against the system's `verifyUrl` endpoint to guarantee functionality before old credentials are revoked.
    - *Key expressions or variables used:* `{{ $('IF - Dry Run?').item.json.adapterUrls.verifyUrl }}`
    - *Input and output connections:* Input: `HTTP - Propagate to Consumers`; Output: `Code - Evaluate Verification`.
  - **Code - Evaluate Verification**
    - *Type and technical role:* `n8n-nodes-base.code` (JavaScript execution)
    - *Configuration choices:* Aggregates HTTP status codes from creation, propagation, and verification steps, and honors test hooks (`simulateVerifyFailure`) to decide if validation passed.
    - *Input and output connections:* Input: `HTTP - Verify New Credential`; Output: `IF - Verification Passed?`.
  - **IF - Verification Passed?**
    - *Type and technical role:* `n8n-nodes-base.if` (Conditional branch)
    - *Configuration choices:* Evaluates boolean `{{ $json.verified }}`.
    - *Input and output connections:* Input: `Code - Evaluate Verification`; Output: True -> `HTTP - Revoke Old Credential`, False -> `HTTP - Rollback New Credential`.
  - **HTTP - Revoke Old Credential**
    - *Type and technical role:* `n8n-nodes-base.httpRequest` (HTTP client)
    - *Configuration choices:* Revokes the outdated credential now that the new one is verified. Uses idempotency headers and up to 3 retries.
    - *Key expressions or variables used:* `{{ $json.adapterUrls.rotateUrl }}`, `{{ $json.rotationId }}`
    - *Input and output connections:* Input: `IF - Verification Passed?` (true); Output: `Code - Result Success`.
  - **Code - Result Success**
    - *Type and technical role:* `n8n-nodes-base.code` (JavaScript execution)
    - *Configuration choices:* Builds a per-target success record indicating whether revocation completed or requires manual intervention.
    - *Input and output connections:* Input: `HTTP - Revoke Old Credential`; Output: `Loop - Over Targets`.
  - **HTTP - Rollback New Credential**
    - *Type and technical role:* `n8n-nodes-base.httpRequest` (HTTP client)
    - *Configuration choices:* Cleans up unverified new credentials to preserve the active status of original credentials.
    - *Key expressions or variables used:* `{{ $json.adapterUrls.rotateUrl }}`, `{{ $json.rotationId }}`
    - *Input and output connections:* Input: `IF - Verification Passed?` (false); Output: `Code - Result Failed`.
  - **Code - Result Failed**
    - *Type and technical role:* `n8n-nodes-base.code` (JavaScript execution)
    - *Configuration choices:* Assembles a failure record detailing the rollback status and action outcomes.
    - *Input and output connections:* Input: `HTTP - Rollback New Credential`; Output: `Loop - Over Targets`.

---

#### 2.4 Audit, Escalate & Notify
- **Overview:** Aggregates all target results, releases environment concurrency locks, persists compliance audit records, triggers incident escalation if failures occur, and dispatches multi-channel outcome notifications.
- **Nodes Involved:**
  - `Code - Build Rotation Report`
  - `HTTP - Audit Log`
  - `Code - Merge Audit Result`
  - `IF - Any Failures?`
  - `HTTP - Escalate Incident`
  - `HTTP - Notify Channels`

- **Node Details:**
  - **Code - Build Rotation Report**
    - *Type and technical role:* `n8n-nodes-base.code` (JavaScript execution)
    - *Configuration choices:* Compiles all target loop outputs, computes summary statistics, generates actionable recommendations, and releases the environment concurrency lock in workflow static data.
    - *Key expressions or variables used:* `$input.all()`, `$getWorkflowStaticData('global')`
    - *Input and output connections:* Input: `Loop - Over Targets` (Output 1); Output: `HTTP - Audit Log`.
  - **HTTP - Audit Log**
    - *Type and technical role:* `n8n-nodes-base.httpRequest` (HTTP client)
    - *Configuration choices:* Posts the complete rotation audit record to the configured audit logging URL with idempotency headers and a 15-second timeout.
    - *Key expressions or variables used:* `{{ $json.urls.audit }}`, `{{ $json.rotationId }}`
    - *Input and output connections:* Input: `Code - Build Rotation Report` or `Code - Build Rejected Report`; Output: `Code - Merge Audit Result`.
  - **Code - Merge Audit Result**
    - *Type and technical role:* `n8n-nodes-base.code` (JavaScript execution)
    - *Configuration choices:* Merges audit response status codes back into the rotation report context.
    - *Input and output connections:* Input: `HTTP - Audit Log`; Output: `IF - Any Failures?`.
  - **IF - Any Failures?**
    - *Type and technical role:* `n8n-nodes-base.if` (Conditional branch)
    - *Configuration choices:* Evaluates boolean `{{ $json.hasFailures }}`.
    - *Input and output connections:* Input: `Code - Merge Audit Result`; Output: True -> `HTTP - Escalate Incident`, False -> `HTTP - Notify Channels`.
  - **HTTP - Escalate Incident**
    - *Type and technical role:* `n8n-nodes-base.httpRequest` (HTTP client)
    - *Configuration choices:* Pages on-call rotation handlers (e.g., PagerDuty) with failure and pending-revoke details.
    - *Key expressions or variables used:* `{{ $json.urls.escalate }}`, `{{ $json.rotationId }}`
    - *Input and output connections:* Input: `IF - Any Failures?` (true); Output: `HTTP - Notify Channels`.
  - **HTTP - Notify Channels**
    - *Type and technical role:* `n8n-nodes-base.httpRequest` (HTTP client)
    - *Configuration choices:* Transmits final status alerts to communication channels (Slack, Teams, Email) based on configuration settings.
    - *Key expressions or variables used:* `{{ $('Code - Merge Audit Result').item.json.urls.notify }}`
    - *Input and output connections:* Input: `IF - Any Failures?` (false) or `HTTP - Escalate Incident`; Output: None (Terminal).

---

#### 2.5 Global Error Safety Net
- **Overview:** Catches unhandled runtime errors across the workflow, formats a diagnostic alert, and transmits failure notices to an alerting endpoint.
- **Nodes Involved:**
  - `Error Trigger - Workflow Failure`
  - `Code - Build Error Alert`
  - `HTTP - Notify Failure`

- **Node Details:**
  - **Error Trigger - Workflow Failure**
    - *Type and technical role:* `n8n-nodes-base.errorTrigger` (Error handler trigger)
    - *Configuration choices:* Activated globally via n8n workflow settings to catch unexpected crashes.
    - *Input and output connections:* Input: None (Trigger); Output: `Code - Build Error Alert`.
  - **Code - Build Error Alert**
    - *Type and technical role:* `n8n-nodes-base.code` (JavaScript execution)
    - *Configuration choices:* Formats exception data, execution IDs, last executed nodes, and troubleshooting notes into a standardized incident alert payload.
    - *Key expressions or variables used:* `$input.first().json`
    - *Input and output connections:* Input: `Error Trigger - Workflow Failure`; Output: `HTTP - Notify Failure`.
  - **HTTP - Notify Failure**
    - *Type and technical role:* `n8n-nodes-base.httpRequest` (HTTP client)
    - *Configuration choices:* Posts the error alert payload to a designated alerting webhook endpoint.
    - *Input and output connections:* Input: `Code - Build Error Alert`; Output: None (Terminal).

---

### 3. Summary Table

| Node Name | Node Type | Functional Role | Input Node(s) | Output Node(s) | Sticky Note |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Sticky Note - Overview | n8n-nodes-base.stickyNote | Visual documentation and overview | None | None | ## Secret Rotation Orchestrator (Approval Gate • Rollback • Audit)... |
| Sticky Note - Intake | n8n-nodes-base.stickyNote | Visual intake block documentation | None | None | ## 1. Intake, Validation & Locking... |
| Sticky Note - Plan | n8n-nodes-base.stickyNote | Visual planning block documentation | None | None | ## 2. Plan & Human Approval Gate... |
| Sticky Note - Execute | n8n-nodes-base.stickyNote | Visual execution block documentation | None | None | ## 3. Execute Rotation Loop (one target at a time)... |
| Sticky Note - Report | n8n-nodes-base.stickyNote | Visual reporting block documentation | None | None | ## 4. Audit, Escalate & Notify... |
| Sticky Note - Errors | n8n-nodes-base.stickyNote | Visual error handling block documentation | None | None | ## 5. Global Error Safety Net... |
| Webhook - Rotation Request | n8n-nodes-base.webhook | Entry point for CI / manual rotation | None | Code - Validate & Normalize | ## Secret Rotation Orchestrator (Approval Gate • Rollback • Audit)... |
| Schedule Trigger - Weekly Rotation | n8n-nodes-base.scheduleTrigger | Cron entry point for scheduled runs | None | Code - Scheduled Rotation Policy | ## Secret Rotation Orchestrator (Approval Gate • Rollback • Audit)... |
| Code - Scheduled Rotation Policy | n8n-nodes-base.code | Creates request body for scheduled runs | Schedule Trigger - Weekly Rotation | Code - Validate & Normalize | ## Secret Rotation Orchestrator (Approval Gate • Rollback • Audit)... |
| Code - Validate & Normalize | n8n-nodes-base.code | Central config, validation & security guards | Webhook - Rotation Request, Code - Scheduled Rotation Policy | IF - Request Valid? | ## Secret Rotation Orchestrator (Approval Gate • Rollback • Audit)... |
| IF - Request Valid? | n8n-nodes-base.if | Routes valid requests to locking | Code - Validate & Normalize | Code - Acquire Rotation Lock, Code - Build Invalid Response | ## Secret Rotation Orchestrator (Approval Gate • Rollback • Audit)... |
| Code - Build Invalid Response | n8n-nodes-base.code | Builds 400/401 error response payload | IF - Request Valid? | Respond - Invalid Request | ## Secret Rotation Orchestrator (Approval Gate • Rollback • Audit)... |
| Respond - Invalid Request | n8n-nodes-base.respondToWebhook | Returns invalid request response | Code - Build Invalid Response | None | ## Secret Rotation Orchestrator (Approval Gate • Rollback • Audit)... |
| Code - Acquire Rotation Lock | n8n-nodes-base.code | Prevents overlapping environment runs | IF - Request Valid? | IF - Lock Acquired? | ## Secret Rotation Orchestrator (Approval Gate • Rollback • Audit)... |
| IF - Lock Acquired? | n8n-nodes-base.if | Checks if environment lock was acquired | Code - Acquire Rotation Lock | Respond - Accepted (202), Respond - Rotation Locked | ## Secret Rotation Orchestrator (Approval Gate • Rollback • Audit)... |
| Respond - Rotation Locked | n8n-nodes-base.respondToWebhook | Returns 409 conflict when locked | IF - Lock Acquired? | None | ## Secret Rotation Orchestrator (Approval Gate • Rollback • Audit)... |
| Respond - Accepted (202) | n8n-nodes-base.respondToWebhook | Immediate async acknowledgement | IF - Lock Acquired? | Code - Build Rotation Plan | ## Secret Rotation Orchestrator (Approval Gate • Rollback • Audit)... |
| Code - Build Rotation Plan | n8n-nodes-base.code | Topological ordering + risk labelling | Respond - Accepted (202), Respond - Rotation Locked | IF - Approval Required? | ## Secret Rotation Orchestrator (Approval Gate • Rollback • Audit)... |
| IF - Approval Required? | n8n-nodes-base.if | Checks if human approval is needed | Code - Build Rotation Plan | HTTP - Request Approval, Code - Expand Targets | ## Secret Rotation Orchestrator (Approval Gate • Rollback • Audit)... |
| HTTP - Request Approval | n8n-nodes-base.httpRequest | Sends approval/rejection links | IF - Approval Required? | Wait - Human Approval | ## Secret Rotation Orchestrator (Approval Gate • Rollback • Audit)... |
| Wait - Human Approval | n8n-nodes-base.wait | Pauses until human clicks link | HTTP - Request Approval | IF - Approved? | ## Secret Rotation Orchestrator (Approval Gate • Rollback • Audit)... |
| IF - Approved? | n8n-nodes-base.if | Evaluates human decision | Wait - Human Approval | Code - Expand Targets, Code - Build Rejected Report | ## Secret Rotation Orchestrator (Approval Gate • Rollback • Audit)... |
| Code - Build Rejected Report | n8n-nodes-base.code | Audit record for rejected/timed-out runs | IF - Approved? | HTTP - Audit Log | ## Secret Rotation Orchestrator (Approval Gate • Rollback • Audit)... |
| Code - Expand Targets | n8n-nodes-base.code | Prepares items for the target loop | IF - Approval Required?, IF - Approved? | Loop - Over Targets | ## Secret Rotation Orchestrator (Approval Gate • Rollback • Audit)... |
| Loop - Over Targets | n8n-nodes-base.splitInBatches | Processes targets one at a time | Code - Expand Targets, Code - Result Success, Code - Result Failed, Code - Dry Run Result | Code - Build Rotation Report, Switch - Route by System | ## Secret Rotation Orchestrator (Approval Gate • Rollback • Audit)... |
| Switch - Route by System | n8n-nodes-base.switch | Routes target by system type | Loop - Over Targets | Set - AWS Params, Set - GitHub Params, Set - Database Params, Set - SaaS Params | ## Secret Rotation Orchestrator (Approval Gate • Rollback • Audit)... |
| Set - AWS Params | n8n-nodes-base.set | Configures AWS adapter parameters | Switch - Route by System | IF - Dry Run? | ## Secret Rotation Orchestrator (Approval Gate • Rollback • Audit)... |
| Set - GitHub Params | n8n-nodes-base.set | Configures GitHub adapter parameters | Switch - Route by System | IF - Dry Run? | ## Secret Rotation Orchestrator (Approval Gate • Rollback • Audit)... |
| Set - Database Params | n8n-nodes-base.set | Configures Database adapter parameters | Switch - Route by System | IF - Dry Run? | ## Secret Rotation Orchestrator (Approval Gate • Rollback • Audit)... |
| Set - SaaS Params | n8n-nodes-base.set | Configures SaaS adapter parameters | Switch - Route by System | IF - Dry Run? | ## Secret Rotation Orchestrator (Approval Gate • Rollback • Audit)... |
| IF - Dry Run? | n8n-nodes-base.if | Checks if execution is dry run | Set - AWS Params, Set - GitHub Params, Set - Database Params, Set - SaaS Params | Code - Dry Run Result, HTTP - Create New Credential | ## Secret Rotation Orchestrator (Approval Gate • Rollback • Audit)... |
| Code - Dry Run Result | n8n-nodes-base.code | Simulates result without changes | IF - Dry Run? | Loop - Over Targets | ## Secret Rotation Orchestrator (Approval Gate • Rollback • Audit)... |
| HTTP - Create New Credential | n8n-nodes-base.httpRequest | Creates new secret credential | IF - Dry Run? | Wait - Propagation Delay | ## Secret Rotation Orchestrator (Approval Gate • Rollback • Audit)... |
| Wait - Propagation Delay | n8n-nodes-base.wait | Pauses for replication | HTTP - Create New Credential | HTTP - Propagate to Consumers | ## Secret Rotation Orchestrator (Approval Gate • Rollback • Audit)... |
| HTTP - Propagate to Consumers | n8n-nodes-base.httpRequest | Updates dependent consumers | Wait - Propagation Delay | HTTP - Verify New Credential | ## Secret Rotation Orchestrator (Approval Gate • Rollback • Audit)... |
| HTTP - Verify New Credential | n8n-nodes-base.httpRequest | Tests new credential functionality | HTTP - Propagate to Consumers | Code - Evaluate Verification | ## Secret Rotation Orchestrator (Approval Gate • Rollback • Audit)... |
| Code - Evaluate Verification | n8n-nodes-base.code | Evaluates verification step success | HTTP - Verify New Credential | IF - Verification Passed? | ## Secret Rotation Orchestrator (Approval Gate • Rollback • Audit)... |
| IF - Verification Passed? | n8n-nodes-base.if | Gate before revoking old credential | Code - Evaluate Verification | HTTP - Revoke Old Credential, HTTP - Rollback New Credential | ## Secret Rotation Orchestrator (Approval Gate • Rollback • Audit)... |
| HTTP - Revoke Old Credential | n8n-nodes-base.httpRequest | Revokes old credential on success | IF - Verification Passed? | Code - Result Success | ## Secret Rotation Orchestrator (Approval Gate • Rollback • Audit)... |
| Code - Result Success | n8n-nodes-base.code | Builds per-target success record | HTTP - Revoke Old Credential | Loop - Over Targets | ## Secret Rotation Orchestrator (Approval Gate • Rollback • Audit)... |
| HTTP - Rollback New Credential | n8n-nodes-base.httpRequest | Rolls back new credential on failure | IF - Verification Passed? | Code - Result Failed | ## Secret Rotation Orchestrator (Approval Gate • Rollback • Audit)... |
| Code - Result Failed | n8n-nodes-base.code | Builds per-target failure record | HTTP - Rollback New Credential | Loop - Over Targets | ## Secret Rotation Orchestrator (Approval Gate • Rollback • Audit)... |
| Code - Build Rotation Report | n8n-nodes-base.code | Aggregates results and releases lock | Loop - Over Targets | HTTP - Audit Log | ## Secret Rotation Orchestrator (Approval Gate • Rollback • Audit)... |
| HTTP - Audit Log | n8n-nodes-base.httpRequest | Persists compliance audit record | Code - Build Rotation Report, Code - Build Rejected Report | Code - Merge Audit Result | ## Secret Rotation Orchestrator (Approval Gate • Rollback • Audit)... |
| Code - Merge Audit Result | n8n-nodes-base.code | Merges audit status into report | HTTP - Audit Log | IF - Any Failures? | ## Secret Rotation Orchestrator (Approval Gate • Rollback • Audit)... |
| IF - Any Failures? | n8n-nodes-base.if | Checks for rotation failures | Code - Merge Audit Result | HTTP - Escalate Incident, HTTP - Notify Channels | ## Secret Rotation Orchestrator (Approval Gate • Rollback • Audit)... |
| HTTP - Escalate Incident | n8n-nodes-base.httpRequest | Pages on-call for failures | IF - Any Failures? | HTTP - Notify Channels | ## Secret Rotation Orchestrator (Approval Gate • Rollback • Audit)... |
| HTTP - Notify Channels | n8n-nodes-base.httpRequest | Sends Slack/Teams/email notifications | IF - Any Failures?, HTTP - Escalate Incident | None | ## Secret Rotation Orchestrator (Approval Gate • Rollback • Audit)... |
| Error Trigger - Workflow Failure | n8n-nodes-base.errorTrigger | Catches unexpected crashes | None | Code - Build Error Alert | ## Secret Rotation Orchestrator (Approval Gate • Rollback • Audit)... |
| Code - Build Error Alert | n8n-nodes-base.code | Formats unexpected crash alert | Error Trigger - Workflow Failure | HTTP - Notify Failure | ## Secret Rotation Orchestrator (Approval Gate • Rollback • Audit)... |
| HTTP - Notify Failure | n8n-nodes-base.httpRequest | Posts workflow crash alert | Code - Build Error Alert | None | ## Secret Rotation Orchestrator (Approval Gate • Rollback • Audit)... |

---

### 4. Reproducing the Workflow from Scratch

#### Step 1: Create Entry Points and Intake Validation
1. Create a **Webhook** node named `Webhook - Rotation Request` (`n8n-nodes-base.webhook`, v2.1). Set HTTP Method to `POST`, path to `secret-rotate`, and response mode to `responseNode`.
2. Create a **Schedule Trigger** node named `Schedule Trigger - Weekly Rotation` (`n8n-nodes-base.scheduleTrigger`, v1.2). Set cron expression rule to `0 2 * * 0`.
3. Create a **Code** node named `Code - Scheduled Rotation Policy` (`n8n-nodes-base.code`, v2). Connect `Schedule Trigger - Weekly Rotation` to it. Insert JavaScript returning a mock scheduled request body containing sample targets.
4. Create a **Code** node named `Code - Validate & Normalize` (`n8n-nodes-base.code`, v2). Connect both `Webhook - Rotation Request` and `Code - Scheduled Rotation Policy` to this node. Insert validation logic checking headers (`X-Rotation-Token`), allowed environments, schema types, and forbidden secret keys.

#### Step 2: Implement Request Validation and Concurrency Locking
1. Create an **IF** node named `IF - Request Valid?` (`n8n-nodes-base.if`, v2.2). Connect `Code - Validate & Normalize` to it. Condition: `{{ $json.valid }}` equals `true`.
2. Create a **Code** node named `Code - Build Invalid Response` (`n8n-nodes-base.code`, v2). Connect the `false` branch of `IF - Request Valid?` here.
3. Create a **Respond to Webhook** node named `Respond - Invalid Request` (`n8n-nodes-base.respondToWebhook`, v1.1). Connect `Code - Build Invalid Response` to it. Set response code expression to `{{ $json.httpStatus }}` and body to `{{ $json.body }}`.
4. Create a **Code** node named `Code - Acquire Rotation Lock` (`n8n-nodes-base.code`, v2). Connect the `true` branch of `IF - Request Valid?` here. Implement workflow static data checks for environment TTL locks.
5. Create an **IF** node named `IF - Lock Acquired?` (`n8n-nodes-base.if`, v2.2). Connect `Code - Acquire Rotation Lock` to it. Condition: `{{ $json.lock.acquired }}` equals `true`.
6. Create a **Respond to Webhook** node named `Respond - Rotation Locked` (`n8n-nodes-base.respondToWebhook`, v1.1). Connect the `false` branch of `IF - Lock Acquired?` here. Set response code to `409` and return lock conflict details.
7. Create a **Respond to Webhook** node named `Respond - Accepted (202)` (`n8n-nodes-base.respondToWebhook`, v1.1). Connect the `true` branch of `IF - Lock Acquired?` here. Set response code to `202`, add header `X-Rotation-Id` equal to `{{ $json.context.rotationId }}`, and return acceptance payload.

#### Step 3: Build the Rotation Plan and Approval Gate
1. Create a **Code** node named `Code - Build Rotation Plan` (`n8n-nodes-base.code`, v2). Connect both `Respond - Accepted (202)` and `Respond - Rotation Locked` to it. Implement Kahn's topological sorting algorithm and risk level assignment.
2. Create an **IF** node named `IF - Approval Required?` (`n8n-nodes-base.if`, v2.2). Connect `Code - Build Rotation Plan` to it. Condition: `{{ $json.context.approvalRequired }}` equals `true`.
3. Create an **HTTP Request** node named `HTTP - Request Approval` (`n8n-nodes-base.httpRequest`, v4.2). Connect the `true` branch of `IF - Approval Required?` to it. Method: `POST`, URL: `={{ $json.urls.notify }}`, Body: JSON containing approval and rejection resume URLs (`{{ $execution.resumeUrl + '?decision=approve' }}`). Set max retries to 3 and continue on error.
4. Create a **Wait** node named `Wait - Human Approval` (`n8n-nodes-base.wait`, v1.1). Connect `HTTP - Request Approval` to it. Set resume to `webhook`, amount to `60`, and unit to `minutes`.
5. Create an **IF** node named `IF - Approved?` (`n8n-nodes-base.if`, v2.2). Connect `Wait - Human Approval` to it. Condition: `{{ $json.query?.decision || '' }}` equals `approve`.
6. Create a **Code** node named `Code - Build Rejected Report` (`n8n-nodes-base.code`, v2). Connect the `false` branch of `IF - Approved?` to it. Release locks and build a rejected run summary.

#### Step 4: Configure the Execution Loop and System Adapters
1. Create a **Code** node named `Code - Expand Targets` (`n8n-nodes-base.code`, v2). Connect the `false` branch of `IF - Approval Required?` and the `true` branch of `IF - Approved?` to it.
2. Create a **Split In Batches** node named `Loop - Over Targets` (`n8n-nodes-base.splitInBatches`, v3). Connect `Code - Expand Targets` to it. Also connect output completion links from `Code - Result Success`, `Code - Result Failed`, and `Code - Dry Run Result` back into this node.
3. Create a **Switch** node named `Switch - Route by System` (`n8n-nodes-base.switch`, v3.2). Connect Output 2 (Batch item) of `Loop - Over Targets` to it. Set 4 rules matching `aws`, `github`, `database`, and `saas` on `{{ $json.system }}`.
4. Create four **Set** nodes named `Set - AWS Params`, `Set - GitHub Params`, `Set - Database Params`, and `Set - SaaS Params` (`n8n-nodes-base.set`, v3.4). Connect each respective output of `Switch - Route by System` to its corresponding Set node, configuring `adapterPayload` objects.
5. Create an **IF** node named `IF - Dry Run?` (`n8n-nodes-base.if`, v2.2). Connect all four Set nodes to this IF node. Condition: `{{ $json.dryRun }}` equals `true`.
6. Create a **Code** node named `Code - Dry Run Result` (`n8n-nodes-base.code`, v2). Connect the `true` branch of `IF - Dry Run?` to it. Connect its output back to `Loop - Over Targets`.

#### Step 5: Implement Core Rotation Lifecycle Steps
1. Create an **HTTP Request** node named `HTTP - Create New Credential` (`n8n-nodes-base.httpRequest`, v4.2). Connect the `false` branch of `IF - Dry Run?` to it. Method: `POST`, URL: `={{ $('IF - Dry Run?').item.json.adapterUrls.rotateUrl }}`, include idempotency headers (`X-Idempotency-Key`), max retries 3, continue on error.
2. Create a **Wait** node named `Wait - Propagation Delay` (`n8n-nodes-base.wait`, v1.1). Connect `HTTP - Create New Credential` to it. Set amount to `3` seconds.
3. Create an **HTTP Request** node named `HTTP - Propagate to Consumers` (`n8n-nodes-base.httpRequest`, v4.2). Connect `Wait - Propagation Delay` to it. Method: `POST`, URL matching rotate URL, action `propagate_to_consumers`.
4. Create an **HTTP Request** node named `HTTP - Verify New Credential` (`n8n-nodes-base.httpRequest`, v4.2). Connect `HTTP - Propagate to Consumers` to it. Method: `POST`, URL: `={{ $('IF - Dry Run?').item.json.adapterUrls.verifyUrl }}`.
5. Create a **Code** node named `Code - Evaluate Verification` (`n8n-nodes-base.code`, v2). Connect `HTTP - Verify New Credential` to it.
6. Create an **IF** node named `IF - Verification Passed?` (`n8n-nodes-base.if`, v2.2). Connect `Code - Evaluate Verification` to it. Condition: `{{ $json.verified }}` equals `true`.
7. Create an **HTTP Request** node named `HTTP - Revoke Old Credential` (`n8n-nodes-base.httpRequest`, v4.2). Connect the `true` branch of `IF - Verification Passed?` to it. Method: `POST`, action `revoke_old_credential`.
8. Create a **Code** node named `Code - Result Success` (`n8n-nodes-base.code`, v2). Connect `HTTP - Revoke Old Credential` to it. Connect its output back to `Loop - Over Targets`.
9. Create an **HTTP Request** node named `HTTP - Rollback New Credential` (`n8n-nodes-base.httpRequest`, v4.2). Connect the `false` branch of `IF - Verification Passed?` to it. Method: `POST`, action `rollback_new_credential`.
10. Create a **Code** node named `Code - Result Failed` (`n8n-nodes-base.code`, v2). Connect `HTTP - Rollback New Credential` to it. Connect its output back to `Loop - Over Targets`.

#### Step 6: Assemble Reporting, Audit, and Notifications
1. Create a **Code** node named `Code - Build Rotation Report` (`n8n-nodes-base.code`, v2). Connect Output 1 (Loop finished) of `Loop - Over Targets` to it.
2. Create an **HTTP Request** node named `HTTP - Audit Log` (`n8n-nodes-base.httpRequest`, v4.2). Connect both `Code - Build Rotation Report` and `Code - Build Rejected Report` to it. Method: `POST`, URL: `={{ $json.urls.audit }}`, max retries 3.
3. Create a **Code** node named `Code - Merge Audit Result` (`n8n-nodes-base.code`, v2). Connect `HTTP - Audit Log` to it.
4. Create an **IF** node named `IF - Any Failures?` (`n8n-nodes-base.if`, v2.2). Connect `Code - Merge Audit Result` to it. Condition: `{{ $json.hasFailures }}` equals `true`.
5. Create an **HTTP Request** node named `HTTP - Escalate Incident` (`n8n-nodes-base.httpRequest`, v4.2). Connect the `true` branch of `IF - Any Failures?` to it. Method: `POST`, URL: `={{ $json.urls.escalate }}`.
6. Create an **HTTP Request** node named `HTTP - Notify Channels` (`n8n-nodes-base.httpRequest`, v4.2). Connect both the `false` branch of `IF - Any Failures?` and `HTTP - Escalate Incident` to it. Method: `POST`, URL: `={{ $('Code - Merge Audit Result').item.json.urls.notify }}`.

#### Step 7: Configure Global Error Handling
1. Create an **Error Trigger** node named `Error Trigger - Workflow Failure` (`n8n-nodes-base.errorTrigger`, v1). Configure in workflow settings under Error Workflow.
2. Create a **Code** node named `Code - Build Error Alert` (`n8n-nodes-base.code`, v2). Connect `Error Trigger - Workflow Failure` to it.
3. Create an **HTTP Request** node named `HTTP - Notify Failure` (`n8n-nodes-base.httpRequest`, v4.2). Connect `Code - Build Error Alert` to it. Method: `POST`, URL: `https://httpbin.org/post`.

---

### 5. General Notes & Resources

| Note Content | Context or Link |
| :--- | :--- |
| Zero-secret-in-payload design pattern | Callers transmit references only (secret IDs, repo names, key names), never raw secret values. |
| Demo endpoints configuration | All default adapter, audit, and notification URLs point to `httpbin.org` for safe testing; replace with production service endpoints before live deployment. |
| Concurrency locks | Locks rely on n8n workflow static data (`$getWorkflowStaticData('global')`), which persists exclusively across active production executions. |