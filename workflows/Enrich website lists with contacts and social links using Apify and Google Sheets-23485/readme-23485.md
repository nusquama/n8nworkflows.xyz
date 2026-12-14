Enrich website lists with contacts and social links using Apify and Google Sheets

https://n8nworkflows.xyz/workflows/enrich-website-lists-with-contacts-and-social-links-using-apify-and-google-sheets-23485


# Enrich website lists with contacts and social links using Apify and Google Sheets

### 1. Workflow Overview

This workflow automates the process of enriching a list of company websites with contact details and social media links. It reads website domains or URLs from a Google Sheet, extracts emails, phone numbers, and social profiles by crawling the target sites, and writes the structured results back to a separate tab in the same Google Sheet.

The logic is organized into a single sequential block:
- **1.1 Input & Data Collection:** Triggers the execution manually, reads input URLs from Google Sheets, and aggregates them into a single payload.
- **1.2 Extraction & Enrichment:** Invokes an Apify actor to crawl the websites and extracts contact data, formatting the resulting data fields into a consistent structure.
- **1.3 Output Persistence:** Appends the formatted contact records back to Google Sheets.

---

### 2. Block-by-Block Analysis

#### 2.1 Input & Data Collection
- **Overview:** Initializes the workflow execution manually, fetches the raw list of website records from Google Sheets, and aggregates individual row items into a single array required by the downstream extraction tool.
- **Nodes Involved:** 
  - `Run manually`
  - `Read websites from Google Sheets`
  - `Collect website list`
- **Node Details:**
  - **Run manually**
    - *Type and Technical Role:* `n8n-nodes-base.manualTrigger` (Version 1) — Serves as the manual entry point for the workflow.
    - *Configuration Choices:* Default parameters (no configuration needed).
    - *Input/Output:* No inputs; outputs execution signal to `Read websites from Google Sheets`.
    - *Edge Cases/Failures:* Manual triggers do not fail unless execution context is forcibly cancelled.
  - **Read websites from Google Sheets**
    - *Type and Technical Role:* `n8n-nodes-base.googleSheets` (Version 4.5) — Reads rows from a specific spreadsheet tab.
    - *Configuration Choices:* Target sheet name set to `Websites`; Document ID configured via URL/ID parameter.
    - *Input/Output:* Input from `Run manually`; output connects to `Collect website list`.
    - *Credentials:* Requires `googleSheetsOAuth2Api`.
    - *Edge Cases/Failures:* Authentication expiration, incorrect sheet names, or invalid document IDs will throw connection errors.
  - **Collect website list**
    - *Type and Technical Role:* `n8n-nodes-base.aggregate` (Version 1) — Aggregates multiple incoming items into a single item containing an array.
    - *Configuration Choices:* Configured to aggregate the field `website`.
    - *Input/Output:* Input from `Read websites from Google Sheets`; output connects to `Extract contacts from websites`.
    - *Edge Cases/Failures:* Empty input streams may result in empty arrays passed to the Apify node, causing actor execution skips or errors.

#### 2.2 Extraction & Enrichment
- **Overview:** Sends the consolidated list of websites to an external Apify actor designed to crawl contact and about pages, then maps and normalizes the returned data fields.
- **Nodes Involved:**
  - `Extract contacts from websites`
  - `Format contact row`
