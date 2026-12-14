Verify and filter signed Systeme.io webhooks with HMAC and n8n Crypto

https://n8nworkflows.xyz/workflows/verify-and-filter-signed-systeme-io-webhooks-with-hmac-and-n8n-crypto-23457


# Verify and filter signed Systeme.io webhooks with HMAC and n8n Crypto

### 1. Workflow Overview

This workflow is designed to securely receive, authenticate, filter, and process incoming webhook events from Systeme.io. Its primary purpose is to protect downstream automation pipelines from unauthorized access, forged requests, stale event replay attacks, and irrelevant data payloads.

The functional logic is structured into the following operational blocks:
- **1.1 Web
hook Reception & Normalization:** Captures raw incoming HTTP POST requests from Systeme.io, reads headers, and normalizes the payload string to match platform signing expectations.
- **1.2 Cryptographic Validation:** Computes SHA-256 HMAC signatures over both normalized and raw request bodies using an encrypted shared secret credential.
- **1.3 Security, Freshness, & Rule Enforcement:** Validates signatures in constant time, verifies message IDs, checks timestamp freshness windows, and applies event-type and tag allowlists.
- **1.4 HTTP Response Routing:** Directs verified, rejected, or ignored events to appropriate HTTP status responses (`200 OK`, `401 Unauthorized`, `200 Ignored`) to manage platform retry behavior correctly.
- **1.5 Deduplication & Downstream Handover:** Eliminates duplicate message IDs processed across previous workflow executions before passing clean items to downstream business logic.

---

### 2. Block-by-Block Analysis

#### 2.1 Webhook Reception & Normalization
- **Overview:** This block captures the incoming HTTP request from Systeme.io with raw body tracking enabled and parses its structural headers and raw byte contents for verification.
- **Nodes Involved:** 
  - `Systeme.io Webhook`
  - `Prepare Delivery`
- **Node Details:**
  - **Systeme.io Webhook**
    - *Type and Role:* `n8n-nodes-base.webhook` (Trigger) — Entry point for incoming webhook events.
    - *Configuration:* HTTP Method set to `POST`, response mode set to `Respond Using 'Respond to Webhook' Node`, raw body collection enabled (`rawBody: true`), and bot filtering disabled.
    - *Key Expressions/Variables:* Uses webhook path `systeme-io-replace-with-a-long-random-path`.
    - *Input/Outputs:* Input: None (Trigger); Output: Connects to `Prepare Delivery`.
    - *Edge Cases / Failures:* Network timeouts, invalid path configuration, or missing HTTPS transport.
  - **Prepare Delivery**
    - *Type and Role:* `n8n-nodes-base.code` (Data transformation) — Extracts raw binary buffers, normalizes string formatting (`/` escaped to `\/`, non-ASCII mapped to Unicode), parses JSON payloads safely, and pulls critical headers (`x-webhook-signature`, `x-webhook-message-id`, `x-webhook-event`, `x-webhook-event-timestamp`).
    - *Configuration:* JavaScript execution block reading input binary data via `this.helpers.getBinaryDataBuffer`.
    - *Key Expressions/Variables:* `$input.first()`, binary index `0`, `headers['x-webhook-signature']`.
    - *Input/Outputs:* Input: `Systeme.io Webhook`; Output: Connects to `Settings`.
    - *Edge Cases / Failures:* Malformed JSON payloads throwing parsing errors (handled safely with `try/catch`), missing headers resulting in empty string outputs.

#### 2.2 Cryptographic Validation
- **Overview:** This block generates cryptographic hashes of the incoming request payload using two distinct formatting variations to ensure high compatibility with Systeme.io's signature generation logic.
- **Nodes Involved:** 
  - `Settings`
  - `Compute HMAC (normalised body)`
  - `Compute HMAC (raw body)`
