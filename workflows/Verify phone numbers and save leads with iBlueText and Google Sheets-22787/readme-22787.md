Verify phone numbers and save leads with iBlueText and Google Sheets

https://n8nworkflows.xyz/workflows/verify-phone-numbers-and-save-leads-with-ibluetext-and-google-sheets-22787


# Verify phone numbers and save leads with iBlueText and Google Sheets

### 1. Workflow Overview

This workflow is designed to capture and verify mobile phone numbers submitted via an n8n form, prevent fake entries, store verified lead data in Google Sheets, and send a personalized welcome text using the iBlueText API. 

The logic is grouped into the following functional blocks:
- **1.1 Input Reception & Preparation:** Collects lead data (name, mobile number, optional email) via an n8n form trigger, normalizes the phone number into an international format, and injects custom message settings.
- **1.2 SMS Verification Dispatch:** Sends a 6-digit verification code via iBlueText and handles delivery failures gracefully.
- **1.3 First Verification Attempt:** Prompts the user for the verification code via a second form, validates the code against the iBlueText API, and routes successful verification toward lead saving.
- **1.4 Second Verification Attempt (Retry Logic):** Provides a single retry attempt for incorrect codes, re-validates the code, and routes ultimate failures to a rejection completion page.
- **1.5 Data Persistence & Welcome Engagement:** Appends or updates the verified lead record in Google Sheets (preventing duplicates using the phone number as a key), sends a personalized welcome message via SMS/iMessage, and displays a final success completion page.

---

### 2. Block-by-Block Analysis

#### 2.1 Input Reception & Preparation
This block captures the initial user input, standardizes the phone number format based on a configured default country code, and appends custom message settings for later engagement.

- **Nodes Involved:** 
  - `Phone number form`
  - `Clean phone number`
  - `Your settings`

- **Node Details:**
  - **Phone number form**
    - *Type & Role:* `n8n-nodes-base.formTrigger` (v2.2) — Acts as the entry point, rendering an interactive input form for Name, Mobile number, and Email.
    - *Configuration Choices:* Response mode set to `lastNode`. Configures fields with "Mobile number" and "Name" as required.
    - *Expressions:* None.
    - *Connections:* Input: None (Trigger); Output: `Clean phone number`.
    - *Edge Cases/Failures:* Form submission errors or invalid field formats handled by the form UI.
  - **Clean phone number**
    - *Type & Role:* `n8n-nodes-base.code` (v2) — JavaScript node that sanitizes and normalizes raw phone inputs into standard international formats.
    - *Configuration Choices:* Sets a constant `DEFAULT_CC = '+1'`, strips non-digit characters, and handles numbers starting with `+`, `00`, or local formats.
    - *Expressions:* Uses JavaScript processing over `$input.all()`.
    - *Connections:* Input: `Phone number form`; Output: `Your settings`.
    - *Edge Cases/Failures:* Expressions fail if required fields are missing or undefined.
  - **Your settings**
    - *Type & Role:* `n8n-nodes-base.set` (v3.4) — Injects workflow-wide configuration parameters, specifically the welcome message template.
    - *Configuration Choices:* Assigns a string variable `welcome_message` containing placeholders like `{first_name}`. Includes other incoming fields.
    - *Expressions:* Static string assignment with placeholders.
    - *Connections:* Input: `Clean phone number`; Output: `Send the code`.
    - *Edge Cases/Failures:* None.

---

#### 2.2 SMS Verification Dispatch
This block communicates with the iBlueText service to generate and dispatch a 6-digit verification code to the target phone number, branching based on API success or failure.

- **Nodes Involved:** 
  - `Send the code`
  - `Show: couldn't send`

