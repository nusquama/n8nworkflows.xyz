Send Stripe invoice payment reminders with GPT-4o and SuprSend

https://n8nworkflows.xyz/workflows/send-stripe-invoice-payment-reminders-with-gpt-4o-and-suprsend-23314


# Send Stripe invoice payment reminders with GPT-4o and SuprSend

### 1. Workflow Overview

This workflow automates the lifecycle management of Stripe invoice payment reminders by listening for invoice events, evaluating customer risk profiles via AI, and coordinating notification sequences through SuprSend. It specifically targets businesses using Stripe's manual collection method (`send_invoice`) where automated card charging is bypassed. 

The execution logic is divided into four functional blocks:
- **1.1 Input Reception & Routing:** Listens for Stripe webhook events (`invoice.finalized`, `invoice.paid`, `invoice.voided`) and splits the path depending on whether an invoice needs reminder sequences initiated or canceled.
- **1.2 AI Reminder Content Generation:** Leverages an OpenAI language model integrated with Stripe customer lookup tools to evaluate customer payment history and generate structured, context-aware notification copy (email, SMS, WhatsApp, and overdue notices).
- **1.3 Reminder Initiation & Audience Management:** Upserts customer profiles in SuprSend, adds them to a `payment-due` audience list, and triggers a designated SuprSend workflow passing all AI-generated content and invoice details.
- **1.4 Reminder Cancellation & Cleanup:** Cancels active SuprSend reminder workflows upon invoice settlement or cancellation and removes the customer from the `payment-due` audience list.

---

### 2. Block-by-Block Analysis

#### 2.1 Input Reception & Routing
- **Overview:** Captures incoming Stripe webhook events and branches execution logic based on the status of the invoice and its collection method.
- **Nodes Involved:** 
  - `When Invoice Status Changes`
  - `Route by Invoice Status`
- **Node Details:**
  - **When Invoice Status Changes** (`n8n-nodes-base.stripeTrigger`)
    - *Role:* Webhook trigger listening for Stripe events.
    - *Configuration:* Subscribed to `invoice.finalized`, `invoice.paid`, and `invoice.voided`.
    - *Input/Output:* Triggered externally by Stripe API; outputs raw webhook event payload containing invoice and customer data.
    - *Edge Cases/Failures:* Webhook signature verification failure if Stripe credentials are misconfigured. Timeout issues if Stripe retries heavily.
  - **Route by Invoice Status** (`n8n-nodes-base.switch`)
    - *Role:* Evaluates event type and collection method to route items down distinct operational paths.
    - *Configuration:* Version 2 rules. Output 0 (“Invoice sent”) matches `{{ $json.type }}` equals `invoice.finalized` AND `{{ $json.data.object.collection_method }}` equals `send_invoice`. Output 1 (“Paid or voided”) matches regex `^invoice\.(paid|voided)$` AND `{{ $json.data.object.collection_method }}` equals `send_invoice`.
    - *Input/Output:* Receives output from `When Invoice Status Changes`; outputs to either the AI Agent or the cancellation sequence.
    - *Edge Cases/Failures:* Invoices utilizing automatic charging (`collection_method` != `send_invoice`) are filtered out and dropped, which is intentional behavior.

#### 2.2 AI Reminder Content Generation
- **Overview:** Employs an AI agent backed by GPT-4o, a Stripe customer lookup tool, and a strict structured output schema to produce personalized payment reminder copy.
- **Nodes Involved:**
  - `Payment Reminder Generator Agent`
  - `OpenAI Chat Model`
  - `Fetch Customer Details`
  - `Prepare Reminder Format`
- **Node Details:**
  - **Payment Reminder Generator Agent** (`@n8n/n8n-nodes-langchain.agent`)
    - *Role:* Orchestrates the LLM prompt, tool usage, and output parsing.
    - *Configuration:* Prompt evaluates customer name, ID, invoice number, formatted amount due, currency, and due date. System message sets tone rules based on historical delinquency retrieved via tool.
    - *Input/Output:* Receives data from `Route by Invoice Status`; outputs validated JSON matching the structured schema.
    - *Edge Cases/Failures:* LLM token limits, API rate limiting, or failure of the model to strictly adhere to the requested JSON schema.
  - **OpenAI Chat Model** (`@n8n/n8n-nodes-langchain.lmChatOpenAi`)
    - *Role:* Provides the foundational intelligence (GPT-4o) for the AI agent.
    - *Configuration:* Model set to `gpt-4o`.
    - *Input/Output:* Connected exclusively as the language model dependency for the agent node.
  - **Fetch Customer Details** (`n8n-nodes-base.stripeTool`)
    - *Role:* Tool available to the AI agent to query Stripe customer metadata (e.g., `delinquent` status).
    - *Configuration:* Resource: `customer`, Operation: `get`, Customer ID expression: `={{ $fromAI('customerId', 'The Stripe customer ID (starts with cus_)', 'string') }}`.
    - *Input/Output:* Invoked dynamically by the AI agent during execution; returns Stripe customer object.
    - *Edge Cases/Failures:* Invalid customer ID or Stripe API downtime.
  - **Prepare Reminder Format** (`@n8n/n8n-nodes-langchain.outputParserStructured`)
    - *Role:* Enforces a JSON schema output contract on the AI agent response.
    - *Configuration:* Defines schema keys: `tone`, `email_subject`, `email_body`, `sms`, `whatsapp`, and `overdue_email_body`.
    - *Input/Output:* Attached as an output parser to the AI agent.

