Run a WhatsApp support agent with Nodium and OpenAI

https://n8nworkflows.xyz/workflows/run-a-whatsapp-support-agent-with-nodium-and-openai-23414


# Run a WhatsApp support agent with Nodium and OpenAI

### 1. Workflow Overview

This workflow implements an automated WhatsApp customer support agent powered by Nodium and OpenAI. Its primary purpose is to receive incoming WhatsApp messages, authenticate them securely, process text or voice notes using an AI language model trained on specific business data, and automatically handle conversation escalation (human handover) when requested by the customer.

The processing logic is divided into the following sequential blocks:
- **1.1 Webhook Reception and Security Verification:** Receives incoming HTTP POST requests from Nodium, extracts the raw body, computes an HMAC-SHA256 signature using a shared secret, and validates both the signature and the request timestamp to prevent replay attacks.
- **1.2 Settings Initialization:** Establishes global configuration parameters, including business information, API base URLs, handover trigger words, and fallback replies.
- **1.3 Message Routing and Handover Management:** Analyzes the event payload, manages stateful pauses for human-agent escalation using workflow static data, and categorizes inbound messages into text, voice, media, or handover requests.
- **1.4 Media Processing and Transcription:** Downloads voice notes from the Nodium API, formats their file extensions correctly, and transcribes them into text using OpenAI's audio transcription model.
- **1.5 AI Processing and Response Delivery:** Triggers a "typing" indicator via the Nodium API, queries an OpenAI chat model configured with business-specific context and a sliding window conversation memory, and sends the generated response back to the customer with idempotency controls.

---

### 2. Block-by-Block Analysis

#### Block 1.1: Webhook Reception and Security Verification
- **Overview:** This block captures incoming webhook events from Nodium, reads the raw payload to preserve binary and string integrity, computes the expected cryptographic signature, and drops unauthorized or stale requests.
- **Nodes Involved:** 
  - `WhatsApp message received`
  - `Read raw body`
  - `Compute signature`
  - `Valid signature?`

- **Node Details:**
  - **WhatsApp message received**
    - Type and Role: Webhook trigger node (`n8n-nodes-base.webhook`). Listens for incoming HTTP POST requests.
    - Configuration: Configured for path `nodium-whatsapp-agent`, HTTP method `POST`, with `rawBody: true` enabled to ensure the exact payload bytes are available for cryptographic verification.
    - Input/Output: No inputs; outputs to `Read raw body`.
    - Edge Cases: Unauthorized requests or timeout errors if Nodium fails to reach the instance.
  - **Read raw body**
    - Type and Role: Data extraction node (`n8n-nodes-base.extractFromFile`). Extracts the text representation from the raw binary body.
    - Configuration: Operation set to `text`, destination key set to `rawBody`, binary property set to `data`.
    - Input/Output: Input from `WhatsApp message received`; outputs to `Compute signature`.
  - **Compute signature**
    - Type and Role: Crypto node (`n8n-nodes-base.crypto`). Generates an HMAC-SHA256 hash to verify authenticity.
    - Configuration: Action set to `hmac`, algorithm set to `SHA256`, encoding set to `hex`. Uses the expression `={{ (($json.headers['x-nodium-signature'] || '').split(',').find(p => p.startsWith('t=')) || 't=').slice(2) }}.{{ $json.rawBody }}` to parse the timestamp and concatenate it with the raw body.
    - Input/Output: Input from `Read raw body`; outputs to `Valid signature?`.
  - **Valid signature?**
    - Type and Role: IF condition node (`n8n-nodes-base.if`). Evaluates whether the computed signature matches the header and ensures the request is less than 5 minutes old.
    - Configuration: Validates cryptographic match via `v1=` extraction and verifies timestamp drift using `Math.abs(Date.now() / 1000 - Number(...)) <= 300`.
    - Input/Output: Input from `Compute signature`; true branch outputs to `Settings`, false branch terminates execution.

---

#### Block 1.2: Settings Initialization
- **Overview:** Centralizes all operational parameters, business descriptions, escalation rules, and API endpoints used across downstream HTTP requests and AI prompts.
- **Nodes Involved:** 
  - `Settings`

- **Node Details:**
  - **Settings**
    - Type and Role: Set (Edit Fields) node (`n8n-nodes-base.set`). Defines static parameters for the execution context.
    - Configuration: Assigns values including `nodiumApiUrl`, `businessInfo`, `handoverReply`, `textOnlyReply`, `handoverWords`, and `handoverHours`.
    - Input/Output: Input from `Valid signature?` (True branch); outputs to `Read the message`.

---

#### Block 1.3: Message Routing and Handover Management
- **Overview:** Evaluates the incoming event structure, checks persistent conversation state to respect ongoing human handovers, and routes messages based on content type.
- **Nodes Involved:** 
  - `Read the message`
  - `Route the message`

