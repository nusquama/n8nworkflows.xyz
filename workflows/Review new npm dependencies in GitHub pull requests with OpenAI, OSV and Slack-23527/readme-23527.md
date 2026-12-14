Review new npm dependencies in GitHub pull requests with OpenAI, OSV and Slack

https://n8nworkflows.xyz/workflows/review-new-npm-dependencies-in-github-pull-requests-with-openai--osv-and-slack-23527


# Review new npm dependencies in GitHub pull requests with OpenAI, OSV and Slack

### 1. Workflow Overview

This workflow automates the security review of newly added npm dependencies within GitHub pull requests. Its primary purpose is to protect software supply chains by detecting typosquatting, malware reports, high-severity vulnerabilities, and risky installation scripts before code is merged. The target use cases include development teams and security operations that need automated, AI-driven oversight of external dependencies introduced via PRs.

The logic is organized into the following functional blocks:
- **1.1 Input Reception & PR Filtering:** Triggers on GitHub pull request events, filters for relevant actions (opened, updated, reopened), and initializes global review settings.
- **1.2 Dependency Extraction & Filtering:** Fetches changed files from the GitHub API, isolates `package.json` diffs, parses added dependencies, removes duplicates, and filters out pre-approved trusted packages.
- **1.3 AI-Powered Package Review:** Employs an AI agent utilizing external tools (npm registry, install scripts, weekly downloads, OSV vulnerability database, and GitHub repository metadata) along with a structured output parser to evaluate each unverified package.
- **1.4 Reporting & Escalation:** Aggregates package verdicts, posts a summary table comment to the pull request, sets a commit status check, labels the PR, and sends alerts to a Slack channel if any package is blocked.
- **1.5 Error Handling:** Captures workflow execution failures and reports them to the security operations channel on Slack.

---

### 2. Block-by-Block Analysis

#### 2.1 Input Reception & PR Filtering
- **Overview:** Listens for GitHub pull request activity, filters out unsupported event types, and establishes baseline configuration settings and identifiers for subsequent processing steps.
- **Nodes Involved:** 
  - `When a Pull Request Changes`
  - `Only Opened or Updated PRs`
  - `Set Review Settings`
- **Node Details:**
  - **When a Pull Request Changes**
    - *Type and technical role:* `n8n-nodes-base.githubTrigger` (Trigger Node)
    - *Configuration choices:* Configured for `pull_request` events using predefined GitHub access token authentication.
    - *Key expressions or variables:* Owner and repository values point to target GitHub targets.
    - *Input/Output connections:* Input: None (Trigger); Output: `Only Opened or Updated PRs`.
    - *Edge cases / potential failure types:* Webhook delivery failures, invalid GitHub credentials, or missing repository permissions.
  - **Only Opened or Updated PRs**
    - *Type and technical role:* `n8n-nodes-base.filter` (Logic Node)
    - *Configuration choices:* Evaluates the PR action type.
    - *Key expressions or variables:* `={{ ["opened", "synchronize", "reopened"].includes($json.body?.action) }}`
    - *Input/Output connections:* Input: `When a Pull Request Changes`; Output: `Set Review Settings`.
    - *Edge cases / potential failure types:* Missing payload fields if webhook structure changes.
  - **Set Review Settings**
    - *Type and technical role:* `n8n-nodes-base.set` (Data Transformation Node)
    - *Configuration choices:* Manually assigns static settings (trusted package list, download thresholds, age constraints, block label) and dynamic PR properties.
    - *Key expressions or variables:* Extracts repository full name, pull request number, head SHA, URL, title, and author login from the webhook payload.
    - *Input/Output connections:* Input: `Only Opened or Updated PRs`; Output: `List Changed Files`.
    - *Edge cases / potential failure types:* Expression evaluation errors if webhook properties are undefined.

