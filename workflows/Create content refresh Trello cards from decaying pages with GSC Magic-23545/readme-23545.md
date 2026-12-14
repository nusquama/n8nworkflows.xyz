Create content refresh Trello cards from decaying pages with GSC Magic

https://n8nworkflows.xyz/workflows/create-content-refresh-trello-cards-from-decaying-pages-with-gsc-magic-23545


# Create content refresh Trello cards from decaying pages with GSC Magic

### 1. Workflow Overview

This workflow automates monthly content maintenance by identifying web pages experiencing steady traffic decline using Google Search Console (GSC) data via GSC Magic. It transforms these decaying pages into actionable content refresh tasks by creating detailed Trello cards populated with performance trends, remaining top-ranking queries, and a suggested optimization checklist.

The workflow logic is divided into the following functional blocks:
- **1.1 Trigger and Configuration:** Initiates the workflow on a monthly schedule and defines baseline parameters (site domain, thresholds, and Trello configuration).
- **1.2 Decay Detection & Filtering:** Queries GSC Magic for pages declining across three consecutive 28-day windows, applies cooldown filters to prevent duplicate cards, and manages execution branching.
- **1.3 Brief Generation & Trello Integration:** Fetches granular query analytics for eligible pages, formats a rich-text markdown brief, creates the corresponding Trello card, and records the action in static storage.

---

### 2. Block-by-Block Analysis

#### Block 1.1: Trigger and Configuration
- **Overview:** Initializes the workflow schedule on the 3rd of every month and injects static operational parameters required for GSC data retrieval and Trello routing.
- **Nodes Involved:** 
  - `3rd of every month at 09:00`
  - `Settings`

- **Node Details:**
  - **`3rd of every month at 09:00`**
    - *Type and Technical Role:* `n8n-nodes-base.scheduleTrigger` (v1.2) - Time-based trigger.
    - *Configuration Choices:* Trigger rule set to execute monthly on day 3 at 09:00 AM using the workflow/instance timezone.
    - *Input/Output Connections:* Output connects to `Settings`.
    - *Edge Cases/Failure Types:* Will not fire if the workflow is inactive.

  - **`Settings`**
    - *Type and Technical Role:* `n8n-nodes-base.set` (v3.4) - Data assigner/initializer.
    - *Configuration Choices:* Assigns 6 key-value pairs: `site` (string), `trelloListId` (string), `minClicks` (number, e.g., 20), `minDropPct` (number, e.g., 25), `maxCards` (number, e.g., 5), and `cooldownDays` (number, e.g., 90).
    - *Input/Output Connections:* Input from trigger; output connects to `GSC Magic: find decaying pages`.
    - *Edge Cases/Failure Types:* Invalid list IDs or misspelled domains will cause downstream API errors.

---

#### Block 2.2: Decay Detection and Filtering
- **Overview:** Queries the GSC Magic API for declining content, unwraps JSON-RPC responses, filters out pages within their cooldown window, and determines whether to proceed with task creation.
- **Nodes Involved:**
  - `GSC Magic: find decaying pages`
  - `Pick pages without a recent card`
  - `Any page needs a card?`
  - `Nothing to refresh this month`

- **Node Details:**
  - **`GSC Magic: find decaying pages`**
    - *Type and Technical Role:* `n8n-nodes-base.httpRequest` (v4.2) - External API client.
    - *Configuration Choices:* POST request to `https://mcp.gscmagic.com/mcp` using HTTP Bearer Auth. Sends a JSON-RPC body invoking `report_content_decay` with site and threshold properties from the `Settings` node. Configured with a 180-second timeout and error handling set to `continueRegularOutput`.
    - *Input/Output Connections:* Input from `Settings`; output connects to `Pick pages without a recent card`.
    - *Edge Cases/Failure Types:* Auth failures (401) if bearer token is invalid; timeout errors on large properties.

  - **`Pick pages without a recent card`**
    - *Type and Technical Role:* `n8n-nodes-base.code` (v2) - JavaScript execution node.
    - *Configuration Choices:* Unwraps MCP JSON-RPC responses, extracts static workflow storage data (`global.carded`), purges expired cooldown records based on `cooldownDays`, filters out recently carded pages, and limits output length to `maxCards`.
    - *Input/Output Connections:* Input from `GSC Magic: find decaying pages`; output connects to `Any page needs a card?`.
    - *Edge Cases/Failure Types:* Throws a descriptive error if the MCP payload returns an explicit error or 401 status.

  - **`Any page needs a card?`**
    - *Type and Technical Role:* `n8n-nodes-base.if` (v2.2) - Conditional router.
    - *Configuration Choices:* Evaluates whether `{{ $json.skip === true }}` is false.
    - *Input/Output Connections:* Input from `Pick pages without a recent card`. True branch connects to `GSC Magic: top queries of the page`; False branch connects to `Nothing to refresh this month`.
    - *Edge Cases/Failure Types:* Loose type validation handles boolean comparisons safely.

  - **`Nothing to refresh this month`**
    - *Type and Technical Role:* `n8n-nodes-base.noOp` (v1) - Terminal placeholder node.
    - *Configuration Choices:* Performs no operations; serves as a graceful exit point when no pages require updates.
    - *Input/Output Connections:* Input from the false branch of `Any page needs a card?`.

