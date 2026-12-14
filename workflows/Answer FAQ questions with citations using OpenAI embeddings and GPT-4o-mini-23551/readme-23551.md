Answer FAQ questions with citations using OpenAI embeddings and GPT-4o-mini

https://n8nworkflows.xyz/workflows/answer-faq-questions-with-citations-using-openai-embeddings-and-gpt-4o-mini-23551


# Answer FAQ questions with citations using OpenAI embeddings and GPT-4o-mini

### 1. Workflow Overview

This workflow implements an automated FAQ Question-Answering system driven by OpenAI-compatible embeddings and chat completion models. It is designed for residential service desks, customer support, or documentation lookups where strict grounding against authorized content is required to prevent hallucinations. The system avoids the complexity and infrastructure overhead of a dedicated vector database by embedding the FAQ items directly within the workflow runtime.

The processing pipeline is organized into the following logical blocks:
- **1.1 Input Reception & Configuration:** Ingests user questions either via a production webhook (`POST /webhook/faq-answer`) or a manual testing trigger, and establishes global settings (models, similarity threshold, and refusal text).
- **1.2 Embedding & Retrieval:** Loads the comprehensive FAQ dataset, formats payloads, requests embeddings for both the user question and all FAQ entries from an external provider, and calculates cosine similarities in-memory to filter and rank the top matching documents.
- **1.3 Gating, Generation, & Verification:** Evaluates whether top similarity scores clear a defined threshold; if not, it triggers a fast refusal. If matched, it structures an engineered prompt forcing strict citations, queries an LLM chat model, and runs a secondary validation code check to confirm that cited sources match valid retrieved documents before responding via webhook.

---

### 2. Block-by-Block Analysis

#### 2.1 Block 1: Input Reception & Configuration
- **Overview:** This block acts as the entry point for the workflow, gathering inputs from external clients or test harnesses while setting core runtime parameters like API base URLs, active models, and strict policy limits.
- **Nodes Involved:** 
  - `Question webhook`
  - `Manual test`
  - `Sample question`
  - `Config`
- **Node Details:**
  - **Question webhook**
    - *Type & Technical Role:* `n8n-nodes-base.webhook` — Receives external HTTP POST requests containing user questions.
    - *Configuration Choices:* Path set to `faq-answer`, HTTP method set to `POST`, response mode configured for explicit node response.
    - *Key Expressions/Variables:* Expects incoming JSON payload matching `{"question": "..."}`.
    - *Input/Output Connections:* Output links to `Config`.
    - *Edge Cases/Failures:* Malformed JSON payloads or missing fields can lead downstream if not caught; timeouts if upstream client drops connection.
  - **Manual test**
    - *Type & Technical Role:* `n8n-nodes-base.manualTrigger` — Initiates the workflow interactively inside the n8n editor.
    - *Configuration Choices:* Default manual trigger parameters.
    - *Input/Output Connections:* Output links to `Sample question`.
    - *Edge Cases/Failures:* None.
  - **Sample question**
    - *Type & Technical Role:* `n8n-nodes-base.code` — Simulates production JSON input structures for testing inside the editor.
    - *Configuration Choices:* JavaScript block wrapping a static test question (`What is the longest a parcel can stay at the desk?`).
    - *Input/Output Connections:* Input from `Manual test`; output links to `Config`.
    - *Edge Cases/Failures:* None.
  - **Config**
    - *Type & Technical Role:* `n8n-nodes-base.set` — Central storage for global operational constants and environment variables.
    - *Configuration Choices:* Assigns string and numeric fields: `llm_base_url` (`https://api.openai.com/v1`), `chat_model` (`gpt-4o-mini`), `embedding_model` (`text-embedding-3-small`), `score_threshold` (`0.5`), `top_k` (`4`), and `refusal_text`.
    - *Input/Output Connections:* Inputs from `Question webhook` and `Sample question`; output links to `FAQ entries (replace with yours)`.
    - *Edge Cases/Failures:* Invalid data types in numerical constants (`score_threshold`, `top_k`) will disrupt calculations downstream.

#### 2.2 Block 2: Embedding & Retrieval
- **Overview:** Prepares the local FAQ knowledge base, formats vector generation payloads, executes embedding requests, and performs in-memory vector similarity scoring to isolate relevant source paragraphs.
- **Nodes Involved:**
  - `FAQ entries (replace with yours)`
  - `Embed question and entries`
  - `Rank entries by similarity`