#### 2.2 Dependency Extraction & Filtering
- **Overview:** Queries the GitHub API for the list of modified files in the pull request, isolates modifications made to `package.json`, extracts newly added dependency entries, deduplicates them, and removes trusted packages.
- **Nodes Involved:**
  - `List Changed Files`
  - `Keep package.json Files`
  - `Read Added Dependencies`
  - `One Item per Dependency`
  - `Drop Repeats`
  - `Skip Trusted Packages`
- **Node Details:**
  - **List Changed Files**
    - *Type and technical role:* `n8n-nodes-base.httpRequest` (Action Node)
    - *Configuration choices:* Sends a GET request to the GitHub REST API (`/repos/{{ $json.repo }}/pulls/{{ $json.prNumber }}/files`) with automatic retry logic. Uses predefined `githubApi` credentials.
    - *Input/Output connections:* Input: `Set Review Settings`; Output: `Keep package.json Files`.
    - *Edge cases / potential failure types:* API rate limits, large pull requests exceeding page limits, or token permission errors.
  - **Keep package.json Files**
    - *Type and technical role:* `n8n-nodes-base.filter` (Logic Node)
    - *Configuration choices:* Filters file objects to retain only those whose filename matches `package.json` patterns and contain a valid git patch.
    - *Key expressions or variables:* `={{ /(^|\/)package\.json$/.test($json.filename ?? "") && !!$json.patch }}`
    - *Input/Output connections:* Input: `List Changed Files`; Output: `Read Added Dependencies`.
  - **Read Added Dependencies**
    - *Type and technical role:* `n8n-nodes-base.set` (Data Transformation Node)
    - *Configuration choices:* Parses unified diff patches to extract newly added dependencies (lines starting with `+` excluding metadata keys).
    - *Input/Output connections:* Input: `Keep package.json Files`; Output: `One Item per Dependency`.
  - **One Item per Dependency**
    - *Type and technical role:* `n8n-nodes-base.splitOut` (Data Transformation Node)
    - *Configuration choices:* Splits the array of newly added dependencies (`newDeps`) into individual execution items.
    - *Input/Output connections:* Input: `Read Added Dependencies`; Output: `Drop Repeats`.
  - **Drop Repeats**
    - *Type and technical role:* `n8n-nodes-base.removeDuplicates` (Data Transformation Node)
    - *Configuration choices:* Compares items based on the selected field (`name`) to remove duplicate package declarations.
    - *Input/Output connections:* Input: `One Item per Dependency`; Output: `Skip Trusted Packages`.
  - **Skip Trusted Packages**
    - *Type and technical role:* `n8n-nodes-base.filter` (Logic Node)
    - *Configuration choices:* Excludes packages present in the comma-separated `trustedPackages` configuration string.
    - *Key expressions or variables:* `={{ !$("Set Review Settings").first().json.trustedPackages.split(",").map(p => p.trim()).includes($json.name) }}`
    - *Input/Output connections:* Input: `Drop Repeats`; Output: `Review the Dependency`.

#### 2.3 AI-Powered Package Review
- **Overview:** Leverages an LLM agent equipped with specific tools to query registry data, install scripts, download statistics, OSV vulnerabilities, and GitHub repository metrics, concluding with a structured risk verdict.
- **Nodes Involved:**
  - `Review the Dependency`
  - `Reviewer Model`
  - `npm Package Info`
  - `npm Install Scripts`
  - `npm Weekly Downloads`
  - `Known Vulnerabilities`
  - `Source Repository`
  - `Think`
  - `Verdict Format`
