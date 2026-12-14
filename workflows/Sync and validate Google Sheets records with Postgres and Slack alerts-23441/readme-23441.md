Sync and validate Google Sheets records with Postgres and Slack alerts

https://n8nworkflows.xyz/workflows/sync-and-validate-google-sheets-records-with-postgres-and-slack-alerts-23441


# Sync and validate Google Sheets records with Postgres and Slack alerts

### 1. Workflow Overview

This workflow automates the hourly synchronization of records from a Google Sheets spreadsheet into a PostgreSQL database. It validates, normalizes, and compares incoming row data against existing records to handle smart upserts, track state changes, execute safety-capped soft deletions for missing entries, log audit summaries, and dispatch operational notifications via Slack.

The workflow logic is grouped into five primary functional blocks:
- **1.1 Trigger and Configuration:** Initiates the workflow either on an hourly schedule or manually with test data, establishing runtime parameters and environment options.
- **1.2 Ingestion and Validation:** Fetches live data from Google Sheets or generates synthetic test rows, then sanitizes and validates data against predefined schemas and business rules.
- **1.3 Database Comparison and Change Planning:** Queries current state records from PostgreSQL and computes diffs to classify rows into new, modified, restored, unchanged, or missing sets.
- **1.4 Execution and Persistence:** Applies upserts to the database, executes safety-checked soft deletes, and records a structured audit trail of the synchronization run.
- **1.5 Reporting and Failure Handling:** Evaluates reporting conditions, formats operation summaries for Slack, and catches step-level errors to alert administrators.

---

### 2. Block-by-Block Analysis

---

#### Block 1.1: Trigger and Configuration
- **Overview:** Initializes the sync pipeline either automatically on an hourly schedule or manually for debugging, setting up shared workflow parameters.
- **Nodes Involved:** `Every hour`, `Test with sample data`, `Config`, `Sample run?`
- **Node Details:**
  - `Every hour`
    - Type: `n8n-nodes-base.scheduleTrigger` (v1.2)
    - Role: Cron-based trigger executing the workflow every hour.
    - Configuration: Interval set to 1 hour.
    - Connections: Output connects to `Config`.
    - Edge Cases: Missed triggers if n8n instance is offline.
  - `Test with sample data`
    - Type: `n8n-nodes-base.manualTrigger` (v1)
    - Role: Interactive entry point for manual testing.
    - Configuration: None.
    - Connections: Output connects to `Config`.
    - Edge Cases: None.
  - `Config`
    - Type: `n8n-nodes-base.set` (v3.4)
    - Role: Establishes global workflow variables and configuration switches.
    - Configuration: Assigns `workflow_label`, `slack_channel`, `allowed_statuses`, `soft_delete_missing`, `max_delete_share`, and `report_when_clean`.
    - Key Expressions: Sets parameters accessed downstream via `$('Config').first().json`.
    - Connections: Input from triggers; output to `Sample run?`.
    - Edge Cases: Typo in configuration keys can cause downstream type mismatches.
  - `Sample run?`
    - Type: `n8n-nodes-base.if` (v2)
    - Role: Branching gate to use live Google Sheets data or synthetic test rows.
    - Configuration: Evaluates if the manual test trigger was executed.
    - Key Expressions: `={{ $('Test with sample data').isExecuted }}`
    - Connections: Input from `Config`; outputs to `Sample rows` (true branch) and `Read sheet` (false branch).
    - Edge Cases: None.

---

