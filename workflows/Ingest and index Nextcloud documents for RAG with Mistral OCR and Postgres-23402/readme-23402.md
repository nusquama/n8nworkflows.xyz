Ingest and index Nextcloud documents for RAG with Mistral OCR and Postgres

https://n8nworkflows.xyz/workflows/ingest-and-index-nextcloud-documents-for-rag-with-mistral-ocr-and-postgres-23402


# Ingest and index Nextcloud documents for RAG with Mistral OCR and Postgres

### 1. Workflow Overview

This workflow automates the ingestion, Optical Character Recognition (OCR), metadata extraction, validation, and storage of documents originating from a Nextcloud folder. It is designed for Small and Medium Enterprises (SMEs) implementing a Retrieval-Augmented Generation (RAG) knowledge base. 

The process periodically polls an inbox folder, locks files during processing, inspects file types and database records for duplicates, processes valid files using Mistral AI models (OCR and structured Chat Completions), stores records in a PostgreSQL database via custom database routines, and manages document archiving or human-in-the-loop validation via email.

The logic is divided into the following functional blocks:
- **1.1 Initialization and Intake:** Sets configuration variables, polls the inbox, selects the oldest valid file, moves it to a working directory, downloads it, converts it to base64, and computes its SHA-256 cryptographic hash.
- **1.2 Pre-Check and Validation:** Verifies if the file format is supported and checks PostgreSQL to determine if the document has already been ingested. Unsupported or duplicate files are routed to respective Nextcloud error or duplicate archives.
- **1.3 AI Processing and Extraction:** Sends valid, unique documents to the Mistral OCR API, retrieves document type vocabulary from PostgreSQL, constructs a structured JSON extraction prompt, and queries the Mistral Chat Completions API.
- **1.4 Rule Application and Storage:** Normalizes and validates extracted metadata against strict business rules, persists the record into PostgreSQL, moves the file to its designated Nextcloud destination folder based on database instructions, and verifies automation status.
- **1.5 Human Review (Optional):** Sends an email notification containing a secure n8n form link if human validation is required, waits for human input, records the review decision in PostgreSQL, and archives the file accordingly.
- **1.6 Downstream Handoff:** Prepares the processed document identifier to trigger downstream chunking and embedding workflows.

---

### 2. Block-by-Block Analysis

#### 2.1 Initialization and Intake
- **Overview:** Initializes global workflow settings, retrieves files from the Nextcloud inbox, selects the oldest eligible file, locks it in a working directory, downloads the binary payload, generates a base64 string, and calculates its SHA-256 fingerprint.
- **Nodes Involved:** `Toutes les 2 minutes`, `Configuration`, `Lister A_classer`, `Choisir un fichier`, `Réserver le fichier`, `Télécharger`, `Encoder en base64`, `Empreinte SHA-256`.
- **Node Details:**
  - **Toutes les 2 minutes** (`n8n-nodes-base.scheduleTrigger`)
    - *Role:* Triggers the workflow execution on a scheduled interval.
    - *Configuration:* Runs every 50 minutes (configured interval rule).
    - *Input/Output:* Trigger (None) -> Output: Schedule execution event.
    - *Edge Cases:* Overlapping executions if processing takes longer than the interval.
  - **Configuration** (`n8n-nodes-base.code`)
    - *Role:* Defines centralized configuration parameters (paths, models, emails).
    - *Configuration:* JavaScript object returning `cfg` parameters (`nc_root`, `inbox`, `work`, `min_age_s`, `reviewer_email`, `from_email`, `ocr_model`, `extraction_model`).
    - *Input/Output:* Input: Trigger -> Output: Configuration JSON object.
  - **Lister A_classer** (`n8n-nodes-base.nextCloud`)
    - *Role:* Lists files inside the Nextcloud inbox directory.
    - *Configuration:* Resource: `folder`, Operation: `list`, Path: `={{ $json.cfg.inbox }}`. Uses NextCloud API credentials.
    - *Input/Output:* Input: Configuration -> Output: List of file objects.
  - **Choisir un fichier** (`n8n-nodes-base.code`)
    - *Role:* Filters out temporary/partial files, selects the oldest unprocessed file, and builds source and work paths.
    - *Configuration:* JavaScript array filtering and sorting logic based on modification timestamps and file extensions.
    - *Input/Output:* Input: Nextcloud file list -> Output: Single selected file object (`original_name`, `source_path`, `work_path`).
  - **Réserver le fichier** (`n8n-nodes-base.nextCloud`)
    - *Role:* Moves the selected file from the inbox to the working directory to lock it against concurrent processing.
    - *Configuration:* Operation: `move`, Path: `={{ $json.source_path }}`, To Path: `={{ $json.work_path }}`.
    - *Input/Output:* Input: Selected file -> Output: Move confirmation metadata.
  - **Télécharger** (`n8n-nodes-base.nextCloud`)
    - *Role:* Downloads the binary content of the locked file from Nextcloud.
    - *Configuration:* Operation: `download`, Path: `={{ $('Choisir un fichier').first().json.work_path }}`.
    - *Input/Output:* Input: Reserved file -> Output: Binary file data.
  - **Encoder en base64** (`n8n-nodes-base.extractFromFile`)
    - *Role:* Converts the downloaded binary file into a base64 string property.
    - *Configuration:* Operation: `binaryToPropery`, Destination Key: `file_b64`, Keep Source: `both`.
    - *Input/Output:* Input: Binary file -> Output: JSON containing binary and base64 string.
  - **Empreinte SHA-256** (`n8n-nodes-base.crypto`)
    - *Role:* Computes the cryptographic SHA-256 hash of the binary file.
    - *Configuration:* Binary Data: `true`, Data Property Name: `sha256`.
    - *Input/Output:* Input: Base64/binary data -> Output: Hashed string property.

