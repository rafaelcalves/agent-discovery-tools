---
name: describe-architecture
description: Generate AGENTS.md and ARCHITECTURE.md for a microservice by gathering context from code, Confluence, Jira, and user input. Use when the user says "describe architecture", "document microservice", "generate AGENTS.md", "generate ARCHITECTURE.md", or wants to create architecture documentation for a service. Do NOT use for code changes, bug fixes, or non-documentation tasks.
---

# Describe Architecture

Generate AGENTS.md and ARCHITECTURE.md for a microservice by gathering context from code, Confluence, Jira, and user input.

## Important Guidelines

- **Always use AskUserQuestion tool** when asking the user anything
- **Write concise documentation** — Must be scannable by AI agents without bloating context windows.
- **Offer suggestions** — Present options the user can confirm, choose between, or correct.
- **Follow templates** — Fill `${}` variables in the embedded AGENTS.md template and ARCHITECTURE.md structure.
- **One repo at a time** — Each run targets a single microservice directory.

---

## Process

### Step 1: Select Target Repository

Check if the user specified a repository when running this command. If they did, skip to Step 2.

If no repository was specified:

1. List directories in the workspace root
2. Identify microservice directories (contain `pom.xml` and `src/`)
3. Use AskUserQuestion to present them:

```
Which microservice should I document?

1. order-service
2. payment-gateway
3. inventory-sync
...

Pick one (name or number):
```

Wait for user response before proceeding.

### Step 2: Gather Context Sources (loop)

If the directory already contains and AGENTS.md with context sources, use it as base and skip to "Step 2a" question listing the full indexed list of context sources found in the existent AGENTS.md.

This step loops until the user says "proceed". Each iteration lets the user add one or more references. After each addition, display the full indexed list so they can review, edit, or remove entries.

**First iteration — present source types:**

Use AskUserQuestion:

```
I'll generate AGENTS.md and ARCHITECTURE.md for ${repository_name}.

To produce accurate documentation, I can pull context from multiple sources. Add as many as you need — I'll keep asking until you say "proceed".

What would you like to add?

1. **Confluence pages** — Provide URLs or search terms for architecture/design docs
2. **Jira epic/tickets** — Provide epic key or ticket IDs that describe the service scope
3. **Open description** — Describe the service purpose, integrations, and patterns in your own words
4. **Existing files** — Point me to specific files (local or remote) with relevant context
5. **Proceed** — I have enough context, move on (codebase analysis always runs automatically)

Pick a type and provide the reference:
```

Wait for user response.

### Step 2a: After each addition — display indexed list and loop:

Maintain a numbered list of all gathered references. After each addition, use AskUserQuestion to show the current state:

```
Gathered references for ${repository_name}:

  [1] Confluence — https://mycompany.atlassian.net/wiki/spaces/PROJ/pages/123456
  [2] Jira — PROJ-1234 (epic)
  [3] Description — "Service handles order processing and fulfillment..."
  [4] File — docs/design-notes.md

What next?

- **Add more** — Pick a type (Confluence / Jira / Description / File) and provide the reference
- **Edit [N]** — Replace reference N with a new value (e.g., "edit 3 = new description text")
- **Remove [N]** — Remove reference N from the list
- **Proceed** — Done gathering, move on to analysis
```

**Loop rules:**
- Keep looping until the user says "proceed" (or equivalent: "done", "continue", "go", "next")
- Re-display the full indexed list after every add/edit/remove
- Codebase analysis (pom.xml, catalog-info.yaml, package structure, etc.) always runs automatically — do not list it as a gathered reference; mention it as a note below the list
- If the user proceeds with zero references, that's fine — codebase analysis alone is sufficient

### Step 3: Analyze Codebase (always runs)

Scan the target repository automatically:

1. **pom.xml** — Extract: Java version, Spring Boot version, key dependencies, Maven profiles
2. **catalog-info.yaml** — Extract: service name, owner, lifecycle, tags, links (Splunk, SonarQube), annotations
3. **README.md** — Extract: existing description, setup instructions, deployment notes
4. **Package structure** (`src/main/java/`) — Identify domain packages, main application class
5. **Configuration** (`src/main/resources/`) — Identify profiles, messaging config, external integrations
6. **Test structure** (`src/test/`) — Identify test frameworks, test patterns
7. **Infrastructure** (`k8s/`, `infra/`) — Identify deployment patterns, environment configs
8. **OpenAPI spec** (`openapi.json`) — Extract API endpoints and their purpose

Summarize findings internally — do not present raw analysis to the user yet.

### Step 4: Fetch External Context (if requested)

For each external source the user provided in Step 2:

**Confluence pages:**
- Use the confluence-assistant skill to fetch page content
- Extract architecture decisions, integration diagrams, data flows, domain descriptions

**Jira epic/tickets:**
- Use the jira-assistant skill to fetch issue details
- Extract service scope, acceptance criteria, integration requirements

**Files:**
- Read the provided file paths or fetch URLs
- Extract relevant architectural information

Merge all gathered context into a unified understanding of the service.

### Step 5: Gather Project-Level AGENTS.md Info

The AGENTS.md template has project-level sections that need user input. Ask for each section using AskUserQuestion. Pre-fill values from the root `AGENTS.md` if it exists, from references given in step 2 or from codebase analysis (e.g., GitHub slug from catalog-info.yaml).

**5a. Ask for Jira configuration:**

```
AGENTS.md needs Jira project details for ${repository_name}.

Please provide or confirm:

- **Project Key** (e.g., PROJ): 
- **Cloud ID** (UUID): 
- **Jira URL** (e.g., https://mycompany.atlassian.net/): 
- **Project Name** (e.g., My Project): 
- **Board URL**: 
- **Project Timeline URL**: 

Or type "skip" to omit this section, or "same" to reuse the values from the root AGENTS.md.
```

Wait for response.

**5b. Ask for Confluence references:**

```
Confluence references for ${repository_name}:

Provide key Confluence page URLs (architecture, design, runbooks, etc.) as a list.
These will appear in the "Main Confluence References" section.

Example:
- Architecture: https://mycompany.atlassian.net/wiki/spaces/PROJ/pages/123456
- Runbook: https://mycompany.atlassian.net/wiki/spaces/PROJ/pages/789012

Or type "skip" to omit, or "same" to reuse root AGENTS.md values.
```

Wait for response.

**5c. Ask for GitHub Space / additional links:**

```
GitHub Space or additional links for ${repository_name}:

- **GitHub Space URL** (e.g., https://github.com/copilot/spaces/my-org/7): 
- Any other links to include?

Or type "skip" to omit, or "same" to reuse root AGENTS.md values.
```

Wait for response.

**5d. Draft & confirm template variables:**

Based on all gathered context (codebase analysis + external sources + project info), propose values. Use AskUserQuestion:

```
Here are the proposed values for ${repository_name}:

| Variable | Value |
|---|---|
| repository_name | order-service |
| project_description | Handles order processing and fulfillment. Exposes REST APIs for order creation, status tracking, and inventory reservation. |

Project config:
- **Jira:** PROJ / https://mycompany.atlassian.net/ / ...
- **Confluence refs:** Architecture (page 123456), Runbook (page 789012)
- **GitHub Space:** https://github.com/copilot/spaces/my-org/7

Additional context I gathered:
- **Tech stack:** Java 21, Spring Boot 3.x, messaging, external API clients
- **Key integrations:** payment gateway, message broker (pub/sub), ...
- **API surface:** POST /orders, GET /orders/{id}, GET /health, ...
- **Deployment:** Kubernetes, accessed via CDN/load balancer

Adjust any values? (confirm / edit: [field] = [new value])
```

Wait for confirmation before proceeding.

### Step 6: Generate AGENTS.md

Generate the service-specific `.agents/AGENTS.md` using the embedded template below. Replace all `${}` variables with confirmed values from Step 5. Omit sections the user skipped.

**AGENTS.md template:**

