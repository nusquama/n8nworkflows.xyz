Turn GEO Search Leads SEO audits into Jira or Trello task lists

https://n8nworkflows.xyz/workflows/turn-geo-search-leads-seo-audits-into-jira-or-trello-task-lists-22777


# Turn GEO Search Leads SEO audits into Jira or Trello task lists

### 1. Workflow Overview

This workflow automates the process of running a website SEO and GEO Search Leads audit, transforming the resulting issues and optimization recommendations into structured, prioritized tasks within either **Jira** or **Trello**. It acts as a bridge between technical auditing and project management, removing duplicate efforts by identifying already tracked items.

The logical execution follows these functional blocks:
- **1.1 Input Reception & Scanning:** Captures user inputs (website URL, destination, language, client name) via an n8n Form trigger and executes a full GEO Search Leads scan.
- **1.2 Normalization & Prioritization:** Parses the deep JSON response structure, maps findings against a predefined technical playbook, estimates implementation effort (Small/Medium/Large), calculates stable identifiers (`geoid`), and sorts tasks by priority.
- **1.3 Destination Routing & Filtering:** Routes processing based on user choice via a Switch node, querying existing tickets in Jira (via JQL) or Trello (via Board API) to filter out duplicate open tasks.
- **1.4 Jira Integration Branch:** Handles the creation of a parent Jira Epic for the audit summary, checks if there are new tasks to process, creates individual Jira issues mapped to priorities/labels, and links each issue back to the Epic.
- **1.5 Trello Integration Branch:** Handles the creation of a parent audit card, checks for new tasks, generates itemized Trello cards with technical step checklists, and registers an overview checklist linking back to the individual task cards.
- **1.6 Completion & Summary:** Consolidates execution metrics, tracks counts of created vs. skipped items, and returns a unified summary object.

---

### 2. Block-by-Block Analysis

#### 2.1 Input Reception & Scanning
This block initializes the workflow execution by serving an interactive form to gather target parameters and invoking the GEO Search Leads scanning engine.

- **Website form**
  - **Type & Role:** `n8n-nodes-base.formTrigger` — Acts as the webhook-driven user entry point.
  - **Configuration:** Configured with form fields for *Website URL* (required), *Send tasks to* (dropdown: Jira/Trello), *Language* (dropdown: English/Dutch/Account default), and *Client name* (optional).
  - **Expressions/Variables:** None.
  - **Connections:** Output connects to `GEO Search Leads`.
  - **Version Requirements:** Type version 2.2.
  - **Failure Types / Edge Cases:** Invalid URL format inputs or form abandonment.

- **GEO Search Leads**
  - **Type & Role:** `n8n-nodes-geosearchleads.geoSearchLeads` — Performs a full technical and generative-engine optimization scan on the target URL.
  - **Configuration:** Executes the `fullScan` operation. Maps language settings dynamically based on form input mappings (`en` for English, `nl` for Dutch).
  - **Expressions/Variables:** `={{ $json['Website URL'] }}`, `={{ ({ English: 'en', Dutch: 'nl' })[$json.Language] || '' }}`
  - **Connections:** Input from `Website form`; output connects to `Extract & prioritise improvements`.
  - **Version Requirements:** Type version 1.
  - **Failure Types / Edge Cases:** API rate limits, invalid target URLs returning HTTP errors, or depleted subscription credits (requires 1 credit per scan).

---

#### 2.2 Normalization & Prioritization
This block digests complex, nested JSON payloads returned by the scan, references an internal playbook of technical fixes, assigns effort sizing, deduplicates items, and prepares structured item sets.

- **Extract & prioritise improvements**
  - **Type & Role:** `n8n-nodes-base.code` — JavaScript-based execution block that flattens issues and recommendations, runs regex matching against a comprehensive `PLAYBOOK`, assigns FNV-1a based unique `geoid` hashes, and formats payload templates optimized for both Jira (wiki markup) and Trello (Markdown).
  - **Configuration:** Runs once for all items using custom ES6 JavaScript logic.
  - **Expressions/Variables:** Accesses items from `$('Website form')` and `<strong>$input.first()</strong>`.
  - **Connections:** Input from `GEO Search Leads`; output connects to `Jira or Trello?`.
  - **Version Requirements:** Type version 2.
  - **Failure Types / Edge Cases:** Malformed or completely empty report nodes; handled gracefully with fallback default playbooks.