- **Node Details:**
  - **Review the Dependency**
    - *Type and technical role:* `@n8n/n8n-nodes-langchain.agent` (AI Agent Node)
    - *Configuration choices:* Configured with batching rules (batch size 2, delay 1000ms), max iterations (10), and a comprehensive system message defining evaluation criteria (`block`, `review`, `ok`).
    - *Input/Output connections:* Inputs: Connected to Language Model, Output Parser, Tools (`Think`, `npm Package Info`, `npm Install Scripts`, `npm Weekly Downloads`, `Known Vulnerabilities`, `Source Repository`), and Main input from `Skip Trusted Packages`; Output: `Bundle Verdicts`.
    - *Edge cases / potential failure types:* Model timeouts, hallucinated metrics, or failure of underlying tools.
  - **Reviewer Model**
    - *Type and technical role:* `@n8n/n8n-nodes-langchain.lmChatOpenAi` (AI Model Node)
    - *Configuration choices:* Uses OpenAI chat model (`gpt-5-mini`) with medium reasoning effort.
    - *Input/Output connections:* Output connected to `Review the Dependency`.
  - **npm Package Info**
    - *Type and technical role:* `n8n-nodes-base.httpRequestTool` (AI Tool Node)
    - *Configuration choices:* Queries the public npm registry (`https://registry.npmjs.org/`) for metadata, creation timestamps, and maintainers.
    - *Input/Output connections:* Output connected as an AI tool to `Review the Dependency`.
  - **npm Install Scripts**
    - *Type and technical role:* `n8n-nodes-base.httpRequestTool` (AI Tool Node)
    - *Configuration choices:* Queries the npm registry for specific package versions to inspect preinstall, install, or postinstall scripts.
    - *Input/Output connections:* Output connected as an AI tool to `Review the Dependency`.
  - **npm Weekly Downloads**
    - *Type and technical role:* `n8n-nodes-base.httpRequestTool` (AI Tool Node)
    - *Configuration choices:* Queries download statistics from `https://api.npmjs.org/downloads/point/last-week/`.
    - *Input/Output connections:* Output connected as an AI tool to `Review the Dependency`.
  - **Known Vulnerabilities**
    - *Type and technical role:* `n8n-nodes-base.httpRequestTool` (AI Tool Node)
    - *Configuration choices:* Sends a POST request to the OSV query API (`https://api.osv.dev/v1/query`) to check for known security advisories and malware reports.
    - *Input/Output connections:* Output connected as an AI tool to `Review the Dependency`.
  - **Source Repository**
    - *Type and technical role:* `n8n-nodes-base.httpRequestTool` (AI Tool Node)
    - *Configuration choices:* Queries GitHub repository metrics (stars, archived status, push dates) using predefined GitHub API credentials.
    - *Input/Output connections:* Output connected as an AI tool to `Review the Dependency`.
  - **Think**
    - *Type and technical role:* `@n8n/n8n-nodes-langchain.toolThink` (AI Tool Node)
    - *Configuration choices:* Internal reasoning helper tool allowing the agent to list and weigh collected facts.
    - *Input/Output connections:* Output connected as an AI tool to `Review the Dependency`.
  - **Verdict Format**
    - *Type and technical role:* `@n8n/n8n-nodes-langchain.outputParserStructured` (AI Output Parser Node)
    - *Configuration choices:* Enforces a strict JSON schema requiring `name`, `verdict` (`block`, `review`, `ok`), `riskScore`, `lookalikeOf`, `ageDays`, `weeklyDownloads`, `installScript`, `knownIssues`, and `reasons`.
    - *Input/Output connections:* Output connected to `Review the Dependency`.

#### 2.4 Reporting & Escalation
- **Overview:** Collects individual package verdicts, formats them into a Markdown summary comment, publishes the comment and status check to GitHub, and triggers alerts if any package is blocked.
- **Nodes Involved:**
  - `Bundle Verdicts`
  - `Build the Review`
  - `Comment on the Pull Request`
  - `Set the Status Check`
  - `If Anything Was Blocked`
  - `Label the Pull Request`
  - `Alert the Security Channel`
