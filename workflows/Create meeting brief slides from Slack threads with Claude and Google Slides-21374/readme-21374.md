Create meeting brief slides from Slack threads with Claude and Google Slides

https://n8nworkflows.xyz/workflows/create-meeting-brief-slides-from-slack-threads-with-claude-and-google-slides-21374


# Create meeting brief slides from Slack threads with Claude and Google Slides

### 1. Workflow Overview

This workflow automates the transformation of text conversations—either submitted manually via an n8n form or retrieved automatically from a Slack thread—into structured, presentation-ready Google Slides decks. It leverages Anthropic Claude to analyze conversation content, synthesize summaries, extract actionable insights, and anchor every point with direct message citations. 

The workflow features robust data validation logic to ensure that all generated titles, metrics, dates, and assignees can be strictly traced back to source messages before modifying templates. Finally, the system instantiates a Google Slides presentation from a master template, replaces predefined template tags, and responds dynamically via a Slack thread reply or a completion page on the n8n form.

The logical blocks comprise:
- **1.1 Input Reception & Normalization:** Handles ingestion from the n8n form trigger or Slack app mentions, parses raw text, filters out irrelevant messages or bot entries, and aggregates user identity profiles.
- **1.2 Prompt Preparation & Configuration:** Defines global configuration parameters (templates, timezone, limits), structures transcripts chronologically, and validates minimum volume constraints.
- **1.3 AI Generation & Structural Validation:** Invokes Anthropic Claude (Haiku) with strict system instructions to generate a strict JSON payload, followed by deep programmatic validation to drop un-traced claims, invalid numbers, and unverified dates.
- **1.4 Template Instantiation & Document Population:** Copies a master Google Slides template in Google Drive and issues batch-update HTTP requests to inject values into placeholder tags.
- **1.5 Dispatch & Response Handling:** Routes output payloads based on the original trigger source, either completing the n8n form response or publishing a formatted summary reply directly into the originating Slack thread.

---

### 2. Blook-by-Block Analysis

#### 2.1 Input Reception & Normalization
This block captures incoming data from either a web form or a Slack thread event, filters unauthorized users or missing parameters, and standardizes messages into a uniform array schema.

- **Nodes Involved:**
  - `Paste a conversation`
  - `Read the pasted conversation`
  - `Slack mention`
  - `Slack settings`
  - `Read the Slack mention`
  - `Inside a thread?`
  - `Read the thread`
  - `List the people`
  - `Look up the names`
  - `Build the Slack conversation`