- **Jira or Trello?**
  - **Type & Role:** `n8n-nodes-base.switch` — Routes execution paths based on the destination chosen in the initial form.
  - **Configuration:** Evaluates whether `{{ $('Website form').first().json['Send tasks to'] }}` equals `Jira` or `Trello`.
  - **Expressions/Variables:** `={{ $('Website form').first().json['Send tasks to'] }}`
  - **Connections:** Input from `Extract & prioritise improvements`; outputs connect to `Find existing Jira tasks` (Jira branch) and `Find Trello board` (Trello branch).
  - **Version Requirements:** Type version 3.2.
  - **Failure Types / Edge Cases:** Unrecognized selection values (defaults to unrouted if neither matches).

---

#### 2.3 Jira Integration Branch
This block handles querying existing open Jira tickets, determining if new work items remain, creating an Epic summary, and provisioning individual issues linked to that Epic.

- **Find existing Jira tasks**
  - **Type & Role:** `n8n-nodes-base.jira` — Queries Jira using JQL to find existing issues carrying the generated `geoid` labels that are not marked as `Done`.
  - **Configuration:** Resource set to `issue`, operation set to `getAll`. Configured with dynamic JQL filtering. Executes once for performance.
  - **Expressions/Variables:** `={{ 'labels in (' + $('Extract & prioritise improvements').all().map(i => '"' + i.json.geoid + '").join(', ') + ') AND statusCategory != Done' }}`
  - **Connections:** Input from `Jira or Trello?` (Jira output); output connects to `Skip existing (Jira)`.
  - **Version Requirements:** Type version 1 (Cloud).
  - **Failure Types / Edge Cases:** JQL length limits if a scan produces an excessively large batch of unique labels. Requires valid Jira Cloud API credentials.

- **Skip existing (Jira)**
  - **Type & Role:** `n8n-nodes-base.code` — Filters out tasks that already have an open Jira issue corresponding to their `geoid`.
  - **Configuration:** Executes once for all items. Builds an audit summary payload if new tasks remain.
  - **Expressions/Variables:** Reads from `$('Extract & prioritise improvements')` and `$input.all()`.
  - **Connections:** Input from `Find existing Jira tasks`; output connects to `New Jira tasks?`.
  - **Version Requirements:** Type version 2.
  - **Failure Types / Edge Cases:** All tasks already tracked, resulting in an early termination flag (`noNewTasks: true`).

- **New Jira tasks?**
  - **Type & Role:** `n8n-nodes-base.if` — Evaluates whether there are new tasks to create or if all items were skipped.
  - **Configuration:** Checks `={{ $json.noNewTasks }}`.
  - **Expressions/Variables:** `={{ $json.noNewTasks }}`
  - **Connections:** Input from `Skip existing (Jira)`. True branch outputs to `Summary`; false branch outputs to `Create Jira epic`.
  - **Version Requirements:** Type version 2.2.

- **Create Jira epic**
  - **Type & Role:** `n8n-nodes-base.jira` — Provisions a parent Epic representing the scan summary.
  - **Configuration:** Resource set to issue creation configured with dynamic summaries, descriptions, and labels. Executes once.
  - **Expressions/Variables:** `={{ $json.epicSummary }}`, `={{ $json.epicLabels }}`, `={{ $json.epicDescription }}`
  - **Connections:** Input from `New Jira tasks?`; output connects to `Prepare Jira tasks`.
  - **Version Requirements:** Type version 1 (Cloud).
  - **Failure Types / Edge Cases:** Missing project configurations or unauthorized project write permissions.

- **Prepare Jira tasks**
  - **Type & Role:** `n8n-nodes-base.code` — Appends parent Epic linkage metadata to each task payload.
  - **Configuration:** JavaScript block running once for all items.
  - **Expressions/Variables:** Accesses `$input.first()` and `$('Skip existing (Jira)')`.
  - **Connections:** Input from `Create Jira epic`; output connects to `Create Jira task`.
  - **Version Requirements:** Type version 2.

