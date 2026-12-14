Audit customer CSVs for missing fields and duplicate emails with n8n Forms

https://n8nworkflows.xyz/workflows/audit-customer-csvs-for-missing-fields-and-duplicate-emails-with-n8n-forms-23419


# Audit customer CSVs for missing fields and duplicate emails with n8n Forms

### 1. Workflow Overview

This workflow is designed to accept, audit, and evaluate customer CSV data uploaded via an interactive n8n Form. It provides sales and operations teams with an automated quality check for CRM imports by validating headers, checking for missing name and email fields, verifying email format consistency, and identifying duplicate email addresses. The process executes entirely within n8n without invoking external APIs or modifying any database.

The workflow logic is divided into the following functional blocks:
- **1.1 Input Reception & Rule Definition:** Accepts the user-submitted CSV file via an n8n Form trigger and assigns configurable validation parameters.
- **1.2 Data Extraction & Core Audit Processing:** Parses the raw CSV file and executes comprehensive data quality validations, generating issue codes and summary metrics.
- **1.3 Decision Routing:** Evaluates whether the file successfully passed parsing and validation rules.
- **1.4 Report Generation & Completion (Success):** Converts the audit findings into a downloadable CSV report presented to the user upon completion.
- **1.5 Error Handling & Guidance (Failure):** Displays actionable correction messages when structural or parsing errors occur.

---

### 2. Block-by-Block Analysis

---

### 2.1 Input Reception & Rule Definition
**Overview:** This block initializes the workflow when a user uploads a customer CSV file and establishes the governing validation rules (such as column aliases and row limits) used during the audit.

**Nodes Involved:**
- `When Customer CSV Uploaded`
- `Set Audit Rules`

#### Node Details:
- **When Customer CSV Uploaded**
  - **Type & Technical Role:** `n8n-nodes-base.formTrigger` (v2.3) – Acts as the entry point, rendering an interactive upload form requesting a single UTF-8 comma-separated CSV file.
  - **Configuration:** Configured with form title “Customer CSV quality check”, button label “Check CSV”, and a single mandatory file field (`Customer_CSV`) accepting `.csv` formats. Response mode is set to `lastNode`.
  - **Key Expressions:** None.
  - **Connections:** Input: None (Trigger); Output: Connects to `Set Audit Rules`.
  - **Version Requirements:** v2.3.
  - **Edge Cases & Failure Types:** Uploading unsupported file types or files exceeding instance execution data limits.

- **Set Audit Rules**
  - **Type & Technical Role:** `n8n-nodes-base.set` (v3.4) – Establishes environmental and validation variables for the audit script.
  - **Configuration:** Assigns parameters: `maxRows` (number: `5000`), `nameAliases` (string: `name,full_name,customer_name,氏名,名前,顧客名`), `emailAliases` (string: `email,email_address,e-mail,メール,メールアドレス`), and `caseInsensitiveEmail` (boolean: `true`).
  - **Key Expressions:** Static assignments.
  - **Connections:** Input: `When Customer CSV Uploaded`; Output: Connects to `Extract CSV Data`.
  - **Version Requirements:** v3.4.
  - **Edge Cases & Failure Types:** Misconfigured alias strings or out-of-range numerical limits.

---

### 2.2 Data Extraction & Core Audit Processing
**Overview:** This block parses the raw binary CSV file into structured arrays and executes a rigorous validation script to detect missing values, syntax issues, and duplicates.

**Nodes Involved:**
- `Extract CSV Data`
- `Audit Customer Data`

#### Node Details:
- **Extract CSV Data**
  - **Type & Technical Role:** `n8n-nodes-base.extractFromFile` (v1.1) – Parses the binary CSV data into JSON row representations.
  - **Configuration:** Operation set to `csv`, binary property `Customer_CSV`, encoding `utf8`, delimiter `,`, with `enableBOM: true`, `headerRow: false`, `relaxQuotes: false`, and `includeEmptyCells: true`. `onError` is set to `continueRegularOutput` with `alwaysOutputData: true`.
  - **Key Expressions:** None.
  - **Connections:** Input: `Set Audit Rules`; Output: Connects to `Audit Customer Data`.
  - **Version Requirements:** v1.1.
  - **Edge Cases & Failure Types:** Malformed quotes, incorrect text encodings, or missing binary data.

