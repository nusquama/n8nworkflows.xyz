Summarize meeting transcripts into action items with OpenAI, Gmail and Sheets

https://n8nworkflows.xyz/workflows/summarize-meeting-transcripts-into-action-items-with-openai--gmail-and-sheets-23102


# Summarize meeting transcripts into action items with OpenAI, Gmail and Sheets

### 1. Workflow Overview

This workflow automates the processing of raw meeting transcripts into structured minutes, decisions, risks, open questions, and actionable items with assigned owners and due dates. It is designed for managers, project leads, and teams looking to eliminate manual note-taking and ensure accountability post-meeting. 

The workflow is categorized into the following functional blocks:
- **1.1 Input Reception & Normalization:** Captures meeting metadata and transcripts via an n8n form, cleans line breaks, parses attendees, and computes word counts.
- **1.2 Length Validation & Chunking:** Intercepts short transcripts below the processing threshold or splits excessively long transcripts into manageable parts for sequential AI summarization.
- **1.3 AI Extraction & Parsing:** Sends meeting content to an OpenAI chat model configured with a structured JSON output schema to extract organized meeting minutes and action items.
- **1.4 Quality Control & Curation:** Validates model response status, normalizes and maps owners against meeting attendees, resolves relative dates, drops duplicates, and formats outputs.
- **1.5 Distribution & Logging:** Upserts action items to Google Sheets, creates an unassigned Gmail follow-up draft, and broadcasts summaries and high-priority flags to Slack.

---

### 2. Block-by-Block Analysis

---

### 2.1 Input Reception & Normalization

#### Overview
This block acts as the entry point for the workflow, receiving raw form inputs from meeting organizers and standardizing string formats, attendee lists, and meeting slugs for tracking.

#### Nodes Involved
- `Meeting Form` (`n8n-nodes-base.formTrigger`)
- `Normalise Intake` (`n8n-nodes-base.code`)

#### Node Details

- **Meeting Form**
  - **Type & Technical Role:** Form Trigger node acting as the webhook entry point.
  - **Configuration:** Configured with form fields: *Meeting title* (required), *Meeting date*, *Attendees (comma separated)*, and *Transcript* (required). Attribution branding is disabled.
  - **Expressions/Variables:** Generates an interactive form endpoint URL.
  - **Connections:** Output connects to `Normalise Intake`.
  - **Edge Cases & Failure Types:** Empty mandatory fields prevent form submission on the client side.

- **Normalise Intake**
  - **Type & Technical Role:** JavaScript Code node used to clean raw text and generate structured metadata.
  - **Configuration:** Executed once for all items (`runOnceForAllItems`). Replaces Windows carriage returns, splits commas for attendees, generates title slugs, and calculates character and word counts.
  - **Expressions/Variables:** Uses `{{ $input.first().json }}` to access raw form payloads.
  - **Connections:** Input from `Meeting Form`; output connects to `Transcript Usable?`.
  - **Edge Cases & Failure Types:** Missing transcripts fallback to empty strings, which are caught by subsequent word count checks.

---

### 2.2 Length Validation & Chunking

#### Overview
This block applies guards against insufficient data by rejecting transcripts under 120 words and routes long texts (>24,000 characters) through a chunking and consolidation process to preserve context without exceeding model limits.

#### Nodes Involved
- `Transcript Usable?` (`n8n-nodes-base.if`)
- `Reject Short Transcript` (`n8n-nodes-base.set`)
- `Long Transcript?` (`n8n-nodes-base.if`)
- `Split Transcript` (`n8n-nodes-base.code`)
- `Summarise Chunk` (`@n8n/n8n-nodes-langchain.chainLlm`)
- `Chunk Model` (`@n8n/n8n-nodes-langchain.lmChatOpenAi`)
- `Merge Chunk Notes` (`n8n-nodes-base.code`)
- `Prepare Analyst Input` (`n8n-nodes-base.code`)

#### Node Details

- **Transcript Usable?**
  - **Type & Technical Role:** Conditional evaluation node.
  - **Configuration:** Evaluates whether `{{ $json.word_count }}` is greater than or equal to `120`.
  - **Connections:** True branch leads to `Long Transcript?`; False branch leads to `Reject Short Transcript`.