- **Node Details:**
  - **Send the code**
    - *Type & Role:* `n8n-nodes-base.httpRequest` (v4.2) — Calls the iBlueText verification endpoint to initiate SMS/iMessage delivery.
    - *Configuration Choices:* POST method to `https://ibluetext.com/api/v1/verify`. Sends JSON body containing the normalized phone number. Authentication uses generic HTTP Header Auth. Error handling set to `continueErrorOutput`.
    - *Expressions:* `={{ JSON.stringify({ phone: $json.phone }) }}`
    - *Connections:* Input: `Your settings`; Output: Main output to `Code form`, Error output to `Show: couldn't send`.
    - *Edge Cases/Failures:* Invalid phone numbers, depleted API credits, or authentication errors route to the error output.
  - **Show: couldn't send**
    - *Type & Role:* `n8n-nodes-base.form` (v1) — Terminal completion form displayed when the verification text cannot be sent.
    - *Configuration Choices:* Operation set to `completion`. Displays a message instructing the user to check their mobile number and country code.
    - *Expressions:* None.
    - *Connections:* Input: `Send the code` (Error branch); Output: None.
    - *Edge Cases/Failures:* Terminal node.

---

#### 2.3 First Verification Attempt
This block prompts the user to input the received verification code, checks it against the validation API, and branches the execution flow depending on whether the code is correct.

- **Nodes Involved:** 
  - `Code form`
  - `Check the code`
  - `Code correct?`

- **Node Details:**
  - **Code form**
    - *Type & Role:* `n8n-nodes-base.form` (v1) — Interactive user prompt requesting the 6-digit code.
    - *Configuration Choices:* Form title set to "Enter your code" with a 10-minute expiration notice. Single required field for the code.
    - *Expressions:* None.
    - *Connections:* Input: `Send the code`; Output: `Check the code`.
    - *Edge Cases/Failures:* Form timeout if the user takes too long.
  - **Check the code**
    - *Type & Role:* `n8n-nodes-base.httpRequest` (v4.2) — Validates the entered code against the iBlueText verification ID.
    - *Configuration Choices:* POST method to `https://ibluetext.com/api/v1/verify?action=check`. Configured with `neverError: true` in response options. Uses HTTP Header Auth.
    - *Expressions:* `={{ JSON.stringify({ id: $('Send the code').item.json.id, code: String($json.Code).trim() }) }}`
    - *Connections:* Input: `Code form`; Output: `Code correct?`.
    - *Edge Cases/Failures:* Network failures or expired IDs handled by API response flags.
  - **Code correct?**
    - *Type & Role:* `n8n-nodes-base.if` (v2.2) — Evaluates the verification response.
    - *Configuration Choices:* Checks if `$json.verified` evaluates to `true`.
    - *Expressions:* `={{ $json.verified }}` (Operator: boolean true).
    - *Connections:* Input: `Check the code`; Output True: `Verified lead`, Output False: `Code form: try again`.
    - *Edge Cases/Failures:* Loose type validation enabled.

---

#### 2.4 Second Verification Attempt (Retry Logic)
If the first code entry fails, this block grants the user one final retry opportunity, re-checks the code, and permanently rejects the submission if it fails again.

- **Nodes Involved:** 
  - `Code form: try again`
  - `Check the code again`
  - `Correct now?`
  - `Show: wrong code`

- **Node Details:**
  - **Code form: try again**
    - *Type & Role:* `n8n-nodes-base.form` (v1) — Secondary user prompt offering a final chance to input the correct code.
    - *Configuration Choices:* Title set to "That code didn't match". Single required field for the code.
    - *Expressions:* None.
    - *Connections:* Input: `Code correct?` (False branch); Output: `Check the code again`.
    - *Edge Cases/Failures:* Expiration or abandonment.
  - **Check the code again**
    - *Type & Role:* `n8n-nodes-base.httpRequest` (v4.2) — Re-validates the retry code against the iBlueText API.
    - *Configuration Choices:* POST method to `https://ibluetext.com/api/v1/verify?action=check`. Configured with `neverError: true`. Uses HTTP Header Auth.
    - *Expressions:* `={{ JSON.stringify({ id: $('Send the code').item.json.id, code: String($json.Code).trim() }) }}`
    - *Connections:* Input: `Code form: try again`; Output: `Correct now?`.
    - *Edge Cases/Failures:* Same as the initial check node.
  - **Correct now?**
    - *Type & Role:* `n8n-nodes-base.if` (v2.2) — Evaluates the retry verification response.
    - *Configuration Choices:* Checks if `$json.verified` evaluates to `true`.
    - *Expressions:* `={{ $json.verified }}` (Operator: boolean true).
    - *Connections:* Input: `Check the code again`; Output True: `Verified lead`, Output False: `Show: wrong code`.
    - *Edge Cases/Failures:* Loose type validation enabled.
  - **Show: wrong code**
    - *Type & Role:* `n8n-nodes-base.form` (v1) — Terminal completion form displayed after two consecutive incorrect code entries.
    - *Configuration Choices:* Operation set to `completion`. Informs the user that the code was wrong twice or has expired.
    - *Expressions:* None.
    - *Connections:* Input: `Correct now?` (False branch); Output: None.
    - *Edge Cases/Failures:* Terminal node.