- **Create Jira task**
  - **Type & Role:** `n8n-nodes-base.jira` — Creates individual Jira issues for each prioritized recommendation.
  - **Configuration:** Resource set to issue creation. Configures summary, issue type, priority ID, labels, and rich descriptions.
  - **Expressions/Variables:** `={{ $json.summary }}`, `={{ $json.labels }}`, `={{ $json.jiraPriorityId }}`, `={{ $json.description }}`
  - **Connections:** Input from `Prepare Jira tasks`; output connects to `Link to epic`.
  - **Version Requirements:** Type version 1 (Cloud).
  - **Failure Types / Edge Cases:** Schema violations on required custom fields inside the target Jira project.

- **Link to epic**
  - **Type & Role:** `n8n-nodes-base.httpRequest` — Makes a REST call to explicitly associate created child issues with the parent Jira Epic.
  - **Configuration:** HTTP PUT request targeting individual issue REST endpoints with JSON bodies updating parent keys. Uses `jiraSoftwareCloudApi` credentials.
  - **Expressions/Variables:** `={{ $json.self }}`, `={{ JSON.stringify({ fields: { parent: { key: $('Create Jira epic').first().json.key } } }) }}`
  - **Connections:** Input from `Create Jira task`; output connects to `Summary`.
  - **Version Requirements:** Type version 4.2.
  - **Failure Types / Edge Cases:** Authentication or permission failures on issue link modifications.

---

#### 2.4 Trello Integration Branch
This block handles retrieving board data via Trello APIs, filtering out completed/archived or "Done" list cards, creating an audit parent card, generating checklist items for technical steps, and compiling an overview tracking checklist.

- **Find Trello board**
  - **Type & Role:** `n8n-nodes-base.httpRequest` — Retrieves board identification context (`idBoard`) based on configured Trello list IDs.
  - **Configuration:** HTTP GET request using Trello API endpoints authenticated via `trelloApi`. Executes once.
  - **Expressions/Variables:** `=https://api.trello.com/1/lists/{{ $('Create Trello card').params.listId }}?fields=idBoard`
  - **Connections:** Input from `Jira or Trello?` (Trello output); output connects to `Get open Trello cards`.
  - **Version Requirements:** Type version 4.2.
  - **Failure Types / Edge Cases:** Invalid list ID parameters supplied in the Trello card node setup.

- **Get open Trello cards**
  - **Type & Role:** `n8n-nodes-base.httpRequest` — Fetches all open cards and list configurations from the target Trello board.
  - **Configuration:** HTTP GET request targeting board entities with card and list filtering parameters. Executes once.
  - **Expressions/Variables:** `=https://api.trello.com/1/boards/{{ $json.idBoard }}?fields=name&cards=open&card_fields=name,desc,dueComplete,idList,shortUrl&lists=open&list_fields=name`
  - **Connections:** Input from `Find Trello board`; output connects to `Skip existing (Trello)`.
  - **Version Requirements:** Type version 4.2.
  - **Failure Types / Edge Cases:** API rate limits or boards containing excessively large numbers of cards.

- **Skip existing (Trello)**
  - **Type & Role:** `n8n-nodes-base.code` — Filters out tasks whose `geoid` appears in open, uncompleted Trello cards not residing in columns designated as "Done" or equivalent.
  - **Configuration:** JavaScript block executing once for all items.
  - **Expressions/Variables:** Reads from `$('Extract & prioritise improvements')` and `$input.first()`.
  - **Connections:** Input from `Get open Trello cards`; output connects to `New Trello tasks?`.
  - **Version Requirements:** Type version 2.
  - **Failure Types / Edge Cases:** Custom list naming conventions that do not match English/Dutch variants of "Done" / "Finished" / "Fait".

- **New Trello tasks?**
  - **Type & Role:** `n8n-nodes-base.if` — Evaluates whether new Trello cards need to be created.
  - **Configuration:** Checks `={{ $json.noNewTasks }}`.
  - **Expressions/Variables:** `={{ $json.noNewTasks }}`
  - **Connections:** Input from `Skip existing (Trello)`. True branch outputs to `Summary`; false branch outputs to `Create audit card`.
  - **Version Requirements:** Type version 2.2.

