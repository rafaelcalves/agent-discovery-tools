---
name: unify-standards
description: Scan all .agents/rules/standards across every subdirectory in the repository, analyze and score each rule, group similar rules across projects, and merge them into unified standards at the root .agents/rules/standards/. Use when the user says "unify standards", "merge rules", "consolidate standards", "harmonize rules", or wants to deduplicate and promote local rules to shared ones. Do NOT use for discovering new standards (use discover-standards), architecture docs, code changes, or bug fixes.
---

# Unify Standards

Consolidate per-project standards into shared, repository-wide rules.

## Important Guidelines

- **Always use AskUserQuestion tool** when asking the user anything
- **Write concise standards** — Use minimal words. Standards must be scannable by AI agents without bloating context windows.
- **Use subagents for parallel work** — Summarizing per-directory rules and evaluating groups must happen via subagents.
- **Preserve provenance** — Every unified rule must cite which projects and files it came from.
- **Do not modify or delete per-project rules** — Only create new unified rules at the root level.

## Process

### Step 1: Discover All Rule Directories

1. Search the workspace for every path matching `**/.agents/rules/standards/` that contains at least one `.md` file.
2. Exclude the root `.agents/rules/standards/` directory itself (that is the output location).
3. Collect the list of directories found. Example:

```
project-alpha/.agents/rules/standards/
project-beta/.agents/rules/standards/
project-gamma/.agents/rules/standards/
project-delta/.agents/rules/standards/
```

4. If zero directories are found, inform the user and stop:

```
No per-project standards found under .agents/rules/standards/ in any subdirectory.
Run the "discover-standards" skill on individual projects first.
```

5. Present the discovered directories to the user:

```
I found standards in N project directories:

1. project-alpha (7 rules)
2. project-beta (6 rules)
3. project-gamma (7 rules)
4. project-delta (3 rules)

Proceeding to analyze all rules. This will use parallel subagents.
Continue? (yes / exclude: [directory] / cancel)
```

Wait for user confirmation before proceeding.

### Step 2: Summarize Rules per Directory (Parallel Subagents)

For **each** discovered directory, launch a **read-only subagent** in parallel. Each subagent receives this prompt:

```
You are a read-only research agent. Do NOT write any files.

Analyze ALL rule files under: {directory_path}

For each .md file found:
1. Read the full content
2. Also read the index.yml in the same standards/ folder for descriptions

Return a JSON array where each element has:
- "file": relative path from repository root (e.g. "project-alpha/.agents/rules/standards/api/some-pattern.md")
- "title": the H1 title from the file
- "description": one-sentence summary of what the rule prescribes
- "category": the subfolder name (api, domain, testing, global, event, config, architecture)
- "domain": the broader concern (e.g. "Logging", "Error Handling", "Immutability", "Testing Infrastructure", "API Integration", "Configuration", "Architecture Patterns")
- "importance": a score from 1-10 based on these three factors (explain the reasoning briefly):
    a) **Usage rate** — How many projects likely follow this pattern (based on the specificity vs generality of the rule). More used = higher score.
    b) **Simplicity** — How easy is the rule to understand and apply. Simpler = higher score.
    c) **Distinctiveness** — How much does it stand out from generic best practices you'd find in any textbook. More distinctive/tribal = higher score.
- "importance_reasoning": one sentence explaining the score

Return ONLY the JSON array, no other text.
```

Collect all subagent responses and merge them into a single flat list of rule summaries.

### Step 3: Present the Summary Table

Present all summaries to the user in a markdown table sorted by domain then by importance descending:

```
## Rule Inventory (N rules across M projects)

| # | Title | Domain | Category | Project | Importance | Reasoning |
|---|-------|--------|----------|---------|------------|-----------|
| 1 | Structured Logging | Logging | api | project-alpha | 9 | ... |
| 2 | Structured Logging | Logging | global | project-beta | 9 | ... |
| 3 | Structured Logging | Logging | domain | project-gamma | 8 | ... |
| ... | ... | ... | ... | ... | ... | ... |
```

No user action needed here — proceed directly to Step 4.

### Step 4: Group Similar Rules

Compare all rule summaries against each other using these similarity criteria:

1. **Same domain** — Rules addressing the same concern
2. **Overlapping prescriptions** — Rules that prescribe the same or very similar patterns
3. **Complementary details** — Rules that cover different facets of the same concept

Form groups where:
- Each group has a **proposed unified name** (e.g. "structured-logging", "client-adapter-pattern", "immutable-domain-models")
- Each group lists the source rules that belong to it
- A rule can only belong to **one** group
- Rules with no matches remain as **singleton groups**

Present the groups to the user:

```
## Proposed Groups (G groups from N rules)

### Group 1: structured-logging
- project-alpha/api/structured-logging.md (importance: 9)
- project-beta/global/structured-logging.md (importance: 9)
- project-gamma/domain/structured-logging.md (importance: 8)
Rationale: All three prescribe the same fluent logging API with key-value pairs for observability.

### Group 2: client-adapter-pattern
- project-beta/api/client-adapter-pattern.md (importance: 8)
- project-delta/api/client-adapter-pattern.md (importance: 7)
Rationale: Both define interface + implementation adapter for external API clients.

### Group 3: immutable-domain-models
- project-beta/domain/immutable-models.md (importance: 7)
- project-gamma/domain/immutable-domain-models.md (importance: 8)
- project-delta/domain/immutable-record-dtos.md (importance: 7)
Rationale: All prescribe immutable record-based domain objects.

### Group 4: wiremock-external-apis (singleton)
- project-beta/testing/wiremock-external-apis.md (importance: 7)
Rationale: Only found in one project but applicable generically.

...

Proceed with merging these groups? (yes / regroup: [instructions] / drop: [group numbers])
```