- **Reject Short Transcript**
  - **Type & Technical Role:** Data editing node to assign cancellation messages.
  - **Configuration:** Manually assigns status messages indicating that the transcript is too short for processing.
  - **Connections:** Input from `Transcript Usable?` (false path); terminates branch execution.

- **Long Transcript?**
  - **Type & Technical Role:** Conditional evaluation node.
  - **Configuration:** Checks `{{ $json.long_transcript }}` (boolean value evaluating if character length exceeds 24,000).
  - **Connections:** True branch leads to `Split Transcript`; False branch leads to `Prepare Analyst Input`.

- **Split Transcript**
  - **Type & Technical Role:** JavaScript Code node that segments large payloads.
  - **Configuration:** Splits transcripts into 12,000-character segments, preferring line breaks and sentence boundaries over hard cuts.
  - **Connections:** Input from `Long Transcript?` (true path); output connects to `Summarise Chunk`.

- **Summarise Chunk**
  - **Type & Technical Role:** LangChain AI Chain node.
  - **Configuration:** Summarizes individual transcript segments to retain decisions, tasks, deadlines, and open questions while stripping filler text.
  - **Connections:** Connected to `Chunk Model` via AI language model parameter; output connects to `Merge Chunk Notes`.

- **Chunk Model**
  - **Type & Technical Role:** OpenAI Chat Model sub-node.
  - **Configuration:** Uses model `gpt-4o-mini` with temperature set to `0.1`.
  - **Connections:** Linked to `Summarise Chunk`.

- **Merge Chunk Notes**
  - **Type & Technical Role:** JavaScript Code node.
  - **Configuration:** Merges processed chunks into a consolidated notes block. Throws an error if no notes are returned.
  - **Connections:** Input from `Summarise Chunk`; output connects to `Prepare Analyst Input`.

- **Prepare Analyst Input**
  - **Type & Technical Role:** JavaScript Code node.
  - **Configuration:** Normalizes data streams from either short-circuit paths or chunked notes, assigning appropriate labels (`full transcript` vs `chunked notes`).
  - **Connections:** Inputs from `Long Transcript?` (false path) and `Merge Chunk Notes`; output connects to `Meeting Analyst`.

---

### 2.3 AI Extraction & Parsing

#### Overview
Sends the curated meeting text to an OpenAI chat model configured with a specific prompt schema to extract summaries, decisions, risks, questions, action items, and follow-up email drafts.

#### Nodes Involved
- `Meeting Analyst` (`@n8n/n8n-nodes-langchain.chainLlm`)
- `OpenAI Chat Model` (`@n8n/n8n-nodes-langchain.lmChatOpenAi`)
- `Minutes Schema` (`@n8n/n8n-nodes-langchain.outputParserStructured`)

#### Node Details

- **Meeting Analyst**
  - **Type & Technical Role:** Advanced AI Chain node.
  - **Configuration:** Maximum 2 retries configured (`maxTries: 2`), error flow continuation enabled (`onError: continueRegularOutput`), wait time between tries set to 3000ms. Prompt instructs the model to act as a meeting minutes generator following strict grounding rules (no invention of tasks or owners).
  - **Expressions/Variables:** Uses `{{ $json.meeting_title }}`, `{{ $json.meeting_date }}`, `{{ $json.attendee_line }}`, and `{{ $json.analyst_input }}`.
  - **Connections:** Linked to `OpenAI Chat Model` and `Minutes Schema`; output connects to `Output Usable?`.
  - **Edge Cases & Failure Types:** OpenAI rate limits or schema violations are caught by retry configurations or diverted to failure flows.

- **OpenAI Chat Model**
  - **Type & Technical Role:** OpenAI Language Model sub-node.
  - **Configuration:** Model: `gpt-4o-mini`, Temperature: `0.1`.
  - **Connections:** Linked to `Meeting Analyst`.

- **Minutes Schema**
  - **Type & Technical Role:** Structured Output Parser sub-node.
  - **Configuration:** Enforces a JSON schema containing `summary`, `decisions` (array), `action_items` (array of objects containing task, owner, due_date, priority enum [high, medium, low], context), `risks`, `open_questions`, `speakers`, and `follow_up_email`.
  - **Connections:** Linked to `Meeting Analyst`.