- **Node Details:**
  - **Bundle Verdicts**
    - *Type and technical role:* `n8n-nodes-base.aggregate` (Data Transformation Node)
    - *Configuration choices:* Aggregates individual output verdicts into a single array (`verdicts`).
    - *Input/Output connections:* Input: `Review the Dependency`; Output: `Build the Review`.
  - **Build the Review**
    - *Type and technical role:* `n8n-nodes-base.set` (Data Transformation Node)
    - *Configuration choices:* Computes the worst-case verdict (`block`, `review`, or `ok`) and constructs a formatted Markdown table detailing package risks, ages, downloads, and justifications.
    - *Input/Output connections:* Input: `Bundle Verdicts`; Outputs: `Comment on the Pull Request` and `Set the Status Check`.
  - **Comment on the Pull Request**
    - *Type and technical role:* `n8n-nodes-base.httpRequest` (Action Node)
    - *Configuration choices:* Posts the Markdown review comment to GitHub PR issues API using predefined credentials. Configured to continue regular output on error.
    - *Input/Output connections:* Input: `Build the Review`; Output: None (Terminal branch).
  - **Set the Status Check**
    - *Type and technical role:* `n8n-nodes-base.httpRequest` (Action Node)
    - *Configuration choices:* Sets the commit status (`success` or `failure`) with context `dependency-check` on the PR head SHA. Configured to continue regular output on error.
    - *Input/Output connections:* Input: `Build the Review`; Output: `If Anything Was Blocked`.
  - **If Anything Was Blocked**
    - *Type and technical role:* `n8n-nodes-base.if` (Logic Node)
    - *Configuration choices:* Checks if the computed worst verdict equals `block`.
    - *Key expressions or variables:* `={{ $("Build the Review").item.json.worst }}`
    - *Input/Output connections:* Input: `Set the Status Check`; Output (True): `Label the Pull Request`.
  - **Label the Pull Request**
    - *Type and technical role:* `n8n-nodes-base.httpRequest` (Action Node)
    - *Configuration choices:* Applies the configured security review label to the pull request via the GitHub API. Configured to continue regular output on error.
    - *Input/Output connections:* Input: `If Anything Was Blocked`; Output: `Alert the Security Channel`.
  - **Alert the Security Channel**
    - *Type and technical role:* `n8n-nodes-base.slack` (Action Node)
    - *Configuration choices:* Posts a formatted Markdown notification to the `#security` Slack channel detailing blocked packages, risk scores, and reasons.
    - *Input/Output connections:* Input: `Label the Pull Request`; Output: None (Terminal node).

#### 2.5 Error Handling
- **Overview:** Catches unhandled workflow execution errors and notifies the security team via Slack.
- **Nodes Involved:**
  - `When This Workflow Fails`
  - `Alert Slack That the Check Failed`
- **Node Details:**
  - **When This Workflow Fails**
    - *Type and technical role:* `n8n-nodes-base.errorTrigger` (Trigger Node)
    - *Configuration choices:* Activates automatically when any node in the workflow encounters a fatal error.
    - *Input/Output connections:* Input: None (Trigger); Output: `Alert Slack That the Check Failed`.
  - **Alert Slack That the Check Failed**
    - *Type and technical role:* `n8n-nodes-base.slack` (Action Node)
    - *Configuration choices:* Sends an alert message to the `#security` channel containing the failing node name, error message, and direct execution link.
    - *Input/Output connections:* Input: `When This Workflow Fails`; Output: None (Terminal node).

---

### 3. Summary Table