- **Create audit card**
  - **Type & Role:** `n8n-nodes-base.trello` — Creates a parent summary card on the target Trello list.
  - **Configuration:** Card creation resource configured with names, descriptions, and source attachments (`urlSource`). Executes once.
  - **Expressions/Variables:** `={{ $json.auditName }}`, `={{ $json.auditDescription }}`, `={{ $json.website }}`
  - **Connections:** Input from `New Trello tasks?`; output connects to `Prepare Trello tasks`.
  - **Version Requirements:** Type version 1.
  - **Failure Types / Edge Cases:** Unassigned list ID values.

- **Prepare Trello tasks**
  - **Type & Role:** `n8n-nodes-base.code` — Injects parent audit card URLs and IDs into task payloads.
  - **Configuration:** JavaScript block running once for all items.
  - **Expressions/Variables:** Accesses `$input.first()` and `$('Skip existing (Trello)')`.
  - **Connections:** Input from `Create audit card`; output connects to `Create Trello card`.
  - **Version Requirements:** Type version 2.

- **Create Trello card**
  - **Type & Role:** `n8n-nodes-base.trello` — Creates individual Trello task cards for each actionable improvement.
  - **Configuration:** Resource set to card creation, mapping titles, descriptions, and source site links.
  - **Expressions/Variables:** `={{ $json.trelloName }}`, `={{ $json.trelloDescription }}`, `={{ $json.website }}`
  - **Connections:** Input from `Prepare Trello tasks`; output branches to `Add steps checklist` and `Add tasks checklist to audit` (via downstream flow).
  - **Version Requirements:** Type version 1.
  - **Failure Types / Edge Cases:** Board permission restrictions or API limits on rapid card creation bursts.

- **Add steps checklist**
  - **Type & Role:** `n8n-nodes-base.trello` — Creates a "Technical steps" checklist container on each newly created task card.
  - **Configuration:** Checklist resource creation pointing to card IDs.
  - **Expressions/Variables:** `={{ $json.id }}`
  - **Connections:** Input from `Create Trello card`; output connects to `Checklist items`.
  - **Version Requirements:** Type version 1.

- **Checklist items**
  - **Type & Role:** `n8n-nodes-base.code` — Flattens individual technical steps from task payloads into discrete checklist item records.
  - **Configuration:** JavaScript block executing once for all items.
  - **Expressions/Variables:** Accesses `$(sourceNode).all()` and `$input.all()`.
  - **Connections:** Input from `Add steps checklist`; output connects to `Add checklist item`.
  - **Version Requirements:** Type version 2.

- **Add checklist item**
  - **Type & Role:** `n8n-nodes-base.trello` — Creates individual check items inside the task's technical steps checklist.
  - **Configuration:** Checklist item creation operation using dynamic checklist IDs and step descriptions.
  - **Expressions/Variables:** `={{ $json.name }}`, `={{ $json.checklistId }}`
  - **Connections:** Input from `Checklist items`.
  - **Version Requirements:** Type version 1.

- **Add tasks checklist to audit**
  - **Type & Role:** `n8n-nodes-base.trello` — Creates a "Tasks" checklist container on the parent audit card.
  - **Configuration:** Checklist resource creation pointing to the audit card's ID. Executes once.
  - **Expressions/Variables:** `={{ $('Create audit card').first().json.id }}`
  - **Connections:** Input from `Create Trello card`; output connects to `Audit checklist items`.
  - **Version Requirements:** Type version 1.

- **Audit checklist items**
  - **Type & Role:** `n8n-nodes-base.code` — Prepares items mapping created card URLs as checklist entries on the audit card.
  - **Configuration:** JavaScript execution block running once for all items.
  - **Expressions/Variables:** Reads from `$('Create Trello card')` and `$input.first()`.
  - **Connections:** Input from `Add tasks checklist to audit`; output connects to `Add audit checklist item`.
  - **Version Requirements:** Type version 2.

