# templates.md - Page Templates, Naming, and Controlled Vocabulary

> Reference file for page creation and updates. Read before creating or updating any wiki page.
> `agents.md` governs workflow/behaviour. This file governs filenames, frontmatter, controlled values, and page skeletons.
> Update `changelog.md` for older history; keep only the latest change in this file.

---

## 1. Naming Rules

Use hyphens between filename words. Use title case for entity page H1 headings and sentence case inside notes/summaries. Search relevant domain index before creating a page. Use exact prefixed folders. New sources enter through `inbox/`; source pages reference the classified `raw/[domain]/...` path.

| Page type | Filename |
|---|---|
| Project | `{Project Name}.md` |
| Workstream | `{Project} - {Workstream}.md` |
| Deliverable | `{Project} - {Deliverable}.md` |
| Action | `{Project} - Action - {Short Name}.md` |
| Risk | `{Project} - Risk - {Short Name}.md` |
| Decision | `{YYYY-MM-DD} - {Project} - Decision - {Short Name}.md` |
| Lesson learned | `{Project} - Lesson - {Short Name}.md` |
| Company | `{Company Name}.md` |
| Person | `{Person Name}.md` |
| SOP/procedure | `{Document Name}.md` |
| SOP template/form | `{Template or Form Name}.md` |
| Knowledge | Plain descriptive name |
| Industry news/source | `YYYY-MM-DD - {Creator or Publisher} - {Short Title}.md` |
| Prompt | `Prompt - {Purpose}.md` |
| Skill | `Skill - {Name}.md` |
| Workflow | `Workflow - {Name}.md` |
| Personal | Plain descriptive name |
| Digest | `YYYY-WNN.md` |

Alias rules:

- Use `aliases:` for abbreviations, legacy names, contract numbers, project numbers, transcript mishearings, spelling variants, and common variants.
- Explain important alias corrections in `Notes`.
- Project pages must include `project_number`, `project_alias`, `project_name`, `client`, `client_aliases`, `main_contact`.
- Project number format: six letters plus four/five digits. Alias = first letter plus digits. These derivation rules are authoritative here; `agents.md` refers to them.
- Project source pages must include the project alias in the short title, e.g. `2026-06-08 - Org - P8470-Executive-Summary.md`. This keeps multi-project source folders separable without subfolders.

Frontmatter syntax rules:

- In frontmatter, always quote wikilink values so YAML parses them as strings, e.g. `client: "[[Harmony]]"`, `project: "[[Hidden-Valley-Dewatering-Cyclone-Detailed-Design]]"`. Unquoted `[[...]]` is parsed as a nested list and breaks Obsidian properties. Update existing pages opportunistically when touching them; do not run a bulk rewrite without instruction.

## 2. Controlled Vocabulary

| Field | Allowed values |
|---|---|
| `status` | `stub`, `active`, `reviewed`, `archived` |
| `domain` | `projects`, `companies`, `people`, `sops-templates`, `knowledge`, `industry-news`, `prompts-skills`, `personal` |
| `source_type` | `meeting-minutes`, `report`, `email`, `contract`, `schedule`, `estimate`, `risk-register`, `action-register`, `presentation`, `article`, `news`, `note`, `standard`, `procedure`, `template`, `form`, `policy`, `guideline`, `work-instruction`, `audio`, `transcript`, `support-pack`, `prompt`, `skill`, `other` |
| `project_phase` | `opportunity`, `study`, `pre-feasibility`, `feasibility`, `detailed-design`, `procurement`, `construction`, `commissioning`, `closeout`, `operations-support`, `on-hold`, `unknown` |
| `delivery_model` | `engineering-design`, `EPCM`, `EPC`, `study`, `owners-engineer`, `advisory`, `internal`, `unknown`, `other` |
| `project_status` | `opportunity`, `active`, `paused`, `closed`, `cancelled`, `unknown` |
| `company_type` | `client`, `contractor`, `consultant`, `vendor`, `regulator`, `partner`, `competitor`, `internal`, `other` |
| `person_type` | `internal`, `external`, `stakeholder`, `regulator`, `client`, `contractor`, `consultant`, `vendor`, `unknown` |
| `document_type` | `sop`, `procedure`, `template`, `form`, `guideline`, `standard`, `policy`, `work-instruction`, `checklist`, `other` |
| `action_status` | `open`, `in-progress`, `closed`, `deferred`, `cancelled`, `unknown` |
| `risk_status` | `open`, `mitigating`, `closed`, `realised`, `watch`, `unknown` |
| `risk_rating` | `low`, `medium`, `high`, `critical`, `unknown` |
| `decision_status` | `proposed`, `approved`, `rejected`, `superseded`, `deferred`, `unknown` |
| `knowledge_area` | `project-management`, `engineering-design`, `epcm`, `epc`, `commercial-contracts`, `controls`, `studies-estimates`, `hse-quality`, `tools-systems`, `other` |
| `news_category` | `mining-minerals`, `energy-infrastructure`, `market-intelligence`, `regulatory`, `company-news`, `project-news`, `other` |
| `prompt_status` | `draft`, `active`, `tested`, `retired` |
| `confidence` | `high`, `medium`, `low`, `contested` |
| `table_status` (informal, body tables only) | `sourced`, `open`, `in-progress`, `closed`, `not yet sourced`, `requires confirmation` |