#### Block 1.2: Ingestion and Validation
- **Overview:** Fetches source records from Google Sheets or generates fallback sample rows, then validates, cleans, and structures data while separating rejected rows.
- **Nodes Involved:** `Read sheet`, `Sample rows`, `Validate and clean`
- **Node Details:**
  - `Read sheet`
    - Type: `n8n-nodes-base.googleSheets` (v4.5)
    - Role: Reads tabular data from a specified Google Sheets document.
    - Configuration: Operation set to `read`, targeting sheet `Records`. Configured with error continuity and 3 retries.
    - Connections: Input from `Sample run?` (false branch); outputs to `Validate and clean` (main) and `Describe failure` (error output).
    - Edge Cases: API rate limits, invalid document URL, or missing sheet name.
  - `Sample rows`
    - Type: `n8n-nodes-base.code` (v2)
    - Role: Provides synthetic rows containing edge cases (duplicates, invalid emails, bad statuses) for testing.
    - Configuration: Custom JavaScript array returning 6 mock rows.
    - Connections: Input from `Sample run?` (true branch); output to `Validate and clean`.
    - Edge Cases: None.
  - `Validate and clean`
    - Type: `n8n-nodes-base.code` (v2)
    - Role: Normalizes fields, calculates row hashes using FNV-1a, and isolates invalid entries into a rejects array.
    - Configuration: Iterates through input items, strips whitespace, formats names/emails/statuses, converts numeric values, and enforces validation rules.
    - Key Expressions: Accesses configuration via `$('Config').first().json`.
    - Connections: Inputs from `Read sheet` and `Sample rows`; output to `Read current table`.
    - Edge Cases: Unhandled structural schema changes in source data headers.

---

#### Block 1.3: Database Comparison and Change Planning
- **Overview:** Fetches the current state of records from PostgreSQL and computes diff plans to determine updates, insertions, and deletions.
- **Nodes Involved:** `Read current table`, `Plan changes`
- **Node Details:**
  - `Read current table`
    - Type: `n8n-nodes-base.postgres` (v2.5)
    - Role: Queries existing record identifiers, row hashes, and soft-delete statuses from the database.
    - Configuration: Executes custom query selecting aggregated JSON records from table `records`. Retries up to 3 times on failure.
    - Connections: Input from `Validate and clean`; outputs to `Plan changes` (main) and `Describe failure` (error output).
    - Edge Cases: Database timeout or connectivity loss.
  - `Plan changes`
    - Type: `n8n-nodes-base.code` (v2)
    - Role: Compares sheet data against database state to classify actions (new, changed, restored, unchanged, deleted) and enforces safety limits on deletions.
    - Configuration: Maps current records, evaluates hash differentials, calculates missing shares against `max_delete_share`.
    - Key Expressions: Accesses upstream validation outputs and config parameters.
    - Connections: Input from `Read current table`; fan-out output to `Rows to write`, `Anything to delete?`, `Log the run`, and `Anything to report?`.
    - Edge Cases: Memory limits if dataset size grows extremely large.

---

#### Block 1.4: Execution and Persistence
- **Overview:** Writes validated changes to PostgreSQL, applies soft deletes when within safety thresholds, and logs execution audit metrics.
- **Nodes Involved:** `Rows to write`, `Upsert into Postgres`, `Anything to delete?`, `Mark missing rows deleted`, `Log the run`
- **Node Details:**
  - `Rows to write`
    - Type: `n8n-nodes-base.code` (v2)
    - Role: Formats upsert payload objects with timestamps and nullified deletion flags.
    - Configuration: Transforms items to include `updated_at` and `deleted_at: null`.
    - Connections: Input from `Plan changes`; output to `Upsert into Postgres`.
    - Edge Cases: None.
  - `Upsert into Postgres`
    - Type: `n8n-nodes-base.postgres` (v2.5)
    - Role: Upserts new, changed, or restored records into the database table.
    - Configuration: Table `records`, schema `public`, matching on column `external_id`.
    - Connections: Input from `Rows to write`; outputs to empty/none (main) and `Describe failure` (error output).
    - Edge Cases: Unique constraint conflicts or schema type violations.
  - `Anything to delete?`
    - Type: `n8n-nodes-base.if` (v2)
    - Role: Conditional check to determine if any records need to be soft-deleted.
    - Configuration: Evaluates if `deletes.length > 0`.
    - Key Expressions: `={{ $json.deletes.length }}`
    - Connections: Input from `Plan changes`; output to `Mark missing rows deleted`.
    - Edge Cases: None.
  - `Mark missing rows deleted`
    - Type: `n8n-nodes-base.postgres` (v2.5)
    - Role: Updates missing records by setting their `deleted_at` timestamp.
    - Configuration: Custom update query using parameterized JSON array replacement.
    - Connections: Input from `Anything to delete?`; outputs to empty/none (main) and `Describe failure` (error output).
    - Edge Cases: Parameter serialization issues with empty delete arrays.
  - `Log the run`
    - Type: `n8n-nodes-base.postgres` (v2.5)
    - Role: Inserts synchronization run metrics into the `sync_runs` audit table.
    - Configuration: Custom SQL insert statement mapping run counters.
    - Connections: Input from `Plan changes`; outputs to empty/none (main) and `Describe failure` (error output).
    - Edge Cases: Table lockouts or missing audit table schema.