---

#### Block 2.3: Brief Generation and Trello Integration
- **Overview:** Retrieves granular keyword data for each targeted page, constructs a structured Markdown brief, creates a Trello card, and logs the processed page into workflow static storage to enforce cooldown periods.
- **Nodes Involved:**
  - `GSC Magic: top queries of the page`
  - `Write the card`
  - `Create Trello card`
  - `Remember carded pages`

- **Node Details:**
  - **`GSC Magic: top queries of the page`**
    - *Type and Technical Role:* `n8n-nodes-base.httpRequest` (v4.2) - External API client.
    - *Configuration Choices:* POST request to the GSC Magic MCP endpoint via HTTP Bearer Auth. Sends a JSON-RPC payload invoking `gsc_query_analytics` filtered by the specific page URL for the last 28 days (limit 10). Set to `continueRegularOutput`.
    - *Input/Output Connections:* Input from the true branch of `Any page needs a card?`; output connects to `Write the card`.
    - *Edge Cases/Failure Types:* Query fetch failures are caught downstream and converted into warning text within the card description.

  - **`Write the card`**
    - *Type and Technical Role:* `n8n-nodes-base.code` (v2) - JavaScript execution node.
    - *Configuration Choices:* Runs once for each incoming item. Parses query analytics, formats historical click trends across three windows, builds a standardized Markdown description containing a refresh checklist, and compiles a clean card title containing the drop percentage.
    - *Input/Output Connections:* Input from `GSC Magic: top queries of the page`; output connects to `Create Trello card`.
    - *Edge Cases/Failure Types:* Handles missing query metrics gracefully by injecting an error placeholder string into the description block.

  - **`Create Trello card`**
    - *Type and Technical Role:* `n8n-nodes-base.trello` (v1) - Service integration node.
    - *Configuration Choices:* Creates a card in Trello using expressions for the name (`{{ $json.title }}`), target list ID (`{{ $('Settings').first().json.trelloListId }}`), and description (`{{ $json.description }}`). Requires valid Trello credentials.
    - *Input/Output Connections:* Input from `Write the card`; output connects to `Remember carded pages`.
    - *Edge Cases/Failure Types:* Trello API limits, rate-limiting, or invalid list IDs will halt execution on this node.

  - **`Remember carded pages`**
    - *Type and Technical Role:* `n8n-nodes-base.code` (v2) - JavaScript execution node.
    - *Configuration Choices:* Runs once per item. Accesses workflow static storage (`$getWorkflowStaticData('global')`) and records the current timestamp against the processed page URL to initialize its cooldown tracking.
    - *Input/Output Connections:* Input from `Create Trello card`.

---

### 3. Summary Table

| Node Name | Node Type | Functional Role | Input Node(s) | Output Node(s) | Sticky Note |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `3rd of every month at 09:00` | `scheduleTrigger` | Monthly trigger | None | `Settings` | |
| `Settings` | `set` | Parameter storage | `3rd of every month at 09:00` | `GSC Magic: find decaying pages` | ## Step 1: Configure<br>- **site**: Search Console property or domain.<br>- **trelloListId**: the list the cards go to.<br>- **minClicks**: clicks the page needed in the oldest window to be considered.<br>- **minDropPct**: total drop from the oldest to the newest window, in percent.<br>- **maxCards**: cards per run, biggest losses first.<br>- **cooldownDays**: no new card for the same page within this many days. |
| `GSC Magic: find decaying pages` | `httpRequest` | API call for decaying pages | `Settings` | `Pick pages without a recent card` | ## Step 2: Find decaying pages<br>Pages that lost clicks in each of the last three 28-day windows, minus pages carded in the last `cooldownDays`. Nothing found ends on **Nothing to refresh this month**. |
| `Pick pages without a recent card` | `code` | Filter & cooldown logic | `GSC Magic: find decaying pages` | `Any page needs a card?` | ## Step 2: Find decaying pages<br>Pages that lost clicks in each of the last three 28-day windows, minus pages carded in the last `cooldownDays`. Nothing found ends on **Nothing to refresh this month**. |
| `Any page needs a card?` | `if` | Conditional branch | `Pick pages without a recent card` | `GSC Magic: top queries of the page`, `Nothing to refresh this month` | ## Step 2: Find decaying pages<br>Pages that lost clicks in each of the last three 28-day windows, minus pages carded in the last `cooldownDays`. Nothing found ends on **Nothing to refresh this month**. |
| `Nothing to refresh this month` | `noOp` | Terminal empty state | `Any page needs a card?` | None | ## Step 2: Find decaying pages<br>Pages that lost clicks in each of the last three 28-day windows, minus pages carded in the last `cooldownDays`. Nothing found ends on **Nothing to refresh this month**. |
| `GSC Magic: top queries of the page` | `httpRequest` | Fetch top queries per URL | `Any page needs a card?` | `Write the card` | ## Step 3: Write the brief<br>Pulls the queries each page still ranks for and writes the card: trend, queries, refresh checklist. |
| `Write the card` | `code` | Format markdown brief | `GSC Magic: top queries of the page` | `Create Trello card` | ## Step 3: Write the brief<br>Pulls the queries each page still ranks for and writes the card: trend, queries, refresh checklist. |
| `Create Trello card` | `trello` | Create task card in Trello | `Write the card` | `Remember carded pages` | ## Step 4: Create the card<br>Creates the Trello card, then remembers the page so it is not carded again too soon. |
| `Remember carded pages` | `code` | Update static state cooldown | `Create Trello card` | None | ## Step 4: Create the card<br>Creates the Trello card, then remembers the page so it is not carded again too soon. |