- **Add audit checklist item**
  - **Type & Role:** `n8n-nodes-base.trello` — Adds card links as items into the audit card's tracking checklist.
  - **Configuration:** Checklist item creation operation.
  - **Expressions/Variables:** `={{ $json.name }}`, `={{ $json.checklistId }}`
  - **Connections:** Input from `Audit checklist items`; output connects to `Summary`.
  - **Version Requirements:** Type version 1.

---

#### 2.5 Completion & Summary
This block aggregates runtime performance data, counts created elements, summarizes issues by priority, and returns a consolidated reporting payload.

- **Summary**
  - **Type & Role:** `n8n-nodes-base.code` — Consolidates execution metrics across branches (whether Jira or Trello was used) to output a unified analytics object.
  - **Configuration:** JavaScript block running once for all items. Inspects execution states of preceding nodes.
  - **Expressions/Variables:** Evaluates node execution state via `try { $(name).isExecuted }`.
  - **Connections:** Inputs converge from `Link to epic`, `New Jira tasks?`, `New Trello tasks?`, and `Add audit checklist item`. Terminal workflow node.
  - **Version Requirements:** Type version 2.

---

### 3. Summary Table

| Node Name | Node Type | Functional Role | Input Node(s) | Output Node(s) | Sticky Note |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Setup notes | `n8n-nodes-base.stickyNote` | Documentation & setup instructions | None | None | ## Report to task list<br>Turns GEO Search Leads scan recommendations into prioritised tasks in **Jira** or **Trello** (chosen in the form).<br><br>**What each run does**<br>- One task per improvement, with priority, **effort (S/M/L)**, why it matters, technical steps and a definition of done.<br>- One parent per scan: a Jira **Epic** / a Trello **audit card** with the score and a summary.<br>- **Skips tasks that are already open** for the same site (finished, archived or "Done" tasks are created again if the problem is still there).<br><br>**Setup (once)**<br>1. **GEO Search Leads** → GEO Search Leads OAuth2 API credential → *Connect my account*.<br>2. **Jira**: Jira SW Cloud credential (email + API token from id.atlassian.com/manage-profile/security/api-tokens) on every Jira node. Pick **Project** + **Issue Type** on *Create Jira task* and the same Project + **Epic** on *Create Jira epic*.<br>3. **Trello**: Trello credential (API key + token from trello.com/power-ups/admin) on every Trello node, and the **List ID** on *Create Trello card* and *Create audit card*.<br>4. Not using Jira or Trello? Select those nodes and press **D** to deactivate them.<br><br>⚠️ Each run uses **1 GEO Search Leads credit** (free re-scan of the same site within 24h). |
| Website form | `n8n-nodes-base.formTrigger` | Captures audit parameters from user | None | GEO Search Leads | |
| GEO Search Leads | `n8n-nodes-geosearchleads.geoSearchLeads` | Runs full SEO/GEO scan on target URL | Website form | Extract & prioritise improvements | |
| Extract & prioritise improvements | `n8n-nodes-base.code` | Normalizes audit data and maps to playbooks | GEO Search Leads | Jira or Trello? | |
| Jira or Trello? | `n8n-nodes-base.switch` | Routes workflow branch by destination choice | Extract & prioritise improvements | Find existing Jira tasks,<br>Find Trello board | |
| Find existing Jira tasks | `n8n-nodes-base.jira` | Queries existing Jira issues by geoid labels | Jira or Trello? | Skip existing (Jira) | |
| Skip existing (Jira) | `n8n-nodes-base.code` | Filters out duplicate tracked Jira issues | Find existing Jira tasks | New Jira tasks? | |
| New Jira tasks? | `n8n-nodes-base.if` | Checks if new Jira tasks require creation | Skip existing (Jira) | Summary,<br>Create Jira epic | |
| Create Jira epic | `n8n-nodes-base.jira` | Provisions parent Epic for scan | New Jira tasks? | Prepare Jira tasks | |
| Prepare Jira tasks | `n8n-nodes-base.code` | Injects parent Epic keys into task payloads | Create Jira epic | Create Jira task | |
| Create Jira task | `n8n-nodes-base.jira` | Creates individual Jira task issues | Prepare Jira tasks | Link to epic | |
| Link to epic | `n8n-nodes-base.httpRequest` | Associates child task issues to parent Epic | Create Jira task | Summary | |
| Find Trello board | `n8n-nodes-base.httpRequest` | Retrieves board ID from specified list ID | Jira or Trello? | Get open Trello cards | |
| Get open Trello cards | `n8n-nodes-base.httpRequest` | Fetches open cards and list states | Find Trello board | Skip existing (Trello) | |
| Skip existing (Trello) | `n8n-nodes-base.code` | Filters out duplicate tracked Trello cards | Get open Trello cards | New Trello tasks? | |
| New Trello tasks? | `n8n-nodes-base.if` | Checks if new Trello cards require creation | Skip existing (Trello) | Summary,<br>Create audit card | |
| Create audit card | `n8n-nodes-base.trello` | Creates parent audit card on Trello list | New Trello tasks? | Prepare Trello tasks | |
| Prepare Trello tasks | `n8n-nodes-base.code` | Injects audit card reference into tasks | Create audit card | Create Trello card | |
| Create Trello card | `n8n-nodes-base.trello` | Creates individual task cards on Trello | Prepare Trello tasks | Add steps checklist,<br>Add tasks checklist to audit | |
| Add steps checklist | `n8n-nodes-base.trello` | Creates technical steps checklist on task card | Create Trello card | Checklist items | |
| Checklist items | `n8n-nodes-base.code` | Formats technical steps into checklist items | Add steps checklist | Add checklist item | |
| Add checklist item | `n8n-nodes-base.trello` | Adds individual step items to task checklist | Checklist items | None | |
| Add tasks checklist to audit | `n8n-nodes-base.trello` | Creates tracking checklist on audit card | Create Trello card | Audit checklist items | |
| Audit checklist items | `n8n-nodes-base.code` | Formats task card links for audit checklist | Add tasks checklist to audit | Add audit checklist item | |
| Add audit checklist item | `n8n-nodes-base.trello` | Adds card links to audit tracking checklist | Audit checklist items | Summary | |
| Summary | `n8n-nodes-base.code` | Aggregates final workflow execution metrics | Link to epic,<br>New Jira tasks?,<br>New Trello tasks?,<br>Add audit checklist item | None | |