#### 2.3 Reminder Initiation & Audience Management
- **Overview:** Synchronizes customer profiles with SuprSend, registers them into an active audience list, and triggers the automated communication workflow.
- **Nodes Involved:**
  - `Save Customer to SuprSend`
  - `Add to Payment-Due List`
  - `Start Reminder Workflow`
- **Node Details:**
  - **Save Customer to SuprSend** (`n8n-nodes-suprsend.suprSend`)
    - *Role:* Upserts the customer profile in SuprSend using Stripe metadata.
    - *Configuration:* Resource: `user`, Operation: `upsert`, Distinct ID: `={{ $('When Invoice Status Changes').item.json.data.object.customer }}`, Additional fields map name, email, and phone from the Stripe payload.
    - *Input/Output:* Receives input from `Payment Reminder Generator Agent`; outputs user profile confirmation to `Add to Payment-Due List`.
  - **Add to Payment-Due List** (`n8n-nodes-suprsend.suprSend`)
    - *Role:* Adds the user to the target tracking list.
    - *Configuration:* Resource: `list`, Operation: `addUser`, List ID: `payment-due`, Distinct ID references the Stripe customer ID.
    - *Input/Output:* Connected from `Save Customer to SuprSend`; outputs to `Start Reminder Workflow`.
  - **Start Reminder Workflow** (`n8n-nodes-suprsend.suprSend`)
    - *Role:* Triggers the external SuprSend notification sequence workflow.
    - *Configuration:* Resource: `workflow`, Operation: `trigger`, Workflow ID: `payment-reminder`, Distinct ID references customer, Payload data (`additionalFields.data`) stringifies a JSON object combining raw Stripe attributes and all AI-generated messaging fields.
    - *Input/Output:* Connected from `Add to Payment-Due List`; final node in this operational branch.

#### 2.4 Reminder Cancellation & Cleanup
- **Overview:** Stops active communication workflows and clears customers from audience lists when invoices are paid or voided.
- **Nodes Involved:**
  - `Stop Reminder Workflow`
  - `Remove from Payment-Due List`
- **Node Details:**
  - **Stop Reminder Workflow** (`n8n-nodes-suprsend.suprSend`)
    - *Role:* Cancels the ongoing SuprSend reminder sequence.
    - *Configuration:* Resource: `workflow`, Operation: `cancel`, Workflow ID: `payment-reminder`, Distinct ID: `={{ $json.data.object.customer }}`, Error handling: `Continue (Using Regular Output)` enabled.
    - *Input/Output:* Receives input from `Route by Invoice Status` (Output 1); outputs to `Remove from Payment-Due List`.
  - **Remove from Payment-Due List** (`n8n-nodes-suprsend.suprSend`)
    - *Role:* Removes the customer from the tracking list to cease reminder eligibility.
    - *Configuration:* Resource: `list`, Operation: `removeUser`, List ID: `payment-due`, Distinct ID references `={{ $('When Invoice Status Changes').item.json.data.object.customer }}`, Error handling: `Continue (Using Regular Output)` enabled.
    - *Input/Output:* Receives input from `Stop Reminder Workflow`; final node in this branch.

---

### 3. Summary Table