- **Node Details:**
  - **Read the message**
    - Type and Role: Code node (`n8n-nodes-base.code`). Executes custom JavaScript to parse message metadata and manage static workflow state.
    - Configuration: Runs once per item. Accesses `$getWorkflowStaticData('global')` to track conversation IDs under active handover pauses (`handoverHours`). Detects trigger keywords (`handoverWords`) using regex and classifies events into `text`, `voice`, `handover`, `media`, or `ignore`.
    - Input/Output: Input from `Settings`; outputs to `Route the message`.
    - Edge Cases: Malformed event structures or missing data properties; handled via optional chaining (`?.`).
  - **Route the message**
    - Type and Role: Switch node (`n8n-nodes-base.switch`). Branches the workflow execution based on the evaluated route classification.
    - Configuration: Evaluates rules matching `$json.route` to `text`, `voice`, `handover`, or `media`.
    - Input/Output: Input from `Read the message`; outputs to `Show typing` (Text), `Download the voice note` (Voice), `Tell the customer a person will answer` (Handover), or `Ask to type instead` (Media).

---

#### Block 1.4: Media Processing and Transcription
- **Overview:** Downloads audio files from Nodium, normalizes their file extensions, and transcribes them using OpenAI.
- **Nodes Involved:** 
  - `Download the voice note`
  - `Name the audio file`
  - `Transcribe the voice note`

- **Node Details:**
  - **Download the voice note**
    - Type and Role: HTTP Request node (`n8n-nodes-base.httpRequest`). Retrieves binary audio data from Nodium.
    - Configuration: Method `GET`, URL constructed from `nodiumApiUrl` and message ID. Response format set to return binary file data. Uses `HttpBearerAuth`.
    - Input/Output: Input from `Route the message` (Voice branch); outputs to `Name the audio file`.
    - Edge Cases: API timeouts or missing audio assets; error handling configured with `onError: continueRegularOutput`.
  - **Name the audio file**
    - Type and Role: Code node (`n8n-nodes-base.code`). Injects appropriate file extensions into binary metadata.
    - Configuration: Maps MIME types (`audio/mpeg`, `audio/mp4`, `audio/wav`, `audio/webm`) to valid extensions (`mp3`, `m4a`, `wav`, `webm`) so OpenAI can process the stream correctly.
    - Input/Output: Input from `Download the voice note`; outputs to `Transcribe the voice note`.
  - **Transcribe the voice note**
    - Type and Role: OpenAI node (`@n8n/n8n-nodes-langchain.openAi`). Converts audio binary data to text.
    - Configuration: Resource set to `audio`, operation set to `transcribe`. Requires an OpenAI credential.
    - Input/Output: Input from `Name the audio file`; outputs to `Show typing`.
    - Error Handling: Configured with `onError: continueRegularOutput` to gracefully handle unreadable audio.

---

#### Block 1.5: AI Processing and Response Delivery
- **Overview:** Sends typing indicators, generates context-aware responses using an OpenAI model with memory, and dispatches the final reply to Nodium.
- **Nodes Involved:** 
  - `Show typing`
  - `Support agent`
  - `OpenAI chat model`
  - `Conversation memory`
  - `Send the agent's reply`
  - `Tell the customer a person will answer`
  - `Ask to type instead`