---

#### Block 1.5: Reporting and Failure Handling
- **Overview:** Formats Slack operational summaries when triggers or error conditions match, and captures failures from upstream nodes for alerting.
- **Nodes Involved:** `Anything to report?`, `Write report`, `Post report (Slack)`, `Describe failure`, `Failure alert (Slack)`
- **Node Details:**
  - `Anything to report?`
    - Type: `n8n-nodes-base.if` (v2)
    - Role: Determines if a sync report should be sent based on rejects, blocked deletions, or configuration settings.
    - Configuration: Evaluates rejection counts, deletion blocking status, and `report_when_clean`.
    - Key Expressions: `={{ $json.rejects.length > 0 || $json.delete_blocked || $('Config').first().json.report_when_clean }}`
    - Connections: Input from `Plan changes`; output to `Write report`.
    - Edge Cases: None.
  - `Write report`
    - Type: `n8n-nodes-base.code` (v2)
    - Role: Compiles text payload summaries detailing row counts, errors, and safety blocks.
    - Configuration: JavaScript template string builder.
    - Connections: Input from `Anything to report?`; output to `Post report (Slack)`.
    - Edge Cases: Message length truncation limits on Slack.
  - `Post report (Slack)`
    - Type: `n8n-nodes-base.slack` (v2.2)
    - Role: Posts the sync execution report to the configured Slack channel.
    - Configuration: Target channel derived dynamically from configuration.
    - Connections: Input from `Write report`; output to none.
    - Edge Cases: Invalid Slack authentication tokens or missing channel access.
  - `Describe failure`
    - Type: `n8n-nodes-base.code` (v2)
    - Role: Extracts error context and originating node details when any protected step fails.
    - Configuration: Parses input error objects and formats failure message text.
    - Connections: Inputs from error outputs of `Read sheet`, `Read current table`, `Upsert into Postgres`, `Mark missing rows deleted`, and `Log the run`; output to `Failure alert (Slack)`.
    - Edge Cases: Unstructured error payloads.
  - `Failure alert (Slack)`
    - Type: `n8n-nodes-base.slack` (v2.2)
    - Role: Sends immediate failure notifications to the designated Slack channel.
    - Configuration: Channel configuration matching the operational alert target.
    - Connections: Input from `Describe failure`; output to none.
    - Edge Cases: Slack API downtime or rate-limiting.

---

### 3. Summary Table

