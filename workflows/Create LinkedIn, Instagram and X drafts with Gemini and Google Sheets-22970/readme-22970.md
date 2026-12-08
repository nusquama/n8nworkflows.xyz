Create LinkedIn, Instagram and X drafts with Gemini and Google Sheets

https://n8nworkflows.xyz/workflows/create-linkedin--instagram-and-x-drafts-with-gemini-and-google-sheets-22970


# Create LinkedIn, Instagram and X drafts with Gemini and Google Sheets

### 1. Workflow Overview

This workflow automates the creation of social media content (LinkedIn, Instagram, X/Twitter, and image ideas) from an initial source URL or raw text submission. Target use cases include marketing teams, content creators, and businesses looking to scale their cross-platform social media distribution while maintaining a consistent brand voice. 

The workflow logic is grouped into five functional blocks:
- **1.1 Input Reception & Configuration:** Collects user submissions via an interactive web form and injects predefined brand voice parameters.
- **1.2 Source Evaluation & Retrieval:** Conditionally evaluates whether a source URL was provided, fetches the webpage HTML, and extracts relevant title and paragraph text.
- **1.3 Validation:** Checks whether valid source text is available for downstream AI processing.
- **1.4 AI Content Generation:** Leverages Google Gemini and structured output parsers to generate platform-specific drafts and image concepts based on strict prompt constraints.
- **1.5 Persistence:** Formats the generated outputs or fallback error messages into a standardized row structure and appends them to a Google Sheets document.

---

### 2. Block-by-Block Analysis

#### 2.1 Input Reception & Configuration
This block serves as the workflow entry point, capturing user input from an online form and binding it with static brand parameters.

- **Nodes Involved:** `Content form`, `Brand settings`
- **Node Details:**
  - **`Content form`**
    - *Type and technical role:* `n8n-nodes-base.formTrigger` (Trigger). Displays a web form to collect a source URL and/or raw idea text.
    - *Configuration choices:* Configured with two form fields (`Source URL` and `Idea or text` as a textarea).
    - *Key expressions or variables:* None.
    - *Input and output connections:* Inputs: None (Trigger). Outputs: `Brand settings`.
    - *Version-specific requirements:* Version 2.6.
    - *Edge cases / potential failure types:* Form submission network failures or missing input validation if fields are left entirely blank.
  - **`Brand settings`**
    - *Type and technical role:* `n8n-nodes-base.set` (Core Data Transformation). Sets static metadata representing company identity, tone, and audience.
    - *Configuration choices:* Assigns variables: `brand_name`, `brand_description`, `audience`, `voice`, `language`, and `call_to_action`.
    - *Key expressions or variables:* None (static string assignments).
    - *Input and output connections:* Inputs: `Content form`. Outputs: `Has a URL?`.
    - *Version-specific requirements:* Version 3.4.
    - *Edge cases / potential failure types:* None.

---

#### 2.2 Source Evaluation & Retrieval
This block determines how content should be sourced, either by scraping an external webpage or falling back to raw text.

