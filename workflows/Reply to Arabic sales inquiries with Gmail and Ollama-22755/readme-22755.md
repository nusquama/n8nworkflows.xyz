Reply to Arabic sales inquiries with Gmail and Ollama

https://n8nworkflows.xyz/workflows/reply-to-arabic-sales-inquiries-with-gmail-and-ollama-22755


# Reply to Arabic sales inquiries with Gmail and Ollama

### 1. Workflow Overview

This workflow is designed to automate the management and response process for incoming sales inquiries written in Arabic via Gmail. It monitors a designated inbox, extracts and cleans email content, utilizes a local AI model (Ollama running Qwen) to classify the message and generate structured outputs, and automatically replies to valid sales inquiries.

The operational logic is divided into the following functional blocks:
- **1.1 Email Intake & Preprocessing:** Polls the Gmail inbox, filters unread messages based on sender criteria, and normalizes headers, body text, and message flags via a custom JavaScript code node.
- **1.2 AI Processing & Classification:** Feeds the cleaned email data into an advanced AI agent powered by an Ollama chat model and a structured output parser to evaluate intent and draft appropriate Arabic responses.
- **1.3 Post-Processing & Output Routing:** Extracts classification results, routes messages according to their assigned category via a switch node, validates draft presence, and sends automated replies through Gmail.

---

### 2. Block-by-Block Analysis

#### 2.1 Email Intake & Preprocessing
- **Overview:** This block connects to Gmail to ingest unread messages from a specific sender filter and processes the raw payload into a standardized, clean data structure suitable for downstream AI analysis.
- **Nodes Involved:** `📥 Gmail Trigger`, `🔧 Extract Email Data`
- **Node Details:**
  - `📥 Gmail Trigger`
    - **Type & Role:** `n8n-nodes-base.gmailTrigger` (Trigger Node) - Periodically polls Gmail for unread messages.
    - **Configuration:** Polls every minute with search filters (`in:inbox from:example.invalid`, `readStatus: "unread"`). Simple mode is disabled (`false`).
    - **Inputs/Outputs:** Output connects to `🔧 Extract Email Data`.
    - **Edge Cases:** Authentication errors if OAuth2 tokens expire; missing trigger filters can ingest unintended emails.
  - `🔧 Extract Email Data`
    - **Type & Role:** `n8n-nodes-base.code` (Data Transformation) - Normalizes and cleans incoming email headers, bodies, and flags into flat attributes.
    - **Configuration:** Executes custom JavaScript to parse safe strings, clean HTML/whitespace from email bodies, truncate text to 3000 characters, and detect attachments, replies, and forwards.
    - **Expressions/Variables:** Uses `$input.all()` to pull raw message items.
    - **Inputs/Outputs:** Input from `📥 Gmail Trigger`; Output connects to `🤖 AI Email Classifier`.
    - **Edge Cases:** Failure to parse complex multi-part email structures or missing body fields defaults to snippets or empty strings.