- **Node Details:**
  - **FAQ entries (replace with yours)**
    - *Type & Technical Role:* `n8n-nodes-base.code` — Stores structured FAQ items, sanitizes user input strings, and merges inputs into a batch embedding array payload.
    - *Configuration Choices:* Array of 24 categorized FAQ strings prefixed with IDs like `[FAQ-01]`. Extracts incoming query strings from webhook or test payloads, trimming length to a maximum of 1,000 characters.
    - *Input/Output Connections:* Input from `Config`; output links to `Embed question and entries`.
    - *Edge Cases/Failures:* Throws an error if the incoming question string evaluates to empty or missing.
  - **Embed question and entries**
    - *Type & Technical Role:* `n8n-nodes-base.httpRequest` — Communicates with an OpenAI-compatible `/embeddings` API endpoint.
    - *Configuration Choices:* POST method, URL derived dynamically from `Config` node base URL, timeout set to 120,000ms, uses Generic Header Authentication (`Authorization: Bearer <API_KEY>`).
    - *Input/Output Connections:* Input from `FAQ entries (replace with yours)`; output links to `Rank entries by similarity`.
    - *Edge Cases/Failures:* Authentication errors, API rate-limits, model name mismatches, or network timeouts from the endpoint provider.
  - **Rank entries by similarity**
    - *Type & Technical Role:* `n8n-nodes-base.code` — Computes mathematical cosine similarities between the embedded question vector and every retrieved entry vector.
    - *Configuration Choices:* In-memory vector normalization and dot-product calculations using JavaScript arrays; sorts items descending by score, filters by `score_threshold`, and slices to `top_k`.
    - *Input/Output Connections:* Input from `Embed question and entries`; output links to `Any entry above threshold?`.
    - *Edge Cases/Failures:* Dimension mismatch between returned vectors and source counts throws runtime errors.

#### 2.3 Block 3: Gating, Generation, & Verification
- **Overview:** Evaluates retrieval confidence, invokes LLM chat completions only for qualified queries, enforces rigid citation guidelines, and validates output integrity before returning the response.
- **Nodes Involved:**
  - `Any entry above threshold?`
  - `Build answer request`
  - `Call chat model`
  - `Verify citations`
  - `Fixed refusal (no model call)`
  - `Return answer`
- **Node Details:**
  - **Any entry above threshold?**
    - *Type & Technical Role:* `n8n-nodes-base.if` — Routes workflow execution based on context retrieval success.
    - *Configuration Choices:* Evaluates boolean expression `{{ $json.has_context }}` against `true`.
    - *Input/Output Connections:* Input from `Rank entries by similarity`; true branch routes to `Build answer request`, false branch routes to `Fixed refusal (no model call)`.
    - *Edge Cases/Failures:* Loose type validation settings could cause false branch routing if booleans are returned as strings.
  - **Build answer request**
    - *Type & Technical Role:* `n8n-nodes-base.code` — Constructs a detailed system prompt with embedded context rules and user query payloads for chat models.
    - *Configuration Choices:* Temperature set to `0`, max tokens set to `400`. Combines top hit texts inside `<context>` XML blocks.
    - *Input/Output Connections:* Input from `Any entry above threshold?` (true branch); output links to `Call chat model`.
    - *Edge Cases/Failures:* Exceeding model token limits if `top_k` or FAQ length is excessively high.
  - **Call chat model**
    - *Type & Technical Role:* `n8n-nodes-base.httpRequest` — Queries an OpenAI-compatible `/chat/completions` API endpoint.
    - *Configuration Choices:* POST method, URL dynamically resolved to `/chat/completions`, timeout set to 180,000ms, Generic Header Authentication (`Authorization: Bearer <API_KEY>`).
    - *Input/Output Connections:* Input from `Build answer request`; output links to `Verify citations`.
    - *Edge Cases/Failures:* Upstream model errors, provider rate limits, or context window rejections.
  - **Verify citations**
    - *Type & Technical Role:* `n8n-nodes-base.code` — Parses LLM text responses to guarantee that referenced FAQ IDs exist within the verified retrieval set.
    - *Configuration Choices:* Regular expression parsing for `Source:` blocks and ID extractions (`[A-Z]+-\d+`). Fallbacks to refusal text if hallucinations or missing citations are detected.
    - *Input/Output Connections:* Input from `Call chat model`; output links to `Return answer`.
    - *Edge Cases/Failures:* Edge formatting deviations by the LLM can trigger false positive security blockages.
  - **Fixed refusal (no model call)**
    - *Type & Technical Role:* `n8n-nodes-base.code` — Instantiates a standardized refusal payload when similarity checks fail prior to chat model invocation.
    - *Configuration Choices:* Pulls `refusal_text` from the `Config` node, setting status flags to `refused_no_match`.
    - *Input/Output Connections:* Input from `Any entry above threshold?` (false branch); output links to `Return answer`.
    - *Edge Cases/Failures:* None.
  - **Return answer**
    - *Type & Technical Role:* `n8n-nodes-base.respondToWebhook` — Delivers the final JSON response payload back to the webhook client.
    - *Configuration Choices:* Responds with JSON data stringified from the active item stream.
    - *Input/Output Connections:* Inputs from `Verify citations` and `Fixed refusal (no model call)`.
    - *Edge Cases/Failures:* Client connection drops prior to response write operations.