---

#### 2.5 Data Persistence & Welcome Engagement
Upon successful verification, this block consolidates lead data, stores or updates the record in Google Sheets, dispatches a personalized welcome message via iBlueText, and renders a final success page.

- **Nodes Involved:** 
  - `Verified lead`
  - `Save lead to Google Sheets`
  - `Send welcome text`
  - `Show: verified`

- **Node Details:**
  - **Verified lead**
    - *Type & Role:* `n8n-nodes-base.set` (v3.4) — Maps and restructures verified lead parameters for persistence.
    - *Configuration Choices:* Assigns fields for `name`, `phone`, `email`, `channel`, and `verified_at`.
    - *Expressions:* Pulls values from `Clean phone number` and evaluation nodes (`$json.verified_at || $now.toISO()`).
    - *Connections:* Input: `Code correct?` or `Correct now?`; Output: `Save lead to Google Sheets`.
    - *Edge Cases/Failures:* Missing upstream nodes could result in empty assignments.
  - **Save lead to Google Sheets**
    - *Type & Role:* `n8n-nodes-base.googleSheets` (v4.5) — Appends or updates the lead record in a designated spreadsheet.
    - *Configuration Choices:* Operation set to `appendOrUpdate`. Matching column configured as `phone` to prevent duplicates. Error handling set to `continueRegularOutput`.
    - *Expressions:* Auto-mapped input data schema.
    - *Connections:* Input: `Verified lead`; Output: `Send welcome text`.
    - *Edge Cases/Failures:* API rate limits, authentication expiry, or invalid sheet configurations; execution continues due to error settings.
  - **Send welcome text**
    - *Type & Role:* `n8n-nodes-base.httpRequest` (v4.2) — Sends a personalized welcome message to the verified lead via iBlueText.
    - *Configuration Choices:* POST method to `https://ibluetext.com/api/v1/send`. Sends JSON payload with recipient phone and formatted message body. Error handling set to `continueRegularOutput`. Uses HTTP Header Auth.
    - *Expressions:* `={{ JSON.stringify({ to: $('Verified lead').item.json.phone, body: $('Your settings').item.json.welcome_message.replaceAll('{first_name}', ($('Verified lead').item.json.name || '').split(' ')[0] || 'there') }) }}`
    - *Connections:* Input: `Save lead to Google Sheets`; Output: `Show: verified`.
    - *Edge Cases/Failures:* Messaging line restrictions or insufficient account credits; execution continues.
  - **Show: verified**
    - *Type & Role:* `n8n-nodes-base.form` (v1) — Terminal success completion form displayed to the user.
    - *Configuration Choices:* Operation set to `completion`. Displays confirmation title and thank-you message.
    - *Expressions:* None.
    - *Connections:* Input: `Send welcome text`; Output: None.
    - *Edge Cases/Failures:* Terminal node.

---

### 3. Summary Table