- **Node Details:**
  - **Settings**
    - *Type and Role:* `n8n-nodes-base.set` (Parameter definition) — Injects configuration variables governing event acceptance rules, tag filtering, and allowed timestamp age limits.
    - *Configuration:* Sets item assignments: `accepted_events` (`CONTACT_TAG_ADDED`), `required_tag_names` (empty/optional), and `max_age_days` (`7`).
    - *Key Expressions/Variables:* Static assignment values passed downstream alongside item data.
    - *Input/Outputs:* Input: `Prepare Delivery`; Output: Connects to `Compute HMAC (normalised body)`.
    - *Edge Cases / Failures:* Missing or incorrectly typed parameter assignments.
  - **Compute HMAC (normalised body)**
    - *Type and Role:* `n8n-nodes-base.crypto` (Cryptographic operation) — Computes an HMAC SHA-256 signature over the normalized body string.
    - *Configuration:* Action set to `hmac`, algorithm set to `SHA256`, encoding set to `hex`, target property `computedSig`, input value set to `={{ $json.normRaw }}`. Requires an active n8n Crypto credential.
    - *Key Expressions/Variables:* `={{ $json.normRaw }}`
    - *Input/Outputs:* Input: `Settings`; Output: Connects to `Compute HMAC (raw body)`.
    - *Edge Cases / Failures:* Missing or incorrect cryptographic credentials will cause authorization failures or execution errors.
  - **Compute HMAC (raw body)**
    - *Type and Role:* `n8n-nodes-base.crypto` (Cryptographic operation) — Computes a secondary HMAC SHA-256 signature directly over the raw, unnormalized request body.
    - *Configuration:* Action set to `hmac`, algorithm set to `SHA256`, encoding set to `hex`, target property `computedSigRaw`, input value set to `={{ $json.rawStr }}`. Uses the same cryptographic credential.
    - *Key Expressions/Variables:* `={{ $json.rawStr }}`
    - *Input/Outputs:* Input: `Compute HMAC (normalised body)`; Output: Connects to `Verify Signature & Rules`.
    - *Edge Cases / Failures:* Cryptographic secret mismatch between Systeme.io and n8n.

#### 2.3 Security, Freshness, & Rule Enforcement
- **Overview:** This block evaluates computed signatures in constant time to prevent timing attacks, checks message ID presence, validates timestamp age windows, and filters events against defined allowlists.
- **Nodes Involved:** 
  - `Verify Signature & Rules`
- **Node Details:**
  - **Verify Signature & Rules**
    - *Type and Role:* `n8n-nodes-base.code` (Security validation) — Runs constant-time string comparisons against provided headers, enforces minimum/maximum timestamp constraints, and evaluates event and tag inclusion rules.
    - *Configuration:* Custom JavaScript evaluation logic returning a gate classification (`continue`, `reject`, or `ignore`) alongside a descriptive reason.
    - *Key Expressions/Variables:* Uses `$json.sigHeader`, `$json.computedSig`, `$json.computedSigRaw`, `$json.eventTs`.
    - *Input/Outputs:* Input: `Compute HMAC (raw body)`; Output: Connects to `Route Result`.
    - *Edge Cases / Failures:* Future timestamps exceeding 10 minutes, expired timestamps past `max_age_days`, or signature mismatches resulting in immediate rejection.

#### 2.4 HTTP Response Routing
- **Overview:** This block directs workflow execution flow based on the security gate evaluation and dispatches appropriate HTTP response status codes back to the webhook caller.
- **Nodes Involved:** 
  - `Route Result`
  - `Respond 200 (accepted)`
  - `Respond 401 (rejected)`
  - `Respond 200 (ignored)`