- **Nodes Involved:** `Has a URL?`, `Fetch the page`, `Extract page text`, `Use the page text`, `Use the text only`
- **Node Details:**
  - **`Has a URL?`**
    - *Type and technical role:* `n8n-nodes-base.if` (Flow Control). Evaluates if the `Source URL` field is populated.
    - *Configuration choices:* Checks if the trimmed string value of `Source URL` is not empty.
    - *Key expressions or variables:* `={{ String($json['Source URL'] || '').trim() }}`
    - *Input and output connections:* Inputs: `Brand settings`. Outputs: `Fetch the page` (true branch), `Use the text only` (false branch).
    - *Version-specific requirements:* Version 2.2.
    - *Edge cases / potential failure types:* Malformed URLs that evaluate as non-empty but fail downstream.
  - **`Fetch the page`**
    - *Type and technical role:* `n8n-nodes-base.httpRequest` (Network Request). Downloads the HTML content of the target URL.
    - *Configuration choices:* Timeout set to 20,000ms. Response format configured as text (`html`). Error output routed to continue on failure (`onError: continueErrorOutput`).
    - *Key expressions or variables:* `={{ String($json['Source URL']).trim() }}`
    - *Input and output connections:* Inputs: `Has a URL?`. Outputs: `Extract page text` (success), `Use the text only` (error output).
    - *Version-specific requirements:* Version 4.2.
    - *Edge cases / potential failure types:* HTTP 403/404 errors, blocks by anti-bot firewalls (Cloudflare), or timeouts. Handled gracefully by routing errors to the text-only fallback path.
  - **`Extract page text`**
    - *Type and technical role:* `n8n-nodes-base.html` (Data Extraction). Parses HTML data to extract clean text.
    - *Configuration choices:* Extracts `page_title` via `<title>` selector and `page_text` via `<p>` selector (returned as an array). Trims values and cleans up text.
    - *Key expressions or variables:* Data property set to `html`.
    - *Input and output connections:* Inputs: `Fetch the page`. Outputs: `Use the page text`.
    - *Version-specific requirements:* Version 1.2.
    - *Edge cases / potential failure types:* Pages with unconventional HTML structures lacking standard `<p>` tags.
  - **`Use the page text`**
    - *Type and technical role:* `n8n-nodes-base.set` (Data Transformation). Consolidates scraped text, enforcing length limits and applying fallback rules.
    - *Configuration choices:* Assigns `source_text`, `source_url`, and `notes`.
    - *Key expressions or variables:* Uses an IIFE to check if scraped text length is $\ge 300$ characters; otherwise falls back to form idea text. Limits string length to 12,000 characters.
    - *Input and output connections:* Inputs: `Extract page text`. Outputs: `Got text to use?`.
    - *Version-specific requirements:* Version 3.4.
    - *Edge cases / potential failure types:* Insufficient text length forcing fallback to user notes.
  - **`Use the text only`**
    - *Type and technical role:* `n8n-nodes-base.set` (Data Transformation). Handles scenarios where no URL was provided or webpage fetching failed.
    - *Configuration choices:* Assigns `source_text` from user ideas, preserves `source_url`, and sets `notes` to empty.
    - *Key expressions or variables:* Pulls directly from `$('Brand settings').first().json['Idea or text']`.
    - *Input and output connections:* Inputs: `Has a URL?`, `Fetch the page` (Error output). Outputs: `Got text to use?`.
    - *Version-specific requirements:* Version 3.4.
    - *Edge cases / potential failure types:* Empty input fields resulting in blank source text.

---

#### 2.3 Validation
This block verifies whether usable content exists before attempting AI generation.

- **Nodes Involved:** `Got text to use?`
- **Node Details:**
  - **`Got text to use?`**
    - *Type and technical role:* `n8n-nodes-base.if` (Flow Control). Checks if a valid source string is present.
    - *Configuration choices:* Evaluates if `source_text` is not empty after trimming.
    - *Key expressions or variables:* `={{ String($json.source_text || '').trim() }}`
    - *Input and output connections:* Inputs: `Use the page text`, `Use the text only`. Outputs: `Write the posts` (true branch), `Prepare no-text row` (false branch).
    - *Version-specific requirements:* Version 2.2.
    - *Edge cases / potential failure types:* Whitespace-only strings passing initial checks if not properly trimmed.

---

#### 2.4 AI Content Generation
This block communicates with Google Gemini, applying brand guidelines and enforcing strict output schemas.

- **Nodes Involved:** `Write the posts`, `Gemini model`, `Parse AI output`
- **Node Details:**
  - **`Write the posts`**
    - *Type and technical role:* `@n8n/n8n-nodes-langchain.chainLlm` (AI / LangChain Chain). Prompts the LLM to generate platform-specific drafts.
    - *Configuration choices:* Defines prompt structure including brand name, description, audience, voice, writing rules, and language. Enforces structured output parsing.
    - *Key expressions or variables:* References brand variables (`brand_name`, `brand_description`, `audience`, `voice`, `call_to_action`, `language`), `$json.source_url`, `$json.notes`, and `$json.source_text`.
    - *Input and output connections:* Inputs: `Got text to use?`, `Gemini model` (AI Model sub-node), `Parse AI output` (AI Output Parser sub-node). Outputs: `Prepare row`.
    - *Version-specific requirements:* Version 1.9.
    - *Edge cases / potential failure types:* Rate limits, API authentication failures, or non-compliant model responses.
  - **`Gemini model`**
    - *Type and technical role:* `@n8n/n8n-nodes-langchain.lmChatGoogleGemini` (AI Sub-Node). Configures the underlying Google Gemini model.
    - *Configuration choices:* Model name set to `models/gemini-3.1-flash-lite`.
    - *Key expressions or variables:* None.
    - *Input and output connections:* Inputs: None (connected via AI sub-node port). Outputs: `Write the posts`.
    - *Version-specific requirements:* Version 1.2.
    - *Edge cases / potential failure types:* Deprecated model identifiers or invalid API credentials.
  - **`Parse AI output`**
    - *Type and technical role:* `@n8n/n8n-nodes-langchain.outputParserStructured` (AI Sub-Node). Enforces a JSON schema for LLM outputs.
    - *Configuration choices:* Expects keys: `linkedin`, `instagram`, `x`, and `image_idea`.
    - *Key expressions or variables:* JSON schema example defining string types for all four properties.
    - *Input and output connections:* Inputs: None (connected via AI parser port). Outputs: `Write the posts`.
    - *Version-specific requirements:* Version 1.3.
    - *Edge cases / potential failure types:* Model hallucinating keys outside the defined schema or failing JSON serialization.