| Node Name | Node Type | Functional Role | Input Node(s) | Output Node(s) | Sticky Note |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Every hour | scheduleTrigger | Triggers sync hourly | None | Config | Sync a Google Sheet to Postgres with validation, change detection and soft deletes |
| Test with sample data | manualTrigger | Manual debugging trigger | None | Config | Sync a Google Sheet to Postgres with validation, change detection and soft deletes |
| Config | set | Sets global configuration variables | Every hour, Test with sample data | Sample run? | Sync a Google Sheet to Postgres with validation, change detection and soft deletes |
| Sample run? | if | Routes execution path based on trigger type | Config | Sample rows, Read sheet | Sync a Google Sheet to Postgres with validation, change detection and soft deletes |
| Read sheet | googleSheets | Reads data from Google Sheets | Sample run? | Validate and clean, Describe failure | Read and check |
| Sample rows | code | Generates test data rows | Sample run? | Validate and clean | Read and check |
| Validate and clean | code | Validates, cleans, and hashes rows | Read sheet, Sample rows | Read current table | Read and check |
| Read current table | postgres | Queries existing records state | Validate and clean | Plan changes, Describe failure | Compare with the table |
| Plan changes | code | Computes diffs and plans changes | Read current table | Rows to write, Anything to delete?, Log the run, Anything to report? | Compare with the table |
| Rows to write | code | Formats upsert payloads | Plan changes | Upsert into Postgres | Write, delete and log |
| Upsert into Postgres | postgres | Writes new or updated rows | Rows to write | None, Describe failure | Write, delete and log |
| Anything to delete? | if | Checks if deletions are required | Plan changes | Mark missing rows deleted | Write, delete and log |
| Mark missing rows deleted | postgres | Applies soft deletes to missing rows | Anything to delete? | None, Describe failure | Write, delete and log |
| Log the run | postgres | Logs sync execution audit stats | Plan changes | None, Describe failure | Write, delete and log |
| Anything to report? | if | Checks if report should be posted | Plan changes | Write report | Report and failures |
| Write report | code | Builds sync report message | Anything to report? | Post report (Slack) | Report and failures |
| Post report (Slack) | slack | Posts sync report to Slack | Write report | None | Report and failures |
| Describe failure | code | Formats error descriptions | Read sheet, Read current table, Upsert into Postgres, Mark missing rows deleted, Log the run | Failure alert (Slack) | Report and failures |
| Failure alert (Slack) | slack | Posts failure alerts to Slack | Describe failure | None | Report and failures |
| Note a8ebc6 | stickyNote | Overview documentation | None | None | Sync a Google Sheet to Postgres with validation, change detection and soft deletes |
| Note 575e02 | stickyNote | Database schema definition | None | None | Table setup |
| Note 12b115 | stickyNote | Read and check documentation | None | None | Read and check |
| Note 1c209c2b | stickyNote | Comparison step documentation | None | None | Compare with the table |
| Note 9615bb25 | stickyNote | Persistence and logging guide | None | None | Write, delete and log |
| Note 559bf557 | stickyNote | Reporting and failure guide | None | None | Report and failures |

---

### 4. Reproducing the Workflow from Scratch

1. **Create Database Tables:** Execute the following SQL statements in your PostgreSQL database to establish the required schema:
   ```sql
   create table records (
     external_id text primary key, 
     name text, 
     email text, 
     status text, 
     amount numeric(12,2), 
     row_hash text, 
     updated_at timestamptz, 
     deleted_at timestamptz
   );
   
   create table sync_runs (
     id bigserial primary key, 
     run_at timestamptz default now(), 
     sheet_rows int, 
     new_rows int, 
     changed_rows int, 
     restored_rows int, 
     unchanged_rows int, 
     rejected_rows int, 
     deleted_rows int, 
     delete_blocked boolean
   );
   ```

2. **Add Triggers:**
   - Create a **Schedule Trigger** node named `Every hour` and configure it to run every `1` hours.
   - Create a **Manual Trigger** node named `Test with sample data`.

3. **Configure Settings:**
   - Create a **Set** node named `Config`.
   - Add string/boolean/number assignments:
     - `workflow_label` (String): `Sheet to Postgres sync`
     - `slack_channel` (String): `#ops-alerts`
     - `allowed_statuses` (String): `active,paused,closed`
     - `soft_delete_missing` (Boolean): `true`
     - `max_delete_share` (Number): `0.2`
     - `report_when_clean` (Boolean): `false`
   - Connect both triggers to `Config`.

4. **Add Routing Logic:**
   - Create an **If** node named `Sample run?`.
   - Set condition to evaluate if `={{ $('Test with sample data').isExecuted }}` is true.
   - Connect `Config` output to `Sample run?`.