- **Node Details:**
  - **Route Result**
    - *Type and Role:* `n8n-nodes-base.switch` (Routing logic) — Branches items based on the evaluation gate result.
    - *Configuration:* Three output branches configured for `continue`, `reject`, and `ignore` based on `$json.gate`.
    - *Key Expressions/Variables:* `={{ $json.gate }}`
    - *Input/Outputs:* Input: `Verify Signature & Rules`; Outputs: Connects to respective response nodes.
  - **Respond 200 (accepted)**
    - *Type and Role:* `n8n-nodes-base.respondToWebhook` (HTTP response) — Returns an HTTP 200 status code with text body `ok`.
    - *Configuration:* Response code `200`, response body `ok`.
    - *Input/Outputs:* Input: `Route Result` (Branch 1); Output: Connects to `Skip Repeat Deliveries`.
  - **Respond 401 (rejected)**
    - *Type and Role:* `n8n-nodes-base.respondToWebhook` (HTTP response) — Returns an HTTP 401 status code with text body `rejected`.
    - *Configuration:* Response code `401`, response body `rejected`.
    - *Input/Outputs:* Input: `Route Result` (Branch 2); Output: None (Terminal branch).
  - **Respond 200 (ignored)**
    - *Type and Role:* `n8n-nodes-base.respondToWebhook` (HTTP response) — Returns an HTTP 200 status code with text body `ignored` to prevent unnecessary platform retries for unwanted events.
    - *Configuration:* Response code `200`, response body `ignored`.
    - *Input/Outputs:* Input: `Route Result` (Branch 3); Output: None (Terminal branch).

#### 2.5 Deduplication & Downstream Handover
- **Overview:** This block filters out duplicate deliveries by tracking processed message identifiers across workflow executions, ensuring each unique event is processed exactly once.
- **Nodes Involved:** 
  - `Skip Repeat Deliveries`
  - `Your next steps here`
- **Node Details:**
  - **Skip Repeat Deliveries**
    - *Type and Role:* `n8n-nodes-base.removeDuplicates` (Data filtering) — Drops items whose message ID has been seen in previous executions.
    - *Configuration:* Scope set to `node`, history size set to `10000`, operation set to `removeItemsSeenInPreviousExecutions`, deduplication value set to `={{ $json.message_id }}`.
    - *Key Expressions/Variables:* `={{ $json.message_id }}`
    - *Input/Outputs:* Input: `Respond 200 (accepted)`; Output: Connects to `Your next steps here`.
    - *Edge Cases / Failures:* High-volume environments exceeding the 10,000-item history size window may process duplicate events if retries occur outside the tracking window.
  - **Your next steps here**
    - *Type and Role:* `n8n-nodes-base.noOp` (Placeholder) — Acts as a stable integration anchor point where custom downstream business automation logic is attached.
    - *Configuration:* Standard empty placeholder node.
    - *Input/Outputs:* Input: `Skip Repeat Deliveries`; Output: None (Ready for downstream extensions).

---

### 3. Summary Table