---

#### 2.2 Pre-Check and Validation
- **Overview:** Evaluates whether the file format is supported and checks the PostgreSQL database to verify if the document's SHA-256 hash is already indexed. Routes invalid or duplicate files to their respective Nextcloud archives.
- **Nodes Involved:** `Préparer le fichier`, `Format pris en charge ?`, `Ranger dans erreurs`, `Déjà indexé ?`, `Nouveau document ?`, `Ranger dans doublons`.
- **Node Details:**
  - **Préparer le fichier** (`n8n-nodes-base.code`)
    - *Role:* Normalizes technical metadata, maps file extensions to MIME types, determines OCR request parameters, and defines error/duplicate destination paths.
    - *Configuration:* JavaScript mapping and path string concatenation.
    - *Input/Output:* Input: Crypto output -> Output: Standardized file metadata object (`supported`, `mime_type`, `ocr_kind`, `sha256`, etc.).
  - **Format pris en charge ?** (`n8n-nodes-base.if`)
    - *Role:* Branches the workflow depending on whether the file MIME type is supported.
    - *Configuration:* Condition evaluates `{{ $json.supported }}` equals `true`.
    - *Input/Output:* Input: Prepared file -> Output: True branch (supported) or False branch (unsupported).
  - **Ranger dans erreurs** (`n8n-nodes-base.nextCloud`)
    - *Role:* Moves unsupported files to the Nextcloud `erreurs` directory.
    - *Configuration:* Operation: `move`, Path: `={{ $json.work_path }}`, To Path: `={{ $json.dest_erreurs }}`.
    - *Input/Output:* Input: Unsupported file metadata -> Output: Move confirmation.
  - **Déjà indexé ?** (`n8n-nodes-base.postgres`)
    - *Role:* Queries the PostgreSQL database to check if a document with the same SHA-256 hash already exists.
    - *Configuration:* Operation: `executeQuery`, Query: `SELECT EXISTS (SELECT 1 FROM documents WHERE sha256 = $1) AS known;`, Query Replacement: `={{ $json.sha256 }}`. Uses Postgres credentials (`RAG Postgres`).
    - *Input/Output:* Input: Supported file -> Output: Query result (`known`: boolean).
  - **Nouveau document ?** (`n8n-nodes-base.if`)
    - *Role:* Determines whether the document is new or an existing duplicate based on database lookup.
    - *Configuration:* Condition evaluates `{{ $json.known }}` equals `false`.
    - *Input/Output:* Input: Database check result -> Output: True branch (new document) or False branch (duplicate).
  - **Ranger dans doublons** (`n8n-nodes-base.nextCloud`)
    - *Role:* Moves duplicate files to the Nextcloud `doublons` directory.
    - *Configuration:* Operation: `move`, Path: `={{ $('Préparer le fichier').first().json.work_path }}`, To Path: `={{ $('Préparer le fichier').first().json.dest_doublons }}`.
    - *Input/Output:* Input: Duplicate file data -> Output: Move confirmation.

