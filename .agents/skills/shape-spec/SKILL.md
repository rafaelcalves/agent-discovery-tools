---
name: shape-spec
description: Gather context from .agents/ directories, Jira cards, and Confluence pages to shape and plan significant work. Use when user says "shape spec", "plan feature", "shape this work", or wants to structure a feature spec before implementation. Must run in plan mode. Do NOT use for code changes, bug fixes, or documentation-only tasks.
metadata:
  references:
    - "Shape Spec Command - Agent-OS": https://github.com/buildermethods/agent-os/blob/main/commands/agent-os/shape-spec.md
---

# Shape Spec

Gather context and structure planning for significant work. **Run this command while in plan mode.**

## Important Guidelines

- **Always use AskUserQuestion tool** when asking the user anything
- **Offer suggestions** — Present options the user can confirm, adjust, or correct
- **Keep it lightweight** — This is shaping, not exhaustive documentation
- **Project-aware** — Always read `.agents/` directories to understand architecture, config, and standards before planning

## Prerequisites

This command **must be run in plan mode**.

**Before proceeding, check if you are currently in plan mode.**

If NOT in plan mode, **stop immediately** and tell the user:

```
Shape-spec must be run in plan mode. Please enter plan mode first, then run /shape-spec again.
```

Do not proceed with any steps below until confirmed to be in plan mode.

## Process

### Step 1: Clarify What We're Building

Use AskUserQuestion to understand the scope:

```
What are we building? Please describe the feature or change.

- If you have a **Jira card** (e.g. PROJ-1234), share it
- If you have a **Confluence link**, share it
- Or describe the feature in your own words

Also: which module/repository does this target? (e.g. my-service, or "new service")
```

**If a Jira card is provided:**
1. Use the jira-assistant workflow to fetch the issue details (summary, description, acceptance criteria, linked epics, subtasks)
2. Extract the feature scope, requirements, and any technical notes from the card
3. Summarize what you found and confirm with the user

**If a Confluence link is provided:**
1. Use the confluence-assistant workflow to fetch the page content
2. Extract relevant context: requirements, architecture decisions, constraints, diagrams
3. Summarize what you found and confirm with the user

**If both are provided**, fetch both and cross-reference them.

Based on the gathered information, ask 1-2 clarifying questions **only if the scope is still unclear**. Examples:
- "The Jira card mentions X but doesn't specify Y — can you clarify?"
- "Is this a new feature or a change to existing functionality?"
- "Are there any constraints not captured in the card?"

### Step 2: Understand Project Context from `.agents/`

**Automatically** read the `.agents/` directories to understand the project. Follow this hierarchy:

1. **Always read the root `.agents/AGENTS.md`** — this has Jira config, Confluence references, and project-wide overview
2. **If a target module was identified** (e.g. `my-service`):
   - Read `{module}/.agents/AGENTS.md` if it exists — this has module-specific overview, epic links, and domain Confluence references
   - Read `{module}/.agents/rules/standards/index.yml` if it exists — module-specific standards
   - **Do NOT read sibling modules' `.agents/` directories** — only parent (root) and the target module
3. **If no module was specified**, read only the root `.agents/AGENTS.md`