- **Node Details:**
  - **Paste a conversation**
    - *Type & Role:* `n8n-nodes-base.formTrigger` — Web form entry point.
    - *Configuration:* Path set to `conversation-to-slides`, configures text areas for conversation paste and slide purpose.
    - *Expressions:* None.
    - *Connections:* Input: None; Output: `Read the pasted conversation`.
    - *Edge Cases:* Missing required fields; unstructured paste formatting.
  - **Read the pasted conversation**
    - *Type & Role:* `n8n-nodes-base.code` — JavaScript data parser.
    - *Configuration:* Parses line-by-line `Name: message` syntax, groups multi-line statements.
    - *Expressions:* Reads `$json.Conversation` and `$json.Purpose`.
    - *Connections:* Input: `Paste a conversation`; Output: `Config`.
    - *Edge Cases:* Empty strings or unformatted text lines defaulting to `(unknown)`.
  - **Slack mention**
    - *Type & Role:* `n8n-nodes-base.slackTrigger` — Webhook event receiver for Slack app mentions.
    - *Configuration:* Watches workspace events for `app_mention`.
    - *Expressions:* None.
    - *Connections:* Input: None; Output: `Slack settings`.
    - *Edge Cases:* Webhook signature mismatches or missing Slack event subscriptions.
  - **Slack settings**
    - *Type & Role:* `n8n-nodes-base.set` — Static data injector.
    - *Configuration:* Manually assigns the `allowed_slack_users` string parameter containing authorized user IDs.
    - *Expressions:* None.
    - *Connections:* Input: `Slack mention`; Output: `Read the Slack mention`.
    - *Edge Cases:* Empty or outdated authorization lists.
  - **Read the Slack mention**
    - *Type & Role:* `n8n-nodes-base.code` — JavaScript logic filter.
    - *Configuration:* Validates user permissions against the whitelist and checks if the mention occurs inside a valid thread.
    - *Expressions:* Evaluates `$json.event`, `$json.allowed_slack_users`.
    - *Connections:* Input: `Slack settings`; Output: `Inside a thread?`.
    - *Edge Cases:* Direct message mentions without thread contexts generate error responses.
  - **Inside a thread?**
    - *Type & Role:* `n8n-nodes-base.if` — Conditional branching router.
    - *Configuration:* Evaluates `ok` boolean flag.
    - *Expressions:* `={{ $json.ok }}`
    - *Connections:* Input: `Read the Slack mention`; Output: True branch to `Read the thread`, False branch to `Reply in Slack`.
    - *Edge Cases:* Unhandled non-thread scopes.
  - **Read the thread**
    - *Type & Role:* `n8n-nodes-base.slack` — API client for fetching channel replies.
    - *Configuration:* Resource: `channel`, Operation: `replies`, returns all thread items. Error output continues on failure.
    - *Expressions:* Channel ID `={{ $json.channel }}`, Timestamp `={{ $json.thread_ts }}`.
    - *Connections:* Input: `Inside a thread?` (True); Output: `List the people`, Error output: `Explain the failure`.
    - *Edge Cases:* API rate limits, deleted threads, or missing `channels:history` permissions.
  - **List the people**
    - *Type & Role:* `n8n-nodes-base.code` — JavaScript deduplication utility.
    - *Configuration:* Extracts unique user IDs from thread items.
    - *Expressions:* Uses `$input.all()`.
    - *Connections:* Input: `Read the thread`; Output: `Look up the names`.
    - *Edge Cases:* Empty user arrays.
  - **Look up the names**
    - *Type & Role:* `n8n-nodes-base.httpRequest` — REST API integration node.
    - *Configuration:* GET request to Slack `users.info` API using predefined Slack OAuth2 credentials.
    - *Expressions:* URL `=https://slack.com/api/users.info?user={{ $json.user }}`
    - *Connections:* Input: `List the people`; Output: `Build the Slack conversation`.
    - *Edge Cases:* Missing `users:read` scope resulting in fallback display names.
  - **Build the Slack conversation**
    - *Type & Role:* `n8n-nodes-base.code` — JavaScript payload builder.
    - *Configuration:* Resolves user profiles, formats display handles, and filters out bot messages or app mention markers.
    - *Expressions:* Accesses nodes `Read the Slack mention`, `List the people`, and `Read the thread`.
    - *Connections:* Input: `Look up the names`; Output: `Config`.
    - *Edge Cases:* Deactivated user profiles or unresolvable mention tokens.

---

#### 2.2 Prompt Preparation & Configuration
This block defines operational variables, formats messages into a sequential text transcript, and verifies that the message volume meets minimum requirements.

- **Nodes Involved:**
  - `Config`
  - `Prepare the prompt`
  - `Enough to work with?`

- **Node Details:**
  - **Config**
    - *Type & Role:* `n8n-nodes-base.set` — Environment & configuration initializer.
    - *Configuration:* Assigns `template_id`, `max_items` (5), `max_messages` (200), `timezone` (`Asia/Tokyo`), and `default_purpose`.
    - *Expressions:* None.
    - *Connections:* Input: `Build the Slack conversation` or `Read the pasted conversation`; Output: `Prepare the prompt`.
    - *Edge Cases:* Invalid Google Slides template identifiers.
  - **Prepare the prompt**
    - *Type & Role:* `n8n-nodes-base.code` — Transcript formatter.
    - *Configuration:* Slices message arrays, applies timezone conversions using Luxon (`DateTime`), and builds a numbered transcript.
    - *Expressions:* Uses properties from `$json`.
    - *Connections:* Input: `Config`; Output: `Enough to work with?`.
    - *Edge Cases:* Conversations with fewer than 2 messages return an `ok: false` status.
  - **Enough to work with?**
    - *Type & Role:* `n8n-nodes-base.if` — Validator branch node.
    - *Configuration:* Evaluates message threshold pass criteria.
    - *Expressions:* `={{ $json.ok }}`
    - *Connections:* Input: `Prepare the prompt`; Output: True branch to `Write the brief`, False branch to `Problem: answer where asked`.
    - *Edge Cases:* Insufficient context halting downstream execution.

---

#### 2.3 AI Generation & Structural Validation
This block routes prompts to Anthropic Claude to generate a structured JSON meeting brief and subsequently executes rigorous programmatic checks to validate quotes, dates, and ownership against source messages.

