Create and email XRechnung e-invoices using forms, data tables and SMTP

https://n8nworkflows.xyz/workflows/create-and-email-xrechnung-e-invoices-using-forms--data-tables-and-smtp-22838


# Create and email XRechnung e-invoices using forms, data tables and SMTP

### 1. Workflow Overview

This workflow automates the creation and distribution of German XRechnung 3.0 (UBL) e-invoices directly within n8n without utilizing paid external APIs. It is engineered for domestic Business-to-Business (B2B) billing scenarios in EUR, validating line items and customer parameters against n8n Data Tables (`xr_customers`), generating compliant XML documents, tracking invoice sequences via `xr_invoices`, and dispatching emails via SMTP.

The logical flow is partitioned into five functional blocks:
- **1.1 Input Reception & Initialization:** Handles multiple entry points (Form, Workflow Trigger, Manual Trigger), sets configuration parameters, and provisions necessary data tables.
- **1.2 Data Verification & Validation:** Looks up customer details, performs decimal-precise arithmetic checks on quantities, prices, and VAT rates (19% or 7%), and flags errors.
- **1.3 Invoice Numbering & Deduplication:** Reserves a sequential tracking row, checks for duplicate order/delivery IDs, and prevents double-billing.
- **1.4 XML Generation & Delivery:** Constructs the XRechnung 3.0 UBL XML string, computes its SHA-256 hash, and transmits it via SMTP along with a human-readable summary.
- **1.5 Status Tracking & Result Output:** Updates the invoice register table with final delivery or error statuses and returns structured execution results to calling workflows.

---

### 2. Block-by-Block Analysis

---

### Block 1.1: Input Reception & Initialization

#### Overview
This block manages the entry points for the workflow, injecting static invoice configurations, creating required database storage tables on first execution, and preparing items for batch iteration.

#### Nodes Involved
- Sticky Note (`Sticky Note`, `Sticky Note1`, `Sticky Note2`, `Sticky Note3`, `Sticky Note7`)
- Create an e-invoice (`n8n-nodes-base.formTrigger`)
- When another workflow sends an invoice (`n8n-nodes-base.executeWorkflowTrigger`)
- Execute workflow (test) (`n8n-nodes-base.manualTrigger`)
- Sample invoice (`n8n-nodes-base.set`)
- Invoice settings (`n8n-nodes-base.set`)
- Create xr_customers table (`n8n-nodes-base.dataTable`)
- Create xr_invoices table (`n8n-nodes-base.dataTable`)
- Continue with the invoices (`n8n-nodes-base.code`)

#### Node Details

- **Create an e-invoice**
  - **Type and Technical Role:** Form Trigger node. Listens for user-submitted form data containing customer numbers, service dates, line items, and optional buyer references.
  - **Configuration Choices:** Uses n8n user authentication (`n8nUserAuth`) with explicit field configurations for customer numbers, service dates, invoice lines, and order IDs.
  - **Key Expressions or Variables:** N/A (Form input properties).
  - **Input and Output Connections:** Input: None (Trigger). Output: `Invoice settings`.
  - **Version-Specific Requirements:** Type version 2.6.
  - **Edge Cases or Potential Failure Types:** Form validation errors if required fields are omitted by the submitter.

- **When another workflow sends an invoice**
  - **Type and Technical Role:** Execute Workflow Trigger node. Allows downstream or parent workflows to invoke this script programmatically by passing JSON payloads.
  - **Configuration Choices:** Configured with a sample JSON payload containing `customerNumber`, `orderId`, `serviceDate`, `periodEnd`, `buyerReference`, `testRun`, and a `lines` array.
  - **Key Expressions or Variables:** Incoming webhook JSON structure.
  - **Input and Output Connections:** Input: None (Trigger). Output: `Invoice settings`.
  - **Version-Specific Requirements:** Type version 1.3.
  - **Edge Cases or Potential Failure Types:** Invalid JSON structures passed from calling workflows will fail validation downstream.

- **Execute workflow (test)**
  - **Type and Technical Role:** Manual Trigger node. Initiates a manual test execution directly from the n8n editor interface.
  - **Configuration Choices:** Default settings.
  - **Key Expressions or Variables:** N/A.
  - **Input and Output Connections:** Input: None (Trigger). Output: `Sample invoice`.
  - **Version-Specific Requirements:** Type version 1.
  - **Edge Cases or Potential Failure Types:** None.