## 3. Domain Paths

| Page type | Wiki path |
|---|---|
| Projects | `wiki/10) Projects/active/`, `completed/`, `opportunities/` |
| Workstreams | `wiki/10) Projects/workstreams/` |
| Deliverables | `wiki/10) Projects/deliverables/` |
| Actions | `wiki/10) Projects/actions/` |
| Risks | `wiki/10) Projects/risks/` |
| Decisions | `wiki/10) Projects/decisions/` |
| Lessons | `wiki/10) Projects/lessons-learned/` |
| Companies | `wiki/30) Companies/{company_type}/` |
| People | `wiki/40) People/internal/`, `external/`, `stakeholders/` |
| SOP/templates | `wiki/50) SOPs, Templates, etc/{procedures|templates|forms|guidelines|other}/` |
| Knowledge | `wiki/60) Knowledge/{knowledge_area}/` (includes `other/` when `knowledge_area: other`) |
| Industry news | `wiki/70) Industry News/{news_category}/` (includes `other/` when `news_category: other`; digests stay in `digests/`) |
| Prompts/skills/workflows | `wiki/80) Prompts-Skills/{prompts|skills|workflows}/` |
| Personal | `wiki/90) Personal/` |
| Source pages | `wiki/[domain]/sources/` |

## 4. Page Skeletons

Skeletons list headings only. For table column layouts and snapshot field lists, follow the most recent existing page of the same type; if none exists, ask Vault Owner or check `.archive/templates-v2.4.md` for the previous fully-tabled skeletons.

### Project

```markdown
---
tags: [project]
domain: projects
status:
project_status:
project_phase:
delivery_model:
project_number:
project_alias:
client_project_number:
contract_number:
project_name:
client:
client_aliases: []
main_contact:
location:
commodity_or_sector:
aliases: []
last_updated: {YYYY-MM-DD}
---

# {Project Name}

## Current Snapshot
## Scope
## Basis, Assumptions & Exclusions
## Key Stakeholders
## Workstreams
## Deliverables
## Decisions
## Risks & Issues
## Open Actions
## Commercial / Contract Notes
## Lessons Learned
## Contradictions & Open Questions
## Sources
```

### Workstream

```markdown
---
tags: [workstream]
domain: projects
status:
project: [[Project Name]]
workstream_type:
lead:
aliases: []
last_updated: {YYYY-MM-DD}
---

# {Project} - {Workstream}

## Purpose
## Scope
## Interfaces
## Current Status
## Key Deliverables
## Risks & Issues
## Decisions
## Sources
```

### Deliverable

```markdown
---
tags: [deliverable]
domain: projects
status:
project: [[Project Name]]
workstream: [[Project - Workstream]]
deliverable_type:
due_date:
owner:
aliases: []
last_updated: {YYYY-MM-DD}
---

# {Project} - {Deliverable}

## Description
## Scope and Basis
## Acceptance Criteria
## Dependencies and Interfaces
## Current Status
## Review and Approval
## Related Decisions
## Related Actions
## Risks
## Sources
```

### Action

```markdown
---
tags: [action]
domain: projects
status:
project: [[Project Name]]
action_status:
owner:
due_date:
source:
related_decision:
related_risk:
related_deliverable:
aliases: []
last_updated: {YYYY-MM-DD}
---

# {Project} - Action - {Short Name}

## Action
## Context
## Owner and Due Date
## Evidence / Source
## Related Decisions, Risks, or Deliverables
## Closeout Notes
```

### Risk

```markdown
> [!note] Style
> Structure as Cause → Event → Impact → Controls → Residual. Be concise. Follow global + Risk Register style rules.

---
tags: [risk]
domain: projects
status:
project: [[Project Name]]
risk_status:
risk_rating:
confidence:
owner:
aliases: []
last_updated: {YYYY-MM-DD}
---

# {Project} - Risk - {Short Name}

## Risk Statement
## Cause
## Event
## Impact
## Controls
## Residual Risk
## Rating
## Owner and Actions
## Related Decisions
## Current Status
## Sources
```

### Decision

```markdown
> [!note] Style
> Lead with the decision. Keep rationale brief. Record owners and conditions clearly. Follow global + Decision Log style rules.

---
tags: [decision]
domain: projects
status:
project: [[Project Name]]
decision_status:
decision_date:
confidence:
approver:
aliases: []
last_updated: {YYYY-MM-DD}
---

# {YYYY-MM-DD} - {Project} - Decision - {Short Name}

## Decision
## Context
## Options Considered
## Rationale
## Impacts
## Follow-Up Actions
## Supersedes / Superseded By
## Sources
```

### Lesson Learned