- **Nodes Involved:**
  - `Claude Haiku 4.5`
  - `Write the brief`
  - `Check the brief`
  - `Anything to show?`

- **Node Details:**
  - **Claude Haiku 4.5**
    - *Type & Role:* `@n8n/n8n-nodes-langchain.lmChatAnthropic` — LLM chat model provider.
    - *Configuration:* Model: `claude-haiku-4-5-20251001`. Requires Anthropic credentials.
    - *Expressions:* None.
    - *Connections:* Output (AI Language Model): Connected to `Write the brief`.
    - *Edge Cases:* API quotas, timeouts, or rate limits.
  - **Write the brief**
    - *Type & Role:* `@n8n/n8n-nodes-langchain.chainLlm` — LangChain LLM chain execution node.
    - *Configuration:* System prompt strictly enforces strict JSON schema output matching background, discussion points, decisions, and next steps with explicit source quotes.
    - *Expressions:* `={{ 'Purpose: ' + $json.purpose + '\n\nConversation:\n' + $json.transcript }}`
    - *Connections:* Input: `Enough to work with?` (True), `Claude Haiku 4.5`; Output: `Check the brief`.
    - *Edge Cases:* Malformed JSON outputs from the LLM.
  - **Check the brief**
    - *Type & Role:* `n8n-nodes-base.code` — Validation and sanitization engine.
    - *Configuration:* Parses AI JSON output, verifies exact character-by-character substring matches for quotes, validates numerical digits and dates against cited messages, filters unassigned or invalid authors, and builds Google Slides replacement payload objects.
    - *Expressions:* Accesses nodes `Prepare the prompt` and `Config`.
    - *Connections:* Input: `Write the brief`; Output: `Anything to show?`.
    - *Edge Cases:* LLM hallucinations resulting in dropped items or empty result sets triggering fallback paths.
  - **Anything to show?**
    - *Type & Role:* `n8n-nodes-base.if` — Result validation gate.
    - *Configuration:* Validates whether any valid, traceable points survived sanitization.
    - *Expressions:* `={{ $json.ok }}`
    - *Connections:* Input: `Check the brief`; Output: True branch to `Copy the template`, False branch to `Problem: answer where asked`.
    - *Edge Cases:* Complete data purging due to strict validation constraints.

---

#### 2.4 Template Instantiation & Document Population
This block clones the master Google Slides presentation file in Google Drive and issues batch-update substitution commands to populate template tags.

- **Nodes Involved:**
  - `Copy the template`
  - `Fill in the slides`
  - `Explain the failure`

- **Node Details:**
  - **Copy the template**
    - *Type & Role:* `n8n-nodes-base.googleDrive` — File management node.
    - *Configuration:* Resource: `file`, Operation: `copy`, same folder storage. Requires Google Drive OAuth2 credentials. Error output continues on failure.
    - *Expressions:* Name `={{ $json.file_name }}`, File ID `={{ $('Config').first().json.template_id }}`.
    - *Connections:* Input: `Anything to show?` (True); Output: `Fill in the slides`, Error output: `Explain the failure`.
    - *Edge Cases:* Insufficient Drive permissions or invalid template ID configurations.
  - **Fill in the slides**
    - *Type & Role:* `n8n-nodes-base.httpRequest` — REST API integration node.
    - *Configuration:* POST request to Google Slides API batch update endpoint (`presentations/{presentationId}:batchUpdate`). Requires Google Slides OAuth2 credentials. Error output continues on failure.
    - *Expressions:* URL `=https://slides.googleapis.com/v1/presentations/{{ $json.id }}:batchUpdate`, JSON Body `={{ JSON.stringify({ requests: $('Check the brief').first().json.requests }) }}`.
    - *Connections:* Input: `Copy the template`; Output: `Answer where asked`, Error output: `Explain the failure`.
    - *Edge Cases:* Malformed replacement request payloads or missing placeholder tags (`{{title}}`, `{{background}}`, etc.) in the template.
  - **Explain the failure**
    - *Type & Role:* `n8n-nodes-base.code` — Error message transformer.
    - *Configuration:* Standardizes error structures across upstream nodes (`Read the thread`, `Copy the template`, `Fill in the slides`).
    - *Expressions:* Reads `$prevNode.name` and `$json.error`.
    - *Connections:* Input: Error outputs from `Read the thread`, `Copy the template`, and `Fill in the slides`; Output: `Problem: answer where asked`.
    - *Edge Cases:* Unhandled exception objects.