- **Sample invoice**
  - **Type and Technical Role:** Set node. Generates dummy assignment parameters (`testRun: true`, `customerNumber: "K-TEST"`, sample lines) for manual testing.
  - **Configuration Choices:** Assigns hardcoded test variables.
  - **Key Expressions or Variables:** `{{ $now.toISODate() }}`
  - **Input and Output Connections:** Input: `Execute workflow (test)`. Output: `Invoice settings`.
  - **Version-Specific Requirements:** Type version 3.5.
  - **Edge Cases or Potential Failure Types:** None.

- **Invoice settings**
  - **Type and Technical Role:** Set node. Defines global seller parameters (company name, address, tax IDs, IBAN, legal footer, and email routing addresses).
  - **Configuration Choices:** Sets static assignments for seller details and ignores conversion errors.
  - **Key Expressions or Variables:** Static configuration assignments.
  - **Input and Output Connections:** Input: `Create an e-invoice`, `When another workflow sends an invoice`, or `Sample invoice`. Output: `Create xr_customers table`.
  - **Version-Specific Requirements:** Type version 3.5.
  - **Edge Cases or Potential Failure Types:** Real invoices are blocked if default template placeholders (e.g., `Muster Software GmbH`, `invoices@example.com`) are left unchanged.

- **Create xr_customers table**
  - **Type and Technical Role:** Data Table node. Ensures the `xr_customers` storage table exists.
  - **Configuration Choices:** Resource: `table`, Operation: `create`, Table Name: `xr_customers`, with `createIfNotExists: true`. Executes once.
  - **Key Expressions or Variables:** N/A.
  - **Input and Output Connections:** Input: `Invoice settings`. Output: `Create xr_invoices table`.
  - **Version-Specific Requirements:** Type version 1.1.
  - **Edge Cases or Potential Failure Types:** Database permission errors if the n8n instance lacks table creation privileges.

- **Create xr_invoices table**
  - **Type and Technical Role:** Data Table node. Ensures the `xr_invoices` sequence and register table exists.
  - **Configuration Choices:** Resource: `table`, Operation: `create`, Table Name: `xr_invoices`, with `createIfNotExists: true`. Executes once.
  - **Key Expressions or Variables:** N/A.
  - **Input and Output Connections:** Input: `Create xr_customers table`. Output: `Continue with the invoices`.
  - **Version-Specific Requirements:** Type version 1.1.
  - **Edge Cases or Potential Failure Types:** Deleting rows from this table compromises invoice number uniqueness.

- **Continue with the invoices**
  - **Type and Technical Role:** Code node. Resets the input flow back to the original settings payload after database table initialization steps.
  - **Configuration Choices:** JavaScript execution block.
  - **Key Expressions or Variables:** `return $('Invoice settings').all();`
  - **Input and Output Connections:** Input: `Create xr_invoices table`. Output: `Loop over invoices` (routed via downstream connections).
  - **Version-Specific Requirements:** Type version 2.
  - **Edge Cases or Potential Failure Types:** Failure to locate the upstream settings node data.

---

### Block 1.2: Data Verification & Validation

#### Overview
This block loops through incoming invoice payloads, queries the customer database, executes precise validation checks (using BigInt arithmetic to avoid floating-point errors), and either proceeds to number generation or triggers a fix notification email.

#### Nodes Involved
- Sticky Note (`Sticky Note4`)
- Loop over invoices (`n8n-nodes-base.splitInBatches`)
- Find the customer (`n8n-nodes-base.dataTable`)
- Check invoice data (`n8n-nodes-base.code`)
- Invoice data complete? (`n8n-nodes-base.if`)
- Tell what to fix (`n8n-nodes-base.emailSend`)
- Result: not created (`n8n-nodes-base.set`)

#### Node Details

- **Loop over invoices**
  - **Type and Technical Role:** Split In Batches node. Processes invoices sequentially in batches of 1 to ensure safe data handling and isolated state management.
  - **Configuration Choices:** Batch size set to `1`.
  - **Key Expressions or Variables:** N/A.
  - **Input and Output Connections:** Input: `Continue with the invoices`, `Mark as sent`, `Result: not sent`, `Result: not created`, `Result: already invoiced`. Output: `Find the customer` (and `Results for the calling workflow`).
  - **Version-Specific Requirements:** Type version 3.
  - **Edge Cases or Potential Failure Types:** Infinite loops if batch pointers are mishandled.