From the gathered `.agents/` context, extract and note:
- **Jira project key and Cloud ID** (for any Jira operations later)
- **Relevant Confluence pages** (architecture, domain docs)
- **Module overview** (what it does, tech stack, integrations)
- **Module-specific epic** (if linked in the module's AGENTS.md)

Present a brief summary to the user:

```
Here's what I know about the project context:

- **Project:** [from AGENTS.md overview]
- **Target module:** [module name — overview from module AGENTS.md]
- **Jira project:** [key] | **Epic:** [if found]
- **Key Confluence docs:** [list relevant links]

Does this align with what we're building? Anything to add or correct?
```

### Step 3: Gather Visuals

Use AskUserQuestion:

```
Do you have any visuals to reference?

- Mockups or wireframes
- Screenshots of similar features
- Examples from other apps

(Paste images, share file paths, or say "none")
```

If visuals are provided, note them for inclusion in the spec folder.

### Step 4: Identify Reference Implementations

Use AskUserQuestion:

```
Is there similar code in this codebase I should reference?

Examples:
- "The comments feature is similar to what we're building"
- "Look at how src/features/notifications/ handles real-time updates"
- "No existing references"

(Point me to files, folders, or features to study)
```

If references are provided, read and analyze them to inform the plan.

### Step 5: Surface Relevant Standards

Read standards from both the **root** and **target module** `.agents/rules/` directories:

1. Read root `.agents/rules/standards/index.yml`
2. If a target module exists, read `{module}/.agents/rules/standards/index.yml`
3. Identify which standards are relevant based on the feature being built
4. For module-specific standards that overlap with root standards, prefer the module-specific version (it's more tailored)

Use AskUserQuestion to confirm:

```
Based on what we're building, these standards apply:

**From project-wide rules:**
1. **api/client-adapter-pattern** — Thin adapter layer for external API integration
2. **domain/immutable-domain-models** — Java records with @Builder

**From {module} rules:**
3. **domain/composition-orchestration** — Layered flow composition

Should I include these in the spec? (yes / adjust)
```

Read the confirmed standards files to include their content in the plan context.

### Step 6: Generate Spec Folder Name

**If a Jira card code was provided** (e.g. `PROJ-1234`), use it as the directory name with a feature slug:
```
{JIRA-CODE}-{feature-slug}/
```
Example: `PROJ-1234-user-comment-system/`

**If no Jira card was provided**, use this format:
```
YYYY-MM-DD-HHMM-{feature-slug}/
```
Where:
- Date/time is current timestamp
- Feature slug is derived from the feature description (lowercase, hyphens, max 40 chars)

Example: `2026-01-15-1430-user-comment-system/`

**Note:** If `.agents/local/specs/` doesn't exist, create it when saving the spec folder. Specs are always saved under `.agents/local/specs/`.

### Step 7: Structure the Plan

Now build the plan with **Task 1 always being "Save spec documentation"**.

Present this structure to the user:

```
Here's the plan structure. Task 1 saves all our shaping work before implementation begins.

---

## Task 1: Save Spec Documentation

Create `.agents/local/specs/{folder-name}/` with:

- **plan.md** — This full plan
- **shape.md** — Shaping notes (scope, decisions, context from our conversation)
- **context.md** — Project context gathered from .agents/ directories, Jira, and Confluence
- **standards.md** — Relevant standards that apply to this work
- **references.md** — Pointers to reference implementations studied
- **visuals/** — Any mockups or screenshots provided

## Task 2: [First implementation task]

[Description based on the feature]

## Task 3: [Next task]

...

---

Does this plan structure look right? I'll fill in the implementation tasks next.
```

### Step 8: Complete the Plan

After Task 1 is confirmed, continue building out the remaining implementation tasks based on:
- The feature scope from Step 1 (including Jira/Confluence content)
- Project context from Step 2 (module architecture, integrations)
- Patterns from reference implementations (Step 4)
- Constraints from standards (Step 5)

Each task should be specific and actionable.

### Step 9: Ready for Execution

When the full plan is ready:

```
Plan complete. When you approve and execute:

1. Task 1 will save all spec documentation first
2. Then implementation tasks will proceed

Ready to start? (approve / adjust)
```

## Output Structure

The spec folder will contain:

```
.agents/local/specs/{JIRA-CODE-feature-slug or YYYY-MM-DD-HHMM-feature-slug}/
├── plan.md           # The full plan
├── shape.md          # Shaping decisions and context
├── context.md        # Project context from .agents/, Jira, Confluence
├── standards.md      # Which standards apply and key points
├── references.md     # Pointers to similar code
└── visuals/          # Mockups, screenshots (if any)
```

## shape.md Content

The shape.md file should capture:

```markdown
# {Feature Name} — Shaping Notes

## Scope

[What we're building, from Step 1]

## Decisions

- [Key decisions made during shaping]
- [Constraints or requirements noted]

## Context

- **Jira card:** [Key and summary, or "N/A"]
- **Confluence pages:** [Links fetched, or "N/A"]
- **Target module:** [Module name and overview from .agents/AGENTS.md]
- **Visuals:** [List of visuals provided, or "None"]
- **References:** [Code references studied]

## Standards Applied

- api/response-format — [why it applies]
- api/error-handling — [why it applies]
```

## context.md Content

Capture everything gathered from external sources and `.agents/` directories:

```markdown
# Project Context for {Feature Name}

## Source: `.agents/AGENTS.md` (root)

[Key project-wide info: Jira config, Confluence refs, overview]

## Source: `{module}/.agents/AGENTS.md`

[Module-specific overview, epic link, domain Confluence refs]

## Source: Jira Card ({ISSUE-KEY})

**Summary:** [issue summary]
**Description:** [issue description]
**Acceptance Criteria:** [if present]
**Epic:** [parent epic if any]
**Status:** [current status]

## Source: Confluence

**Page:** [title and link]
**Key content:** [summarized relevant content]

## Extracted Requirements

1. [Requirement derived from all sources]
2. [...]
```

## standards.md Content

Include the full content of each relevant standard:

```markdown
# Standards for {Feature Name}

The following standards apply to this work.

---

## api/response-format

[Full content of the standard file]

---

## api/error-handling

[Full content of the standard file]
```

## references.md Content

```markdown
# References for {Feature Name}

## Similar Implementations

### {Reference 1 name}

- **Location:** `src/features/comments/`
- **Relevance:** [Why this is relevant]
- **Key patterns:** [What to borrow from this]

### {Reference 2 name}

...
```

## Tips

- **Keep shaping fast** — Don't over-document. Capture enough to start, refine as you build.
- **Visuals are optional** — Not every feature needs mockups.
- **Standards guide, not dictate** — They inform the plan but aren't always mandatory.
- **Specs are discoverable** — Months later, someone can find this spec and understand what was built and why.