5. **Create Ingestion and Validation Nodes:**
   - Create a **Google Sheets** node named `Read sheet`:
     - Set operation to `Read`.
     - Select Document URL/ID and set Sheet Name to `Records`.
     - Enable error output branching and retry settings (3 retries).
   - Create a **Code** node named `Sample rows`:
     - Insert JavaScript code returning mock records.
   - Connect `Sample run?` true branch to `Sample rows`, and false branch to `Read sheet`.
   - Create a **Code** node named `Validate and clean`:
     - Insert normalization, hashing, and validation logic checking IDs, emails, statuses, and amounts.
   - Connect both `Read sheet` and `Sample rows` outputs to `Validate and clean`.

6. **Create Database Comparison Nodes:**
   - Create a **Postgres** node named `Read current table`:
     - Set operation to `Execute Query`.
     - Query: `select coalesce(json_agg(json_build_object('external_id', external_id, 'row_hash', row_hash, 'deleted', deleted_at is not null)), '[]') as rows from records;`
     - Enable error output branching.
   - Create a **Code** node named `Plan changes`:
     - Insert diff planning logic comparing valid sheet rows against database items and calculating safety thresholds.
   - Connect `Validate and clean` to `Read current table`, and `Read current table` main output to `Plan changes`.

7. **Create Execution and Persistence Nodes:**
   - Create a **Code** node named `Rows to write`:
     - Insert timestamp mapping logic for upserts.
   - Create a **Postgres** node named `Upsert into Postgres`:
     - Set operation to `Upsert`, schema to `public`, table to `records`, matching columns to `external_id`. Enable error output.
   - Create an **If** node named `Anything to delete?`:
     - Condition: `={{ $json.deletes.length }}` > `0`.
   - Create a **Postgres** node named `Mark missing rows deleted`:
     - Set operation to `Execute Query`.
     - Query: `update records set deleted_at = now() where deleted_at is null and external_id in (select jsonb_array_elements_text($1::jsonb));`
     - Query replacement: `={{ [ JSON.stringify($json.deletes) ] }}`
     - Enable error output.
   - Create a **Postgres** node named `Log the run`:
     - Set operation to `Execute Query`.
     - Query: `insert into sync_runs (sheet_rows, new_rows, changed_rows, restored_rows, unchanged_rows, rejected_rows, deleted_rows, delete_blocked) values ($1, $2, $3, $4, $5, $6, $7, $8);`
     - Query replacement mapping run counters. Enable error output.
   - Connect `Plan changes` output branches to `Rows to write`, `Anything to delete?`, `Log the run`, and `Anything to report?`.
   - Connect `Rows to write` to `Upsert into Postgres`.
   - Connect `Anything to delete?` to `Mark missing rows deleted`.

8. **Create Reporting and Failure Handling Nodes:**
   - Create an **If** node named `Anything to report?`:
     - Condition: `={{ $json.rejects.length > 0 || $json.delete_blocked || $('Config').first().json.report_when_clean }}`
   - Create a **Code** node named `Write report`:
     - Insert report builder script formatting text output.
   - Create a **Slack** node named `Post report (Slack)`:
     - Set operation to post text to channel `={{ $('Config').first().json.slack_channel }}`.
   - Create a **Code** node named `Describe failure`:
     - Insert error description parser script.
   - Create a **Slack** node named `Failure alert (Slack)`:
     - Set operation to post text to channel `={{ $('Config').first().json.slack_channel }}`.
   - Connect `Anything to report?` to `Write report`, and `Write report` to `Post report (Slack)`.
   - Connect error outputs from `Read sheet`, `Read current table`, `Upsert into Postgres`, `Mark missing rows deleted`, and `Log the run` to `Describe failure`.
   - Connect `Describe failure` to `Failure alert (Slack)`.

---

### 5. General Notes & Resources

| Note Content | Context or Link |
| :--- | :--- |
| For teams whose Google Sheet has become their database and who want it in Postgres (Supabase, Neon, RDS or self-hosted) without losing the sheet people already edit. | Architecture intent and target use case |
| Add a Postgres credential on the four Postgres steps, a Google Sheets credential on Read sheet, and a Slack credential on the two Slack steps. | Credential setup requirements |