| Node Name | Node Type | Functional Role | Input Node(s) | Output Node(s) | Sticky Note |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `When Invoice Status Changes` | `n8n-nodes-base.stripeTrigger` | Listens for Stripe invoice lifecycle events | External (Stripe Webhook) | `Route by Invoice Status` | Send automated Stripe Invoice Payment Reminders<br><br>### How it works<br><br>This workflow listens for Stripe invoice events and routes them based on whether an invoice was sent or has been paid/voided. For newly sent invoices, it uses AI and Stripe customer lookup data to write reminder content, then saves the customer in SuprSend, adds them to a payment-due list, and starts a reminder workflow. For paid or voided invoices, it stops the SuprSend reminders and removes the customer from the payment-due list.<br><br>### Setup steps<br><br>- Connect Stripe credentials and configure the trigger for the relevant invoice events, such as invoice sent, paid, and voided.<br>- Configure the switch conditions so sent invoices go to the reminder creation path and paid/voided invoices go to the stop-reminders path.<br>- Connect OpenAI credentials for the chat model and Stripe credentials for the customer lookup tool used by the AI agent.<br>- Connect SuprSend credentials and verify the customer identifiers, payment-due list name, and reminder workflow name match your SuprSend configuration.<br>- Activate the workflow so Stripe can deliver events to the n8n webhook.<br><br>### Customization<br><br>Adjust the AI prompt and structured reminder format to change reminder tone, timing, or message fields. You can also change the SuprSend list and workflow names to support different reminder campaigns.<br><br>*Works for emailed invoices only, not automatic card charges.* |
| `Route by Invoice Status` | `n8n-nodes-base.switch` | Routes execution based on invoice event type and collection method | `When Invoice Status Changes` | `Payment Reminder Generator Agent`, `Stop Reminder Workflow` | Receive and route invoices<br><br>Captures Stripe invoice lifecycle events and branches the workflow depending on whether the invoice should start reminders or stop them. |
| `Payment Reminder Generator Agent` | `@n8n/n8n-nodes-langchain.agent` | Generates personalized copy based on customer metadata | `Route by Invoice Status` | `Save Customer to SuprSend` | Generate reminder content<br><br>Uses an AI agent with an OpenAI chat model, Stripe customer lookup, and a structured output parser to create formatted payment reminder content for sent invoices. |
| `OpenAI Chat Model` | `@n8n/n8n-nodes-langchain.lmChatOpenAi` | LLM backend for AI agent (GPT-4o) | None (AI Model binding) | `Payment Reminder Generator Agent` | Generate reminder content<br><br>Uses an AI agent with an OpenAI chat model, Stripe customer lookup, and a structured output parser to create formatted payment reminder content for sent invoices. |
| `Fetch Customer Details` | `n8n-nodes-base.stripeTool` | Stripe customer lookup tool for the AI agent | None (AI Tool binding) | `Payment Reminder Generator Agent` | Generate reminder content<br><br>Uses an AI agent with an OpenAI chat model, Stripe customer lookup, and a structured output parser to create formatted payment reminder content for sent invoices. |
| `Prepare Reminder Format` | `@n8n/n8n-nodes-langchain.outputParserStructured` | Enforces JSON schema output structure for the agent | None (Output Parser binding) | `Payment Reminder Generator Agent` | Generate reminder content<br><br>Uses an AI agent with an OpenAI chat model, Stripe customer lookup, and a structured output parser to create formatted payment reminder content for sent invoices. |
| `Save Customer to SuprSend` | `n8n-nodes-suprsend.suprSend` | Upserts customer profile into SuprSend | `Payment Reminder Generator Agent` | `Add to Payment-Due List` | Start payment reminders<br><br>Registers or updates the customer in SuprSend, adds them to the payment-due audience list, and starts the automated reminder workflow. |
| `Add to Payment-Due List` | `n8n-nodes-suprsend.suprSend` | Adds customer to the payment-due audience list | `Save Customer to SuprSend` | `Start Reminder Workflow` | Start payment reminders<br><br>Registers or updates the customer in SuprSend, adds them to the payment-due audience list, and starts the automated reminder workflow. |
| `Start Reminder Workflow` | `n8n-nodes-suprsend.suprSend` | Triggers the SuprSend reminder workflow | `Add to Payment-Due List` | None (Terminal Node) | Start payment reminders<br><br>Registers or updates the customer in SuprSend, adds them to the payment-due audience list, and starts the automated reminder workflow. |
| `Stop Reminder Workflow` | `n8n-nodes-suprsend.suprSend` | Cancels active SuprSend reminder workflow | `Route by Invoice Status` | `Remove from Payment-Due List` | Stop settled reminders<br><br>Handles paid or voided invoices by stopping the active SuprSend reminder workflow and removing the customer from the payment-due list. |
| `Remove from Payment-Due List` | `n8n-nodes-suprsend.suprSend` | Removes customer from payment-due list | `Stop Reminder Workflow` | None (Terminal Node) | Stop settled reminders<br><br>Handles paid or voided invoices by stopping the active SuprSend reminder workflow and removing the customer from the payment-due list. |