#### 2.2 AI Processing & Classification
- **Overview:** This block sends the cleaned email context to an LLM running locally via Ollama. It applies strict system instructions in Arabic to categorize the intent (`action_required` vs `follow_up`) and construct a professional sales reply draft using a rigid JSON schema.
- **Nodes Involved:** `🤖 AI Email Classifier`, `Ollama Chat Model`, `Structured Output Parser`, `🎯 Extract Classification`
- **Node Details:**
  - `🤖 AI Email Classifier`
    - **Type & Role:** `@n8n/n8n-nodes-langchain.agent` (AI Agent) - Orchestrates the LLM prompt execution and parses responses.
    - **Configuration:** Uses a detailed system prompt defining classification rules (e.g., product inquiries vs. generic notifications) and formatting constraints for Arabic sales replies. Connected to an LLM and an Output Parser.
    - **Expressions/Variables:** Injects email parameters (`{{ $json.from }}`, `{{ $json.subject }}`, `{{ $json.bodyText }}`) into the prompt template.
    - **Inputs/Outputs:** Inputs from `🔧 Extract Email Data`, `Ollama Chat Model`, and `Structured Output Parser`; Output connects to `🎯 Extract Classification`.
    - **Edge Cases:** LLM hallucinations or failure to adhere strictly to JSON format; mitigated by downstream fallback handling.
  - `Ollama Chat Model`
    - **Type & Role:** `@n8n/n8n-nodes-langchain.lmChatOllama` (AI Language Model) - Connects n8n to a local Ollama server running the `qwen3.5:4b` model.
    - **Configuration:** Model set to `qwen3.5:4b` with thinking disabled.
    - **Inputs/Outputs:** Connects via `ai_languageModel` to `🤖 AI Email Classifier`.
    - **Edge Cases:** Connection refused errors if Ollama is not running or network endpoints (such as loopback or Docker host addresses) are incorrectly configured.
  - `Structured Output Parser`
    - **Type & Role:** `@n8n/n8n-nodes-langchain.outputParserStructured` (Output Parser) - Enforces a strict JSON schema requiring `category` (`action_required` or `follow_up`) and `replyDraft` properties.
    - **Configuration:** Manual schema configuration defining object types and required properties.
    - **Inputs/Outputs:** Connects via `ai_outputParser` to `🤖 AI Email Classifier`.
    - **Edge Cases:** Parsing errors if the model returns unexpected text outside the JSON specification.
  - `🎯 Extract Classification`
    - **Type & Role:** `n8n-nodes-base.code` (Data Transformation) - Validates and normalizes the AI classification payload.
    - **Configuration:** Runs once per item via JavaScript to extract JSON objects, handle malformed model outputs, and set safe default fallback values (`follow_up` category) if parsing fails.
    - **Inputs/Outputs:** Input from `🤖 AI Email Classifier`; Output connects to `🔀 Route by Category`.

#### 2.3 Post-Processing & Output Routing
- **Overview:** This block evaluates the categorized output, filters out non-actionable emails, confirms that a reply draft exists, and dispatches the automated Arabic response via Gmail.
- **Nodes Involved:** `🔀 Route by Category`, `If1`, `Reply to a message1`
- **Node Details:**
  - `🔀 Route by Category`
    - **Type & Role:** `n8n-nodes-base.switch` (Routing) - Directs workflow execution based on the email category string.
    - **Configuration:** Configured with multiple conditional rules (urgent, action_required, follow_up, newsletter, automated, spam_promo) with unmatched outputs disabled.
    - **Expressions/Variables:** Evaluates `={{ $json.category }}`.
    - **Inputs/Outputs:** Input from `🎯 Extract Classification`; Output index 1 (`action_required`) connects to `If1`.
  - `If1`
    - **Type & Role:** `n8n-nodes-base.if` (Conditional Check) - Verifies that the generated reply draft contains text before proceeding.
    - **Configuration:** Checks if the trimmed `replyDraft` property is not empty.
    - **Expressions/Variables:** Evaluates `={{ ($json.replyDraft ?? '').trim() }}` using a string `notEmpty` operator.
    - **Inputs/Outputs:** Input from `🔀 Route by Category`; Output (true branch) connects to `Reply to a message1`.
  - `Reply to a message1`
    - **Type & Role:** `n8n-nodes-base.gmail` (Action Node) - Sends an automated reply back to the original email thread.
    - **Configuration:** Operation set to `reply` using text email type, referencing the original message ID.
    - **Expressions/Variables:** Sets message content to `={{ $json.replyDraft }}` and message ID to `={{ $json.gmailId }}`.
    - **Inputs/Outputs:** Input from `If1` (true branch).
    - **Edge Cases:** Gmail API permission errors, missing message IDs, or sending replies to invalid recipients.

---

### 3. Summary Table