---

#### 2.3 AI Processing and Extraction
- **Overview:** Extracts text content using Mistral OCR, retrieves authorized document types from PostgreSQL, builds a constrained JSON extraction prompt, and calls the Mistral Chat Completions API.
- **Nodes Involved:** `Mistral OCR`, `Charger le vocabulaire`, `Construire la requête`, `Extraction Mistral`.
- **Node Details:**
  - **Mistral OCR** (`n8n-nodes-base.httpRequest`)
    - *Role:* Sends the document (URL or base64 image/document) to Mistral’s OCR API.
    - *Configuration:* Method: `POST`, URL: `https://api.mistral.ai/v1/ocr`, Timeout: 300,000ms, Authentication: HTTP Header Auth (`Mistral API`), Retries on fail up to 3 times.
    - *Input/Output:* Input: New document -> Output: OCR JSON response containing page markdown and structural metadata.
    - *Edge Cases:* API rate limits, timeouts on large documents.
  - **Charger le vocabulaire** (`n8n-nodes-base.postgres`)
    - *Role:* Retrieves authorized document types, domain codes, and definitions from PostgreSQL to guide the LLM extraction schema.
    - *Configuration:* Operation: `executeQuery`, Query fetches aggregated prompt descriptions and code arrays from `ref_doc_type`. Uses Postgres credentials (`RAG Postgres`).
    - *Input/Output:* Input: OCR output -> Output: Vocabulary list (`types_prompt`, `type_codes`).
  - **Construire la requête** (`n8n-nodes-base.code`)
    - *Role:* Assembles the system prompt, extracts head and tail segments of the OCR markdown, and defines a strict JSON schema for Mistral metadata extraction.
    - *Configuration:* JavaScript payload builder with strict typing and enum constraints.
    - *Input/Output:* Input: Vocabulary -> Output: Formatted API request payload for Mistral chat completions (`body`, `content_md`, `page_count`).
  - **Extraction Mistral** (`n8n-nodes-base.httpRequest`)
    - *Role:* Calls Mistral Chat Completions API to extract structured metadata based on the constructed schema.
    - *Configuration:* Method: `POST`, URL: `https://api.mistral.ai/v1/chat/completions`, Timeout: 120,000ms, Authentication: HTTP Header Auth (`Mistral API`), Retries on fail up to 3 times.
    - *Input/Output:* Input: Request payload -> Output: LLM completion response containing structured JSON text.

---