- **Audit Customer Data**
  - **Type & Technical Role:** `n8n-nodes-base.code` (v2) – Executes custom JavaScript containing the complete validation and reporting engine.
  - **Configuration:** Mode set to `runOnceForAllItems`. Validates row count boundaries (1 to 20,000), checks header uniqueness and normalization via name/email aliases, flags missing/invalid email syntax, identifies duplicate groups, escapes formula-like source cells, and constructs a downloadable CSV report string alongside summary telemetry.
  - **Key Expressions:** References upstream configuration via `$('Set Audit Rules').first().json` and input payloads via `$input.all()`.
  - **Connections:** Input: `Extract CSV Data`; Output: Connects to `If Report Ready`.
  - **Version Requirements:** v2.
  - **Edge Cases & Failure Types:** Empty files, duplicated header names after normalization, missing header rows, mismatched field counts per row, or severe encoding errors.

---

### 2.3 Decision Routing
**Overview:** Evaluates the boolean output flag from the audit engine to determine whether the CSV was successfully processed or if parsing/structural errors occurred.

**Nodes Involved:**
- `If Report Ready`

#### Node Details:
- **If Report Ready**
  - **Type & Technical Role:** `n8n-nodes-base.if` (v2.2) – Conditional router branching based on processing outcomes.
  - **Configuration:** Evaluates strict boolean condition: Left Value `={{ $json.ok }}` equals `true`.
  - **Key Expressions:** `={{ $json.ok }}`
  - **Connections:** Input: `Audit Customer Data`; Outputs: True branch connects to `Create Review CSV`; False branch connects to `Explain Corrections Needed`.
  - **Version Requirements:** v2.2.
  - **Edge Cases & Failure Types:** Expression evaluation errors if upstream data format is altered.

---

### 2.4 Report Generation & Completion (Success)
**Overview:** Transforms the generated audit CSV text string into a downloadable binary file and presents a success screen with telemetry metrics to the user.

**Nodes Involved:**
- `Create Review CSV`
- `Download Audit Report`

#### Node Details:
- **Create Review CSV**
  - **Type & Technical Role:** `n8n-nodes-base.convertToFile` (v1.1) – Converts text data into a binary file format.
  - **Configuration:** Operation set to `toText`, source property `reportCsv`, binary property name `data`, file name `customer-quality-report.csv`, with `encoding: utf8` and `addBOM: true`.
  - **Key Expressions:** None.
  - **Connections:** Input: `If Report Ready` (True branch); Output: Connects to `Download Audit Report`.
  - **Version Requirements:** v1.1.
  - **Edge Cases & Failure Types:** Missing `reportCsv` property string.

- **Download Audit Report**
  - **Type & Technical Role:** `n8n-nodes-base.form` (v1) – Serves an n8n Form completion page allowing the user to download the generated report.
  - **Configuration:** Operation set to `completion`, response mode `returnBinary`, input data field name `data`, completion title “Your CSV quality report is ready”.
  - **Key Expressions:** Completion message dynamically constructed using: `={{ $('Audit Customer Data').first().json.summary + ' Download the CSV and filter status = REVIEW. Record numbers include the header. Original rows are retained; formula-like values are escaped.' }}`
  - **Connections:** Input: `Create Review CSV`; Output: None (Terminal node).
  - **Version Requirements:** v1.
  - **Edge Cases & Failure Types:** Binary data payload drop before reaching the response node.

---

### 2.5 Error Handling & Guidance (Failure)
**Overview:** Handles structurally invalid or malformed CSV submissions by displaying a corrective informational message to the user.

**Nodes Involved:**
- `Explain Corrections Needed`