- **Find the customer**
  - **Type and Technical Role:** Data Table node. Queries the `xr_customers` table for records matching the target customer number.
  - **Configuration Choices:** Resource: `row`, Operation: `get`, Match Type: `allConditions`, Return All: `true`.
  - **Key Expressions or Variables:** `={{ String($json['Customer number'] ?? $json.customerNumber ?? '').trim() }}`
  - **Input and Output Connections:** Input: `Loop over invoices`. Output: `Check invoice data`.
  - **Version-Specific Requirements:** Type version 1.1.
  - **Edge Cases or Potential Failure Types:** Missing customer entries trigger fallback handling during test runs.

- **Check invoice data**
  - **Type and Technical Role:** Code node. Performs rigorous validation of seller settings, customer addresses, date sequencing, item quantity constraints, unit codes (UN/ECE Rec 20), VAT percentages (19% or 7%), and exact cent calculations using BigInt.
  - **Configuration Choices:** Custom JavaScript validation engine.
  - **Key Expressions or Variables:** Utilizes `$execution.mode`, `$now`, and batch input items.
  - **Input and Output Connections:** Input: `Find the customer`. Output: `Invoice data complete?`.
  - **Version-Specific Requirements:** Type version 2.
  - **Edge Cases or Potential Failure Types:** Ambiguous number formatting (e.g., thousands separators) throws explicit validation errors.

- **Invoice data complete?**
  - **Type and Technical Role:** If node. Evaluates whether the validation check passed without errors.
  - **Configuration Choices:** Evaluates boolean condition on `inputOk`.
  - **Key Expressions or Variables:** `={{ $json.inputOk }}`
  - **Input and Output Connections:** Input: `Check invoice data`. Output: True -> `Reserve a row in xr_invoices`; False -> `Tell you what to fix`.
  - **Version-Specific Requirements:** Type version 2.4.
  - **Edge Cases or Potential Failure Types:** Boolean evaluation mismatches if data types are altered.

- **Tell you what to fix**
  - **Type and Technical Role:** Send Email (SMTP) node. Emails the administrator (`copyToEmail`) detailing validation failures when invoice creation is blocked.
  - **Configuration Choices:** Plain text email format, disabling n8n attribution.
  - **Key Expressions or Variables:** `={{ ($json.inputErrors || '').split('; ').join('\n') }}`, `={{ $('Loop over invoices').first().json.copyToEmail }}`
  - **Input and Output Connections:** Input: `Invoice data complete?` (False path). Output: `Result: not created`.
  - **Version-Specific Requirements:** Type version 2.1.
  - **Edge Cases or Potential Failure Types:** SMTP authentication or connection timeout failures.

- **Result: not created**
  - **Type and Technical Role:** Set node. Formats the output payload indicating that the invoice was rejected prior to creation.
  - **Configuration Choices:** Assigns status `not_created`, error reasons, and test flags.
  - **Key Expressions or Variables:** `={{ $('Check invoice data').first().json.customerNumber }}`, `={{ $('Check invoice data').first().json.inputErrors }}`
  - **Input and Output Connections:** Input: `Tell you what to fix`. Output: `Loop over invoices`.
  - **Version-Specific Requirements:** Type version 3.5.
  - **Edge Cases or Potential Failure Types:** None.

---

### Block 1.3: Invoice Numbering & Deduplication

#### Overview
This block secures a sequential tracking entry in the database, inspects past records to ensure the order or delivery ID has not been billed previously, and handles duplicate rejections.

#### Nodes Involved
- Sticky Note (`Sticky Note5`)
- Reserve a row in xr_invoices (`n8n-nodes-base.dataTable`)
- Earlier invoices for this order (`n8n-nodes-base.dataTable`)
- Number it, check the order ID (`n8n-nodes-base.code`)
- First invoice for this order? (`n8n-nodes-base.if`)
- Mark as duplicate (`n8n-nodes-base.dataTable`)
- Tell you it was already invoiced (`n8n-nodes-base.emailSend`)
- Result: already invoiced (`n8n-nodes-base.set`)

#### Node Details

- **Reserve a row in xr_invoices**
  - **Type and Technical Role:** Data Table node. Inserts a placeholder row into `xr_invoices` to lock in a unique auto-incrementing database ID.
  - **Configuration Choices:** Resource: `row`, Operation: `insert`, Mapping Mode: `defineBelow`.
  - **Key Expressions or Variables:** `={{ $json.issueYear }}`, `={{ $json.prefix }}`, `={{ $json.orderId }}`, `={{ $json.reservation }}`
  - **Input and Output Connections:** Input: `Invoice data complete?` (True path). Output: `Earlier invoices for this order`.
  - **Version-Specific Requirements:** Type version 1.1.
  - **Edge Cases or Potential Failure Types:** Database write locks or constraint violations.