---

#### 2.5 Dispatch & Response Handling
This block routes success and error payloads dynamically based on whether the workflow was invoked via the web form trigger or a Slack thread mention.

- **Nodes Involved:**
  - `Answer where asked`
  - `Problem: answer where asked`
  - `Write the Slack reply`
  - `Reply in Slack`
  - `Done`
  - `Show the problem`

- **Node Details:**
  - **Answer where asked**
    - *Type & Role:* `n8n-nodes-base.switch` — Conditional path router.
    - *Configuration:* Routes execution based on whether the Slack trigger was executed.
    - *Expressions:* `={{ $('Read the Slack mention').isExecuted ? 1 : 0 }}`
    - *Connections:* Input: `Fill in the slides`; Output Index 0 (Form): `Done`, Output Index 1 (Slack): `Write the Slack reply`.
    - *Edge Cases:* Undefined execution states.
  - **Problem: answer where asked**
    - *Type & Role:* `n8n-nodes-base.switch` — Error path router.
    - *Configuration:* Routes failure notifications depending on the original trigger context.
    - *Expressions:* `={{ $('Read the Slack mention').isExecuted ? 1 : 0 }}`
    - *Connections:* Input: `Explain the failure`, `Enough to work with?` (False), and `Anything to show?` (False); Output Index 0 (Form): `Show the problem`, Output Index 1 (Slack): `Write the Slack reply`.
    - *Edge Cases:* Unhandled error context branches.
  - **Write the Slack reply**
    - *Type & Role:* `n8n-nodes-base.code` — Slack message formatter.
    - *Configuration:* Constructs Markdown-formatted message bodies detailing generated slides links, counts, dropped items, and failure descriptions.
    - *Expressions:* Accesses nodes `Read the Slack mention`, `Check the brief`, and `Copy the template`.
    - *Connections:* Input: `Problem: answer where asked` or `Answer where asked`; Output: `Reply in Slack`.
    - *Edge Cases:* Missing thread timestamps or channel metadata.
  - **Reply in Slack**
    - *Type & Role:* `n8n-nodes-base.slack` — Chat message posting node.
    - *Configuration:* Resource: `message`, Operation: `post`, message type text, configured to reply within thread timestamps (`thread_ts`). Requires Slack bot credentials.
    - *Expressions:* Channel ID `={{ $json.channel }}`, Text `={{ $json.text }}`, Thread timestamp `={{ $json.thread_ts }}`.
    - *Connections:* Input: `Write the Slack reply` and `Inside a thread?` (False branch); Output: None (Terminal node).
    - *Edge Cases:* Expired bot tokens or revoked channel posting permissions.
  - **Done**
    - *Type & Role:* `n8n-nodes-base.form` — Web form completion display node.
    - *Configuration:* Operation: `completion`, responds with text, sets custom completion title and message.
    - *Expressions:* Title `={{ 'Slides ready: ' + $('Check the brief').all(0)[0].json.values.title }}`, Message includes presentation URL and dropped item warnings.
    - *Connections:* Input: `Answer where asked`; Output: None (Terminal node).
    - *Edge Cases:* Closed web form sessions.
  - **Show the problem**
    - *Type & Role:* `n8n-nodes-base.form` — Web form error completion node.
    - *Configuration:* Operation: `completion`, sets failure title and message details.
    - *Expressions:* Completion message `={{ $json.problem }}`.
    - *Connections:* Input: `Problem: answer where asked`; Output: None (Terminal node).
    - *Edge Cases:* Rendering unescaped error strings.

---

### 3. Summary Table