#### 2.4 Rule Application and Storage
- **Overview:** Parses the LLM response, applies business validation rules (dates, confidence scores, version parsing), persists the document metadata in PostgreSQL, and moves the file to its targeted Nextcloud archive folder.
- **Nodes Involved:** `Appliquer les règles`, `Enregistrer le document`, `Ranger le fichier`, `Créer le dossier`, `Déplacer le fichier`, `Validé automatiquement ?`.
- **Node Details:**
  - **Appliquer les règles** (`n8n-nodes-base.code`)
    - *Role:* Validates model output, flags data anomalies, parses version labels, and encodes the structured payload into base64.
    - *Configuration:* JavaScript rule engine calculating review flags, date boundaries, and base64 payload conversion.
    - *Input/Output:* Input: Mistral completion -> Output: Base64 payload string and review flags array.
  - **Enregistrer le document** (`n8n-nodes-base.postgres`)
    - *Role:* Executes the PostgreSQL database function `ingest_document()` to insert or update document records and determine storage paths and review statuses.
    - *Configuration:* Operation: `executeQuery`, Query: `SELECT * FROM ingest_document(convert_from(decode($1, 'base64'), 'UTF8')::jsonb);`, Query Replacement: `={{ $json.payload_b64 }}`. Uses Postgres credentials.
    - *Input/Output:* Input: Base64 payload -> Output: Ingestion results (`doc_id`, `review_status`, `storage_path`, etc.).
  - **Ranger le fichier** (`n8n-nodes-base.code`)
    - *Role:* Determines the final Nextcloud source, destination, and directory paths based on the database ingestion response.
    - *Configuration:* JavaScript string manipulation.
    - *Input/Output:* Input: Ingestion result -> Output: Path configuration object (`from_path`, `dest_path`, `dest_dir`).
  - **Créer le dossier** (`n8n-nodes-base.nextCloud`)
    - *Role:* Ensures the destination folder exists in Nextcloud before moving the file.
    - *Configuration:* Resource: `folder`, Path: `={{ $json.dest_dir }}`, Error Handling: `continueRegularOutput`. Uses NextCloud API credentials.
    - *Input/Output:* Input: Path config -> Output: Folder creation confirmation.
  - **Déplacer le fichier** (`n8n-nodes-base.nextCloud`)
    - *Role:* Moves the file from the working directory to its calculated permanent storage location in Nextcloud.
    - *Configuration:* Operation: `move`, Path: `={{ $('Ranger le fichier').first().json.from_path }}`, To Path: `={{ $('Ranger le fichier').first().json.dest_path }}`.
    - *Input/Output:* Input: Folder creation output -> Output: File move confirmation.
  - **Validé automatiquement ?** (`n8n-nodes-base.if`)
    - *Role:* Checks if the ingestion engine automatically validated the document or flagged it for human review.
    - *Configuration:* Condition evaluates `{{ $('Enregistrer le document').first().json.review_status }}` equals `AUTO_OK`.
    - *Input/Output:* Input: Moved file confirmation -> Output: True branch (auto-validated) or False branch (requires review).

---

#### 2.5 Human Review (Optional)
- **Overview:** Handles documents requiring manual review by emailing an n8n form link, pausing execution until the reviewer submits the form, updating PostgreSQL with human decisions, and relocating the file accordingly.
- **Nodes Involved:** `Demander une revue`, `Attendre la revue`, `Préparer la décision`, `Appliquer la revue`, `Ranger après revue`, `Créer le dossier (revue)`, `Déplacer après revue`, `Validé ?`.
- **Node Details:**
  - **Demander une revue** (`n8n-nodes-base.emailSend`)
    - *Role:* Sends an email notification to the designated reviewer with document details and a resume form link.
    - *Configuration:* Webhook ID configured, SMTP credentials (`SMTP OVH`), To: `={{ $('Configuration').first().json.cfg.reviewer_email }}`, From: `={{ $('Configuration').first().json.cfg.from_email }}`, Subject and HTML body configured.
    - *Input/Output:* Input: Auto-validation check -> Output: Email delivery confirmation.
  - **Attendre la revue** (`n8n-nodes-base.wait`)
    - *Role:* Pauses workflow execution until the reviewer submits the n8n review form.
    - *Configuration:* Resume type: `form`, Form Title: `Revue documentaire`, configured form dropdown fields and textarea.
    - *Input/Output:* Input: Email sent -> Output: Form submission payload containing reviewer edits.
  - **Préparer la décision** (`n8n-nodes-base.code`)
    - *Role:* Formats form inputs into parameters required by the `review_document()` database function and encodes them into base64.
    - *Configuration:* JavaScript cleaning, slugification, and base64 encoding.
    - *Input/Output:* Input: Form data -> Output: Base64 review payload.
  - **Appliquer la revue** (`n8n-nodes-base.postgres`)
    - *Role:* Executes the PostgreSQL function `review_document()` to apply human corrections and update document status.
    - *Configuration:* Operation: `executeQuery`, Query: `SELECT * FROM review_document(convert_from(decode($1, 'base64'), 'UTF8')::jsonb);`, Query Replacement: `={{ $json.payload_b64 }}`. Uses Postgres credentials.
    - *Input/Output:* Input: Base64 review payload -> Output: Updated document record and new storage path.
  - **Ranger après revue** (`n8n-nodes-base.code`)
    - *Role:* Calculates updated Nextcloud paths following manual review changes.
    - *Configuration:* JavaScript path builder.
    - *Input/Output:* Input: Review database output -> Output: Path configuration object (`from_path`, `dest_path`, `dest_dir`).
  - **Créer le dossier (revue)** (`n8n-nodes-base.nextCloud`)
    - *Role:* Ensures the post-review destination directory exists in Nextcloud.
    - *Configuration:* Resource: `folder`, Path: `={{ $json.dest_dir }}`, Error Handling: `continueRegularOutput`. Uses NextCloud API credentials.
    - *Input/Output:* Input: Path config -> Output: Folder creation confirmation.
  - **Déplacer après revue** (`n8n-nodes-base.nextCloud`)
    - *Role:* Moves
 the file in Nextcloud from the review folder to its final destination.
    - *Configuration:* Operation: `move`, Path: `={{ $('Ranger après revue').first().json.from_path }}`, To Path: `={{ $('Ranger après revue').first().json.dest_path }}`.
    - *Input/Output:* Input: Folder creation confirmation -> Output: File move confirmation.
  - **Validé ?** (`n8n-nodes-base.if`)
    - *Role:* Checks whether the document was successfully validated after human review.
    - *Configuration:* Condition evaluates `{{ $('Appliquer la revue').first().json.review_status }}` equals `VALIDATED`.
    - *Input/Output:* Input: Moved file confirmation -> Output: True branch (validated) or False branch.