- **Earlier invoices for this order**
  - **Type and Technical Role:** Data Table node. Queries `xr_invoices` for any prior billing records tied to the same order or delivery ID.
  - **Configuration Choices:** Resource: `row`, Operation: `get`, Match Type: `allConditions`, Return All: `true`.
  - **Key Expressions or Variables:** Filters by non-empty `orderId` matching `={{ $json.orderId }}`.
  - **Input and Output Connections:** Input: `Reserve a row in xr_invoices`. Output: `Number it, check the order ID`.
  - **Version-Specific Requirements:** Type version 1.1.
  - **Edge Cases or Potential Failure Types:** None.

- **Number it, check the order ID**
  - **Type and Technical Role:** Code node. Combines the reserved database row ID with the configured prefix and year to assign the official invoice number (`<prefix>-<year>-<id>`), while screening past records for duplicate valid billings.
  - **Configuration Choices:** JavaScript execution block.
  - **Key Expressions or Variables:** Reads upstream reservation and query data.
  - **Input and Output Connections:** Input: `Earlier invoices for this order`. Output: `First invoice for this order?`.
  - **Version-Specific Requirements:** Type version 2.
  - **Edge Cases or Potential Failure Types:** Mismatched reservation tokens throw runtime errors.

- **First invoice for this order?**
  - **Type and Technical Role:** If node. Checks whether a duplicate billing exists for the specified order ID.
  - **Configuration Choices:** Evaluates negation of `duplicateOf`.
  - **Key Expressions or Variables:** `={{ !$json.duplicateOf }}`
  - **Input and Output Connections:** Input: `Number it, check the order ID`. Output: True -> `Build XRechnung XML`; False -> `Mark as duplicate`.
  - **Version-Specific Requirements:** Type version 2.4.
  - **Edge Cases or Potential Failure Types:** Incorrect boolean evaluation if duplicate strings are improperly formatted.

- **Mark as duplicate**
  - **Type and Technical Role:** Data Table node. Updates the reserved tracking row status to `duplicate` and records the reason.
  - **Configuration Choices:** Resource: `row`, Operation: `update`, Matching criteria by `reservation`.
  - **Key Expressions or Variables:** `={{ 'Number ' + $json.invoiceNumber + ' not used: order or delivery ' + $json.orderId + ' already has invoice ' + $json.duplicateOf + ' (' + $json.duplicateStatus + ')' }}`
  - **Input and Output Connections:** Input: `First invoice for this order?` (False path). Output: `Tell you it was already invoiced`.
  - **Version-Specific Requirements:** Type version 1.1.
  - **Edge Cases or Potential Failure Types:** Database update failures.

- **Tell you it was already invoiced**
  - **Type and Technical Role:** Send Email (SMTP) node. Notifies the administrator (`copyToEmail`) that invoice creation was halted due to a duplicate order ID.
  - **Configuration Choices:** Plain text email format, no attribution.
  - **Key Expressions or Variables:** `={{ $json.reason }}`, `={{ $('Loop over invoices').first().json.copyToEmail }}`
  - **Input and Output Connections:** Input: `Mark as duplicate`. Output: `Result: already invoiced`.
  - **Version-Specific Requirements:** Type version 2.1.
  - **Edge Cases or Potential Failure Types:** SMTP dispatch failures.

- **Result: already invoiced**
  - **Type and Technical Role:** Set node. Prepares the structured output payload for duplicate invoice events.
  - **Configuration Choices:** Assigns status `duplicate` and maps error metadata.
  - **Key Expressions or Variables:** `={{ $('Number it, check the order ID').first().json.customerNumber }}`
  - **Input and Output Connections:** Input: `Tell you it was already invoiced`. Output: `Loop over invoices`.
  - **Version-Specific Requirements:** Type version 3.5.
  - **Edge Cases or Potential Failure Types:** None.

---

### Block 1.4: XML Generation & Delivery

#### Overview
This block constructs the XRechnung 3.0 UBL XML string conforming to EN 16931 standards, attaches it as a binary file, computes its SHA-256 hash, and emails it to the recipient.

