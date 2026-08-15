# Project Management Wiki Vault

Empty scaffold. No project content.

This folder is the files you need to start a vault: `agents.md`, `templates.md`, `changelog.md`, empty indexes, a starter `log.md`, and the `inbox/` / `raw/` / `wiki/` tree. Drop sources in `inbox/` and follow the ingest workflow.

It is a private, source-backed **Obsidian** knowledge base for project delivery (engineering design, EPCM, related work). Humans and agents use one contract: `raw/` is immutable evidence; `wiki/` is the maintained, linked layer.

**Read this first.** Then use `agents.md` (behaviour) and `templates.md` (page shape and vocabulary).

**Origin:** Craig Unthank — [craig@integratedsteel.com](mailto:craig@integratedsteel.com) — [LinkedIn](https://www.linkedin.com/in/craigunthank/)  
**Licence:** The empty scaffold (structure, governance, templates — not your project data) is under licence only. No ownership or IP transfers. See `licence`. Keep the attribution notice if you use or adapt the scaffold.

---

## 1. What this vault is

| Goal | Meaning |
|---|---|
| **Track delivery** | Projects, companies, people, decisions, risks, actions, deliverables, lessons, SOPs/templates |
| **Compound knowledge** | Turn sources into durable wiki pages. Not one-shot chat answers. |
| **Stay source-backed** | Facts cite wiki source pages that point at files under `raw/` |
| **Support AI maintainers** | An agent or human follows `agents.md` + `templates.md` to classify, ingest, query, and lint |

```text
  Drop files          Classify              Maintain
  ─────────► inbox/  ─────────► raw/  ─────────► wiki/
  (intake)            (immutable           (linked pages,
                       evidence)            indexes, log)
```

| Layer | Role |
|---|---|
| **`inbox/`** | Unprocessed sources |
| **`raw/`** | Classified originals. Do not edit after filing. |
| **`wiki/`** | Structured notes, entities, domain indexes |
| **`index.md`** | Master index |
| **`log.md`** | Live journal. Newest entry at the top. |

The wiki is not a PDF dump. Each useful source gets a **source page** under `wiki/.../sources/`. Project, company, and person pages pull those claims together.

### Domains

| Domain | Wiki path | Typical content |
|---|---|---|
| Projects | `wiki/10) Projects/` | Active / completed / opportunities, workstreams, deliverables, actions, risks, decisions, lessons, sources |
| Companies | `wiki/30) Companies/` | Clients, contractors, internal entities |
| People | `wiki/40) People/` | Internal, external, stakeholders |
| SOPs, Templates, etc | `wiki/50) SOPs, Templates, etc/` | Procedures, templates, forms, guidelines |
| Knowledge | `wiki/60) Knowledge/` | Reusable methods (PM, EPCM, estimates, HSE, tools) |
| Industry News | `wiki/70) Industry News/` | Market / regulatory / company / project news + digests |
| Prompts/Skills | `wiki/80) Prompts-Skills/` | Prompts, skills, workflows |
| Personal | `wiki/90) Personal/` | Personal reference. Not client or project evidence. |

### What this vault is not

- Not a DMS or document-control system. `raw/` is evidence. Controlled issue lives elsewhere.
- Not a free-form second brain with no rules.
- Not a place to reorganise healthy pages to chase metrics.
- Not public. Treat project, client, commercial, HSE, and personal material as private unless the vault owner says otherwise.

---

## 2. How to install

### Prerequisites

1. **Obsidian** (desktop) — required to browse and edit the vault.
2. Optional: an AI vault agent (Claude Code, Cursor, Grok, other) that can read and write this folder.
3. Optional: **Git** if you version the vault.

### Install Obsidian

1. Download from [https://obsidian.md/download](https://obsidian.md/download).
2. Pick Windows, macOS, or Linux.
3. If the installer asks, install **for your user account only**, not for all users. A per-user install usually needs no admin rights. A machine-wide install usually does.
4. If your organisation blocks installers, ask IT for an approved package. Do not bypass security policy.
5. Launch Obsidian once and confirm it starts.

Obsidian is free for personal use. Commercial and team licensing is separate. Follow your organisation’s policy if this vault is for work.

### Open this folder as a vault

1. Copy or clone the vault to a path you control (example: `~/Vaults/Project-Wiki` or `S:\Project-Wiki`).
2. In Obsidian: **Open folder as vault** → select the folder that contains `agents.md`, `inbox/`, `raw/`, `wiki/`.
3. Keep existing `.obsidian/` settings, or accept defaults.
4. Confirm you can open `index.md`, `agents.md`, and `templates.md`.
5. Optional — Git:
   ```text
   git status
   ```
   Commit only what policy allows. Do not push client or commercial material to a public remote.
6. Check **Restricted Mode**. Enable **Dataview** only if you need it (below).

### Restricted Mode

Restricted Mode turns **off all community plugins**, including Dataview, until you trust the vault.

| Situation | What to do |
|---|---|
| First open | Obsidian may warn about Restricted Mode / community plugins |
| You want Dataview | Turn Restricted Mode **off** for this vault. Enable Dataview under Settings → Community plugins |
| Policy requires Restricted Mode | Leave it on. Core plugins still work. Dataview will not run |
| You do not need Dataview | Leave Restricted Mode on |

Typical path: Settings → Community plugins → turn off Restricted Mode → enable **Dataview**. Enable only plugins you trust. Do not install random plugins into a vault that may hold client or commercial material.

This scaffold ships Dataview under `.obsidian/plugins/dataview` and lists it in `community-plugins.json`. You still have to turn Restricted Mode off once for it to load.

### Bundled plugins

| Layer | Enabled |
|---|---|
| **Core** | Search, switcher, graph, backlinks, outgoing links, properties, page preview, outline, bookmarks, note composer, command palette, word count, file recovery, footnotes, slash command, Bases |
| **Core off by default** | Canvas, Daily notes, Templates (core), Sync, Publish, Workspaces |
| **Community** | Dataview only (needs Restricted Mode off) |

Dataview queries frontmatter. It does not replace domain indexes or `log.md`. Do not use plugins that rewrite files under `raw/`.

### Greenfield (empty structure, no existing tree)

1. Create a folder and open it as an Obsidian vault.
2. Add `agents.md`, `templates.md`, `changelog.md`, `log.md`, `index.md`.
3. Add `inbox/`, `inbox/unclassified/`, `raw/`, `wiki/`, `my-notes/`, `outputs/`, `.archive/`, `.reports/`, `temp/`.
4. Under `raw/` and `wiki/`, add the numbered domain folders in `agents.md` §3.
5. Under each wiki domain, add the standard subfolders and a domain `index.md`.
6. Point your agent at the vault root. Tell it to follow `agents.md` + `templates.md`.

### First-run checks

| Check | Expected |
|---|---|
| Vault opens | Links like `[[index]]` resolve |
| Restricted Mode | Off if you need Dataview; on is fine for core-only |
| `inbox/` | Empty, or only new drop-ins |
| `raw/` vs `wiki/` | Sources under raw; pages under wiki |
| `my-notes/` | Owner private notes. Agents do not write here unless instructed |
| Agent session start | Contract read, inbox count, last log activity, lint due or not due |

---

## 3. How to use it

### Daily use

| Task | What to do |
|---|---|
| **Browse** | `index.md` → domain index → page |
| **Find a project** | `wiki/10) Projects/index.md` or search by alias / number |
| **Add a source** | Drop the file in `inbox/`. Do not put new evidence straight into `wiki/` |
| **Personal scratch** | `my-notes/` — owner only |
| **Ad-hoc research** | `outputs/` (not indexed as wiki) |
| **Scratch conversions** | `temp/` (clearable; not evidence) |

### Working with an AI agent

1. Open the vault root as the agent’s workspace.
2. Say: **read `agents.md`**. The agent should confirm: contract read; `my-notes/` read-only; recent `log.md`; inbox count; whether a lint is due.
3. Give a clear task:
   - Classify and ingest everything in `inbox/`
   - What is the status of project Pxxxx?
   - Update the risk page for X from this source
   - Run a lint pass
4. If you only need an answer, say so. Pure queries are read-only unless you ask to file the answer.

### Ingest workflow

All new sources enter through **`inbox/`**.

1. **Classify**
   - Identify domain, source type, project, people, companies, dates.
   - Check duplicates (indexes, source pages, live `log.md`).
   - Move the file to the correct `raw/[domain]/...` path, or to `inbox/unclassified/` if unsure.
2. **Ingest**
   - Create or update a source page under `wiki/[domain]/sources/`.
   - Create or update entity pages from `templates.md`.
   - Link both ways. Attribute claims to the source page.
   - Update the domain index, then `index.md`, then prepend a `log.md` entry.
3. Do **not** edit `raw/` after classification.

### Questions that work

- Summarise commercial position on [project], with citations.
- List open actions for [project] and owners.
- Who is [person], and which projects are they on?
- What contradictions exist on [topic]?

The agent should answer from **wiki** first. Open **raw** only if the wiki is thin or you ask for verification. Separate fact, interpretation, and recommendation.

### Writing

See `agents.md` Writing Style. Clear, direct technical English. Short sentences. Active voice. Precise mining / EPCM / commercial terms when needed.

For decisions, risks, and meeting notes: lead with the outcome. Stay concise. Use controlled status language. Risks follow **Cause → Event → Impact → Controls → Residual**.

### Lint

Run a lint every **10 ingests** or **14 days**, or when you ask. Results go under `.reports/` (not the wiki indexes). Fix what is broken. Do not reorganise the vault to chase a score.

### Absolute rules (short form)

1. Do not write to `my-notes/` unless the owner allows it.
2. Classified `raw/` is immutable.
3. Do not invent facts. Use `unknown`, `not yet sourced`, or `requires confirmation`.
4. Prefer update over a duplicate page.
5. Use exact prefixed folders.
6. After wiki changes: domain index → master index → `log.md`.
7. Treat client, commercial, and HSE material as private.
8. Separate fact, interpretation, and recommendation.
9. Do not silently overwrite contradictions.
10. Do not publish or externalise sensitive material without owner approval.
11. Preserve contested material on rewrite. Relocate it. Do not discard it.
12. Date live status flips: prior value, new value, date, basis.

---

## 4. Key files

| File / folder | Purpose |
|---|---|
| `agents.md` | Operating contract |
| `templates.md` | Filenames, frontmatter, vocabulary, skeletons |
| `changelog.md` | Governance file versions |
| `index.md` | Master index |
| `log.md` | Live journal (newest at top; may rotate to `.archive/`) |
| `inbox/` | New source drop zone |
| `raw/` | Classified immutable sources |
| `wiki/` | Maintained knowledge pages |
| `my-notes/` | Owner-only personal notes |
| `outputs/` | Ad-hoc outputs (not wiki) |
| `.reports/` | Lint reports |
| `.archive/` | Old governance / rolled logs |
| `temp/` | Clearable scratch. Sole scratch root. |

---

## 5. First hour

1. Open the vault in Obsidian. Skim `index.md`.
2. Read `agents.md` §1–3 and Writing Style.
3. Skim `templates.md` naming rules and one project + one source skeleton.
4. Open one project page under `wiki/10) Projects/` if any exist, and follow its source links.
5. Drop a test file in `inbox/` and run classify → ingest, with an agent or by hand.
6. Confirm a new `log.md` entry and index updates.

---

## 6. Related guides

| Document | When |
|---|---|
| `agents.md` | Every wiki-maintenance session |
| `templates.md` | Creating or reshaping a wiki page |

---

## 7. Privacy and ownership

This vault may hold client, commercial, contract, HSE, and personnel material. Do not share it, publish it, or sync it to public AI services in a way that breaks your organisation’s policy. If you are not the vault owner, treat the content as confidential.

**Scaffold:** Craig Unthank ([craig@integratedsteel.com](mailto:craig@integratedsteel.com)). Empty framework: licence only; no IP transfer (`licence`). Your `raw/` and `wiki/` content stays yours (or your client’s). It is not covered by the scaffold licence.

---

_Onboarding README. Companion to agents.md + templates.md. Not a wiki page. Do not index._