---

#### 2.6 Downstream Handoff
- **Overview:** Prepares the processed document ID to trigger downstream chunking and embedding pipelines.
- **Nodes Involved:** `Document prêt`, `Chunking et embedding`.
- **Node Details:**
  - **Document prêt** (`n8n-nodes-base.code`)
    - *Role:* Extracts the database document ID to pass to the downstream sub-workflow.
    - *Configuration:* JavaScript object returning `{ doc_id: ... }`.
    - *Input/Output:* Input: Validation checks -> Output: Document ID object.
  - **Chunking et embedding** (`n8n-nodes-base.executeWorkflow`)
    - *Role:* Invokes a sub-workflow responsible for vector chunking and embedding. Note: Currently disabled in the workflow definition.
    - *Configuration:* Workflow ID (unassigned), Wait for Sub-Workflow: `false`, Disabled: `true`.
    - *Input/Output:* Input: Document ID -> Output: Sub-workflow execution results.

---

### 3. Summary Table

| Node Name | Node Type | Functional Role | Input Node(s) | Output Node(s) | Sticky Note |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Toutes les 2 minutes | scheduleTrigger | Triggers workflow periodically | None | Configuration | |
| Configuration | code | Sets global workflow variables | Toutes les 2 minutes | Lister A_classer | |
| Lister A_classer | nextCloud | Lists files in Nextcloud inbox | Configuration | Choisir un fichier | |
| Choisir un fichier | code | Selects oldest eligible file | Lister A_classer | Réserver le fichier | |
| Réserver le fichier | nextCloud | Moves file to working directory | Choisir un fichier | Télécharger | |
| Télécharger | nextCloud | Downloads file binary content | Réserver le fichier | Encoder en base64 | |
| Encoder en base64 | extractFromFile | Converts binary to base64 string | Télécharger | Empreinte SHA-256 | |
| Empreinte SHA-256 | crypto | Computes SHA-256 hash | Encoder en base64 | Préparer le fichier | |
| Préparer le fichier | code | Normalizes technical file metadata | Empreinte SHA-256 | Format pris en charge ? | |
| Format pris en charge ? | if | Checks if file MIME type is supported | Préparer le fichier | Déjà indexé ?, Ranger dans erreurs | |
| Ranger dans erreurs | nextCloud | Moves unsupported files to errors folder | Format pris en charge ? | None | |
| Déjà indexé ? | postgres | Checks if hash exists in DB | Format pris en charge ? | Nouveau document ? | |
| Nouveau document ? | if | Branches if document is new or duplicate | Déjà indexé ? | Mistral OCR, Ranger dans doublons | |
| Ranger dans doublons | nextCloud | Moves duplicate files to duplicates folder | Nouveau document ? | None | |
| Mistral OCR | httpRequest | Performs OCR on document via Mistral API | Nouveau document ? | Charger le vocabulaire | |
| Charger le vocabulaire | postgres | Loads document type vocabulary from DB | Mistral OCR | Construire la requête | |
| Construire la requête | code | Builds prompt and extraction JSON schema | Charger le vocabulaire | Extraction Mistral | |
| Extraction Mistral | httpRequest | Extracts structured metadata via Mistral LLM | Construire la requête | Appliquer les règles | |
| Appliquer les règles | code | Validates LLM response and applies rules | Extraction Mistral | Enregistrer le document | |
| Enregistrer le document | postgres | Persists document metadata via DB function | Appliquer les règles | Ranger le fichier | |
| Ranger le fichier | code | Determines target file path | Enregistrer le document | Créer le dossier | |
| Créer le dossier | nextCloud | Ensures target folder exists in Nextcloud | Ranger le fichier | Déplacer le fichier | |
| Déplacer le fichier | nextCloud | Moves file to final storage path | Créer le dossier | Validé automatiquement ? | |
| Validé automatiquement ? | if | Checks if document passed auto-validation | Déplacer le fichier | Document prêt, Demander une revue | |
| Demander une revue | emailSend | Sends review request email to reviewer | Validé automatiquement ? | Attendre la revue | ### Revue humaine<br>Un e-mail contient le lien du formulaire. L'exécution attend la réponse, puis applique les corrections, renomme et range le fichier. Le nom lu dans le document est ajouté aux alias de l'entité choisie : il sera reconnu la prochaine fois. |
| Attendre la revue | wait | Pauses execution for human form submission | Demander une revue | Préparer la décision | ### Revue humaine<br>Un e-mail contient le lien du formulaire. L'exécution attend la réponse, puis applique les corrections, renomme et range le fichier. Le nom lu dans le document est ajouté aux alias de l'entité choisie : il sera reconnu la prochaine fois. |
| Préparer la décision | code | Prepares review decision for DB ingestion | Attendre la revue | Appliquer la revue | ### Revue humaine<br>Un e-mail contient le lien du formulaire. L'exécution attend la réponse, puis applique les corrections, renomme et range le fichier. Le nom lu dans le document est ajouté aux alias de l'entité choisie : il sera reconnu la prochaine fois. |
| Appliquer la revue | postgres | Applies review decision via DB function | Préparer la décision | Ranger après revue | ### Revue humaine<br>Un e-mail contient le lien du formulaire. L'exécution attend la réponse, puis applique les corrections, renomme et range le fichier. Le nom lu dans le document est ajouté aux alias de l'entité choisie : il sera reconnu la prochaine fois. |
| Ranger après revue | code | Calculates paths after human review | Appliquer la revue | Créer le dossier (revue) | ### Revue humaine<br>Un e-mail contient le lien du formulaire. L'exécution attend la réponse, puis applique les corrections, renomme et range le fichier. Le nom lu dans le document est ajouté aux alias de l'entité choisie : il sera reconnu la prochaine fois. |
| Créer le dossier (revue) | nextCloud | Creates post-review folder in Nextcloud | Ranger après revue | Déplacer après revue | ### Revue humaine<br>Un e-mail contient le lien du formulaire. L'exécution attend la réponse, puis applique les corrections, renomme et range le fichier. Le nom lu dans le document est ajouté aux alias de l'entité choisie : il sera reconnu la prochaine fois. |
| Déplacer après revue | nextCloud | Moves file after human review | Créer le dossier (revue) | Validé ? | ### Revue humaine<br>Un e-mail contient le lien du formulaire. L'exécution attend la réponse, puis applique les corrections, renomme et range le fichier. Le nom lu dans le document est ajouté aux alias de l'entité choisie : il sera reconnu la prochaine fois. |
| Validé ? | if | Checks if post-review status is validated | Déplacer après revue | Document prêt | ### Revue humaine<br>Un e-mail contient le lien du formulaire. L'exécution attend la réponse, puis applique les corrections, renomme et range le fichier. Le nom lu dans le document est ajouté aux alias de l'entité choisie : il sera reconnu la prochaine fois. |
| Document prêt | code | Prepares document ID for downstream tasks | Validé automatiquement ?, Validé ? | Chunking et embedding | ### Chunking et embedding<br>Nœud désactivé : à brancher sur le sous-workflow de découpage (entrée : `doc_id`, déclencheur *When Executed by Another Workflow*, mode *Accept all data*). |
| Chunking et embedding | executeWorkflow | Triggers downstream sub-workflow | Document prêt | None | ### Chunking et embedding<br>Nœud désactivé : à brancher sur le sous-workflow de découpage (entrée : `doc_id`, déclencheur *When Executed by Another Workflow*, mode *Accept all data*). |