---

### 2.4 Quality Control & Curation

#### Overview
Validates model output viability. If extraction fails, it alerts via Slack. If successful, it normalizes owners against attendee rosters, parses relative dates, eliminates duplicates, and prepares records for output sinks.

#### Nodes Involved
- `Output Usable?` (`n8n-nodes-base.if`)
- `Parsing Failed` (`n8n-nodes-base.set`)
- `Alert on Failure` (`n8n-nodes-base.slack`)
- `Curate Action Items` (`n8n-nodes-base.code`)

#### Node Details

- **Output Usable?**
  - **Type & Technical Role:** Conditional evaluation node.
  - **Configuration:** Validates that `{{ $json.error === undefined && $json.output !== undefined && $json.output !== null }}`.
  - **Connections:** True branch leads to `Curate Action Items`; False branch leads to `Parsing Failed`.

- **Parsing Failed**
  - **Type & Technical Role:** Data editing node.
  - **Configuration:** Assigns failure log data and user alert notes.
  - **Connections:** Input from `Output Usable?` (false path); output connects to `Alert on Failure`.

- **Alert on Failure**
  - **Type & Technical Role:** Slack notification node.
  - **Configuration:** Posts failure notes to the specified Slack channel ID.
  - **Connections:** Input from `Parsing Failed`.

- **Curate Action Items**
  - **Type & Technical Role:** JavaScript Code node handling core business logic.
  - **Configuration:** Executes name matching algorithms against rosters, resolves relative date expressions (e.g., "by Friday", "tomorrow") against meeting dates, filters out duplicate tasks, computes quality flags, and compiles Markdown recaps and email fallbacks.
  - **Connections:** Input from `Output Usable?` (true path); output fans out to tracking, email, and Slack nodes.

---

### 2.5 Distribution & Logging

#### Overview
Distributes the curated meeting artifacts: upserts individual action items into Google Sheets, creates a draft email in Gmail, and sends summary cards and urgent item alerts to Slack channels.

#### Nodes Involved
- `Split Items for Tracker` (`n8n-nodes-base.code`)
- `Write Items to Tracker` (`n8n-nodes-base.googleSheets`)
- `Post Recap to Slack` (`n8n-nodes-base.slack`)
- `Draft Follow-up Email` (`n8n-nodes-base.gmail`)
- `High Priority Items?` (`n8n-nodes-base.if`)
- `Post First-Priority Items` (`n8n-nodes-base.slack`)

#### Node Details

- **Split Items for Tracker**
  - **Type & Technical Role:** JavaScript Code node.
  - **Configuration:** Flattens the action items array so each item maps to an individual row.
  - **Connections:** Input from `Curate Action Items`; output connects to `Write Items to Tracker`.

- **Write Items to Tracker**
  - **Type & Technical Role:** Google Sheets integration node.
  - **Configuration:** Operation: `appendOrUpdate`, matching columns set to `item_id`, sheet name: `Action Items`. Document ID set via placeholder `YOUR_GOOGLE_SHEET_ID`.
  - **Connections:** Input from `Split Items for Tracker`.
  - **Credentials Required:** Google OAuth2 API credentials.
  - **Edge Cases & Failure Types:** Missing spreadsheet tabs or unauthorized access will fail row updates.

- **Post Recap to Slack**
  - **Type & Technical Role:** Slack integration node.
  - **Configuration:** Operation: `post`, resource: `message`, selects channel by ID (`YOUR_SLACK_CHANNEL_ID`).
  - **Expressions/Variables:** Uses `{{ $json.recap_slack }}`.
  - **Connections:** Input from `Curate Action Items`.
  - **Credentials Required:** Slack API credentials.

- **Draft Follow-up Email**
  - **Type & Technical Role:** Gmail integration node.
  - **Configuration:** Operation: `create`, resource: `draft`, email type: `text`.
  - **Expressions/Variables:** Subject line uses `Recap and next steps — {{ $json.meeting_title }}`; message body uses `{{ $json.follow_up_email }}`.
  - **Connections:** Input from `Curate Action Items`.
  - **Credentials Required:** Google OAuth2 API credentials (with Gmail scope).