```markdown
---
tags: [lesson-learned]
domain: projects
status:
project: [[Project Name]]
knowledge_area:
aliases: []
last_updated: {YYYY-MM-DD}
---

# {Project} - Lesson - {Short Name}

## Lesson
## Context
## What Happened
## Why It Matters
## Recommended Practice
## Related Knowledge Pages
## Sources
```

### Company

```markdown
---
tags: [company, {company_type}]
domain: companies
status:
company_type:
parent_company:
aliases: []
website:
last_updated: {YYYY-MM-DD}
---

# {Company Name}

## Overview
## Relationship to organisation / owner
## Linked Projects
## Key People
## Commercial / Contract Context
## Notes and History
## Sources
```

### Person

```markdown
---
tags: [person, {person_type}]
domain: people
status:
person_type:
employer:
role:
aliases: []
last_updated: {YYYY-MM-DD}
---

# {Person Name}

## Overview
## Role and Organisation
## Linked Projects
## Key Interactions / Decisions
## Notes
## Sources
```

### SOP / Template

```markdown
---
tags: [sops-templates, {document_type}]
domain: sops-templates
status:
document_type:
owner:
document_number:
version:
effective_date:
review_date:
applicability:
related_source_page:
aliases: []
last_updated: {YYYY-MM-DD}
---

# {Document Name}

## Overview
## Purpose
## Applicability
## Key Requirements or Usage Notes
## Owner / Governance
## How To Use
## Related Projects / Workstreams
## Related Knowledge Pages
## Source and Provenance
```

### Knowledge

```markdown
---
tags: [knowledge, {knowledge_area}]
domain: knowledge
status:
knowledge_area:
aliases: []
last_updated: {YYYY-MM-DD}
---

# {Knowledge Topic}

## Overview
## Practical Application
## Project Delivery Relevance
## Patterns and Rules of Thumb
## Related Projects
## Related Lessons Learned
## Sources
```

### Industry News

```markdown
---
tags: [industry-news, {news_category}]
domain: industry-news
status:
news_category:
published_date:
source_publisher:
source_url:
companies: []
commodities: []
regions: []
last_updated: {YYYY-MM-DD}
---

# {News Title}

## Summary
## Why It Matters
## Companies / Projects Mentioned
## Market, Delivery, or Strategic Implications
## Related Wiki Pages
## Source
```

### Source Page

```markdown
---
tags: [source, {domain}]
domain:
source_type:
original_file: raw/{exact prefixed path}
ingested: {YYYY-MM-DD}
source_date:
author_or_creator:
confidence:
key_entities: []
related_sources: []
derivative_of:
supersedes: []
superseded_by:
current:
---

# {Source Title}

## Origin
- **Type:**
- **Author / creator:**
- **Date:**
- **URL or reference:**
- **Raw file:** `raw/{exact prefixed path}`

## Summary
## Key Entities Extracted
## Project Delivery Relevance
## Wiki Pages Created or Updated
## Related Sources
## Key Facts / Claims
## Open Questions / Follow-Up
## Reliability / Sensitivity Notes
```

### Prompt

```markdown
---
tags: [prompt]
domain: prompts-skills
status:
prompt_status:
use_case:
aliases: []
last_updated: {YYYY-MM-DD}
---

# Prompt - {Purpose}

## Purpose
## Prompt
## When To Use
## Inputs Required
## Expected Output
## Version History
## Related Workflows / Skills
```

### Skill

```markdown
---
tags: [skill]
domain: prompts-skills
status:
prompt_status:
use_case:
aliases: []
last_updated: {YYYY-MM-DD}
---

# Skill - {Name}

## Purpose
## Trigger / When To Use
## Workflow
## Inputs
## Outputs
## Quality Checks
## Version History
## Related Prompts
```

### Workflow

```markdown
---
tags: [workflow]
domain: prompts-skills
status:
prompt_status:
use_case:
aliases: []
last_updated: {YYYY-MM-DD}
---

# Workflow - {Name}

## Purpose
## Trigger / When To Use
## Steps
## Inputs
## Outputs
## Quality Checks
## Version History
## Related Prompts / Skills
```

### Digest

```markdown
---
tags: [digest, industry-news]
domain: industry-news
status:
date_range: {YYYY-MM-DD to YYYY-MM-DD}
sources_included: []
last_updated: {YYYY-MM-DD}
---

# Industry Digest - {YYYY-WNN} ({date_range})

## Key Takeaways
## Items
## Emerging Themes
## Pages Updated
```

### Personal

```markdown
---
tags: [personal]
domain: personal
status:
topic:
aliases: []
last_updated: {YYYY-MM-DD}
---

# {Topic}

## Overview
## Notes
## Related Pages
## Sources
```

## 5. Latest Change

| Version | Date | Change |
|---|---|---|
| 2.10 | 2026-08-10 | Aligned Risk skeleton headings with Cause → Event → Impact → Controls → Residual structure. |

_Templates version: 2.10 | Created: 2026-06-03 | Updated: 2026-08-10 | Vault owner: Vault Owner_