```markdown
# Welcome to ${project_name} - ${repository_name}

# Jira Configuration

- **Project Key:** ${jira_project_key}
- **Cloud ID:** ${jira_cloud_id}
- **URL:** ${jira_url}
- **Project Name:** ${jira_project_name}
- **Board URL:** ${jira_board_url}
- **Project Timeline:** ${jira_timeline_url}

# Main Confluence References

${confluence_references}

# Github Space

${github_space_links}

---

## Overview

${project_description}

These instructions guide AI assistants to generate correct, secure, and idiomatic changes for this project.

## Output preferences (how to respond)

- Default to code-first answers with minimal prose; include imports and file paths to edit.
- Add needed imports diff to code suggestions.
- No emojis.
- Provide small, focused diffs; avoid project-wide refactors unless asked.
- Add or update tests when adding behavior.
- Always run `mvn spotless apply` after any change on java code.

---

**Reference**:

- [architecture.md](https://architecture.md/)
- [agents.md](https://agents.md/)
- [dot-agents.com](https://dot-agents.com/)
```

**Variable resolution:**
- `${confluence_references}` — Render as markdown list: `- **Label:** URL` for each Confluence page provided in Step 5b
- `${github_space_links}` — Render as markdown list: `- **Label:** URL` for each link provided in Step 5c
- All other `${}` variables — Direct substitution from Step 5 confirmed values

Draft the filled content and use AskUserQuestion to confirm:

```
Here's the draft AGENTS.md for ${repository_name}:

---
[full content]
---

Create this file at ${repository_name}/.agents/AGENTS.md? (yes / edit: [changes] / skip)
```

Create the file only after confirmation.

### Step 7: Generate ARCHITECTURE.md

Generate an `.agents/memories/ARCHITECTURE.md` covering these sections (omit sections with no data):

```markdown
# ${repository_name} Architecture

## Overview
Brief description of what the service does and its role in the system.

## Tech Stack
- Java version, Spring Boot version
- Key frameworks and libraries
- Build tool and profiles

## Package Structure
High-level package layout with one-line descriptions. Do not go file specific. Summarize the packages based on the files in it.

## API Surface
Summary of exposed endpoints (from OpenAPI or code scan).

## Integrations
External systems this service communicates with (messaging, APIs, databases).

## Data Flow
How data enters, is processed, and exits the service. Do it in a mermaid diagram.

## Configuration
Key configuration properties and profiles.

## Deployment
Kubernetes, infrastructure, environments.

## Testing
Test frameworks, patterns, and how to run tests.

## Observability
Logging, monitoring, health checks (Splunk, SonarQube links from catalog-info).
```

Draft the content and use AskUserQuestion to confirm:

```
Here's the draft ARCHITECTURE.md for ${repository_name}:

---
[full content]
---

Create this file at ${repository_name}/.agents/memories/ARCHITECTURE.md? (yes / edit: [changes] / skip)
```

Create the file only after confirmation.

### Step 8: Final Check

After creating both files:

- Verify both files were created successfully
- Summarize what was generated:

```
Done. Created for ${repository_name}:
- AGENTS.md — Service-specific agent instructions with filled template variables
- ARCHITECTURE.md — Architecture documentation with [N] sections

Next steps:
- Run this command again for another microservice
- Review and commit the generated files
```

---

## Template Reference

Variables use `${variable_name}` syntax. The AGENTS.md template is embedded in Step 6 above.

| Variable | Source | Description |
|---|---|---|
| `repository_name` | Directory name / catalog-info.yaml | Name of the microservice |
| `project_description` | User input / Confluence / README | One-paragraph service description |
| `jira_project_key` | User input (Step 5a) | Jira project key (e.g., PROJ) |
| `jira_cloud_id` | User input (Step 5a) | Atlassian Cloud ID (UUID) |
| `jira_url` | User input (Step 5a) | Jira instance URL |
| `jira_project_name` | User input (Step 5a) | Jira project display name |
| `jira_board_url` | User input (Step 5a) | Jira board URL |
| `jira_timeline_url` | User input (Step 5a) | Jira project timeline URL |
| `confluence_references` | User input (Step 5b) | Markdown list of Confluence page links |
| `github_space_links` | User input (Step 5c) | Markdown list of GitHub Space / other links |