---

### 4. Reproducing the Workflow from Scratch

Follow these steps to manually recreate the workflow in n8n:

1. **Create the Trigger Node:**
   - Add a **Stripe Trigger** node named `When Invoice Status Changes`.
   - Set events to: `invoice.finalized`, `invoice.paid`, `invoice.voided`.
   - Configure required Stripe API credentials.

2. **Create the Routing Node:**
   - Add a **Switch** node named `Route by Invoice Status`. Connect input from `When Invoice Status Changes`.
   - Configure Rule 0 ("Invoice sent"):
     - Condition 1: `{{ $json.type }}` equals `invoice.finalized`
     - Condition 2: `{{ $json.data.object.collection_method }}` equals `send_invoice`
   - Configure Rule 1 ("Paid or voided"):
     - Condition 1: `{{ $json.type }}` matches regex `^invoice\.(paid|voided)$`
     - Condition 2: `{{ $json.data.object.collection_method }}` equals `send_invoice`

3. **Configure the AI Generation Branch:**
   - Add an **AI Agent** node named `Payment Reminder Generator Agent` (Prompt Type: Define). Connect Output 0 of `Route by Invoice Status` to this node.
   - Set the agent text prompt to evaluate invoice details (customer name/ID, invoice number, amount due, currency, due date, pay link).
   - Set the system message instructions for tone handling and message structure.
   - Add an **OpenAI Chat Model** node, set model to `gpt-4o`, and connect it to the agent (`ai_languageModel`). Configure OpenAI credentials.
   - Add a **Stripe Tool** node named `Fetch Customer Details` (Resource: `customer`, Operation: `get`, Customer ID expression: `={{ $fromAI('customerId', 'The Stripe customer ID (starts with cus_)', 'string') }}`). Connect it to the agent (`ai_tool`).
   - Add a **Structured Output Parser** node named `Prepare Reminder Format`. Define the JSON schema example containing keys: `tone`, `email_subject`, `email_body`, `sms`, `whatsapp`, `overdue_email_body`. Connect it to the agent (`ai_outputParser`).

4. **Configure the SuprSend Reminder Initiation Path:**
   - Add a **SuprSend** node named `Save Customer to SuprSend`. Connect input from `Payment Reminder Generator Agent`.
     - Resource: `user`, Operation: `upsert`.
     - Distinct ID: `={{ $('When Invoice Status Changes').item.json.data.object.customer }}`.
     - Additional Fields: Map `name`, `email`, and `phone` from Stripe payload data.
   - Add a **SuprSend** node named `Add to Payment-Due List`. Connect input from `Save Customer to SuprSend`.
     - Resource: `list`, Operation: `addUser`.
     - List ID: `payment-due`.
     - Distinct ID: `={{ $('When Invoice Status Changes').item.json.data.object.customer }}`.
   - Add a **SuprSend** node named `Start Reminder Workflow`. Connect input from `Add to Payment-Due List`.
     - Resource: `workflow`, Operation: `trigger`.
     - Workflow ID: `payment-reminder`.
     - Distinct ID: `={{ $('When Invoice Status Changes').item.json.data.object.customer }}`.
     - Additional Fields (`data`): Stringified JSON object mapping customer name, invoice number, amount, currency, due date, invoice URL, tone, and all AI-generated message fields.
   - Configure SuprSend credentials across all SuprSend nodes.

5. **Configure the SuprSend Reminder Cancellation Path:**
   - Add a **SuprSend** node named `Stop Reminder Workflow`. Connect Output 1 of `Route by Invoice Status` to this node.
     - Resource: `workflow`, Operation: `cancel`.
     - Workflow ID: `payment-reminder`.
     - Distinct ID: `={{ $json.data.object.customer }}`.
     - Error Handling: Set `On Error` to `Continue (Using Regular Output)`.
   - Add a **SuprSend** node named `Remove from Payment-Due List`. Connect input from `Stop Reminder Workflow`.
     - Resource: `list`, Operation: `removeUser`.
     - List ID: `payment-due`.
     - Distinct ID: `={{ $('When Invoice Status Changes').item.json.data.object.customer }}`.
     - Error Handling: Set `On Error` to `Continue (Using Regular Output)`.

---

### 5. General Notes & Resources

| Note Content | Context or Link |
| :--- | :--- |
| Works exclusively for emailed invoices (`send_invoice` collection method) and does not support automatic card charges. | Operational constraint |
| Requires pre-configured SuprSend environment with an audience list ID `payment-due` and a trigger workflow ID `payment-reminder`. | Integration requirement |