#### Nodes Involved
- Sticky Note (`Sticky Note6`)
- Build XRechnung XML (`n8n-nodes-base.code`)
- SHA-256 of the XML (`n8n-nodes-base.crypto`)
- Send the invoice (`n8n-nodes-base.emailSend`)

#### Node Details

- **Build XRechnung XML**
  - **Type and Technical Role:** Code node. Programmatically generates the UBL 2.1 XML structure, handles XML escaping, injects seller/buyer metadata, computes totals, and prepares binary file attachments.
  - **Configuration Choices:** JavaScript execution block utilizing helper functions for XML node generation.
  - **Key Expressions or Variables:** `await this.helpers.prepareBinaryData(...)`
  - **Input and Output Connections:** Input: `First invoice for this order?` (True path). Output: `SHA-256 of the XML`.
  - **Version-Specific Requirements:** Type version 2.
  - **Edge Cases or Potential Failure Types:** Special characters escaping errors or schema non-compliance if required fields are missing.

- **SHA-256 of the XML**
  - **Type and Technical Role:** Crypto node. Computes the cryptographic SHA-256 hash of the generated XML content for audit logging.
  - **Configuration Choices:** Type: `SHA256`, Action: `hash`, Encoding: `hex`, Data Property Name: `xmlSha256`.
  - **Key Expressions or Variables:** `={{ $json.xml }}`
  - **Input and Output Connections:** Input: `Build XRechnung XML`. Output: `Send the invoice`.
  - **Version-Specific Requirements:** Type version 2.
  - **Edge Cases or Potential Failure Types:** Null string inputs.

- **Send the invoice**
  - **Type and Technical Role:** Send Email (SMTP) node. Transmits the email containing the human-readable summary, German legal wording, and the attached XML e-invoice file.
  - **Configuration Choices:** Email format: text, appends BCC copy to `copyToEmail` (unless in test mode), attaches binary `invoice`. Error handling set to continue regular output (`onError: continueRegularOutput`).
  - **Key Expressions or Variables:** `={{ $json.invoiceNumber }}`, `={{ $json.recipient }}`, `={{ $('Loop over invoices').first().json.senderEmail }}`
  - **Input and Output Connections:** Input: `SHA-256 of the XML`. Output: `E-mail accepted?`.
  - **Version-Specific Requirements:** Type version 2.1.
  - **Edge Cases or Potential Failure Types:** SMTP server rejection, invalid recipient email formats, or attachment size limits.

---

### Block 1.5: Status Tracking & Result Output

#### Overview
This block checks whether the email transmission succeeded, updates the invoice status in the database to either `sent` or `send_failed`, sends failure alert emails if needed, and outputs final execution results.

#### Nodes Involved
- E-mail accepted? (`n8n-nodes-base.if`)
- Mark as sent (`n8n-nodes-base.dataTable`)
- Mark as not sent (`n8n-nodes-base.dataTable`)
- Tell you why it was not sent (`n8n-nodes-base.emailSend`)
- Result: not sent (`n8n-nodes-base.set`)
- Results for the calling workflow (`n8n-nodes-base.set`)

#### Node Details

- **E-mail accepted?**
  - **Type and Technical Role:** If node. Verifies if the SMTP server accepted the email transmission without fatal errors or recipient rejections.
  - **Configuration Choices:** Evaluates delivery success expression.
  - **Key Expressions or Variables:** `={{ !$json.error && !($json.rejected || []).map((a) => String(a).toLowerCase()).includes($('SHA-256 of the XML').item.json.recipient.toLowerCase()) }}`
  - **Input and Output Connections:** Input: `Send the invoice`. Output: True -> `Mark as sent`; False -> `Mark as not sent`.
  - **Version-Specific Requirements:** Type version 2.4.
  - **Edge Cases or Potential Failure Types:** False positives if SMTP provider swallows delivery failure notices.

- **Mark as sent**
  - **Type and Technical Role:** Data Table node. Updates the tracking row in `xr_invoices` to `sent`, recording monetary totals, timestamp, recipient, and the XML SHA-256 hash.
  - **Configuration Choices:** Resource: `row`, Operation: `update`, Matching criteria by `reservation`.
  - **Key Expressions or Variables:** `={{ $('SHA-256 of the XML').item.json.reservation }}`
  - **Input and Output Connections:** Input: `E-mail accepted?` (True path). Output: `Loop over invoices`.
  - **Version-Specific Requirements:** Type version 1.1.
  - **Edge Cases or Potential Failure Types:** Database write errors.