- **Node Details:**
  - **Extract contacts from websites**
    - *Type and Technical Role:* `@apify/n8n-nodes-apify.apify` (Version 1) — Runs an Apify actor and retrieves the resulting dataset.
    - *Configuration Choices:* Resource set to `Actors`, operation set to `Run actor and get dataset`. Actor ID set to `iscle~website-contact-extractor`. Memory allocated to 1024 MB. Custom body provided via expression stringifying filtered websites (`maxPagesPerWebsite: 5`, `onlyWithContacts: false`). Maximum total charge capped at USD 2.
    - *Key Expressions:* `={{ JSON.stringify({ websites: $json.website.filter(Boolean), maxPagesPerWebsite: 5, onlyWithContacts: false }) }}`
    - *Input/Output:* Input from `Collect website list`; output connects to `Format contact row`.
    - *Credentials:* Requires `apifyApi`.
    - *Edge Cases/Failures:* API rate limits, invalid JSON input structures, exceeding the maximum total charge limit, or actor timeouts.
  - **Format contact row**
    - *Type and Technical Role:* `n8n-nodes-base.set` (Version 3.4) — Maps, renames, and transforms incoming fields into a standardized schema.
    - *Configuration Choices:* Assigns explicit string values to target properties: `Website`, `Email`, `All emails`, `Phone`, `All phones`, `LinkedIn`, `Facebook`, `Instagram`, and `Status`.
    - *Key Expressions:* 
      - Website: `={{ $json.website || $json.domain }}`
      - Email: `={{ $json.email }}`
      - All emails: `={{ ($json.emails || []).map(e => e.email || e).join(", ") }}`
      - Phone: `={{ $json.phone }}`
      - All phones: `={{ ($json.phones || []).map(p => p.display || p.phone || p).join(", ") }}`
      - LinkedIn: `={{ $json.linkedin }}`
      - Facebook: `={{ $json.facebook }}`
      - Instagram: `={{ $json.instagram }}`
      - Status: `={{ $json.status }}`
    - *Input/Output:* Input from `Extract contacts from websites`; output connects to `Append contacts to Google Sheets`.
    - *Edge Cases/Failures:* Expression evaluation errors if unexpected data types (non-arrays) are returned by the Apify dataset.

#### 2.3 Output Persistence
- **Overview:** Writes the formatted contact and social link rows sequentially back to the destination Google Sheet.
- **Nodes Involved:**
  - `Append contacts to Google Sheets`
- **Node Details:**
  - **Append contacts to Google Sheets**
    - *Type and Technical Role:* `n8n-nodes-base.googleSheets` (Version 4.5) — Appends new rows to an existing spreadsheet.
    - *Configuration Choices:* Operation set to `append`; sheet name set to `Contacts`; auto-maps incoming data fields to sheet columns.
    - *Input/Output:* Input from `Format contact row`; no downstream output.
    - *Credentials:* Requires `googleSheetsOAuth2Api`.
    - *Edge Cases/Failures:* Schema mismatches, missing destination columns, or API write permission restrictions.

---

### 3. Summary Table

| Node Name | Node Type | Functional Role | Input Node(s) | Output Node(s) | Sticky Note |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Run manually** | `n8n-nodes-base.manualTrigger` | Triggers the workflow execution manually. | None | Read websites from Google Sheets | ## Enrich websites with emails, phones and socials<br>Reads a list of company websites from Google Sheets, visits the contact/about pages of each one and writes back **emails, phone numbers (E.164) and LinkedIn/Facebook/Instagram links**.<br><br>The Apify Actor charges **only for websites where contacts are found**. |
| **Read websites from Google Sheets** | `n8n-nodes-base.googleSheets` | Reads website domains/URLs from the input sheet. | Run manually | Collect website list | ## Enrich websites with emails, phones and socials<br>Reads a list of company websites from Google Sheets, visits the contact/about pages of each one and writes back **emails, phone numbers (E.164) and LinkedIn/Facebook/Instagram links**.<br><br>The Apify Actor charges **only for websites where contacts are found**. |
| **Collect website list** | `n8n-nodes-base.aggregate` | Aggregates individual website items into an array. | Read websites from Google Sheets | Extract contacts from websites | ## Setup<br>1. Connect your Apify account in the **Apify** node.<br>2. Google Sheet with two tabs: **Websites** (column `website`, one domain or URL per row) and **Contacts** (empty).<br>3. Paste the sheet URL in both Google Sheets nodes and run.<br><br>Tip: up to 1,000 websites per run. Set *Maximum Cost per Run* in the Apify node to cap spend. |
| **Extract contacts from websites** | `@apify/n8n-nodes-apify.apify` | Crawls websites via Apify actor to extract contacts. | Collect website list | Format contact row | ## Setup<br>1. Connect your Apify account in the **Apify** node.<br>2. Google Sheet with two tabs: **Websites** (column `website`, one domain or URL per row) and **Contacts** (empty).<br>3. Paste the sheet URL in both Google Sheets nodes and run.<br><br>Tip: up to 1,000 websites per run. Set *Maximum Cost per Run* in the Apify node to cap spend. |
| **Format contact row** | `n8n-nodes-base.set` | Formats and normalizes extracted contact fields. | Extract contacts from websites | Append contacts to Google Sheets | |
| **Append contacts to Google Sheets** | `n8n-nodes-base.googleSheets` | Appends formatted contact records to the destination sheet. | Format contact row | None | |