| Node Name | Node Type | Functional Role | Input Node(s) | Output Node(s) | Sticky Note |
| :--- | :--- | :--- | :--- | :--- | :--- |
| When a Pull Request Changes | n8n-nodes-base.githubTrigger | Webhook trigger for GitHub pull requests | None | Only Opened or Updated PRs | ## Review new npm dependencies in GitHub pull requests with an AI agent, OSV and Slack<br><br>**Who it is for:** teams where anyone can add a package in a PR, and nobody checks whether `lodahs` is really `lodash`.<br><br>### How it works<br>1. A GitHub trigger fires when a PR is opened or updated. The changed `package.json` diffs are read and every added dependency is pulled out with plain expressions.<br>2. Trusted packages are skipped. For each new one, an AI agent calls five APIs: npm registry, npm install scripts, npm downloads, OSV (vulnerabilities and malware reports) and GitHub (source repo).<br>3. It returns block, review or ok with a risk score, a lookalike name if there is one, and the reasons.<br>4. One table comment lands on the PR and a `dependency-check` status is set, so branch protection can stop a merge.<br>5. If anything is blocked, the PR gets a label and the security channel gets the details.<br><br>### Setup steps<br>- [ ] Add a GitHub credential (repo scope) and set the owner and repository in the trigger<br>- [ ] Add OpenAI and Slack credentials and pick the channel<br>- [ ] Edit the trusted list and limits in **Set Review Settings**<br>- [ ] Optional: require the `dependency-check` status in your branch protection rules<br><br>### Customization<br>Add more lookalike rules to the agent prompt, or send review verdicts to a Jira queue instead of only the PR. |
| Only Opened or Updated PRs | n8n-nodes-base.filter | Filters out irrelevant PR actions | When a Pull Request Changes | Set Review Settings | ## 1 · Find added dependencies<br>Only package.json diffs. Each added name and version becomes one item; repeats and trusted packages drop out. |
| Set Review Settings | n8n-nodes-base.set | Assigns global thresholds and PR metadata | Only Opened or Updated PRs | List Changed Files | ## 1 · Find added dependencies<br>Only package.json diffs. Each added name and version becomes one item; repeats and trusted packages drop out. |
| List Changed Files | n8n-nodes-base.httpRequest | Fetches PR file modifications from GitHub API | Set Review Settings | Keep package.json Files | ## 1 · Find added dependencies<br>Only package.json diffs. Each added name and version becomes one item; repeats and trusted packages drop out. |
| Keep package.json Files | n8n-nodes-base.filter | Retains only package.json diff modifications | List Changed Files | Read Added Dependencies | ## 1 · Find added dependencies<br>Only package.json diffs. Each added name and version becomes one item; repeats and trusted packages drop out. |
| Read Added Dependencies | n8n-nodes-base.set | Parses diff patches for added dependencies | Keep package.json Files | One Item per Dependency | ## 1 · Find added dependencies<br>Only package.json diffs. Each added name and version becomes one item; repeats and trusted packages drop out. |
| One Item per Dependency | n8n-nodes-base.splitOut | Splits dependency arrays into individual items | Read Added Dependencies | Drop Repeats | ## 1 · Find added dependencies<br>Only package.json diffs. Each added name and version becomes one item; repeats and trusted packages drop out. |
| Drop Repeats | n8n-nodes-base.removeDuplicates | Removes duplicate package entries | One Item per Dependency | Skip Trusted Packages | ## 1 · Find added dependencies<br>Only package.json diffs. Each added name and version becomes one item; repeats and trusted packages drop out. |
| Skip Trusted Packages | n8n-nodes-base.filter | Filters out pre-approved trusted packages | Drop Repeats | Review the Dependency | ## 1 · Find added dependencies<br>Only package.json diffs. Each added name and version becomes one item; repeats and trusted packages drop out. |
| Review the Dependency | @n8n/n8n-nodes-langchain.agent | AI agent reviewing package security risks | Skip Trusted Packages, Reviewer Model, npm Package Info, npm Install Scripts, npm Weekly Downloads, Known Vulnerabilities, Source Repository, Think, Verdict Format | Bundle Verdicts | ## 2 · AI agent checks each package<br>npm registry, install scripts, downloads, OSV and the GitHub repo, then a verdict with reasons. |
| Reviewer Model | @n8n/n8n-nodes-langchain.lmChatOpenAi | Provides LLM backend for the agent | None | Review the Dependency | ## 2 · AI agent checks each package<br>npm registry, install scripts, downloads, OSV and the GitHub repo, then a verdict with reasons. |
| npm Package Info | n8n-nodes-base.httpRequestTool | Tool querying npm registry metadata | None | Review the Dependency | ## 2 · AI agent checks each package<br>npm registry, install scripts, downloads, OSV and the GitHub repo, then a verdict with reasons. |
| npm Install Scripts | n8n-nodes-base.httpRequestTool | Tool checking version-specific install scripts | None | Review the Dependency | ## 2 · AI agent checks each package<br>npm registry, install scripts, downloads, OSV and the GitHub repo, then a verdict with reasons. |
| npm Weekly Downloads | n8n-nodes-base.httpRequestTool | Tool retrieving weekly download stats | None | Review the Dependency | ## 2 · AI agent checks each package<br>npm registry, install scripts, downloads, OSV and the GitHub repo, then a verdict with reasons. |
| Known Vulnerabilities | n8n-nodes-base.httpRequestTool | Tool querying OSV for vulnerabilities | None | Review the Dependency | ## 2 · AI agent checks each package<br>npm registry, install scripts, downloads, OSV and the GitHub repo, then a verdict with reasons. |
| Source Repository | n8n-nodes-base.httpRequestTool | Tool fetching GitHub repository metadata | None | Review the Dependency | ## 2 · AI agent checks each package<br>npm registry, install scripts, downloads, OSV and the GitHub repo, then a verdict with reasons. |
| Think | @n8n/n8n-nodes-langchain.toolThink | Reasoning tool for the AI agent | None | Review the Dependency | ## 2 · AI agent checks each package<br>npm registry, install scripts, downloads, OSV and the GitHub repo, then a verdict with reasons. |
| Verdict Format | @n8n/n8n-nodes-langchain.outputParserStructured | Enforces structured JSON output schema | None | Review the Dependency | ## 2 · AI agent checks each package<br>npm registry, install scripts, downloads, OSV and the GitHub repo, then a verdict with reasons. |
| Bundle Verdicts | n8n-nodes-base.aggregate | Aggregates individual package verdicts | Review the Dependency | Build the Review | ## 3 · Report on the PR<br>One table comment and a dependency-check status that branch protection can require. |
| Build the Review | n8n-nodes-base.set | Formats verdicts into Markdown table and worst-case flag | Bundle Verdicts | Comment on the Pull Request, Set the Status Check | ## 3 · Report on the PR<br>One table comment and a dependency-check status that branch protection can require. |
| Comment on the Pull Request | n8n-nodes-base.httpRequest | Posts review comment to GitHub PR | Build the Review | None | ## 3 · Report on the PR<br>One table comment and a dependency-check status that branch protection can require. |
| Set the Status Check | n8n-nodes-base.httpRequest | Sets commit status on PR head SHA | Build the Review | If Anything Was Blocked | ## 3 · Report on the PR<br>One table comment and a dependency-check status that branch protection can require. |
| If Anything Was Blocked | n8n-nodes-base.if | Branches if any package received a block verdict | Set the Status Check | Label the Pull Request | ## 4 · Escalate blocks<br>Label the PR and post the blocked packages to the security channel. |
| Label the Pull Request | n8n-nodes-base.httpRequest | Applies security review label to PR | If Anything Was Blocked | Alert the Security Channel | ## 4 · Escalate blocks<br>Label the PR and post the blocked packages to the security channel. |
| Alert the Security Channel | n8n-nodes-base.slack | Posts security alert to Slack channel | Label the Pull Request | None | ## 4 · Escalate blocks<br>Label the PR and post the blocked packages to the security channel. |
| When This Workflow Fails | n8n-nodes-base.errorTrigger | Triggers on workflow execution failure | None | Alert Slack That the Check Failed | ## 5 · Failure alert<br>If the check breaks, the security channel knows a PR went unreviewed. |
| Alert Slack That the Check Failed | n8n-nodes-base.slack | Sends failure notification to Slack | When This Workflow Fails | None | ## 5 · Failure alert<br>If the check breaks, the security channel knows a PR went unreviewed. |
| Sticky Note | n8n-nodes-base.stickyNote | Workflow documentation note | None | None | ## Review new npm dependencies in GitHub pull requests with an AI agent, OSV and Slack<br><br>**Who it is for:** teams where anyone can add a package in a PR, and nobody checks whether `lodahs` is really `lodash`.<br><br>### How it works<br>1. A GitHub trigger fires when a PR is opened or updated. The changed `package.json` diffs are read and every added dependency is pulled out with plain expressions.<br>2. Trusted packages are skipped. For each new one, an AI agent calls five APIs: npm registry, npm install scripts, npm downloads, OSV (vulnerabilities and malware reports) and GitHub (source repo).<br>3. It returns block, review or ok with a risk score, a lookalike name if there is one, and the reasons.<br>4. One table comment lands on the PR and a `dependency-check` status is set, so branch protection can stop a merge.<br>5. If anything is blocked, the PR gets a label and the security channel gets the details.<br><br>### Setup steps<br>- [ ] Add a GitHub credential (repo scope) and set the owner and repository in the trigger<br>- [ ] Add OpenAI and Slack credentials and pick the channel<br>- [ ] Edit the trusted list and limits in **Set Review Settings**<br>- [ ] Optional: require the `dependency-check` status in your branch protection rules<br><br>### Customization<br>Add more lookalike rules to the agent prompt, or send review verdicts to a Jira queue instead of only the PR. |
| Sticky Note1 | n8n-nodes-base.stickyNote | Block 1 documentation note | None | None | ## 1 · Find added dependencies<br>Only package.json diffs. Each added name and version becomes one item; repeats and trusted packages drop out. |
| Sticky Note2 | n8n-nodes-base.stickyNote | Block 2 documentation note | None | None | ## 2 · AI agent checks each package<br>npm registry, install scripts, downloads, OSV and the GitHub repo, then a verdict with reasons. |
| Sticky Note3 | n8n-nodes-base.stickyNote | Block 3 documentation note | None | None | ## 3 · Report on the PR<br>One table comment and a dependency-check status that branch protection can require. |
| Sticky Note4 | n8n-nodes-base.stickyNote | Block 4 documentation note | None | None | ## 4 · Escalate blocks<br>Label the PR and post the blocked packages to the security channel. |
| Sticky Note5 | n8n-nodes-base.stickyNote | Block 5 documentation note | None | None | ## 5 · Failure alert<br>If the check breaks, the security channel knows a PR went unreviewed. |
| Sticky Note6 | n8n-nodes-base.stickyNote | Security disclaimer note | None | None | **Nothing is installed or run.** The agent only reads metadata from public APIs. Treat a block as a signal to look, not proof of malware. |