---

#### 2.5 Persistence
This block formats successful AI outputs or missing-text errors into row items and appends them to a destination spreadsheet.

- **Nodes Involved:** `Prepare row`, `Prepare no-text row`, `Save drafts to Google Sheets`
- **Node Details:**
  - **`Prepare row`**
    - *Type and technical role:* `n8n-nodes-base.set` (Data Transformation). Structures successful generation outputs into spreadsheet-compatible columns.
    - *Configuration choices:* Maps fields: `Date` (current timestamp), `Source` (URL or truncated idea text), `LinkedIn`, `Instagram`, `X`, `Image idea`, and `Status` (set to `Draft`).
    - *Key expressions or variables:* Uses `$now.toFormat('yyyy-MM-dd HH:mm')` and accesses nested properties like `$json.output.linkedin`.
    - *Input and output connections:* Inputs: `Write the posts`. Outputs: `Save drafts to Google Sheets`.
    - *Version-specific requirements:* Version 3.4.
    - *Edge cases / potential failure types:* Missing keys in parsed AI output causing undefined references.
  - **`Prepare no-text row`**
    - *Type and technical role:* `n8n-nodes-base.set` (Data Transformation). Formats a fallback row when no source text is available.
    - *Configuration choices:* Sets `Status` to an error directive instructing the user to paste text into the form, leaving social draft columns blank.
    - *Key expressions or variables:* Uses `$now.toFormat('yyyy-MM-dd HH:mm')`.
    - *Input and output connections:* Inputs: `Got text to use?` (false branch). Outputs: `Save drafts to Google Sheets`.
    - *Version-specific requirements:* Version 3.4.
    - *Edge cases / potential failure types:* None.
  - **`Save drafts to Google Sheets`**
    - *Type and technical role:* `n8n-nodes-base.googleSheets` (Action Node). Appends rows to a specified Google Sheet.
    - *Configuration choices:* Operation set to `append`. Mapping mode set to auto-map input data. Document ID and Sheet Name resolved via list selection.
    - *Key expressions or variables:* None (auto-mapping).
    - *Input and output connections:* Inputs: `Prepare row`, `Prepare no-text row`. Outputs: None (Terminal node).
    - *Version-specific requirements:* Version 4.7.
    - *Edge cases / potential failure types:* Spreadsheet permission errors, mismatched column headers, or missing Google OAuth2 scopes.

---

### 3. Summary Table