- **Node Details:**
  - **Show typing**
    - Type and Role: HTTP Request node (`n8n-nodes-base.httpRequest`). Notifies Nodium to display a typing indicator in the WhatsApp chat.
    - Configuration: Method `POST`, URL points to `/conversations/{conversation_id}/typing`. Uses `HttpBearerAuth`.
    - Input/Output: Inputs from `Route the message` (Text branch) and `Transcribe the voice note`; outputs to `Support agent`.
  - **Support agent**
    - Type and Role: Advanced AI Agent node (`@n8n/n8n-nodes-langchain.agent`). Coordinates prompt generation, context retrieval, and model interaction.
    - Configuration: System message injects business settings and visitor details. Dynamically handles text inputs or transcription prefixed with `[Voice note]`.
    - Input/Output: Inputs from `Show typing`, `OpenAI chat model`, and `Conversation memory`; outputs to `Send the agent's reply`.
  - **OpenAI chat model**
    - Type and Role: Language Model node (`@n8n/n8n-nodes-langchain.lmChatOpenAi`). Provides the underlying text generation model.
    - Configuration: Model selected as `gpt-4o-mini`. Requires an OpenAI API credential.
    - Input/Output: Connects to `Support agent` via `ai_languageModel`.
  - **Conversation memory**
    - Type and Role: Memory Buffer Window node (`@n8n/n8n-nodes-langchain.memoryBufferWindow`). Maintains short-term conversational context.
    - Configuration: Session key evaluated from conversation ID (`body.data.conversation_id`), context window length set to `10` messages.
    - Input/Output: Connects to `Support agent` via `ai_memory`.
  - **Send the agent's reply**
    - Type and Role: HTTP Request node (`n8n-nodes-base.httpRequest`). Posts the AI-generated response back to Nodium.
    - Configuration: Method `POST`, URL points to `/messages`. JSON body includes channel ID, recipient, message type `text`, output text, and an idempotency key (`reply-{event_id}`). Uses `HttpBearerAuth`.
    - Input/Output: Input from `Support agent`; terminates branch.
  - **Tell the customer a person will answer**
    - Type and Role: HTTP Request node (`n8n-nodes-base.httpRequest`). Sends an automated escalation message when handover keywords are detected.
    - Configuration: Method `POST`, URL points to `/messages`. Sends `handoverReply` text with idempotency protection. Uses `HttpBearerAuth`.
    - Input/Output: Input from `Route the message` (Handover branch); terminates branch.
  - **Ask to type instead**
    - Type and Role: HTTP Request node (`n8n-nodes-base.httpRequest`). Sends a fallback prompt when unsupported media (images, files) is received.
    - Configuration: Method `POST`, URL points to `/messages`. Sends `textOnlyReply` text. Uses `HttpBearerAuth`.
    - Input/Output: Input from `Route the message` (Media branch); terminates branch.

---

### 3. Summary Table

| Node Name | Node Type | Functional Role | Input Node(s) | Output Node(s) | Sticky Note |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Overview | n8n-nodes-base.stickyNote | Documentation and setup instructions | None | None | ## WhatsApp AI support agent with Nodium... [API reference](https://nodium.io/en/docs/api) |
| Receive and verify | n8n-nodes-base.stickyNote | Section grouping for security checks | None | None | ## 1. Receive and verify<br>Only calls signed with your webhook secret... |
| Your settings | n8n-nodes-base.stickyNote | Section grouping for configuration | None | None | ## 2. Your settings<br>Edit this node: your business information... |
| Route note | n8n-nodes-base.stickyNote | Section grouping for message routing | None | None | ## 3. Route the message<br>Text and button replies go to the agent... |
| Reply note | n8n-nodes-base.stickyNote | Section grouping for response actions | None | None | ## 4. Reply<br>Top: the handover message. Middle: voice notes... |
| Paste your secret | n8n-nodes-base.stickyNote | Credential placement indicator | None | None | Paste your `whsec_...` webhook secret here. |
| WhatsApp message received | n8n-nodes-base.webhook | Receives inbound HTTP webhook events | None | Read raw body | |
| Read raw body | n8n-nodes-base.extractFromFile | Extracts raw body text from binary data | WhatsApp message received | Compute signature | |
| Compute signature | n8n-nodes-base.crypto | Generates HMAC-SHA256 expected signature | Read raw body | Valid signature? | |
| Valid signature? | n8n-nodes-base.if | Validates signature match and timestamp age | Compute signature | Settings (True), None (False) | |
| Settings | n8n-nodes-base.set | Defines business details and runtime parameters | Valid signature? | Read the message | |
| Support agent | @n8n/n8n-nodes-langchain.agent | Orchestrates prompt and AI response generation | Show typing, OpenAI chat model, Conversation memory | Send the agent's reply | |
| OpenAI chat model | @n8n/n8n-nodes-langchain.lmChatOpenAi | Provides gpt-4o-mini language model | None | Support agent | |
| Conversation memory | @n8n/n8n-nodes-langchain.memoryBufferWindow | Maintains sliding window conversation history | None | Support agent | |
| Send the agent's reply | n8n-nodes-base.httpRequest | Posts AI text reply via Nodium API | Support agent | None | |
| Tell the customer a person will answer | n8n-nodes-base.httpRequest | Posts handover notification reply via Nodium API | Route the message | None | |
| Ask to type instead | n8n-nodes-base.httpRequest | Posts fallback media reply via Nodium API | Route the message | None | |
| Read the message | n8n-nodes-base.code | Parses payload, handles stateful handover pauses | Settings | Route the message | |
| Route the message | n8n-nodes-base.switch | Branches execution based on message route type | Read the message | Show typing, Download the voice note, Tell the customer a person will answer, Ask to type instead | |
| Show typing | n8n-nodes-base.httpRequest | Triggers typing status indicator in Nodium | Route the message, Transcribe the voice note | Support agent | |
| Download the voice note | n8n-nodes-base.httpRequest | Downloads binary audio file from Nodium API | Route the message | Name the audio file | |
| Name the audio file | n8n-nodes-base.code | Assigns proper file extension for transcription | Download the voice note | Transcribe the voice note | |
| Transcribe the voice note | @n8n/n8n-nodes-langchain.openAi | Transcribes audio file binary to text | Name the audio file | Show typing | |