| Node Name | Node Type | Functional Role | Input Node(s) | Output Node(s) | Sticky Note |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Overview | `n8n-nodes-base.stickyNote` | Documentation and setup guide | None | None | ## Verify signed Systeme.io webhooks<br><br>Accept Systeme.io webhook deliveries only when the signature proves they came from your account. Fake, altered, stale or irrelevant deliveries never reach the rest of your workflow.<br><br>**Who it's for:** anyone sending Systeme.io events (for example *Contact tag added*) to n8n who wants to act on them safely.<br><br>### How it works<br>1. **Systeme.io Webhook** receives the delivery with its raw body.<br>2. **Prepare Delivery** reads the headers and builds the normalised body string Systeme.io signs.<br>3. **Compute HMAC** (two nodes) calculates the SHA256 signature with your secret, held in an n8n Crypto credential.<br>4. **Verify Signature & Rules** compares signatures in constant time and checks the message ID, the timestamp (not older than `max_age_days`, not in the future), the event name and the tag.<br>5. **Route Result**: verified → 200 and continue; bad → 401; valid but not wanted → 200 "ignored" (so Systeme.io doesn't keep retrying it).<br>6. **Skip Repeat Deliveries** drops verified deliveries whose `message_id` was already processed in an earlier execution. Repeats still get a 200, so Systeme.io stops retrying them.<br><br>### Setup<br>1. Change the Webhook **Path** to a long random string.<br>2. Create a **Crypto** credential and paste your webhook secret into **Hmac Secret**. Select it on both Compute HMAC nodes.<br>3. Adjust **Settings**: `accepted_events` (comma-separated), `required_tag_names` (blank = any tag), `max_age_days`.<br>4. **Publish** the workflow and copy the Webhook node's **production** URL.<br>5. In Systeme.io: **Settings → Webhooks → Create**, paste the URL and the same secret, tick the events you need, save.<br>6. Add your own steps after **Your next steps here**.<br><br>### Test it<br>Add your tag to a test contact in Systeme.io, then check the webhook's delivery log (expect 200) and this workflow's executions. If the delivery log lets you resend a delivery, resend it: the new execution stops at **Skip Repeat Deliveries**. To test a rejection, change one character of the secret in the Crypto credential: the delivery log shows 401. Change it back afterwards.<br><br>### Limitations<br>Systeme.io retries failed deliveries (up to 12 times over about 5 days). **Skip Repeat Deliveries** remembers the last 10,000 message IDs; raise **History Size** if you receive more. Because the 200 is sent before your own steps run, a failure in those steps is not retried by Systeme.io: add an error workflow if you need alerts. Systeme.io disables a subscription whose success rate falls below 80%, so keep the secret identical on both sides. |
| Signature check | `n8n-nodes-base.stickyNote` | Documentation comment | None | None | ### Signature check<br>The secret lives only in the Crypto credential. Both the normalised and the raw body are hashed; either match is accepted. |
| Your logic | `n8n-nodes-base.stickyNote` | Documentation comment | None | None | ### Your logic<br>Items arriving here are verified and seen for the first time. Fields: `message_id`, `event_name`, `event_timestamp`, `contact_id`, `email`, `tag_name`, `payload` (full body). |
| Systeme.io Webhook | `n8n-nodes-base.webhook` | Trigger incoming webhook deliveries | None | Prepare Delivery | |
| Prepare Delivery | `n8n-nodes-base.code` | Normalizes body strings and extracts headers | Systeme.io Webhook | Settings | |
| Settings | `n8n-nodes-base.set` | Defines configuration parameters and allowlists | Prepare Delivery | Compute HMAC (normalised body) | |
| Compute HMAC (normalised body) | `n8n-nodes-base.crypto` | Computes SHA-256 HMAC over normalized body | Settings | Compute HMAC (raw body) | |
| Compute HMAC (raw body) | `n8n-nodes-base.crypto` | Computes SHA-256 HMAC over raw body | Compute HMAC (normalised body) | Verify Signature & Rules | |
| Verify Signature & Rules | `n8n-nodes-base.code` | Validates signatures, timestamps, and rules | Compute HMAC (raw body) | Route Result | |
| Route Result | `n8n-nodes-base.switch` | Routes execution based on validation gate status | Verify Signature & Rules | Respond 200 (accepted), Respond 401 (rejected), Respond 200 (ignored) | |
| Respond 200 (accepted) | `n8n-nodes-base.respondToWebhook` | Sends HTTP 200 OK response for valid deliveries | Route Result | Skip Repeat Deliveries | |
| Respond 401 (rejected) | `n8n-nodes-base.respondToWebhook` | Sends HTTP 401 Unauthorized response | Route Result | None | |
| Respond 200 (ignored) | `n8n-nodes-base.respondToWebhook` | Sends HTTP 200 OK response for filtered events | Route Result | None | |
| Skip Repeat Deliveries | `n8n-nodes-base.removeDuplicates` | Removes duplicate message IDs from prior executions | Respond 200 (accepted) | Your next steps here | |
| Your next steps here | `n8n-nodes-base.noOp` | Anchor node for downstream business logic | Skip Repeat Deliveries | None | |

---

### 4. Reproducing the Workflow from Scratch

To recreate this workflow manually from scratch, follow these step-by-step instructions:

1. **Create Webhook Node:**
   - Add a **Webhook** node (`n8n-nodes-base.webhook`).
   - Set HTTP Method to `POST`.
   - Set Response Mode to `Respond Using 'Respond to Webhook' Node`.
   - Enable the option `Raw Body` in options.
   - Set path to a secure, randomized string (e.g., `systeme-io-secure-webhook-path`).
   - Name the node: `Systeme.io Webhook`.

2. **Create Prepare Delivery Code Node:**
   - Add a **Code** node (`n8n-nodes-base.code`) and connect it to the output of `Systeme.io Webhook`.
   - Name the node: `Prepare Delivery`.
   - Insert the following JavaScript logic to read raw binary buffers, normalize escape sequences, and extract HTTP headers:
     ```javascript
     function buildOut(raw, headers) {
       const norm = raw.replace(/\//g, '\\/').replace(/[\u0080-]/g, c => '\\u' + c.charCodeAt(0).toString(16).padStart(4, '0'));
       let parsed = null; try { parsed = JSON.parse(raw); } catch (e) {}
       const c0 = (parsed && (parsed.contact || parsed)) || {};
       const c = (c0 && c0.contact && typeof c0.contact === 'object') ? c0.contact : c0;
       return {
         rawStr: raw, normRaw: norm, parsedOk: !!parsed, payload: parsed,
         sigHeader: String(headers['x-webhook-signature'] || ''),
         msgId: String(headers['x-webhook-message-id'] || ''),
         eventName: String(headers['x-webhook-event'] || ''),
         eventTs: String(headers['x-webhook-event-timestamp'] || ''),
         contactId: c.id !== undefined && c.id !== null ? String(c.id) : '',
         email: String(c.email || ''),
         tagName: (parsed && parsed.tag && parsed.tag.name) ? String(parsed.tag.name) : '',
       };
     }
     const it = $input.first();
     const headers = Object.fromEntries(Object.entries(it.json.headers || {}).map(([k, v]) => [k.toLowerCase(), v]));
     let raw = '';
     try { raw = (await this.helpers.getBinaryDataBuffer(0, 'data')).toString('utf8'); } catch (e) { raw = ''; }
     return [{ json: buildOut(raw, headers) }];
     ```

3. **Create Settings Node:**
   - Add a **Set** node (`n8n-nodes-base.set`) and connect it to `Prepare Delivery`.
   - Name the node: `Settings`.
   - Add string assignment: Name: `accepted_events`, Value: `CONTACT_TAG_ADDED`.
   - Add string assignment: Name: `required_tag_names`, Value: `""`.
   - Add number assignment: Name: `max_age_days`, Value: `7`.

4. **Configure Credentials:**
   - Create an n8n **Crypto** credential containing your shared webhook secret in the `Hmac Secret` field.

5. **Create First Crypto Node (Normalized Body):**
   - Add a **Crypto** node (`n8n-nodes-base.crypto`) and connect it to `Settings`.
   - Name the node: `Compute HMAC (normalised body)`.
   - Configure Action: `hmac`, Type: `SHA256`, Encoding: `hex`, Data Property Name: `computedSig`.
   - Value expression: `={{ $json.normRaw }}`.
   - Attach the Crypto credential created above.

6. **Create Second Crypto Node (Raw Body):**
   - Add a second **Crypto** node (`n8n-nodes-base.crypto`) and connect it to `Compute HMAC (normalised body)`.
   - Name the node: `Compute HMAC (raw body)`.
   - Configure Action: `hmac`, Type: `SHA256`, Encoding: `hex`, Data Property Name: `computedSigRaw`.
   - Value expression: `={{ $json.rawStr }}`.
   - Attach the same Crypto credential.