---

### 4. Reproducing the Workflow from Scratch

1. **Create Trigger Node:** Add a **GitHub Trigger** node (`When a Pull Request Changes`). Set authentication to access token, event to `pull_request`, and configure target owner and repository.
2. **Add PR Filter:** Create a **Filter** node (`Only Opened or Updated PRs`). Configure condition to check if payload action is included in `["opened", "synchronize", "reopened"]`. Connect output of Step 1 to this node.
3. **Configure Settings:** Create a **Set** node (`Set Review Settings`). Assign manual fields for `trustedPackages`, `minWeeklyDownloads`, `minAgeDays`, `blockLabel`, and extract dynamic properties (`repo`, `prNumber`, `headSha`, `prUrl`, `prTitle`, `author`) from the webhook payload. Connect Step 2.
4. **Fetch PR Files:** Create an **HTTP Request** node (`List Changed Files`). Configure method as `GET`, URL to `https://api.github.com/repos/{{ $json.repo }}/pulls/{{ $json.prNumber }}/files?per_page=100`, and use predefined GitHub API credentials. Connect Step 3.
5. **Filter package.json:** Create a **Filter** node (`Keep package.json Files`). Set condition to verify filename matches `package.json` and `patch` exists. Connect Step 4.
6. **Extract Dependencies:** Create a **Set** node (`Read Added Dependencies`). Assign an expression to parse added dependency lines from the git patch. Connect Step 5.
7. **Split Dependencies:** Create a **Split Out** node (`One Item per Dependency`). Set `fieldToSplitOut` to `newDeps`. Connect Step 6.
8. **Deduplicate:** Create a **Remove Duplicates** node (`Drop Repeats`). Set comparison to selected fields and `fieldsToCompare` to `name`. Connect Step 7.
9. **Skip Trusted Packages:** Create a **Filter** node (`Skip Trusted Packages`). Exclude packages matching the trusted packages list from Step 3. Connect Step 8.
10. **Set Up AI Agent Sub-graph:**
    - Create an **AI Agent** node (`Review the Dependency`). Set batch size to 2, delay to 1000ms, and configure system instructions for supply-chain risk review.
    - Create an **OpenAI Chat Model** node (`Reviewer Model`). Set model to `gpt-5-mini` and connect its output to the AI Agent model input.
    - Create a structured **Output Parser** node (`Verdict Format`). Configure the JSON schema with required fields (`name`, `verdict`, `riskScore`, `lookalikeOf`, `ageDays`, `weeklyDownloads`, `installScript`, `knownIssues`, `reasons`) and connect it to the AI Agent parser input.
    - Create a **Think** tool node (`Think`) and connect it as an AI tool input.
    - Create five **HTTP Request Tool** nodes (`npm Package Info`, `npm Install Scripts`, `npm Weekly Downloads`, `Known Vulnerabilities`, `Source Repository`) targeting respective public registry and API endpoints (npm registry, npm downloads API, OSV query API, GitHub API). Connect each tool as an AI tool input to the AI Agent.
    - Connect Step 9 main output to the AI Agent main input.