- **High Priority Items?**
  - **Type & Technical Role:** Conditional evaluation node.
  - **Configuration:** Evaluates whether `{{ $json.high_count }}` is greater than `0`.
  - **Connections:** True branch connects to `Post First-Priority Items`.

- **Post First-Priority Items**
  - **Type & Technical Role:** Slack integration node.
  - **Configuration:** Operation: `post`, resource: `message`, selects channel by ID (`YOUR_SLACK_CHANNEL_ID`).
  - **Expressions/Variables:** Uses `{{ $json.urgent_slack }}`.
  - **Connections:** Input from `High Priority Items?` (true path).

---

### 3. Summary Table

| Node Name | Node Type | Functional Role | Input Node(s) | Output Node(s) | Sticky Note |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Note - Overview | `n8n-nodes-base.stickyNote` | Documentation placeholder | None | None | ### How it works<br>This template is for anyone who runs meetings: it turns a raw transcript into minutes with a summary, decisions, open questions, and action items that carry an owner and a due date. A form takes the title, date, attendees and transcript. Text under 120 words stops before any model call. Transcripts over 24,000 characters are split, condensed part by part and merged, so long calls fit the model window. The analyst returns one JSON object: summary, decisions, risks, open questions, speakers and action items with owner, due date and priority. A quality pass matches owners to attendees and speakers, resolves dates like "by Friday" against the meeting date, drops duplicates and flags guesses. Rows go to a Google Sheets tracker keyed on item_id, so re-running a meeting updates them; the same run posts a Slack recap, creates a Gmail follow-up draft with no recipient, and sends a separate message for high-priority items. If the model fails twice, it posts one alert and writes nothing.<br><br>### Setup<br>1. Add an OpenAI credential to both model nodes; gpt-4o-mini is enough.<br>2. Add Google OAuth2 with Gmail and Sheets. Create a tab named `Action Items` with these row-1 headers: meeting_id, meeting_date, meeting_title, item_id, item_no, task, owner, owner_status, due_date, priority, context, status, created_at. Keep item_id as text; it is the match column.<br>3. Replace `YOUR_GOOGLE_SHEET_ID` in Write Items to Tracker and `YOUR_SLACK_CHANNEL_ID` in the three Slack nodes.<br>4. Slack is optional: delete its three nodes for rows and draft only.<br>5. Run one real transcript, check the rows, draft and recap, then share the form URL.<br><br>### Customization<br>The 120-word minimum and 24,000-character threshold sit in Normalise Intake; owner matching, duplicates and dates in Curate Action Items. Edit the analyst prompt and schema to change the minutes fields. |
| Note - Intake | `n8n-nodes-base.stickyNote` | Documentation placeholder | None | None | ## Intake and guards<br>The form takes title, date, attendees and transcript. The text is tidied, counted and keyed by meeting. Under 120 words the run stops here, before any model call. |
| Note - Long transcripts | `n8n-nodes-base.stickyNote` | Documentation placeholder | None | None | ## Long transcripts<br>Only transcripts over 24,000 characters take this path. Text is cut on line or sentence ends, condensed a part at a time, then merged into notes that replace the raw transcript. |
| Note - Extraction | `n8n-nodes-base.stickyNote` | Documentation placeholder | None | None | ## Extraction<br>One model call against one schema: summary, decisions, risks, open questions, speakers and action items with owner, due date and priority. |
| Note - Guard and quality pass | `n8n-nodes-base.stickyNote` | Documentation placeholder | None | None | ## Guard and quality pass<br>Unusable model output stops here instead of reaching the tracker. Good output gets owners matched to attendees and speakers, relative dates resolved, duplicates dropped and guesses flagged. |
| Note - Failure alert | `n8n-nodes-base.stickyNote` | Documentation placeholder | None | None | ## Failure alert<br>Two retries, then one message to Slack. Nothing is written to the sheet and no draft is created, so a failed run leaves no half recap behind. |
| Note - Outputs | `n8n-nodes-base.stickyNote` | Documentation placeholder | None | None | ## Outputs<br>Tracker rows upserted on item_id, so a re-run updates instead of duplicating. A Slack recap, an unsent Gmail draft, and a separate post when something is high priority. |
| Meeting Form | `n8n-nodes-base.formTrigger` | Triggers execution via web form submission | None | Normalise Intake | ## Intake and guards<br>The form takes title, date, attendees and transcript. The text is tidied, counted and keyed by meeting. Under 120 words the run stops here, before any model call. |
| Normalise Intake | `n8n-nodes-base.code` | Cleans form data and computes word/char counts | Meeting Form | Transcript Usable? | ## Intake and guards<br>The form takes title, date, attendees and transcript. The text is tidied, counted and keyed by meeting. Under 120 words the run stops here, before any model call. |
| Transcript Usable? | `n8n-nodes-base.if` | Validates minimum word count threshold (>= 120) | Normalise Intake | Long Transcript?, Reject Short Transcript | ## Intake and guards<br>The form takes title, date, attendees and transcript. The text is tidied, counted and keyed by meeting. Under 120 words the run stops here, before any model call. |
| Reject Short Transcript | `n8n-nodes-base.set` | Assigns rejection messaging for short transcripts | Transcript Usable? | None | ## Intake and guards<br>The form takes title, date, attendees and transcript. The text is tidied, counted and keyed by meeting. Under 120 words the run stops here, before any model call. |
| Long Transcript? | `n8n-nodes-base.if` | Checks if text length exceeds 24,000 characters | Transcript Usable? | Prepare Analyst Input, Split Transcript | ## Intake and guards<br>The form takes title, date, attendees and transcript. The text is tidied, counted and keyed by meeting. Under 120 words the run stops here, before any model call. |
| Split Transcript | `n8n-nodes-base.code` | Chunks long transcripts into segments | Long Transcript? | Summarise Chunk | ## Long transcripts<br>Only transcripts over 24,000 characters take this path. Text is cut on line or sentence ends, condensed a part at a time, then merged into notes that replace the raw transcript. |
| Summarise Chunk | `@n8n/n8n-nodes-langchain.chainLlm` | Summarizes individual transcript segments | Split Transcript, Chunk Model | Merge Chunk Notes | ## Long transcripts<br>Only transcripts over 24,000 characters take this path. Text is cut on line or sentence ends, condensed a part at a time, then merged into notes that replace the raw transcript. |
| Chunk Model | `@n8n/n8n-nodes-langchain.lmChatOpenAi` | LLM backend for chunk summarization | None | Summarise Chunk | ## Long transcripts<br>Only transcripts over 24,000 characters take this path. Text is cut on line or sentence ends, condensed a part at a time, then merged into notes that replace the raw transcript. |
| Merge Chunk Notes | `n8n-nodes-base.code` | Merges segmented chunk summaries into unified notes | Summarise Chunk | Prepare Analyst Input | ## Long transcripts<br>Only transcripts over 24,000 characters take this path. Text is cut on line or sentence ends, condensed a part at a time, then merged into notes that replace the raw transcript. |
| Prepare Analyst Input | `n8n-nodes-base.code` | Prepares final input payload for analysis | Long Transcript?, Merge Chunk Notes | Meeting Analyst | ## Extraction<br>One model call against one schema: summary, decisions, risks, open questions, speakers and action items with owner, due date and priority. |
| Meeting Analyst | `@n8n/n8n-nodes-langchain.chainLlm` | Extracts structured minutes using OpenAI | Prepare Analyst Input, OpenAI Chat Model, Minutes Schema | Output Usable? | ## Extraction<br>One model call against one schema: summary, decisions, risks, open questions, speakers and action items with owner, due date and priority. |
| OpenAI Chat Model | `@n8n/n8n-nodes-langchain.lmChatOpenAi` | LLM model (`gpt-4o-mini`) for meeting analysis | None | Meeting Analyst | ## Extraction<br>One model call against one schema: summary, decisions, risks, open questions, speakers and action items with owner, due date and priority. |
| Minutes Schema | `@n8n/n8n-nodes-langchain.outputParserStructured` | Enforces JSON output structure for extraction | None | Meeting Analyst | ## Extraction<br>One model call against one schema: summary, decisions, risks, open questions, speakers and action items with owner, due date and priority. |
| Output Usable? | `n8n-nodes-base.if` | Verifies successful model response parsing | Meeting Analyst | Curate Action Items, Parsing Failed | ## Guard and quality pass<br>Unusable model output stops here instead of reaching the tracker. Good output gets owners matched to attendees and speakers, relative dates resolved, duplicates dropped and guesses flagged. |
| Parsing Failed | `n8n-nodes-base.set` | Formats failure payload on parse error | Output Usable? | Alert on Failure | ## Failure alert<br>Two retries, then one message to Slack. Nothing is written to the sheet and no draft is created, so a failed run leaves no half recap behind. |
| Alert on Failure | `n8n-nodes-base.slack` | Posts extraction failure alert to Slack | Parsing Failed | None | ## Failure alert<br>Two retries, then one message to Slack. Nothing is written to the sheet and no draft is created, so a failed run leaves no half recap behind. |
| Curate Action Items | `n8n-nodes-base.code` | Matches owners, parses dates, deduplicates items | Output Usable? | Split Items for Tracker, Post Recap to Slack, Draft Follow-up Email, High Priority Items? | ## Guard and quality pass<br>Unusable model output stops here instead of reaching the tracker. Good output gets owners matched to attendees and speakers, relative dates resolved, duplicates dropped and guesses flagged. |
| Split Items for Tracker | `n8n-nodes-base.code` | Flattens items array for row insertion | Curate Action Items | Write Items to Tracker | ## Outputs<br>Tracker rows upserted on item_id, so a re-run updates instead of duplicating. A Slack recap, an unsent Gmail draft, and a separate post when something is high priority. |
| Write Items to Tracker | `n8n-nodes-base.googleSheets` | Upserts action items into Google Sheets tracker | Split Items for Tracker | None | ## Outputs<br>Tracker rows upserted on item_id, so a re-run updates instead of duplicating. A Slack recap, an unsent Gmail draft, and a separate post when something is high priority. |
| Post Recap to Slack | `n8n-nodes-base.slack` | Posts meeting recap markdown to Slack | Curate Action Items | None | ## Outputs<br>Tracker rows upserted on item_id, so a re-run updates instead of duplicating. A Slack recap, an unsent Gmail draft, and a separate post when something is high priority. |
| Draft Follow-up Email | `n8n-nodes-base.gmail` | Creates unsent Gmail follow-up draft | Curate Action Items | None | ## Outputs<br>Tracker rows upserted on item_id, so a re-run updates instead of duplicating. A Slack recap, an unsent Gmail draft, and a separate post when something is high priority. |
| High Priority Items? | `n8n-nodes-base.if` | Checks if any extracted action items are high priority | Curate Action Items | Post First-Priority Items | ## Outputs<br>Tracker rows upserted on item_id, so a re-run updates instead of duplicating. A Slack recap, an unsent Gmail draft, and a separate post when something is high priority. |
| Post First-Priority Items | `n8n-nodes-base.slack` | Broadcasts urgent action items alert to Slack | High Priority Items? | None | ## Outputs<br>Tracker rows upserted on item_id, so a re-run updates instead of duplicating. A Slack recap, an unsent Gmail draft, and a separate post when something is high priority. |