---

### 4. Reproducing the Workflow from Scratch

Follow these sequential steps to manually rebuild the workflow in n8n:

1. **Create the Webhook Trigger:**
   - Add a **Webhook** node named `WhatsApp message received`.
   - Set HTTP Method to `POST`, Path to `nodium-whatsapp-agent`, and enable **Respond Immediately** or set options with `rawBody: true`.
2. **Add Raw Body Extraction:**
   - Create an **Extract From File** node named `Read raw body`.
   - Set Operation to `text`, Destination Key to `rawBody`, and Binary Property to `data`.
   - Connect `WhatsApp message received` to `Read raw body`.
3. **Configure Signature Verification:**
   - Create a **Crypto** node named `Compute signature`.
   - Set Type to `SHA256`, Action to `hmac`, Encoding to `hex`, and Data Property to `expected`. Set the secret to your placeholder string.
   - Use the expression: `={{ (($json.headers['x-nodium-signature'] || '').split(',').find(p => p.startsWith('t=')) || 't=').slice(2) }}.{{ $json.rawBody }}`.
   - Connect `Read raw body` to `Compute signature`.
   - Add an **IF** node named `Valid signature?`.
   - Configure conditions to evaluate signature inclusion and timestamp freshness ($\le 300$ seconds). Connect `Compute signature` to `Valid signature?`.
4. **Setup Global Settings:**
   - Add a **Set (Edit Fields)** node named `Settings`.
   - Add assignments for `nodiumApiUrl` (`https://nodium.io/api/v1`), `businessInfo`, `handoverReply`, `textOnlyReply`, `handoverWords`, and `handoverHours`.
   - Connect the `True` branch of `Valid signature?` to `Settings`.
5. **Implement Message Routing and Handover Logic:**
   - Add a **Code** node named `Read the message`. Insert the JavaScript snippet handling static state and keyword matching. Connect `Settings` to `Read the message`.
   - Add a **Switch** node named `Route the message`. Configure four output rules matching `$json.route` values (`text`, `voice`, `handover`, `media`). Connect `Read the message` to `Route the message`.
6. **Set up Media and Voice Processing Branches:**
   - For the Voice branch, add an **HTTP Request** node named `Download the voice note` (Method `GET`, URL pointing to Nodium media endpoint, binary response format, HTTP Bearer Auth). Connect Route output 2 to this node.
   - Add a **Code** node named `Name the audio file` to map MIME types to extensions (`mp3`, `m4a`, `wav`, `webm`). Connect download to naming.
   - Add an **OpenAI** node named `Transcribe the voice note` (Resource `audio`, Operation `transcribe`). Connect naming to transcription.
7. **Configure AI Agent and Response Delivery:**
   - Add an **HTTP Request** node named `Show typing` (Method `POST`, URL pointing to typing endpoint, HTTP Bearer Auth). Connect the Text route and Transcription output to this node.
   - Add an **Advanced AI Agent** node named `Support agent`. Configure its system prompt using expressions referencing business info and customer profiles. Connect `Show typing` to its main input.
   - Attach an **OpenAI Chat Model** node (`gpt-4o-mini`) via `ai_languageModel` and a **Memory Buffer Window** node (context window length `10`, custom session key) via `ai_memory` to the Agent node.
   - Add an **HTTP Request** node named `Send the agent's reply` (Method `POST`, URL `/messages`, JSON body with `channelId`, `to`, `text`, and `idempotencyKey`, HTTP Bearer Auth). Connect `Support agent` to this node.
8. **Configure Handover and Fallback Response Nodes:**
   - Add an **HTTP Request** node named `Tell the customer a person will answer` (Method `POST`, URL `/messages`, JSON body sending `handoverReply`, HTTP Bearer Auth). Connect Route output 3 (Handover) to this node.
   - Add an **HTTP Request** node named `Ask to type instead` (Method `POST`, URL `/messages`, JSON body sending `textOnlyReply`, HTTP Bearer Auth). Connect Route output 4 (Media) to this node.
9. **Configure Credentials:**
   - Create an **OpenAI API** credential and assign it to the OpenAI chat model and audio transcription nodes.
   - Create an **HTTP Bearer Auth** credential containing your Nodium API key (`nod_...`) and assign it to all five HTTP Request nodes.

---

### 5. General Notes & Resources

| Note Content | Context or Link |
| :--- | :--- |
| Nodium Official API Documentation | [https://nodium.io/en/docs/api](https://nodium.io/en/docs/api) |
| Workflow Target Audience | Small businesses and SaaS teams automating WhatsApp support |