---

### 4. Reproducing the Workflow from Scratch

Follow these step-by-step instructions to rebuild the workflow manually in n8n:

1. **Trigger Setup:**
   - Create a **Schedule Trigger** node (`Toutes les 2 minutes`). Configure interval rule to run every 50 minutes.

2. **Configuration Setup:**
   - Create a **Code** node named `Configuration`.
   - Set mode to JavaScript and return the configuration object defining `nc_root`, `inbox`, `work`, `min_age_s`, `reviewer_email`, `from_email`, `ocr_model`, and `extraction_model`.
   - Connect `Toutes les 2 minutes` to `Configuration`.

3. **Nextcloud Inbox Listing & Selection:**
   - Create a **Nextcloud** node (`Lister A_classer`). Set resource to `folder`, operation to `list`, and path to `={{ $json.cfg.inbox }}`. Configure NextCloud API credentials. Connect `Configuration` to it.
   - Create a **Code** node (`Choisir un fichier`). Insert the file filtering and sorting JavaScript to pick the oldest valid file. Connect `Lister A_classer` to it.
   - Create a **Nextcloud** node (`Réserver le fichier`). Set operation to `move`, path to `={{ $json.source_path }}`, and destination path to `={{ $json.work_path }}`. Connect `Choisir un fichier` to it.