| Node Name | Node Type | Functional Role | Input Node(s) | Output Node(s) | Sticky Note |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Paste a conversation | n8n-nodes-base.formTrigger | Web form entry point | None | Read the pasted conversation | ## Turn a Slack thread into meeting slides, with nothing the thread did not say<br>Mention the app inside a Slack thread ("make slides for the weekly meeting"), or paste a conversation into the form. **Claude fills a fixed outline** — background, discussion points, decisions needed, next steps (who, what, by when) — and **quotes the message behind every item**.<br><br>**Code checks each item** before it reaches the slides: the quotes must be in the conversation, every number and date must be written in the quoted messages, owners must be people in the thread. What fails is left out and listed in the reply. Relative deadlines like "next week" stay as written.<br><br>### Setup<br>1. Credentials: Slack (bot token), Google Drive, Google Slides (OAuth2), Anthropic.<br>2. A Slides template with the {{placeholders}} from the description (your company layout).<br>3. Slack app: bot scopes app_mentions:read, channels:history, chat:write, users:read; Event Subscriptions with the production URL of **Slack mention**, subscribed to app_mention.<br>4. Paste the template ID into **Config**, list member IDs in **Slack settings**. Try the form first.<br><br>## 1. The conversation comes in<br>**Form**: paste "Name: message" lines. **Slack**: mention the app inside a thread; the thread is read, people's names are looked up (users:read), bots and earlier requests to the app are left out. The words after the mention say what the slides are for. |
| Read the pasted conversation | n8n-nodes-base.code | Parses raw pasted conversation text | Paste a conversation | Config | ## 1. The conversation comes in<br>**Form**: paste "Name: message" lines. **Slack**: mention the app inside a thread; the thread is read, people's names are looked up (users:read), bots and earlier requests to the app are left out. The words after the mention say what the slides are for. |
| Slack mention | n8n-nodes-base.slackTrigger | Receives Slack app mention webhook events | None | Slack settings | ## 1. The conversation comes in<br>**Form**: paste "Name: message" lines. **Slack**: mention the app inside a thread; the thread is read, people's names are looked up (users:read), bots and earlier requests to the app are left out. The words after the mention say what the slides are for. |
| Slack settings | n8n-nodes-base.set | Assigns allowed user whitelist IDs | Slack mention | Read the Slack mention | ## 1. The conversation comes in<br>**Form**: paste "Name: message" lines. **Slack**: mention the app inside a thread; the thread is read, people's names are looked up (users:read), bots and earlier requests to the app are left out. The words after the mention say what the slides are for. |
| Read the Slack mention | n8n-nodes-base.code | Validates user permissions and thread context | Slack settings | Inside a thread? | ## 1. The conversation comes in<br>**Form**: paste "Name: message" lines. **Slack**: mention the app inside a thread; the thread is read, people's names are looked up (users:read), bots and earlier requests to the app are left out. The words after the mention say what the slides are for. |
| Inside a thread? | n8n-nodes-base.if | Checks if mention is inside a thread | Read the Slack mention | Read the thread, Reply in Slack | ## 1. The conversation comes in<br>**Form**: paste "Name: message" lines. **Slack**: mention the app inside a thread; the thread is read, people's names are looked up (users:read), bots and earlier requests to the app are left out. The words after the mention say what the slides are for. |
| Read the thread | n8n-nodes-base.slack | Fetches Slack thread message history | Inside a thread? | List the people, Explain the failure | ## 1. The conversation comes in<br>**Form**: paste "Name: message" lines. **Slack**: mention the app inside a thread; the thread is read, people's names are looked up (users:read), bots and earlier requests to the app are left out. The words after the mention say what the slides are for. |
| List the people | n8n-nodes-base.code | Extracts unique user IDs from thread items | Read the thread | Look up the names | ## 1. The conversation comes in<br>**Form**: paste "Name: message" lines. **Slack**: mention the app inside a thread; the thread is read, people's names are looked up (users:read), bots and earlier requests to the app are left out. The words after the mention say what the slides are for. |
| Look up the names | n8n-nodes-base.httpRequest | Retrieves user profiles from Slack API | List the people | Build the Slack conversation | ## 1. The conversation comes in<br>**Form**: paste "Name: message" lines. **Slack**: mention the app inside a thread; the thread is read, people's names are looked up (users:read), bots and earlier requests to the app are left out. The words after the mention say what the slides are for. |
| Build the Slack conversation | n8n-nodes-base.code | Normalizes Slack thread messages and usernames | Look up the names | Config | ## 1. The conversation comes in<br>**Form**: paste "Name: message" lines. **Slack**: mention the app inside a thread; the thread is read, people's names are looked up (users:read), bots and earlier requests to the app are left out. The words after the mention say what the slides are for. |
| Config | n8n-nodes-base.set | Sets global configuration variables and limits | Build the Slack conversation, Read the pasted conversation | Prepare the prompt | ## 2. Claude fills the outline<br>Numbered transcript in, JSON out: each item with one or more exact quotes and message numbers. Claude is told not to add facts, dates or names, not to turn relative dates into calendar dates, and not to turn plans into decisions. |
| Prepare the prompt | n8n-nodes-base.code | Formats timestamped transcripts | Config | Enough to work with? | ## 2. Claude fills the outline<br>Numbered transcript in, JSON out: each item with one or more exact quotes and message numbers. Claude is told not to add facts, dates or names, not to turn relative dates into calendar dates, and not to turn plans into decisions. |
| Enough to work with? | n8n-nodes-base.if | Validates minimum message count threshold | Prepare the prompt | Write the brief, Problem: answer where asked | ## 2. Claude fills the outline<br>Numbered transcript in, JSON out: each item with one or more exact quotes and message numbers. Claude is told not to add facts, dates or names, not to turn relative dates into calendar dates, and not to turn plans into decisions. |
| Claude Haiku 4.5 | @n8n/n8n-nodes-langchain.lmChatAnthropic | Anthropic language model provider | None | Write the brief | ## 2. Claude fills the outline<br>Numbered transcript in, JSON out: each item with one or more exact quotes and message numbers. Claude is told not to add facts, dates or names, not to turn relative dates into calendar dates, and not to turn plans into decisions. |
| Write the brief | @n8n/n8n-nodes-langchain.chainLlm | Executes LLM prompt chain for JSON meeting brief | Enough to work with?, Claude Haiku 4.5 | Check the brief | ## 2. Claude fills the outline<br>Numbered transcript in, JSON out: each item with one or more exact quotes and message numbers. Claude is told not to add facts, dates or names, not to turn relative dates into calendar dates, and not to turn plans into decisions. |
| Check the brief | n8n-nodes-base.code | Validates quotes, numbers, dates, and build requests | Write the brief | Anything to show? | ## 3. Code checks every item<br>Quotes found? Numbers and dates written in those messages? Owner a person in the thread? Failing items or fields are dropped and listed. |
| Anything to show? | n8n-nodes-base.if | Verifies presence of valid traceable brief items | Check the brief | Copy the template, Problem: answer where asked | ## 4. Slides<br>Copy your template and replace the {{placeholders}}. Each item ends with the message numbers it came from; the last slide lists the quotes. |
| Copy the template | n8n-nodes-base.googleDrive | Duplicates Google Slides master template file | Anything to show? | Fill in the slides, Explain the failure | ## 4. Slides<br>Copy your template and replace the {{placeholders}}. Each item ends with the message numbers it came from; the last slide lists the quotes. |
| Fill in the slides | n8n-nodes-base.httpRequest | Updates Google Slides template with batch replacement API | Copy the template | Answer where asked, Explain the failure | ## 4. Slides<br>Copy your template and replace the {{placeholders}}. Each item ends with the message numbers it came from; the last slide lists the quotes. |
| Explain the failure | n8n-nodes-base.code | Standardizes upstream error messages | Read the thread, Copy the template, Fill in the slides | Problem: answer where asked | ## 5. The answer<br>In the Slack thread: the link, what went in, and what was left out and why. On the form: a result page. |
| Answer where asked | n8n-nodes-base.switch | Routes successful output based on input source | Fill in the slides | Done, Write the Slack reply | ## 5. The answer<br>In the Slack thread: the link, what went in, and what was left out and why. On the form: a result page. |
| Problem: answer where asked | n8n-nodes-base.switch | Routes error output based on input source | Explain the failure, Enough to work with?, Anything to show? | Show the problem, Write the Slack reply | ## 5. The answer<br>In the Slack thread: the link, what went in, and what was left out and why. On the form: a result page. |
| Write the Slack reply | n8n-nodes-base.code | Formats Slack notification reply text | Problem: answer where asked, Answer where asked | Reply in Slack | ## 5. The answer<br>In the Slack thread: the link, what went in, and what was left out and why. On the form: a result page. |
| Reply in Slack | n8n-nodes-base.slack | Posts response message into Slack thread | Write the Slack reply, Inside a thread? | None | ## 5. The answer<br>In the Slack thread: the link, what went in, and what was left out and why. On the form: a result page. |
| Done | n8n-nodes-base.form | Displays success completion page on web form | Answer where asked | None | ## 5. The answer<br>In the Slack thread: the link, what went in, and what was left out and why. On the form: a result page. |
| Show the problem | n8n-nodes-base.form | Displays error completion page on web form | Problem: answer where asked | None | ## 5. The answer<br>In the Slack thread: the link, what went in, and what was left out and why. On the form: a result page. |