---

### 4. Reproducing the Workflow from Scratch

1. **Create a Sticky Note:** Place a sticky note containing setup notes and credential reminders for reference.
2. **Create the Form Trigger:** Add a `Website form` trigger (`n8n-nodes-base.formTrigger`). Configure form fields: *Website URL* (Text, required), *Send tasks to* (Dropdown with options: `Jira`, `Trello`), *Language* (Dropdown with options: `English`, `Dutch`, `Account default`), and *Client name* (Text, optional).
3. **Add GEO Search Leads Node:** Create a `GEO Search Leads` node (`n8n-nodes-geosearchleads.geoSearchLeads`). Connect `Website form` to it. Set operation to `fullScan`, map URL to `={{ $json['Website URL'] }}`, and map language based on form selections. Configure your GEO Search Leads API credentials.
4. **Add Extraction Code Node:** Create a Code node named `Extract & prioritise improvements` (`n8n-nodes-base.code`). Connect `GEO Search Leads` to it. Paste the JavaScript logic that parses scan reports, matches against playbooks, assigns `geoid` hashes, and formats Markdown/Wiki outputs.
5. **Add Router Switch Node:** Create a Switch node named `Jira or Trello?` (`n8n-nodes-base.switch`). Connect `Extract & prioritise improvements` to it. Define two output rules checking if `={{ $('Website form').first().json['Send tasks to'] }}` equals `Jira` or `Trello`.
6. **Build Jira Branch:**
   - **Find existing Jira tasks:** Add a Jira node (`n8n-nodes-base.jira`) configured to resource `issue`, operation `getAll`, using JQL filtering by generated `geoid` labels and excluding `Done` status. Connect output 0 of `Jira or Trello?` here. Configure Jira Cloud API credentials. Set execution mode to run once.
   - **Skip existing (Jira):** Add a Code node (`n8n-nodes-base.code`) to filter out already tracked tasks. Connect `Find existing Jira tasks` to it.
   - **New Jira tasks?** Add an If node (`n8n-nodes-base.if`) evaluating `={{ $json.noNewTasks }}`. Connect `Skip existing (Jira)` to it.
   - **Create Jira epic:** Add a Jira node (`n8n-nodes-base.jira`) to create the parent Epic. Connect the false branch of `New Jira tasks?` to it. Configure Project and Issue Type selectors and mapping for summary, description, and labels.
   - **Prepare Jira tasks:** Add a Code node (`n8n-nodes-base.code`) to inject the epic key into child payloads. Connect `Create Jira epic` to it.
   - **Create Jira task:** Add a Jira node (`n8n-nodes-base.jira`) to create issues in bulk. Connect `Prepare Jira tasks` to it. Set Project, Issue Type, priority mappings, and description.
   - **Link to epic:** Add an HTTP Request node (`n8n-nodes-base.httpRequest`) configured for a PUT request using `jiraSoftwareCloudApi` credentials to link child issues to the Epic. Connect `Create Jira task` to it. Route output to `Summary`.
   - **Route empty state:** Connect the true branch of `New Jira tasks?` directly to `Summary`.