| Node Name | Node Type | Functional Role | Input Node(s) | Output Node(s) | Sticky Note |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `📥 Gmail Trigger` | `n8n-nodes-base.gmailTrigger` | Polls inbox for unread messages | None | `🔧 Extract Email Data` | Email intake<br>Connect Gmail<br>Start here |
| `🔧 Extract Email Data` | `n8n-nodes-base.code` | Cleans and structures raw email payload | `📥 Gmail Trigger` | `🤖 AI Email Classifier` | Email intake |
| `🤖 AI Email Classifier` | `@n8n/n8n-nodes-langchain.agent` | Analyzes context and drafts replies | `🔧 Extract Email Data`, `Ollama Chat Model`, `Structured Output Parser` | `🎯 Extract Classification` | Classify and draft |
| `Ollama Chat Model` | `@n8n/n8n-nodes-langchain.lmChatOllama` | Provides local LLM backend | None | `🤖 AI Email Classifier` | Connect Ollama |
| `Structured Output Parser` | `@n8n/n8n-nodes-langchain.outputParserStructured` | Enforces JSON schema constraints | None | `🤖 AI Email Classifier` | Classify and draft |
| `🎯 Extract Classification` | `n8n-nodes-base.code` | Parses and validates AI response output | `🤖 AI Email Classifier` | `🔀 Route by Category` | Classify and draft |
| `🔀 Route by Category` | `n8n-nodes-base.switch` | Routes emails by classification category | `🎯 Extract Classification` | `If1` | Reply in Gmail |
| `If1` | `n8n-nodes-base.if` | Validates non-empty reply draft text | `🔀 Route by Category` | `Reply to a message1` | Reply in Gmail |
| `Reply to a message1` | `n8n-nodes-base.gmail` | Sends reply message via Gmail API | `If1` | None | Connect Gmail<br>Reply in Gmail<br>Test both paths |

---

### 4. Reproducing the Workflow from Scratch

1. **Initialize Workflow:** Create a new workflow in n8n and set execution order to v1.
2. **Create Gmail Trigger:** Add a `Gmail Trigger` node. Set parameters to poll every minute, disable simple mode, set read status to unread, and configure the query search filter to `in:inbox from:example.invalid`. Connect a Gmail OAuth2 credential.
3. **Add Data Extraction Code Node:** Create a `Code` node named `🔧 Extract Email Data`. Paste the JavaScript parsing script to normalize headers, body text, and flags (`hasAttachments`, `isReply`, `isForward`). Connect the `Gmail Trigger` output to this node.
4. **Set Up AI Agent & Model:** 
   - Add an `AI Agent` node (`🤖 AI Email Classifier`).
   - Add an `Ollama Chat Model` node, configure it to use the `qwen3.5:4b` model, set the appropriate base URL (e.g., `http://127.0.0.1:11434`), and connect its output to the Agent's language model input.
   - Add a `Structured Output Parser` node, define the JSON schema with `category` (enum: `action_required`, `follow_up`) and `replyDraft` properties, and connect its output to the Agent's output parser input.
   - Configure the Agent's system prompt with the Arabic classification and response-generation rules, and bind the input data fields from `🔧 Extract Email Data`.
5. **Add Classification Extraction Code Node:** Create a `Code` node named `🎯 Extract Classification` to sanitize and parse the LLM output into standardized variables with fallback values. Connect the AI Agent's main output here.
6. **Configure Routing:**
   - Add a `Switch` node (`🔀 Route by Category`) taking input from the classification node. Set up conditions to route matching category strings, specifically targeting `action_required`.
   - Add an `If` node (`If1`) connected to the `action_required` output of the switch. Set the condition to verify that `={{ ($json.replyDraft ?? '').trim() }}` is not empty.
7. **Configure Gmail Reply Action:** Add a `Gmail` node configured with the `reply` operation, linking the same Gmail OAuth2 credential. Map `Message ID` to `={{ $json.gmailId }}` and `Message` to `={{ $json.replyDraft }}`. Connect the true output of the `If` node to this action node.
8. **Testing:** Perform a test run with a simulated sales inquiry email to verify correct categorization, draft generation, and outgoing reply dispatch.

---

### 5. General Notes & Resources

| Note Content | Context or Link |
| :--- | :--- |
| Adapted from the official n8n community template | [n8n template link](https://n8n.io/workflows/13463-auto-label-gmail-with-ollama-ai-and-draft-smart-replies/) |
| Instructions for setting up Google OAuth2 credentials for Gmail integration | [Gmail OAuth2 setup documentation](https://docs.n8n.io/integrations/builtin/credentials/google/oauth-single-service/) |
| Guide on connecting and running local models via Ollama in n8n | [Ollama setup documentation](https://docs.ollama.com/integrations/n8n) |