Wait for user confirmation before proceeding.

### Step 5: Merge Rules per Group (Parallel Subagents)

For **each** group, launch a **read-only subagent** in parallel. Each subagent receives this prompt:

```
You are a read-only research agent. Do NOT write any files.

You are merging these standards into one unified rule:

Group name: {group_name}
Source files:
{list of full file paths}

For each source file listed, read its FULL content.
Also explore the codebase of each source project directory to verify how the patterns described in the rules are actually used in production code. Check 3-5 representative files per project.

Then produce a SINGLE merged standard that:
1. Captures the UNION of all prescriptions (nothing lost)
2. Generalizes project-specific references (e.g. replace vendor names with "external API" where appropriate)
3. Keeps project-specific details ONLY as examples, not as the rule itself
4. Follows this format exactly:

---
# {Title}

{One-line summary of the rule}

## Rules

- Bullet point prescriptions (imperative voice, concise)

## Pattern

```java
// Generic code example showing the pattern
```

## Examples

### From {project-name}
```java
// Project-specific example
```

## Sources

- {relative path to source rule 1}
- {relative path to source rule 2}
---

Also return:
- "target_category": the most appropriate subfolder (api, domain, testing, global, event, config, architecture)
- "target_filename": kebab-case filename without extension

Return the full markdown content and the target metadata.
```

Collect all subagent responses.

### Step 6: Present Merged Rules for Approval (One by One)

For each merged rule, present it to the user individually:

```
## Unified Rule 1 of G: {title}

**Sources:**
- project-alpha/api/structured-logging.md
- project-beta/global/structured-logging.md
- project-gamma/domain/structured-logging.md

**Why grouped:** All prescribe the same fluent structured logging pattern with key-value pairs for observability output.

**Target:** .agents/rules/standards/{category}/{filename}.md

---
{full draft content}
---

Decision? (approve / reject / edit: [your changes])
```

**Loop behavior for each rule:**
- **approve** → Mark as approved, move to next rule
- **reject** → Mark as rejected (will not be created), move to next rule
- **edit: [changes]** → Apply the requested changes to the draft, present the updated version again. Repeat until approved or rejected.

**IMPORTANT:** Process each rule through this full loop before presenting the next one. Do NOT batch approvals.

### Step 7: Save Approved Rules

For each approved rule:

1. Create the file at `.agents/rules/standards/{category}/{filename}.md` in the **root** `.agents/` directory (NOT inside any project subdirectory)
2. After all files are created, create or update `.agents/rules/standards/index.yml` at the root:

```yaml
{category}:
  {filename}:
    description: {one-line description}
    sources:
      - {source path 1}
      - {source path 2}
```

Alphabetize by category, then by filename.

### Step 8: Summary

Present a final summary:

```
## Unification Complete

**Approved:** X rules created at .agents/rules/standards/
**Rejected:** Y rules skipped
**Source rules analyzed:** N across M projects

Created files:
- .agents/rules/standards/{category}/{filename}.md
- ...

Index updated: .agents/rules/standards/index.yml

Per-project rules were NOT modified. Projects can now reference the unified standards or keep their local overrides.

Would you like to run unify-standards again for any remaining rules, or are we done?
```

## Output Location

All unified standards: `.agents/rules/standards/[category]/[standard].md` (root level)
Index file: `.agents/rules/standards/index.yml` (root level)

## Writing Concise Standards

Standards will be injected into AI context windows. Every word costs tokens. Follow these rules:

- **Lead with the rule** — State what to do first, explain why second (if needed)
- **Use code examples** — Show, don't tell
- **Skip the obvious** — Don't document what the code already makes clear
- **One standard per concept** — Don't combine unrelated patterns
- **Bullet points over paragraphs** — Scannable beats readable
- **Generalize over specialize** — Unified rules should be project-agnostic with project-specific examples only as illustration

**Good:**
```markdown
# Error Response Format

Return structured error responses with code and message. Never expose stack traces to clients.

## Rules

- Use error codes: `{DOMAIN}_{NUMBER}` (e.g. `AUTH_001`, `VAL_002`)
- Always include both code and message fields
- Log full error server-side, return safe message to client

## Pattern

```json
{ "success": false, "error": { "code": "AUTH_001", "message": "Invalid credentials" } }
```
```

**Bad:**
```markdown
# Error Handling Guidelines

Our error handling approach has evolved over time. We initially returned raw exceptions
but have since moved to a more structured approach...
[continues for 3 more paragraphs]
```

## Importance Scoring Reference

Each rule is scored 1-10 based on three equally weighted factors:

| Factor | Low (1-3) | Medium (4-6) | High (7-10) |
|--------|-----------|--------------|-------------|
| **Usage rate** | Only in 1 project, niche use case | 2-3 projects, common scenario | 4+ projects or universally applicable |
| **Simplicity** | Complex setup, many conditions | Moderate setup, some nuance | One-liner or obvious convention |
| **Distinctiveness** | Standard framework practice | Opinionated but recognizable | Tribal knowledge, team-specific |

Final score = average of the three factors, rounded to nearest integer.