---

### 4. Reproducing the Workflow from Scratch

1. **Create the Trigger Node:** Add a **Schedule Trigger** node (`n8n-nodes-base.scheduleTrigger`). Set the interval rule to trigger monthly on the 3rd day at 09:00 AM. Name the node `3rd of every month at 09:00`.
2. **Create the Settings Node:** Add an **Edit Fields (Set)** node (`n8n-nodes-base.set`). Name it `Settings`. Add string assignments for `site` (e.g., `example.com`) and `trelloListId` (your target Trello list ID), and number assignments for `minClicks` (`20`), `minDropPct` (`25`), `maxCards` (`5`), and `cooldownDays` (`90`). Connect `3rd of every month at 09:00` to this node.
3. **Create the Decay Report HTTP Request Node:** Add an **HTTP Request** node (`n8n-nodes-base.httpRequest`) named `GSC Magic: find decaying pages`. 
   - Set method to `POST`, URL to `https://mcp.gscmagic.com/mcp`.
   - Set Authentication to **Generic Credential Type** -> **HTTP Bearer Auth** (requires your GSC Magic access token).
   - Add header: Name=`Accept`, Value=`application/json, text/event-stream`.
   - Enable **Specify Body** as `JSON` and use an expression sending a JSON-RPC payload calling `report_content_decay` utilizing values from the `Settings` node.
   - Set **On Error** behavior to `Continue Regular Output`. Configure timeout to `180000ms`.
   - Connect `Settings` to this node.
4. **Create the Cooldown Filtering Code Node:** Add a **Code** node (`n8n-nodes-base.code`) named `Pick pages without a recent card`. Insert JavaScript logic to unwrap the JSON-RPC response, check static workflow storage (`$getWorkflowStaticData('global')`) for cooldown constraints, filter out recently carded items, slice by `maxCards`, and handle empty results by outputting a skip flag. Connect `GSC Magic: find decaying pages` to this node.
5. **Create the Conditional Routing Node:** Add an **If** node (`n8n-nodes-base.if`) named `Any page needs a card?`. Configure a condition checking that `{{ $json.skip === true }}` evaluates to `false`. Connect `Pick pages without a recent card` to this node.
6. **Create the Terminal Empty-State Node:** Add a **No Operation (NoOp)** node (`n8n-nodes-base.noOp`) named `Nothing to refresh this month`. Connect the *false* output of `Any page needs a card?` to this node.
7. **Create the Query Analytics HTTP Request Node:** Add an **HTTP Request** node (`n8n-nodes-base.httpRequest`) named `GSC Magic: top queries of the page`. 
   - Configure identically to step 3 regarding authentication and headers.
   - Use a JSON-RPC body invoking `gsc_query_analytics` passing the current item's `site` and `page`, requesting 10 query dimensions for the last 28 days.
   - Set **On Error** to `Continue Regular Output`. Connect the *true* output of `Any page needs a card?` to this node.
8. **Create the Brief Formatting Code Node:** Add a **Code** node (`n8n-nodes-base.code`) named `Write the card`. Configure it to run once per item, extract query metrics, generate a markdown trend block, compile a refresh checklist, and build an object containing `page`, `title`, and `description`. Connect `GSC Magic: top queries of the page` to this node.
9. **Create the Trello Integration Node:** Add a **Trello** node (`n8n-nodes-base.trello`) named `Create Trello card`. Configure the authentication using a valid Trello credential. Set the Name parameter to `={{ $json.title }}`, List ID to `={{ $('Settings').first().json.trelloListId }}`, and Description to `={{ $json.description }}`. Connect `Write the card` to this node.
10. **Create the State Storage Node:** Add a **Code** node (`n8n-nodes-base.code`) named `Remember carded pages`. Insert JavaScript logic to store the current timestamp in workflow static data (`$getWorkflowStaticData('global')`) mapped to the processed page URL. Connect `Create Trello card` to this node.

---

### 5. General Notes & Resources

| Note Content | Context or Link |
| :--- | :--- |
| Content decay to refresh tasks workflow overview and guidance. | [GSC Magic Dashboard](https://app.gscmagic.com) |
| Instructions for generating GSC Magic access tokens via Connect > Access tokens. | GSC Magic Documentation |
| Trello board configuration (appending `.json` to board URL to extract list IDs). | Trello API Guide |