11. **Aggregate Verdicts:** Create an **Aggregate** node (`Bundle Verdicts`). Set aggregation mode to aggregate individual fields (`output` -> `verdicts`). Connect the AI Agent output.
12. **Build Review Summary:** Create a **Set** node (`Build the Review`). Assign expressions to compute the worst verdict (`block`, `review`, `ok`) and format the Markdown table. Connect Step 11.
13. **Post GitHub Comment:** Create an **HTTP Request** node (`Comment on the Pull Request`). Configure `POST` method to `https://api.github.com/repos/{{ $("Set Review Settings").first().json.repo }}/issues/{{ $("Set Review Settings").first().json.prNumber }}/comments`, sending JSON body with `body`. Enable error continuation. Connect Step 12.
14. **Set GitHub Status Check:** Create an **HTTP Request** node (`Set the Status Check`). Configure `POST` method to `https://api.github.com/repos/{{ $("Set Review Settings").first().json.repo }}/statuses/{{ $("Set Review Settings").first().json.headSha }}`, sending JSON with state (`success`/`failure`), context (`dependency-check`), and description. Enable error continuation. Connect Step 12.
15. **Check for Blocks:** Create an **If** node (`If Anything Was Blocked`). Set condition to check if `$("Build the Review").item.json.worst` equals `block`. Connect Step 14.
16. **Apply PR Label:** Create an **HTTP Request** node (`Label the Pull Request`). Configure `POST` method to `https://api.github.com/repos/{{ $("Set Review Settings").first().json.repo }}/issues/{{ $("Set Review Settings").first().json.prNumber }}/labels`, sending JSON body with `blockLabel`. Enable error continuation. Connect Step 15 True output.
17. **Alert Security via Slack (Block):** Create a **Slack** node (`Alert the Security Channel`). Set resource to `message`, operation to `post`, channel to `#security`, and provide the alert message text. Connect Step 16.
18. **Configure Error Trigger:** 
    - Create an **Error Trigger** node (`When This Workflow Fails`).
    - Create a **Slack** node (`Alert Slack That the Check Failed`). Set channel to `#security`, operation to `post`, and configure text using execution error properties and execution URL. Connect Error Trigger to this Slack node.

---

### 5. General Notes & Resources

| Note Content | Context or Link |
| :--- | :--- |
| Security Disclaimer: Nothing is installed or run. The agent only reads metadata from public APIs. Treat a block as a signal to look, not proof of malware. | General Workflow Design |
| Target Audience: Teams where anyone can add a package in a PR, and nobody checks whether lookalike packages (e.g., `lodahs` vs `lodash`) are introduced. | Target Use Cases |