---

### 4. Reproducing the Workflow from Scratch

#### Step 1: Initialize Trigger Nodes
1. **Create Form Trigger Node (`Paste a conversation`):**
   - Type: `n8n-nodes-base.formTrigger` (Version 2.6)
   - Configuration: Set path options to `conversation-to-slides`. Configure form fields for conversation (textarea) and purpose (text). Set response mode to `lastToken`.
2. **Create Code Parser Node (`Read the pasted conversation`):**
   - Type: `n8n-nodes-base.code` (Version 2)
   - Configuration: Insert JavaScript parsing logic to split lines matching `Name: message`.
   - Connection: Connect `Paste a conversation` -> `Read the pasted conversation`.
3. **Create Slack Trigger Node (`Slack mention`):**
   - Type: `n8n-nodes-base.slackTrigger` (Version 1)
   - Configuration: Watch workspace events for `app_mention`.
4. **Create Set Node (`Slack settings`):**
   - Type: `n8n-nodes-base.set` (Version 3.4)
   - Configuration: Add manual string assignment for `allowed_slack_users` containing authorized Slack User IDs.
   - Connection: Connect `Slack mention` -> `Slack settings`.

#### Step 2: Build Slack Thread Extraction Logic
5. **Create Code Node (`Read the Slack mention`):**
   - Type: `n8n-nodes-base.code` (Version 2)
   - Configuration: Add validation code for whitelist membership and thread presence.
   - Connection: Connect `Slack settings` -> `Read the Slack mention`.