7. **Build Trello Branch:**
   - **Find Trello board:** Add an HTTP Request node (`n8n-nodes-base.httpRequest`) making a GET request to Trello API endpoints to fetch `idBoard` for a given list ID. Connect output 1 of `Jira or Trello?` here. Configure `trelloApi` credentials.
   - **Get open Trello cards:** Add an HTTP Request node (`n8n-nodes-base.httpRequest`) to fetch board cards and list details. Connect `Find Trello board` to it.
   - **Skip existing (Trello):** Add a Code node (`n8n-nodes-base.code`) to filter out tasks with active cards. Connect `Get open Trello cards` to it.
   - **New Trello tasks?** Add an If node (`n8n-nodes-base.if`) evaluating `={{ $json.noNewTasks }}`. Connect `Skip existing (Trello)` to it.
   - **Create audit card:** Add a Trello node (`n8n-nodes-base.trello`) to create the audit parent card. Connect the false branch of `New Trello tasks?` to it. Configure List ID and card properties.
   - **Prepare Trello tasks:** Add a Code node (`n8n-nodes-base.code`) to attach audit card references. Connect `Create audit card` to it.
   - **Create Trello card:** Add a Trello node (`n8n-nodes-base.trello`) to create task cards. Connect `Prepare Trello tasks` to it.
   - **Add steps checklist:** Add a Trello node (`n8n-nodes-base.trello`) to create a checklist container on task cards named `Technical steps`. Connect `Create Trello card` to it.
   - **Checklist items:** Add a Code node (`n8n-nodes-base.code`) to extract technical steps. Connect `Add steps checklist` to it.
   - **Add checklist item:** Add a Trello node (`n8n-nodes-base.trello`) configured for `createCheckItem`. Connect `Checklist items` to it.
   - **Add tasks checklist to audit:** Add a Trello node (`n8n-nodes-base.trello`) to create a `Tasks` checklist on the audit card. Connect `Create Trello card` to it.
   - **Audit checklist items:** Add a Code node (`n8n-nodes-base.code`) to format card links. Connect `Add tasks checklist to audit` to it.
   - **Add audit checklist item:** Add a Trello node (`n8n-nodes-base.trello`) configured for `createCheckItem`. Connect `Audit checklist items` to it. Route output to `Summary`.
   - **Route empty state:** Connect the true branch of `New Trello tasks?` directly to `Summary`.
8. **Add Summary Node:** Create a final Code node named `Summary` (`n8n-nodes-base.code`). Connect terminal outputs from both Jira and Trello branches to this node to finalize execution metrics.

---

### 5. General Notes & Resources

| Note Content | Context or Link |
| :--- | :--- |
| Create and connect a GEO Search Leads account | [GEO Search Leads Registration](https://app.geosearchleads.com/pages/register) |
| Generate Jira API tokens for cloud credentials | [Atlassian Account Security](https://id.atlassian.com/manage-profile/security/api-tokens) |
| Obtain Trello API keys and tokens | [Trello Power-Ups Admin](https://trello.com/power-ups/admin) |
| Credit usage notice | Each scan run consumes 1 GEO Search Leads credit (free re-scans of the same site within 24 hours are supported). |