---

### 3. Summary Table

| Node Name | Node Type | Functional Role | Input Node(s) | Output Node(s) | Sticky Note |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Overview | n8n-nodes-base.stickyNote | Workflow documentation & setup instructions | None | None | ## Answer questions from your FAQ with citations, and refuse when the FAQ doesn't cover it<br><br>### How it works<br>A question arrives by webhook (or use **Manual test**). The workflow embeds the question and every FAQ entry with an OpenAI-compatible embeddings API, ranks entries by cosine similarity in a Code node, and keeps the top matches above a score threshold. **If nothing clears the threshold, it returns a fixed refusal and never calls the chat model.** Otherwise the model answers only from the retrieved entries and must end with `Source: FAQ-xx`. A final Code node checks the reply: if it cites an ID that wasn't retrieved, or cites nothing, the answer is replaced by the refusal and the reason is returned. No vector database is needed for FAQs of up to a few hundred entries.<br><br>### Setup<br>1. In **Config** set `llm_base_url`, `chat_model`, `embedding_model` (e.g. OpenAI `text-embedding-3-small`, or Ollama `bge-m3`) and `score_threshold`.<br>2. Select one Header Auth credential (`Authorization` / `Bearer YOUR_KEY`) on both HTTP nodes.<br>3. Replace the synthetic entries in **FAQ entries (replace with yours)**. Keep one entry per paragraph, each starting with an ID like `[FAQ-01]`.<br>4. Run **Manual test**, then publish and POST `{\"question\": \"...\"}` to `/webhook/faq-answer`.<br><br>### Customization<br>Re-tune `score_threshold` whenever you change the embedding model: run 10 answerable and 5 out-of-scope questions, then put the threshold between their top scores. Edit the refusal line and the assistant role in **Config** and **Build answer request**. |
| Section: input | n8n-nodes-base.stickyNote | Visual container for input nodes | None | None | ## Question in<br>Webhook for production, manual trigger for testing. All settings are in **Config**. |
| Section: retrieve | n8n-nodes-base.stickyNote | Visual container for retrieval and similarity steps | None | None | ## Retrieve in code<br>Embed question + entries, rank by cosine similarity, apply the threshold. |
| Section: answer | n8n-nodes-base.stickyNote | Visual container for generation and verification steps | None | None | ## Answer only from sources<br>No match = fixed refusal without a model call. Citations are verified in code. |
| Warning: threshold | n8n-nodes-base.stickyNote | Advisory warning regarding model-specific threshold adjustments | None | None | ## Re-tune on model change<br>Scores differ a lot between embedding models. Test before going live. |
| Question webhook | n8n-nodes-base.webhook | Ingests production HTTP POST webhook requests | None | Config | |
| Manual test | n8n-nodes-base.manualTrigger | Initiates workflow manually in the editor UI | None | Sample question | |
| Sample question | n8n-nodes-base.code | Provides mock input data for testing workflows | Manual test | Config | |
| Config | n8n-nodes-base.set | Assigns global workflow configuration variables | Question webhook, Sample question | FAQ entries (replace with yours) | |
| FAQ entries (replace with yours) | n8n-nodes-base.code | Stores community FAQ database and prepares embedding payloads | Config | Embed question and entries | |
| Embed question and entries | n8n-nodes-base.httpRequest | Fetches vector embeddings from external API | FAQ entries (replace with yours) | Rank entries by similarity | |
| Rank entries by similarity | n8n-nodes-base.code | Calculates cosine similarity scores and filters matches | Embed question and entries | Any entry above threshold? | |
| Any entry above threshold? | n8n-nodes-base.if | Routes execution path based on retrieval matching | Rank entries by similarity | Build answer request, Fixed refusal (no model call) | |
| Build answer request | n8n-nodes-base.code | Constructs prompt messages and LLM request body | Any entry above threshold? | Call chat model | |
| Call chat model | n8n-nodes-base.httpRequest | Queries the LLM chat completion endpoint | Build answer request | Verify citations | |
| Verify citations | n8n-nodes-base.code | Validates LLM outputs against retrieved citations | Call chat model | Return answer | |
| Fixed refusal (no model call) | n8n-nodes-base.code | Generates direct fallback responses when retrieval fails | Any entry above threshold? | Return answer | |
| Return answer | n8n-nodes-base.respondToWebhook | Sends JSON response to caller | Verify citations, Fixed refusal (no model call) | None | |