#### Node Details:
- **Explain Corrections Needed**
  - **Type & Technical Role:** `n8n-nodes-base.form` (v1) – Form completion node displaying failure messaging.
  - **Configuration:** Operation set to `completion`, response mode `text`, completion title “Please correct the CSV and try again”.
  - **Key Expressions:** Completion message dynamically evaluated: `={{ $json.userMessage || 'Unable to parse the CSV. Upload a UTF-8, comma-separated file with a header row, consistent field counts and properly closed quotes. The upload field must contain one .csv file.' }}`
  - **Connections:** Input: `If Report Ready` (False branch); Output: None (Terminal node).
  - **Version Requirements:** v1.
  - **Edge Cases & Failure Types:** Unhandled error payloads.

---

### 3. Summary Table

| Node Name | Node Type | Functional Role | Input Node(s) | Output Node(s) | Sticky Note |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `Sticky Note` | `n8n-nodes-base.stickyNote` | Documents high-level workflow overview, setup instructions, and customization details. | None | None | ## Customer CSV quality audit<br><br>### How it works<br>1. Sales and operations teams upload a customer CSV to check it before CRM import.<br>2. The workflow validates headings, required names and emails, practical email syntax, and repeated email addresses. All occurrences in a duplicate group are flagged.<br>3. A downloadable review CSV retains every customer record with issue codes and duplicate record references. Invalid CSV structure shows correction guidance instead. No database is changed or external API called.<br><br>### Setup<br>- [ ] Import this JSON into a fresh workflow. No API credentials, community nodes or sub-workflows are required. Tested with n8n 2.48.7.<br>- [ ] Review maxRows, nameAliases, emailAliases and caseInsensitiveEmail in Set Audit Rules.<br>- [ ] Prepare a comma-separated UTF-8 CSV with name,email or 氏名,メールアドレス headers and at least one customer record. Keep Header Row disabled in Extract CSV Data.<br>- [ ] Click Execute workflow and open the trigger's Test URL. Upload a synthetic sample and inspect the downloaded CSV. Test missing fields, duplicate emails, empty files and malformed CSV before publishing.<br><br>### Customization<br>Change aliases and limits in Set Audit Rules. Matching trims email whitespace and optionally ignores letter case; dots and plus tags remain. Duplicates are checked only within one upload. Record numbers count parsed non-empty records including the header, not physical lines. Formula-like source cells receive a leading apostrophe. Email checks do not verify delivery or every international address format. Instance execution-data retention applies. |
| `Sticky Note1` | `n8n-nodes-base.stickyNote` | Describes the upload and configuration block. | None | None | ## Upload and configure<br><br>Starts the workflow with a customer CSV upload form and sets the audit options that control how the file will be interpreted. |
| `Sticky Note2` | `n8n-nodes-base.stickyNote` | Describes the extraction and core audit processing block. | None | None | ## Extract and audit records<br><br>Parses the uploaded CSV into records and runs the core audit logic to identify missing fields and duplicate email addresses. |
| `Sticky Note3` | `n8n-nodes-base.stickyNote` | Describes the report readiness evaluation block. | None | None | ## Check report readiness<br><br>Evaluates the audit output and branches the workflow depending on whether a usable quality report can be produced. |
| `Sticky Note4` | `n8n-nodes-base.stickyNote` | Describes the review report generation block. | None | None | ## Create downloadable report<br><br>Converts the audit results into a CSV file and presents it to the user as a downloadable quality report. |
| `Sticky Note5` | `n8n-nodes-base.stickyNote` | Describes the correction guidance block. | None | None | ## Explain input correction<br><br>Shows a separate correction message when the uploaded CSV cannot produce a ready report, such as when required structure or data is missing. |
| `When Customer CSV Uploaded` | `n8n-nodes-base.formTrigger` | Accepts the user CSV file upload via an interactive form. | None | `Set Audit Rules` | |
| `Set Audit Rules` | `n8n-nodes-base.set` | Assigns parameter limits and column name aliases for validation. | `When Customer CSV Uploaded` | `Extract CSV Data` | |
| `Extract CSV Data` | `n8n-nodes-base.extractFromFile` | Parses binary CSV data into JSON rows. | `Set Audit Rules` | `Audit Customer Data` | |
| `Audit Customer Data` | `n8n-nodes-base.code` | Executes core validation logic, checks syntax, detects duplicates, and builds report CSV string. | `Extract CSV Data` | `If Report Ready` | |
| `If Report Ready` | `n8n-nodes-base.if` | Branches execution based on whether parsing and validation succeeded. | `Audit Customer Data` | `Create Review CSV`, `Explain Corrections Needed` | |
| `Create Review CSV` | `n8n-nodes-base.convertToFile` | Converts the report CSV text string into a binary file payload. | `If Report Ready` | `Download Audit Report` | |
| `Download Audit Report` | `n8n-nodes-base.form` | Displays form completion screen providing the downloadable report. | `Create Review CSV` | None | |
| `Explain Corrections Needed` | `n8n-nodes-base.form` | Displays form completion screen detailing input correction instructions. | `If Report Ready` | None | |