| Node Name | Node Type | Functional Role | Input Node(s) | Output Node(s) | Sticky Note |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `Content form` | `n8n-nodes-base.formTrigger` | Collects source URL or text ideas | None | `Brand settings` | ## Content to Social Posts: turn a link or an idea into LinkedIn, Instagram and X drafts<br><br>### How it works<br>1. You send a link to an article, an idea or a text through the form.<br>2. If there's a link, the workflow reads the page and keeps its text. If the page can't be read (some sites block bots), it uses your text instead. With no text at all, the AI is skipped and the row says so.<br>3. AI (Gemini by default) writes a LinkedIn post, an Instagram caption, a post for X and an image idea, in **your brand voice** and **your language**.<br>4. The drafts are saved in Google Sheets with the status *Draft*, ready to review and publish.<br><br>Nothing is published automatically.<br><br>### Setup<br>1. Open **Brand settings** and describe your brand, audience, voice, language and call to action.<br>2. Add a Google Gemini API credential to **Gemini model** (the free tier works).<br>3. Create a Google Sheet with these headers in row 1:<br>`Date \| Source \| LinkedIn \| Instagram \| X \| Image idea \| Status`<br>Connect Google Sheets and select it in **Save drafts to Google Sheets**.<br>4. Click **Execute workflow** and send a link or an idea.<br><br>### Customization<br>- Change the length, tone or platforms in the **Write the posts** prompt.<br>- Swap Gemini for OpenAI, Claude or any other chat model.<br>- Privacy: connect Google with a service account that can only see this sheet. |
| `Brand settings` | `n8n-nodes-base.set` | Assigns static brand voice variables | `Content form` | `Has a URL?` | ## Your brand<br>Describe your brand, audience and voice: the AI writes like you.<br><br>`language` is the language of the posts. |
| `Has a URL?` | `n8n-nodes-base.if` | Checks if source URL is provided | `Brand settings` | `Fetch the page`, `Use the text only` | ## Read the source<br>With a link, the page is fetched and its title and paragraphs are kept (up to 12,000 characters).<br><br>Without a link, or if the page fails, your text is used. No text at all: no posts, just a row asking you to paste it. |
| `Fetch the page` | `n8n-nodes-base.httpRequest` | Downloads webpage HTML | `Has a URL?` | `Extract page text`, `Use the text only` | ## Read the source<br>With a link, the page is fetched and its title and paragraphs are kept (up to 12,000 characters).<br><br>Without a link, or if the page fails, your text is used. No text at all: no posts, just a row asking you to paste it. |
| `Extract page text` | `n8n-nodes-base.html` | Extracts title and paragraphs from HTML | `Fetch the page` | `Use the page text` | ## Read the source<br>With a link, the page is fetched and its title and paragraphs are kept (up to 12,000 characters).<br><br>Without a link, or if the page fails, your text is used. No text at all: no posts, just a row asking you to paste it. |
| `Use the page text` | `n8n-nodes-base.set` | Formats scraped webpage text | `Extract page text` | `Got text to use?` | ## Read the source<br>With a link, the page is fetched and its title and paragraphs are kept (up to 12,000 characters).<br><br>Without a link, or if the page fails, your text is used. No text at all: no posts, just a row asking you to paste it. |
| `Use the text only` | `n8n-nodes-base.set` | Fallback assignment for text-only inputs | `Has a URL?`, `Fetch the page` | `Got text to use?` | ## Read the source<br>With a link, the page is fetched and its title and paragraphs are kept (up to 12,000 characters).<br><br>Without a link, or if the page fails, your text is used. No text at all: no posts, just a row asking you to paste it. |
| `Got text to use?` | `n8n-nodes-base.if` | Validates availability of source text | `Use the page text`, `Use the text only` | `Write the posts`, `Prepare no-text row` | |
| `Prepare no-text row` | `n8n-nodes-base.set` | Formats error row for missing text | `Got text to use?` | `Save drafts to Google Sheets` | |
| `Write the posts` | `@n8n/n8n-nodes-langchain.chainLlm` | Generates social posts via LLM | `Got text to use?`, `Gemini model`, `Parse AI output` | `Prepare row` | ## Write the posts<br>LinkedIn, Instagram, X and an image idea.<br><br>It only uses facts from the source and never invents figures. |
| `Gemini model` | `@n8n/n8n-nodes-langchain.lmChatGoogleGemini` | Provides Gemini LLM engine | None | `Write the posts` | ## Write the posts<br>LinkedIn, Instagram, X and an image idea.<br><br>It only uses facts from the source and never invents figures. |
| `Parse AI output` | `@n8n/n8n-nodes-langchain.outputParserStructured` | Parses LLM response into JSON schema | None | `Write the posts` | ## Write the posts<br>LinkedIn, Instagram, X and an image idea.<br><br>It only uses facts from the source and never invents figures. |
| `Prepare row` | `n8n-nodes-base.set` | Formats successful AI output for sheets | `Write the posts` | `Save drafts to Google Sheets` | ## Save the drafts<br>One row per request with the status *Draft*.<br><br>**Prepare row** sets the column names. Your sheet headers must match them exactly. |
| `Save drafts to Google Sheets` | `n8n-nodes-base.googleSheets` | Appends rows to Google Sheet | `Prepare row`, `Prepare no-text row` | None | ## Save the drafts<br>One row per request with the status *Draft*.<br><br>**Prepare row** sets the column names. Your sheet headers must match them exactly. |

---

### 4. Reproducing the Workflow from Scratch