6. **Create IF Node (`Inside a thread?`):**
   - Type: `n8n-nodes-base.if` (Version 2.2)
   - Configuration: Condition checking `{{ $json.ok }}` equals `true`.
   - Connection: Connect `Read the Slack mention` -> `Inside a thread?`.
7. **Create Slack Node (`Read the thread`):**
   - Type: `n8n-nodes-base.slack` (Version 2.3)
   - Configuration: Resource: `channel`, Operation: `replies`. Set error handling to continue on error output.
   - Credentials: Configure Slack Bot token.
   - Connection: Connect `Inside a thread?` (True branch) -> `Read the thread`.
8. **Create Code Node (`List the people`):**
   - Type: `n8n-nodes-base.code` (Version 2)
   - Configuration: Extract unique user IDs from thread items.
   - Connection: Connect `Read the thread` -> `List the people`.
9. **Create HTTP Request Node (`Look up the names`):**
   - Type: `n8n-nodes-base.httpRequest` (Version 4.5)
   - Configuration: Method: `GET`, URL: `=https://slack.com/api/users.info?user={{ $json.user }}`.
   - Credentials: Configure Slack API credentials (`slackApi`).
   - Connection: Connect `List the people` -> `Look up the names`.
10. **Create Code Node (`Build the Slack conversation`):**
    - Type: `n8n-nodes-base.code` (Version 2)
    - Configuration: Map user display names and clean up mention tokens.
    - Connection: Connect `Look up the names` -> `Build the Slack conversation`.

#### Step 3: Configure Settings & Transcript Preparation
11. **Create Set Node (`Config`):**
    - Type: `n8n-nodes-base.set` (Version 3.4)
    - Configuration: Assign parameters `template_id` (string), `max_items` (number: 5), `max_messages` (number: 200), `timezone` (string: `Asia/Tokyo`), and `default_purpose` (string).
    - Connections: Connect both `Build the Slack conversation` and `Read the pasted conversation` -> `Config`.
12. **Create Code Node (`Prepare the prompt`):**
    - Type: `n8n-nodes-base.code` (Version 2)
    - Configuration: Format transcript messages with timezones using Luxon and enforce minimum message counts.
    - Connection: Connect `Config` -> `Prepare the prompt`.
13. **Create IF Node (`Enough to work with?`):**
    - Type: `n8n-nodes-base.if` (Version 2.2)
    - Configuration: Condition checking `{{ $json.ok }}` equals `true`.
    - Connection: Connect `Prepare the prompt` -> `Enough to work with?`.

#### Step 4: Configure AI Model and Prompt Chain
14. **Create Anthropic Chat Model Node (`Claude Haiku 4.5`):**
    - Type: `@n8n/n8n-nodes-langchain.lmChatAnthropic` (Version 1.5)
    - Configuration: Select model `claude-haiku-4-5-20251001`.
    - Credentials: Configure Anthropic API credentials.