7. **Create Verify Signature & Rules Code Node:**
   - Add a **Code** node (`n8n-nodes-base.code`) and connect it to `Compute HMAC (raw body)`.
   - Name the node: `Verify Signature & Rules`.
   - Insert validation logic evaluating constant-time signature comparison, timestamp age limits, and filter rules:
     ```javascript
     const j = $json;
     const eq = (a, b) => { if (a.length !== b.length) return false; let r = 0; for (let i = 0; i < a.length; i++) r |= a.charCodeAt(i) ^ b.charCodeAt(i); return r === 0; };
     const list = s => String(s || '').split(',').map(x => x.trim()).filter(Boolean);
     const accept = list(j.accepted_events);
     const tags = list(j.required_tag_names);
     const maxAgeMs = Number(j.max_age_days || 7) * 86400000;
     const sig = String(j.sigHeader).toLowerCase();
     const sigOk = !!sig && (eq(String(j.computedSig || '').toLowerCase(), sig) || eq(String(j.computedSigRaw || '').toLowerCase(), sig));
     const ts = Date.parse(j.eventTs);
     let gate = 'continue', reason = 'verified';
     if (!sigOk) { gate = 'reject'; reason = 'bad-signature'; }
     else if (!j.parsedOk) { gate = 'reject'; reason = 'bad-json'; }
     else if (!j.msgId) { gate = 'reject'; reason = 'no-message-id'; }
     else if (Number.isNaN(ts)) { gate = 'reject'; reason = 'bad-timestamp'; }
     else if (Date.now() - ts > maxAgeMs) { gate = 'reject'; reason = 'too-old'; }
     else if (ts - Date.now() > 600000) { gate = 'reject'; reason = 'future-timestamp'; }
     else if (accept.length && !accept.includes(j.eventName)) { gate = 'ignore'; reason = 'event-not-used'; }
     else if (tags.length && !tags.includes(j.tagName)) { gate = 'ignore'; reason = 'tag-not-used'; }
     return [{ json: { gate, reason, message_id: j.msgId, event_name: j.eventName, event_timestamp: j.eventTs, contact_id: j.contactId, email: j.email, tag_name: j.tagName, payload: gate === 'continue' ? j.payload : null } }];
     ```

8. **Create Route Result Switch Node:**
   - Add a **Switch** node (`n8n-nodes-base.switch`) and connect it to `Verify Signature & Rules`.
   - Name the node: `Route Result`.
   - Configure three rules checking condition `={{ $json.gate }}` equals:
     - Branch 1: `continue` (Rename output key to `continue`)
     - Branch 2: `reject` (Rename output key to `reject`)
     - Branch 3: `ignore` (Rename output key to `ignore`)

9. **Create Response Nodes:**
   - Add three **Respond to Webhook** nodes (`n8n-nodes-base.respondToWebhook`):
     - **Respond 200 (accepted):** Connect to `Route Result` output `continue`. Set Response Code to `200`, Respond With `text`, Response Body `ok`.
     - **Respond 401 (rejected):** Connect to `Route Result` output `reject`. Set Response Code to `401`, Respond With `text`, Response Body `rejected`.
     - **Respond 200 (ignored):** Connect to `Route Result` output `ignore`. Set Response Code to `200`, Respond With `text`, Response Body `ignored`.

10. **Create Deduplication & Handover Nodes:**
    - Add a **Remove Duplicates** node (`n8n-nodes-base.removeDuplicates`) connected to the output of `Respond 200 (accepted)`.
    - Name the node: `Skip Repeat Deliveries`. Set Scope to `node`, History Size to `10000`, Operation to `removeItemsSeenInPreviousExecutions`, and Dedupe Value to `={{ $json.message_id }}`.
    - Add a **No Operation** (`n8n-nodes-base.noOp`) node connected to `Skip Repeat Deliveries`.
    - Name the node: `Your next steps here`.

---

### 5. General Notes & Resources

| Note Content | Context or Link |
| :--- | :--- |
| Workflow purpose: Verifying and filtering signed Systeme.io webhooks via HMAC signatures and cryptographic validation. | Integration Security & Webhook Handling |
| Platform retry limits: Systeme.io retries failed webhook deliveries up to 12 times over approximately 5 days. | Platform Delivery Management |
| Deduplication constraints: `Skip Repeat Deliveries` retains a history window of 10,000 message IDs. | Duplicate Event Prevention |