- **Mark as not sent**
  - **Type and Technical Role:** Data Table node. Updates the tracking row in `xr_invoices` to `send_failed` when email dispatch fails.
  - **Configuration Choices:** Resource: `row`, Operation: `update`, Matching criteria by `reservation`.
  - **Key Expressions or Variables:** `={{ $('SHA-256 of the XML').item.json.reservation }}`
  - **Input and Output Connections:** Input: `E-mail accepted?` (False path). Output: `Tell you why it was not sent`.
  - **Version-Specific Requirements:** Type version 1.1.
  - **Edge Cases or Potential Failure Types:** Database update failures.

- **Tell you why it was not sent**
  - **Type and Technical Role:** Send Email (SMTP) node. Notifies the administrator (`copyToEmail`) that email transmission failed.
  - **Configuration Choices:** Plain text email format, no attribution.
  - **Key Expressions or Variables:** `={{ $json.reason }}`, `={{ $('Loop over invoices').first().json.copyToEmail }}`
  - **Input and Output Connections:** Input: `Mark as not sent`. Output: `Result: not sent`.
  - **Version-Specific Requirements:** Type version 2.1.
  - **Edge Cases or Potential Failure Types:** Cascading SMTP failures if the mail server is entirely offline.

- **Result: not sent**
  - **Type and Technical Role:** Set node. Formats the structured output payload indicating delivery failure.
  - **Configuration Choices:** Assigns status `send_failed` and failure reasons.
  - **Key Expressions or Variables:** `={{ $('Mark as not sent').first().json.customerNumber }}`
  - **Input and Output Connections:** Input: `Tell you why it was not sent`. Output: `Loop over invoices`.
  - **Version-Specific Requirements:** Type version 3.5.
  - **Edge Cases or Potential Failure Types:** None.

- **Results for the calling workflow**
  - **Type and Technical Role:** Set node. Standardizes final execution results returned to parent calling workflows.
  - **Configuration Choices:** Maps customer number, order ID, invoice number, status, reason, and test run flags.
  - **Key Expressions or Variables:** `={{ $json.customerNumber ?? '' }}`
  - **Input and Output Connections:** Input: `Loop over invoices` (branch output). Output: None (Terminal output).
  - **Version-Specific Requirements:** Type version 3.5.
  - **Edge Cases or Potential Failure Types:** Missing context properties if invoked outside batch iteration loops.

---

### 3. Summary Table