15. **Create LLM Chain Node (`Write the brief`):**
    - Type: `@n8n/n8n-nodes-langchain.chainLlm` (Version 1.9)
    - Configuration: Configure system prompt template to enforce strict JSON output with exact message quotes and grounding restrictions.
    - Connections: Connect `Enough to work with?` (True branch) -> `Write the brief`, and `Claude Haiku 4.5` -> `Write the brief` (AI language model input).

#### Step 5: Programmatic Validation & Google Slides Integration
16. **Create Code Node (`Check the brief`):**
    - Type: `n8n-nodes-base.code` (Version 2)
    - Configuration: Add validation code to verify quotes, numerical matching, dates, and author validity; generate slides replacement payloads.
    - Connection: Connect `Write the brief` -> `Check the brief`.
17. **Create IF Node (`Anything to show?`):**
    - Type: `n8n-nodes-base.if` (Version 2.2)
    - Configuration: Condition checking `{{ $json.ok }}` equals `true`.
    - Connection: Connect `Check the brief` -> `Anything to show?`.
18. **Create Google Drive Node (`Copy the template`):**
    - Type: `n8n-nodes-base.googleDrive` (Version 3)
    - Configuration: Resource: `file`, Operation: `copy`. Set error handling to continue on error output.
    - Credentials: Configure Google Drive OAuth2 credentials.
    - Connection: Connect `Anything to show?` (True branch) -> `Copy the template`.
19. **Create HTTP Request Node (`Fill in the slides`):**
    - Type: `n8n-nodes-base.httpRequest` (Version 4.5)
    - Configuration: Method: `POST`, URL: `=https://slides.googleapis.com/v1/presentations/{{ $json.id }}:batchUpdate`, JSON body mapping requests. Set error handling to continue on error output.
    - Credentials: Configure Google Slides OAuth2 API credentials (`googleSlidesOAuth2Api`).
    - Connection: Connect `Copy the template` -> `Fill in the slides`.

#### Step 6: Error Handling & Dispatch Routing
20. **Create Code Node (`Explain the failure`):**
    - Type: `n8n-nodes-base.code` (Version 2)
    - Configuration: Standardize error payloads from upstream failures.
    - Connections: Connect error outputs from `Read the thread`, `Copy the template`, and `Fill in the slides` -> `Explain the failure`.
21. **Create Switch Nodes (`Answer where asked` & `Problem: answer where asked`):**
    - Type: `n8n-nodes-base.switch` (Version 3.4)
    - Configuration: Set mode to expression evaluating `={{ $('Read the Slack mention').isExecuted ? 1 : 0 }}` with 2 outputs.
    - Connections: 
      - Connect `Fill in the slides` -> `Answer where asked`.
      - Connect error routes (`Explain the failure`, `Enough to work with?` False, `Anything to show?` False) -> `Problem: answer where asked`.
22. **Create Code Node (`Write the Slack reply`):**
    - Type: `n8n-nodes-base.code` (Version 2)
    - Configuration: Format Slack notification Markdown bodies.
    - Connections: Connect Output index 1 of `Answer where asked` -> `Write the Slack reply`, and Output index 1 of `Problem: answer where asked` -> `Write the Slack reply`.
23. **Create Slack Node (`Reply in Slack`):**
    - Type: `n8n-nodes-base.slack` (Version 2.3)
    - Configuration: Resource: `message`, Operation: `post`, configure thread timestamp mapping.
    - Credentials: Configure Slack Bot credentials.
    - Connections: Connect `Write the Slack reply` -> `Reply in Slack`, and `Inside a thread?` (False branch) -> `Reply in Slack`.
24. **Create Form Nodes (`Done` & `Show the problem`):**
    - Type: `n8n-nodes-base.form` (Version 2.5)
    - Configuration: Operation: `completion`, configuring success and error display titles and messages.
    - Connections: 
      - Connect Output index 0 of `Answer where asked` -> `Done`.
      - Connect Output index 0 of `Problem: answer where asked` -> `Show the problem`.

---

### 5. General Notes & Resources

| Note Content | Context or Link |
| :--- | :--- |
| Turn a Slack thread into meeting slides, with nothing the thread did not say | Workflow summary overview |
| Anthropic Claude Haiku 4.5 integration requirements | LLM system instructions and grounding restrictions |
| Slack Bot API Scopes: `app_mentions:read`, `channels:history`, `chat:write`, `users:read` | Required Slack OAuth scopes for event handling and user lookup |