---

### 4. Reproducing the Workflow from Scratch

Follow these step-by-step instructions to rebuild the workflow manually in n8n:

1. **Create Form Trigger Node:**
   - Add a **Form Trigger** node named `Meeting Form`.
   - Set form title to `Meeting → minutes and action items`.
   - Add form fields: *Meeting title* (text, required), *Meeting date* (date), *Attendees (comma separated)* (text), and *Transcript* (textarea, required).
2. **Add Intake Normalization:**
   - Add a **Code** node named `Normalise Intake`. Connect `Meeting Form` output to it.
   - Set execution mode to `Run Once for All Items`. Paste JavaScript code to sanitize line breaks, parse comma-separated attendees into arrays, calculate word/character counts, and flag if character length exceeds `24000`.
3. **Add Transcript Guard:**
   - Add an **If** node named `Transcript Usable?`. Connect `Normalise Intake` to it.
   - Add condition: Left value `{{ $json.word_count }}` greater than or equal to `120`.
   - Add a **Set** node named `Reject Short Transcript`, connected to the `false` output branch, assigning cancellation notes.
4. **Add Long Transcript Handling:**
   - Connect the `true` branch of `Transcript Usable?` to an **If** node named `Long Transcript?`.
   - Add condition: Left value `{{ $json.long_transcript }}` equals boolean `true`.
   - **Short Path:** Connect the `false` output branch to a **Code** node named `Prepare Analyst Input`.
   - **Long Path:** Connect the `true` output branch to a **Code** node named `Split Transcript` to segment texts over 12,000 characters.
   - Connect `Split Transcript` to an Advanced AI **Basic LLM Chain** node named `Summarise Chunk`.
   - Attach an **OpenAI Chat Model** sub-node named `Chunk Model` (Model: `gpt-4o-mini`, Temperature: `0.1`) to `Summarise Chunk`.
   - Connect `Summarise Chunk` to a **Code** node named `Merge Chunk Notes`, and route its output into `Prepare Analyst Input`.