| Node Name | Node Type | Functional Role | Input Node(s) | Output Node(s) | Sticky Note |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Overview | n8n-nodes-base.stickyNote | Documentation & Setup Guide | None | None | Collect only real phone numbers: verify, save and welcome<br><br>**Who it's for:** anyone collecting phone numbers who keeps getting fake or mistyped ones (sign-ups, giveaways, quote requests, bookings).<br><br>**What it does:**<br>1. Page 1 of the form asks for a name, mobile number and (optionally) email.<br>2. iBlueText texts a 6-digit code to that number: iMessage on iPhones (it one-tap autofills), SMS on everything else.<br>3. Page 2 asks for the code. A wrong code gets **one more try** before the form gives up.<br>4. A verified lead is added to (or updated in) your **Google Sheet**, matched on phone number, so repeat sign-ups don't create duplicates.<br>5. The lead gets a **welcome text** from your iBlueText number that starts a conversation, and sees a thank-you page.<br><br>### Setup (about 10 minutes)<br>1. Create a free account at ibluetext.com. Your first 10 verifications are free, then 1 credit ($0.005) each. Under **Integrations → API keys** click **Generate new key**. To test without texting anyone, use a test key from **Sandbox** (starts with `sk-ibt-test-`): any number works and the code is always `000000`.<br>2. Create a **Header Auth** credential with Name `Authorization` and Value `Bearer YOUR_KEY`, and pick it in the four iBlueText nodes (**Send the code**, **Check the code**, **Check the code again**, **Send welcome text**).<br>3. Make a Google Sheet with the headers `name`, `phone`, `email`, `channel`, `verified_at`. Pick it in **Save lead to Google Sheets**.<br>4. Edit the welcome text in **Your settings**. Use `{first_name}` for their first name.<br>5. Activate the workflow and share the form link.<br><br>Codes go out from iBlueText's own numbers. The welcome text needs a sending line on your account (a free trial line works); if you don't want it, delete **Send welcome text**. |
| Phone number form | n8n-nodes-base.formTrigger | Collects lead name, mobile number, and email | None | Clean phone number | |
| Clean phone number | n8n-nodes-base.code | Normalizes phone input into international format | Phone number form | Your settings | |
| Send the code | n8n-nodes-base.httpRequest | Calls iBlueText to send verification SMS/iMessage | Your settings | Code form, Show: couldn't send | |
| Code form | n8n-nodes-base.form | Prompts user to enter the 6-digit verification code | Send the code | Check the code | |
| Check the code | n8n-nodes-base.httpRequest | Validates verification code against iBlueText API | Code form | Code correct? | |
| Code correct? | n8n-nodes-base.if | Branches based on initial verification success | Check the code | Verified lead, Code form: try again | |
| Verified lead | n8n-nodes-base.set | Formats payload for successful lead verification | Code correct?, Correct now? | Save lead to Google Sheets | |
| Show: verified | n8n-nodes-base.form | Displays final verification success page | Send welcome text | None | |
| Show: wrong code | n8n-nodes-base.form | Displays completion page after failed retries | Correct now? | None | |
| Show: couldn't send | n8n-nodes-base.form | Displays completion page when SMS dispatch fails | Send the code | None | |
| Good to know | n8n-nodes-base.stickyNote | Supplemental operational notes | None | None | ### Good to know<br>- Codes expire after 10 minutes. Two wrong codes end on **Show: wrong code**.<br>- **Show: couldn't send** appears when iBlueText rejects the number (not a real number, missing country code) or the account is out of credits.<br>- A Google Sheets or welcome-text problem never blocks the lead: they still see the thank-you page, and the verification is saved in iBlueText with proof of consent (**SMS Verify → Download contacts**).<br>- The welcome text asks a question and has no link. First texts that start a conversation get far more replies, and carriers trust them more.<br>- Change the default country in **Clean phone number**. |
| Your settings | n8n-nodes-base.set | Sets up the customizable welcome message text | Clean phone number | Send the code | |
| Code form: try again | n8n-nodes-base.form | Prompts user for a second and final code attempt | Code correct? | Check the code again | |
| Check the code again | n8n-nodes-base.httpRequest | Re-validates the retry verification code | Code form: try again | Correct now? | |
| Correct now? | n8n-nodes-base.if | Branches based on retry verification success | Check the code again | Verified lead, Show: wrong code | |
| Save lead to Google Sheets | n8n-nodes-base.googleSheets | Appends or updates lead record in Google Sheets | Verified lead | Send welcome text | |
| Send welcome text | n8n-nodes-base.httpRequest | Sends personalized welcome message via iBlueText | Save lead to Google Sheets | Show: verified | |

---

### 4. Reproducing the Workflow from Scratch

Follow these sequential steps to rebuild the workflow manually in n8n:

1. **Create the Entry Point:** Add a **Form Trigger** node named `Phone number form`. Configure form fields with required labels for `Name` and `Mobile number`, and an optional field for `Email`. Set the response mode to `lastNode`.
2. **Add Phone Normalization:** Create a **Code** node named `Clean phone number`. Connect `Phone number form` to it. Insert JavaScript to strip non-digit characters and prepend the default country code (`+1`).
3. **Configure Settings:** Add a **Set** node named `Your settings`. Connect `Clean phone number` to it. Create a string assignment variable named `welcome_message` containing your welcome text with the `{first_name}` placeholder. Include other fields.
4. **Trigger SMS Verification:** Add an **HTTP Request** node named `Send the code`. Connect `Your settings` to it. Set method to `POST`, URL to `https://ibluetext.com/api/v1/verify`, body type to JSON with expression `={{ JSON.stringify({ phone: $json.phone }) }}`, and configure HTTP Header Authentication (`Authorization: Bearer <your_key>`). Enable `Continue On Fail` (error output).
5. **Handle Send Failure:** Add a **Form** node named `Show: couldn't send`. Set its operation to `completion` with an error message instructing the user to check their mobile number and country code. Connect the error output of `Send the code` here.
6. **Create First Code Prompt:** Add a **Form** node named `Code form`. Connect the main output of `Send the code` to it. Set form title to "Enter your code" with a single required field for `Code`.
7. **Verify First Code:** Add an HTTP Request node named `Check the code`. Connect `Code form` to it. Set method to `POST`, URL to `https://ibluetext.com/api/v1/verify?action=check`, body to `={{ JSON.stringify({ id: $('Send the code').item.json.id, code: String($json.Code).trim() }) }}`, and configure HTTP Header Authentication. Set response option `Never Error` to true.
8. **Evaluate First Attempt:** Add an **If** node named `Code correct?`. Connect `Check the code` to it. Set condition to check if `={{ $json.verified }}` equals `true` (boolean).
9. **Prepare Verified Payload:** Add a **Set** node named `Verified lead`. Connect the `True` output of `Code correct?` to it. Assign fields: `name`, `phone`, `email`, `channel`, and `verified_at` (`={{ $json.verified_at || $now.toISO() }}`).
10. **Handle Retry Attempt:** Add a **Form** node named `Code form: try again`. Connect the `False` output of `Code correct?` to it. Set form title to "That code didn't match" with a single required field for `Code`.
11. **Re-check Retry Code:** Add an HTTP Request node named `Check the code again`. Connect `Code form: try again` to it. Configure identically to `Check the code` (POST to verification check endpoint using the same verification ID). Set response option `Never Error` to true.
12. **Evaluate Retry Attempt:** Add an **If** node named `Correct now?`. Connect `Check the code again` to it. Set condition to check if `={{ $json.verified }}` equals `true` (boolean). Route the `True` output to `Verified lead`.
13. **Handle Final Failure:** Add a **Form** node named `Show: wrong code`. Connect the `False` output of `Correct now?` to it. Set operation to `completion` indicating code failure after two attempts.
14. **Save Lead to Spreadsheet:** Add a **Google Sheets** node named `Save lead to Google Sheets`. Connect `Verified lead` to it. Set operation to `appendOrUpdate`, select your Document and Sheet, and configure `phone` as the matching column. Enable `Continue On Fail` (regular output).
15. **Send Welcome Message:** Add an HTTP Request node named `Send welcome text`. Connect `Save lead to Google Sheets` to it. Set method to `POST`, URL to `https://ibluetext.com/api/v1/send`, body to `={{ JSON.stringify({ to: $('Verified lead').item.json.phone, body: $('Your settings').item.json.welcome_message.replaceAll('{first_name}', ($('Verified lead').item.json.name || '').split(' ')[0] || 'there') }) }}`, and configure HTTP Header Authentication. Enable `Continue On Fail` (regular output).
16. **Finalize Success Flow:** Add a **Form** node named `Show: verified`. Connect `Send welcome text` to it. Set operation to `completion` with a success title and message confirming verification.

---

### 5. General Notes & Resources

| Note Content | Context or Link |
| :--- | :--- |
| iBlueText API Platform | [ibluetext.com](https://ibluetext.com) |
| API Authentication Requirement | Requires an n8n Header Auth credential using `Authorization: Bearer <your_key>` for all iBlueText requests. |
| Sandbox Testing | Use sandbox test keys starting with `sk-ibt-test-` to test without sending real SMS messages (codes will always evaluate as `000000`). |