| Node Name | Node Type | Functional Role | Input Node(s) | Output Node(s) | Sticky Note |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Sticky Note | n8n-nodes-base.stickyNote | Workflow overview and general documentation | None | None | ## Create XRechnung e-invoices without a paid API and e-mail them... |
| Create an e-invoice | n8n-nodes-base.formTrigger | User form entry point for invoice creation | None | Invoice settings | ## Start... |
| When another workflow sends an invoice | n8n-nodes-base.executeWorkflowTrigger | Programmatic trigger from parent workflows | None | Invoice settings | ## Start... |
| Execute workflow (test) | n8n-nodes-base.manualTrigger | Manual execution trigger for testing | None | Sample invoice | ## Start... |
| Sample invoice | n8n-nodes-base.set | Assigns test payload data for manual runs | Execute workflow (test) | Invoice settings | ## Start... |
| Invoice settings | n8n-nodes-base.set | Configures global seller details and defaults | Create an e-invoice, When another workflow sends an invoice, Sample invoice | Create xr_customers table | ## Settings and tables... |
| Loop over invoices | n8n-nodes-base.splitInBatches | Iterates through invoices sequentially | Continue with the invoices, Mark as sent, Result: not sent, Result: not created, Result: already invoiced | Find the customer, Results for the calling workflow | ## Check the data... |
| Find the customer | n8n-nodes-base.dataTable | Queries customer records from xr_customers | Loop over invoices | Check invoice data | ## Check the data... |
| Check invoice data | n8n-nodes-base.code | Validates invoice parameters and calculates totals | Find the customer | Invoice data complete? | ## Check the data... |
| Invoice data complete? | n8n-nodes-base.if | Evaluates validation success | Check invoice data | Reserve a row in xr_invoices, Tell you what to fix | ## Check the data... |
| Reserve a row in xr_invoices | n8n-nodes-base.dataTable | Inserts tracking reservation into xr_invoices | Invoice data complete? | Earlier invoices for this order | ## Reserve the number... |
| Earlier invoices for this order | n8n-nodes-base.dataTable | Checks for prior billings of the order ID | Reserve a row in xr_invoices | Number it, check the order ID | ## Reserve the number... |
| Number it, check the order ID | n8n-nodes-base.code | Assigns sequential invoice number and checks duplicates | Earlier invoices for this order | First invoice for this order? | ## Reserve the number... |
| First invoice for this order? | n8n-nodes-base.if | Checks if order ID has been billed before | Number it, check the order ID | Build XRechnung XML, Mark as duplicate | ## Reserve the number... |
| Mark as duplicate | n8n-nodes-base.dataTable | Updates reservation row status to duplicate | First invoice for this order? | Tell you it was already invoiced | ## Reserve the number... |
| Build XRechnung XML | n8n-nodes-base.code | Generates UBL 3.0 XML and binary attachment | First invoice for this order? | SHA-256 of the XML | ## Build and send... |
| SHA-256 of the XML | n8n-nodes-base.crypto | Computes cryptographic hash of XML string | Build XRechnung XML | Send the invoice | ## Build and send... |
| Send the invoice | n8n-nodes-base.emailSend | Transmits invoice email with XML attachment | SHA-256 of the XML | E-mail accepted? | ## Build and send... |
| E-mail accepted? | n8n-nodes-base.if | Verifies successful SMTP email delivery | Send the invoice | Mark as sent, Mark as not sent | ## Build and send... |
| Mark as sent | n8n-nodes-base.dataTable | Updates invoice status to sent | E-mail accepted? | Loop over invoices | ## Build and send... |
| Mark as not sent | n8n-nodes-base.dataTable | Updates invoice status to send_failed | E-mail accepted? | Tell you why it was not sent | ## Build and send... |
| Tell you what to fix | n8n-nodes-base.emailSend | Sends validation error report to admin | Invoice data complete? | Result: not created | ## Check the data... |
| Tell you why it was not sent | n8n-nodes-base.emailSend | Sends delivery failure report to admin | Mark as not sent | Result: not sent | ## Build and send... |
| Tell you it was already invoiced | n8n-nodes-base.emailSend | Sends duplicate billing warning to admin | Mark as duplicate | Result: already invoiced | ## Reserve the number... |
| Result: already invoiced | n8n-nodes-base.set | Outputs duplicate execution result | Tell you it was already invoiced | Loop over invoices | ## Reserve the number... |
| Result: not created | n8n-nodes-base.set | Outputs validation failure result | Tell you what to fix | Loop over invoices | ## Check the data... |
| Result: not sent | n8n-nodes-base.set | Outputs delivery failure result | Tell you why it was not sent | Loop over invoices | ## Build and send... |
| Results for the calling workflow | n8n-nodes-base.set | Terminal result output for calling workflows | Loop over invoices | None | ## Check the data... |
| Sticky Note1 | n8n-nodes-base.stickyNote | Documents start triggers and testing behavior | None | None | ## Start... |
| Sticky Note2 | n8n-nodes-base.stickyNote | Reminds user to replace example settings | None | None | Replace every example here before you publish: real invoices are refused while one is left. |
| Sticky Note3 | n8n-nodes-base.stickyNote | Details seller settings and table creation | None | None | ## Settings and tables... |
| Sticky Note4 | n8n-nodes-base.stickyNote | Outlines invoice validation requirements | None | None | ## Check the data... |
| Sticky Note5 | n8n-nodes-base.stickyNote | Explains number reservation and deduplication | None | None | ## Reserve the number... |
| Sticky Note6 | n8n-nodes-base.stickyNote | Explains XML generation and email dispatch | None | None | ## Build and send... |
| Sticky Note7 | n8n-nodes-base.stickyNote | Details additional invoice settings parameters | None | None | ## More settings... |
| Create xr_customers table | n8n-nodes-base.dataTable | Creates xr_customers data table | Invoice settings | Create xr_invoices table | ## Settings and tables... |
| Create xr_invoices table | n8n-nodes-base.dataTable | Creates xr_invoices data table | Create xr_customers table | Continue with the invoices | ## Settings and tables... |
| Continue with the invoices | n8n-nodes-base.code | Resumes flow after table initialization | Create xr_invoices table | Loop over invoices | ## Settings and tables... |

---

### 4. Reproducing the Workflow from Scratch

To rebuild this workflow manually in n8n, follow these sequential steps:

1. **Configure Workflow Settings:** Set the timezone to `Europe/Berlin` and execution order to `v1`.
2. **Create Entry Points:**
   - Add a **Form Trigger** (`Create an e-invoice`) with fields for customer number, service dates, invoice lines, buyer reference, and order ID.
   - Add an **Execute Workflow Trigger** (`When another workflow sends an invoice`) configured with example JSON.
   - Add a **Manual Trigger** (`Execute workflow (test)`) connected to a **Set** node (`Sample invoice`) assigning `testRun: true`, `customerNumber: "K-TEST"`, and sample lines.
3. **Setup Global Configuration:**
   - Add a **Set** node (`Invoice settings`) to define seller attributes (`sellerName`, `sellerStreet`, `sellerPostcode`, `sellerCity`, `sellerContactName`, `sellerPhone`, `sellerEmail`, `sellerVatId`, `sellerIban`, `legalFooter`, `paymentDays`, `invoicePrefix`, `senderEmail`, `copyToEmail`).
4. **Setup Data Tables:**
   - Add a **Data Table** node (`Create xr_customers table`) set to create table `xr_customers` (columns: `customerNumber`, `name`, `street`, `postcode`, `city`, `country`, `email`, `vatId`, `buyerReference`, `paymentDays`, `skontoDays`, `skontoPercent`). Set to execute once.
   - Add a **Data Table** node (`Create xr_invoices table`) set to create table `xr_invoices` (columns: `invoiceNumber`, `prefix`, `year`, `reservation`, `customerNumber`, `orderId`, `status`, `reason`, `issueDate`, `net`, `tax`, `gross`, `recipient`, `xmlSha256`, `reservedAt`, `sentAt`). Set to execute once.
   - Add a **Code** node (`Continue with the invoices`) to return settings items.
5. **Implement Validation Block:**
   - Add a **Split In Batches** node (`Loop over invoices`) with batch size `1`.
   - Add a **Data Table** node (`Find the customer`) to query `xr_customers` by `customerNumber`.
   - Add a **Code** node (`Check invoice data`) containing validation logic for quantities, prices, unit codes, VAT rates (19% or 7%), and BigInt cent calculations.
   - Add an **If** node (`Invoice data complete?`) checking `{{ $json.inputOk }}`.
   - On the false branch, add an **Email Send** node (`Tell you what to fix`) targeting `copyToEmail`, followed by a **Set** node (`Result: not created`) looping back to `Loop over invoices`.
6. **Implement Numbering & Deduplication Block:**
   - On the true branch of `Invoice data complete?`, add a **Data Table** node (`Reserve a row in xr_invoices`) to insert reservation metadata.
   - Add a **Data Table** node (`Earlier invoices for this order`) to query prior billings by `orderId`.
   - Add a **Code** node (`Number it, check the order ID`) to generate the formatted invoice number (`<prefix>-<year>-<id>`) and evaluate duplicates.
   - Add an **If** node (`First invoice for this order?`) checking `{{ !$json.duplicateOf }}`.
   - On the false branch, add a **Data Table** node (`Mark as duplicate`), an **Email Send** node (`Tell you it was already invoiced`), and a **Set** node (`Result: already invoiced`) looping back to `Loop over invoices`.
7. **Implement XML Generation & Delivery Block:**
   - On the true branch of `First invoice for this order?`, add a **Code** node (`Build XRechnung XML`) to construct the UBL 3.0 XML and binary attachment.
   - Add a **Crypto** node (`SHA-256 of the XML`) to hash the XML string.
   - Add an **Email Send** node (`Send the invoice`) configured with an SMTP credential, attaching the binary file and setting BCC routing to `copyToEmail`. Set error handling to continue regular output.
8. **Implement Status Tracking & Completion Block:**
   - Add an **If** node (`E-mail accepted?`) to verify delivery success.
   - On the true branch, add a **Data Table** node (`Mark as sent`) updating status to `sent`, then loop back to `Loop over invoices`.
   - On the false branch, add a **Data Table** node (`Mark as not sent`) updating status to `send_failed`, an **Email Send** node (`Tell you why it was not sent`), and a **Set** node (`Result: not sent`) looping back to `Loop over invoices`.
   - Connect the secondary output of `Loop over invoices` to a final **Set** node (`Results for the calling workflow`) to output execution summaries.

---

### 5. General Notes & Resources

| Note Content | Context or Link |
| :--- | :--- |
| Create XRechnung e-invoices without a paid API and e-mail them | Primary workflow branding and template title |
| KoSIT validator (1.6.3, XRechnung 3.0.2) | Compliance validation benchmark referenced in workflow documentation |