5. **Configure Meeting Analyst Chain:**
   - Connect `Prepare Analyst Input` to an Advanced AI **Basic LLM Chain** node named `Meeting Analyst`.
   - Configure parameters: Max retries `2`, wait time `3000ms`, error handling set to continue regular output. Use system prompt instructing the model to act as a structured meeting minutes parser.
   - Attach an **OpenAI Chat Model** sub-node named `OpenAI Chat Model` (Model: `gpt-4o-mini`, Temperature: `0.1`) and a **Structured Output Parser** sub-node named `Minutes Schema`.
   - Configure `Minutes Schema` with the JSON schema defining `summary`, `decisions`, `action_items` (task, owner, due_date, priority enum, context), `risks`, `open_questions`, `speakers`, and `follow_up_email`.
6. **Configure Output Validation & Failure Routing:**
   - Connect `Meeting Analyst` output to an **If** node named `Output Usable?`.
   - Condition: Left value `{{ $json.error === undefined && $json.output !== undefined && $json.output !== null }}` equals boolean `true`.
   - Connect the `false` branch to a **Set** node named `Parsing Failed`, then link it to a **Slack** node named `Alert on Failure` to post error notifications.
7. **Configure Curation Logic:**
   - Connect the `true` branch of `Output Usable?` to a **Code** node named `Curate Action Items`.
   - Implement logic to match owners against attendees/speakers, resolve relative dates (e.g., "tomorrow", "next week"), filter out duplicates, and assemble Markdown recaps and fallback email drafts.