4. **Download and Hashing:**
   - Create a **Nextcloud** node (`Télécharger`). Set operation to `download`, path to `={{ $('Choisir un fichier').first().json.work_path }}`. Connect `Réserver le fichier` to it.
   - Create an **Extract from File** node (`Encoder en base64`). Set operation to `binaryToPropery`, destination key to `file_b64`, and keep source to `both`. Connect `Télécharger` to it.
   - Create a **Crypto** node (`Empreinte SHA-256`). Enable binary data and set data property name to `sha256`. Connect `Encoder en base64` to it.

5. **Validation & Duplicate Checks:**
   - Create a **Code** node (`Préparer le fichier`). Add MIME type mapping and path preparation logic. Connect `Empreinte SHA-256` to it.
   - Create an **If** node (`Format pris en charge ?`). Check condition `={{ $json.supported }}` equals `true`. Connect `Préparer le fichier` to it.
   - **False Branch:** Create a **Nextcloud** node (`Ranger dans erreurs`). Set operation to `move`, path to `={{ $json.work_path }}`, destination path to `={{ $json.dest_erreurs }}`. Connect to the False output of `Format pris en charge ?`.
   - **True Branch:** Create a **Postgres** node (`Déjà indexé ?`). Set operation to `executeQuery`, query to `SELECT EXISTS (SELECT 1 FROM documents WHERE sha256 = $1) AS known;`, and query replacement to `={{ $json.sha256 }}`. Configure Postgres credentials (`RAG Postgres`). Connect to the True output of `Format pris en charge ?`.
   - Create an **If** node (`Nouveau document ?`). Check condition `={{ $json.known }}` equals `false`. Connect `Déjà indexé ?` to it.
   - **False Branch (Duplicate):** Create a **Nextcloud** node (`Ranger dans doublons`). Set operation to `move`, path to working path, destination to destination duplicate path. Connect to False output of `Nouveau document ?`.

6. **Mistral OCR & Vocabulary Loading:**
   - **True Branch (New Document):** Create an **HTTP Request** node (`Mistral OCR`). Set method to `POST`, URL to `https://api.mistral.ai/v1/ocr`, timeout to `300000`, specify body as JSON, authentication to HTTP Header Auth (`Mistral API`), retry on fail enabled. Connect to True output of `Nouveau document ?`.
   - Create a **Postgres** node (`Charger le vocabulaire`). Set operation to `executeQuery` to fetch document types from `ref_doc_type`. Use Postgres credentials. Connect `Mistral OCR` to it.
   - Create a **Code** node (`Construire la requête`). Add script to assemble markdown pages, system prompt, and JSON schema. Connect `Charger le vocabulaire` to it.
   - Create an **HTTP Request** node (`Extraction Mistral`). Set method to `POST`, URL to `https://api.mistral.ai/v1/chat/completions`, timeout to `120000`, specify body as JSON, authentication to HTTP Header Auth (`Mistral API`), retry on fail enabled. Connect `Construire la requête` to it.