---

### 4. Reproducing the Workflow from Scratch

1. **Create Entry Points:**
   - Add a **Webhook** node (`n8n-nodes-base.webhook`). Set HTTP Method to `POST`, Path to `faq-answer`, and Response Mode to `Response Node`.
   - Add a **Manual Trigger** node (`n8n-nodes-base.manualTrigger`).
   - Add a **Code** node named `Sample question` (`n8n-nodes-base.code`), connected downstream from the Manual Trigger. Set JavaScript code to simulate a webhook body:
     ```javascript
     return [{ json: { body: { question: 'What is the longest a parcel can stay at the desk?' } } }];
     ```

2. **Configure Global Variables:**
   - Add a **Set** node named `Config` (`n8n-nodes-base.set`). Connect both `Question webhook` and `Sample question` to this node.
   - Define the following assignments:
     - `llm_base_url` (String): `https://api.openai.com/v1`
     - `chat_model` (String): `gpt-4o-mini`
     - `embedding_model` (String): `text-embedding-3-small`
     - `score_threshold` (Number): `0.5`
     - `top_k` (Number): `4`
     - `refusal_text` (String): `I couldn't find a reliable answer to that in our FAQ. Please contact the service desk directly (Mon–Fri 08:00–21:00).`

3. **Set Up Knowledge Base & Embeddings:**
   - Add a **Code** node named `FAQ entries (replace with yours)` (`n8n-nodes-base.code`). Connect `Config` to it. Populate it with your array of FAQ entries formatted with bracketed IDs (e.g., `"[FAQ-01] ..."`), and add logic to sanitize and package the incoming question with the entries.
   - Add an **HTTP Request** node named `Embed question and entries` (`n8n-nodes-base.httpRequest`). Connect `FAQ entries (replace with yours)` to it.
     - Method: `POST`
     - URL: `={{ $('Config').first().json.llm_base_url.replace(/\/$/, '') }}/embeddings`
     - Authentication: Generic Credential Type -> Header Auth (`Authorization: Bearer <API_KEY>`)
     - Body Content Type: JSON (`={{ JSON.stringify($json.request) }}`)

4. **Add Retrieval & Similarity Logic:**
   - Add a **Code** node named `Rank entries by similarity` (`n8n-nodes-base.code`). Connect `Embed question and entries` to it.
   - Implement cosine similarity calculations comparing index `0` (question vector) against indices `1` through `N` (FAQ vectors), filter by `score_threshold`, and slice by `top_k`.
   - Add an **If** node named `Any entry above threshold?` (`n8n-nodes-base.if`). Connect `Rank entries by similarity` to it. Configure conditions to check `{{ $json.has_context }}` equals `true`.

5. **Build Generation & Verification Branches:**
   - **True Branch (Match Found):**
     - Add a **Code** node named `Build answer request` (`n8n-nodes-base.code`) connected to the `true` output of the If node. Format system prompts constraining answers strictly to retrieved context.
     - Add an **HTTP Request** node named `Call chat model` (`n8n-nodes-base.httpRequest`).
       - Method: `POST`
       - URL: `={{ $('Config').first().json.llm_base_url.replace(/\/$/, '') }}/chat/completions`
       - Authentication: Header Auth (same credential as embeddings)
       - Body Content Type: JSON (`={{ JSON.stringify($json.request) }}`)
     - Add a **Code** node named `Verify citations` (`n8n-nodes-base.code`). Parse model output, extract citations, and verify they belong to retrieved items.
   - **False Branch (No Match):**
     - Add a **Code** node named `Fixed refusal (no model call)` (`n8n-nodes-base.code`) connected to the `false` output of the If node to return a fast refusal payload.

6. **Finalize Response Delivery:**
   - Add a **Respond to Webhook** node named `Return answer` (`n8n-nodes-base.respondToWebhook`). Connect outputs from both `Verify citations` and `Fixed refusal (no model call)` into this node. Configure response body to return `={{ JSON.stringify($json) }}`.

---

### 5. General Notes & Resources

| Note Content | Context or Link |
| :--- | :--- |
| Model Embedding Threshold Tuning | Scores vary significantly between embedding models (e.g., OpenAI text-embedding models vs. local Ollama bge-m3 models). Always run a validation set of in-scope and out-of-scope questions before production deployment. |
| Vector Database Optionality | For knowledge bases under a few hundred entries, in-memory cosine similarity execution inside n8n Code nodes eliminates external database dependencies. |