8. **Configure Downstream Outputs:**
   - **Tracker Integration:** Connect `Curate Action Items` to a **Code** node named `Split Items for Tracker`, followed by a **Google Sheets** node named `Write Items to Tracker`. Set operation to `appendOrUpdate`, matching columns to `item_id`, sheet name to `Action Items`, and document ID to your spreadsheet ID (`YOUR_GOOGLE_SHEET_ID`). Requires Google OAuth2 credentials.
   - **Slack Recap:** Connect `Curate Action Items` to a **Slack** node named `Post Recap to Slack`. Set operation to `post`, resource to `message`, and select channel ID (`YOUR_SLACK_CHANNEL_ID`). Requires Slack credentials.
   - **Gmail Draft:** Connect `Curate Action Items` to a **Gmail** node named `Draft Follow-up Email`. Set operation to `create`, resource to `draft`, email type to `text`, subject line expression to `Recap and next steps — {{ $json.meeting_title }}`, and message body to `{{ $json.follow_up_email }}`. Requires Google OAuth2 credentials with Gmail scopes.
   - **Urgent Alerts:** Connect `Curate Action Items` to an **If** node named `High Priority Items?`. Condition: Left value `{{ $json.high_count }}` greater than `0`. Connect the `true` branch to a **Slack** node named `Post First-Priority Items` configured to post urgent tasks to your channel ID (`YOUR_SLACK_CHANNEL_ID`).

---

### 5. General Notes & Resources

| Note Content | Context or Link |
| :--- | :--- |
| Google Sheets Template Requirements | Ensure the target spreadsheet contains a sheet named `Action Items` with row-1 headers: `meeting_id`, `meeting_date`, `meeting_title`, `item_id`, `item_no`, `task`, `owner`, `owner_status`, `due_date`, `priority`, `context`, `status`, `created_at`. Keep `item_id` formatted as text. |
| Optional Integrations | Slack nodes (`Post Recap to Slack`, `Alert on Failure`, `Post First-Priority Items`) are optional and can be removed or disabled if Slack integration is not required. |