---

### 4. Reproducing the Workflow from Scratch

1. **Create the Entry Point:**
   - Add a **Form Trigger** node named `When Customer CSV Uploaded`.
   - Set form title to `Customer CSV quality check`, button label to `Check CSV`, and add a single file form field labeled `Customer CSV` requiring `.csv` files.

2. **Configure Audit Rules:**
   - Add a **Set** node named `Set Audit Rules`.
   - Connect `When Customer CSV Uploaded` to `Set Audit Rules`.
   - Configure assignments:
     - `maxRows` (Number) = `5000`
     - `nameAliases` (String) = `name,full_name,customer_name,氏名,名前,顧客名`
     - `emailAliases` (String) = `email,email_address,e-mail,メール,メールアドレス`
     - `caseInsensitiveEmail` (Boolean) = `true`

3. **Extract CSV Data:**
   - Add an **Extract from File** node named `Extract CSV Data`.
   - Connect `Set Audit Rules` to `Extract CSV Data`.
   - Set operation to `CSV`, binary property to `Customer_CSV`, encoding to `utf8`, delimiter to `,`, enable BOM, keep header row disabled, and include empty cells. Set error handling (`onError`) to continue regular output.

4. **Implement Audit Logic:**
   - Add a **Code** node named `Audit Customer Data`.
   - Connect `Extract CSV Data` to `Audit Customer Data`.
   - Set mode to `Run Once for All Items` and insert the validation JavaScript code handling row boundaries, header normalization, email syntax validation, duplicate grouping, formula cell escaping, and CSV report compilation.

5. **Establish Branching Logic:**
   - Add an **If** node named `If Report Ready`.
   - Connect `Audit Customer Data` to `If Report Ready`.
   - Configure a strict boolean condition checking `{{ $json.ok }}` equals `true`.

6. **Build the Success Path:**
   - Add a **Convert to File** node named `Create Review CSV`.
   - Connect the True output of `If Report Ready` to `Create Review CSV`.
   - Set operation to `To Text`, source property to `reportCsv`, binary property name to `data`, file name to `customer-quality-report.csv`, with UTF-8 encoding and BOM enabled.
   - Add a **Form** node named `Download Audit Report`.
   - Connect `Create Review CSV` to `Download Audit Report`.
   - Set operation to `Completion`, response mode to `Return Binary`, input data field name to `data`, completion title to `Your CSV quality report is ready`, and use the dynamic expression for the completion message.

7. **Build the Failure Path:**
   - Add a **Form** node named `Explain Corrections Needed`.
   - Connect the False output of `If Report Ready` to `Explain Corrections Needed`.
   - Set operation to `Completion`, response mode to `Text`, completion title to `Please correct the CSV and try again`, and set the completion message expression to evaluate `$json.userMessage`.

8. **Workflow Settings:**
   - Set execution order to `v1`, binary mode to `separate`, and configure timezone as needed (e.g., `Asia/Tokyo`).

---

### 5. General Notes & Resources

| Note Content | Context or Link |
| :--- | :--- |
| No external API credentials, community nodes, or sub-workflows are required. Tested with n8n 2.48.7. | System Requirements & Compatibility |
| Instance execution-data retention applies to uploaded binary files and generated reports. | Storage & Data Retention |