1. **Create the Trigger Node:** Add a **Form Trigger** (`n8n-nodes-base.formTrigger`) named `Content form`. Set the form title to `Turn content into social posts`. Add two form fields: `Source URL` (text input, placeholder `https://...`) and `Idea or text` (textarea, placeholder `An idea, a news item, notes... (optional if you add a URL)`).
2. **Add Brand Configuration:** Create a **Set** node (`n8n-nodes-base.set`) named `Brand settings`. Connect `Content form` to it. Configure string assignments for `brand_name` (e.g., "Bloom Coffee"), `brand_description`, `audience`, `voice`, `language`, and `call_to_action`. Ensure "Include Other Fields" is enabled.
3. **Add URL Evaluation Branch:** Add an **If** node (`n8n-nodes-base.if`) named `Has a URL?`. Connect `Brand settings` to it. Set condition to verify that `={{ String($json['Source URL'] || '').trim() }}` is not empty.
4. **Configure Web Scraping Path (True Branch):**
   - Create an **HTTP Request** node (`n8n-nodes-base.httpRequest`) named `Fetch the page`. Connect the true output of `Has a URL?` to it. Set URL to `={{ String($json['Source URL']).trim() }}`, timeout to `20000`, response format to text (`html`), and enable `onError: continueErrorOutput`.
   - Create an **HTML** node (`n8n-nodes-base.html`) named `Extract page text`. Connect `Fetch the page` success output to it. Configure extraction values: key `page_title` with CSS selector `title`, and key `page_text` with CSS selector `p` (returning an array).
   - Create a **Set** node (`n8n-nodes-base.set`) named `Use the page text`. Connect `Extract page text` to it. Assign `source_text`, `source_url`, and `notes` using expressions handling text length limits ($\le 12000$ characters).
5. **Configure Text-Only Path (False Branch & Error Routing):**
   - Create a **Set** node (`n8n-nodes-base.set`) named `Use the text only`. Connect the false output of `Has a URL?` and the error output of `Fetch the page` to it. Assign `source_text` to the form idea text, `source_url` to the URL string, and `notes` to an empty string.
6. **Add Content Validation:** Create an **If** node (`n8n-nodes-base.if`) named `Got text to use?`. Connect both `Use the page text` and `Use the text only` nodes to it. Set condition to check that `={{ String($json.source_text || '').trim() }}` is not empty.
7. **Configure AI Generation Path (True Branch of Validation):**
   - Create an **Advanced AI -> Chain LLM** node (`@n8n/n8n-nodes-langchain.chainLlm`) named `Write the posts`. Connect the true output of `Got text to use?` to it. Paste the multi-line prompt defining platform rules, brand attributes, and source injection.
   - Create a **Google Gemini Chat Model** sub-node (`@n8n/n8n-nodes-langchain.lmChatGoogleGemini`) named `Gemini model`. Configure model name to `models/gemini-3.1-flash-lite`. Connect its AI model output to `Write the posts`. Requires a Google Gemini API credential.
   - Create a **Structured Output Parser** sub-node (`@n8n/n8n-nodes-langchain.outputParserStructured`) named `Parse AI output`. Provide the JSON schema example containing `linkedin`, `instagram`, `x`, and `image_idea`. Connect its output to `Write the posts`.
   - Create a **Set** node (`n8n-nodes-base.set`) named `Prepare row`. Connect `Write the posts` to it. Map fields: `Date` ($now format), `Source`, `LinkedIn`, `Instagram`, `X`, `Image idea`, and `Status` (`Draft`).
8. **Configure Fallback Path (False Branch of Validation):**
   - Create a **Set** node (`n8n-nodes-base.set`) named `Prepare no-text row`. Connect the false output of `Got text to use?` to it. Map columns with empty social fields and `Status` set to `Could not read the page: paste the text in the form`.
9. **Configure Persistence:** Create a **Google Sheets** node (`n8n-nodes-base.googleSheets`) named `Save drafts to Google Sheets`. Connect both `Prepare row` and `Prepare no-text row` to it. Configure operation to `append`, select target Document ID and Sheet Name, and use auto-mapping. Requires Google Sheets OAuth2 credentials. Ensure sheet headers match: `Date`, `Source`, `LinkedIn`, `Instagram`, `X`, `Image idea`, `Status`.

---

### 5. General Notes & Resources

| Note Content | Context or Link |
| :--- | :--- |
| Nothing is published automatically; all records are saved with a *Draft* status in Google Sheets for manual review. | Workflow execution design |
| Ensure Google Sheets headers match exactly: `Date`, `Source`, `LinkedIn`, `Instagram`, `X`, `Image idea`, `Status`. | Spreadsheet schema requirement |
| Free tier Google Gemini API keys are fully sufficient to run this automation. | API requirements |