7. **Rule Application & Database Ingestion:**
   - Create a **Code** node (`Appliquer les règles`). Add validation logic, date checks, confidence evaluations, and base64 payload conversion. Connect `Extraction Mistral` to it.
   - Create a **Postgres** node (`Enregistrer le document`). Set operation to `executeQuery`, query to `SELECT * FROM ingest_document(convert_from(decode($1, 'base64'), 'UTF8')::jsonb);`, with query replacement set to `={{ $json.payload_b64 }}`. Use Postgres credentials. Connect `Appliquer les règles` to it.
   - Create a **Code** node (`Ranger le fichier`). Set up destination path evaluation. Connect `Enregistrer le document` to it.
   - Create a **Nextcloud** node (`Créer le dossier`). Set resource to `folder`, path to `={{ $json.dest_dir }}`, error handling to `continueRegularOutput`. Connect `Ranger le fichier` to it.
   - Create a **Nextcloud** node (`Déplacer le fichier`). Set operation to `move`, path to source, destination to destination path. Connect `Créer le dossier` to it.
   - Create an **If** node (`Validé automatiquement ?`). Check condition `={{ $('Enregistrer le document').first().json.review_status }}` equals `AUTO_OK`. Connect `Déplacer le fichier` to it.

8. **Human Review Sub-flow (False Branch of Auto-Validation):**
   - Create an **Email Send** node (`Demander une revue`). Configure SMTP credentials (`SMTP OVH`), recipient `={{ $('Configuration').first().json.cfg.reviewer_email }}`, sender `={{ $('Configuration').first().json.cfg.from_email }}`, subject, and HTML body with resume form link. Connect to False output of `Validé automatiquement ?`.
   - Create a **Wait** node (`Attendre la revue`). Set resume type to `form`, form title to `Revue documentaire`, and configure form dropdowns and textarea fields. Connect `Demander une revue` to it.
   - Create a **Code** node (`Préparer la décision`). Add script to format form inputs and encode to base64. Connect `Attendre la revue` to it.
   - Create a **Postgres** node (`Appliquer la revue`). Set operation to `executeQuery`, query to `SELECT * FROM review_document(convert_from(decode($1, 'base64'), 'UTF8')::jsonb);`, with query replacement set to `={{ $json.payload_b64 }}`. Use Postgres credentials. Connect `Préparer la décision` to it.
   - Create a **Code** node (`Ranger après revue`). Set up post-review path logic. Connect `Appliquer la revue` to it.
   - Create a **Nextcloud** node (`Créer le dossier (revue)`). Set resource to `folder`, path to `={{ $json.dest_dir }}`, error handling to `continueRegularOutput`. Connect `Ranger après revue` to it.
   - Create a **Nextcloud** node (`Déplacer après revue`). Set operation to `move`, source path, and destination path. Connect `Créer le dossier (revue)` to it.
   - Create an **If** node (`Validé ?`). Check condition `={{ $('Appliquer la revue').first().json.review_status }}` equals `VALIDATED`. Connect `Déplacer après revue` to it.

9. **Downstream Handoff:**
   - Create a **Code** node (`Document prêt`). Extract `doc_id`. Connect True output of `Validé automatiquement ?` and True output of `Validé ?` to it.
   - Create an **Execute Workflow** node (`Chunking et embedding`). Leave workflow ID unassigned and disabled by default. Connect `Document prêt` to it.

---

### 5. General Notes & Resources

| Note Content | Context or Link |
| :--- | :--- |
| Database setup requirements | Ensure SQL schema, ingestion functions (`ingest_document`), review functions (`review_document`), and reference tables (`ref_doc_type`) are created in PostgreSQL before activation. |
| Nextcloud folder structure | Create `RAG/` root with subfolders: `A_classer`, `en_cours`, `bibliotheque`, `a_revoir`, `rejetes`, `doublons`, and `erreurs`. |
| Credential configuration | Configure valid credentials for Nextcloud WebDAV access, Mistral API (HTTP Header Auth), PostgreSQL database, and SMTP mail server. |