---

### 4. Reproducing the Workflow from Scratch

1. **Create the Entry Point:**
   - Add a **Manual Trigger** node (`n8n-nodes-base.manualTrigger`).
2. **Configure Data Input:**
   - Add a **Google Sheets** node (`n8n-nodes-base.googleSheets`).
   - Set operation to **Read** (default options).
   - Set the `Document ID` to your target Google Sheet URL/ID and select the sheet name `Websites`.
   - Configure credentials for `Google Sheets OAuth2 API`.
   - Connect the **Manual Trigger** to this node.
3. **Aggregate URLs:**
   - Add an **Aggregate** node (`n8n-nodes-base.aggregate`).
   - Configure the field to aggregate as `website`.
   - Connect the output of the **Read websites from Google Sheets** node to this aggregate node.
4. **Setup Extraction via Apify:**
   - Add an **Apify** node (`@apify/n8n-nodes-apify.apify`).
   - Set resource to `Actors` and operation to `Run actor and get dataset`.
   - Set Actor ID to `iscle~website-contact-extractor`.
   - Set memory to `1024` MB and maximum total charge to `2` USD.
   - Set the Custom Body parameter to expression: `={{ JSON.stringify({ websites: $json.website.filter(Boolean), maxPagesPerWebsite: 5, onlyWithContacts: false }) }}`.
   - Configure credentials for `Apify API`.
   - Connect the **Collect website list** node output to this Apify node.
5. **Format the Output Payload:**
   - Add an **Edit Fields (Set)** node (`n8n-nodes-base.set`).
   - Add the following field assignments (all types as `string`):
     - `Website`: `={{ $json.website || $json.domain }}`
     - `Email`: `={{ $json.email }}`
     - `All emails`: `={{ ($json.emails || []).map(e => e.email || e).join(", ") }}`
     - `Phone`: `={{ $json.phone }}`
     - `All phones`: `={{ ($json.phones || []).map(p => p.display || p.phone || p).join(", ") }}`
     - `LinkedIn`: `={{ $json.linkedin }}`
     - `Facebook`: `={{ $json.facebook }}`
     - `Instagram`: `={{ $json.instagram }}`
     - `Status`: `={{ $json.status }}`
   - Connect the **Extract contacts from websites** node output to this node.
6. **Write Back to Google Sheets:**
   - Add a second **Google Sheets** node (`n8n-nodes-base.googleSheets`).
   - Set the operation to `Append`.
   - Use the same Google Sheet Document ID/URL and set the sheet name to `Contacts`.
   - Set mapping mode to `Auto Map Input Data`.
   - Configure credentials for `Google Sheets OAuth2 API`.
   - Connect the **Format contact row** node output to this append node.

---

### 5. General Notes & Resources

| Note Content | Context or Link |
| :--- | :--- |
| Apify Actor pricing note | The Apify actor (`iscle~website-contact-extractor`) charges exclusively for websites where contact information is successfully found. |
| Operational capacity recommendation | Supports processing up to 1,000 websites per execution run, governed by the configured maximum cost limit on the Apify node. |