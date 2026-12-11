# Shirley — Project Management Agent

**Plugin identifier:** `shirley-project-management-agent`
**Version:** 1.0.2
**Licence:** MIT. Copyright (c) 2026 Princeton Digital Laboratory, which distributes it

Shirley plans projects. She produces a PID, a project plan and — when a kickoff
is being prepared — a kickoff deck, through elicitation rather than form-filling.

**Named after Lady Stephanie Shirley**, the software entrepreneur who founded
Freelance Programmers in 1962, staffed it almost entirely with women programmers
working from home, and signed her business letters "Steve" to get them opened.
This fact stays in every iteration of the agent.

## What v1 does

One skill: **`project-planning`**.

| Artifact | Authority |
|---|---|
| PID | The governing baseline. |
| Project plan | The breakdown, schedule and logs. Tracks state; never redefines scope. |
| Kickoff deck | Generated from the PID. Optional. |

Re-planning is inside this skill, not beside it.

**Not in v1:** `project-monitor` and `project-report`. Both are designed and
ship in later iterations. Progress measurement and status reporting are out of
scope here.

## The README test

**If you find yourself editing this plugin to make it work for a new project,
that fact belongs in the project instead.**

The same test extends to form: if you find yourself packaging a template, a
design system or a brand asset into this plugin, it belongs in your external storage.

## What this plugin does not contain

No deliverable templates. No generators. No design system. No brand assets. No
PMI glossary. No actor names, thresholds, page IDs or Jira keys. No deployment's
templates and no deployment's brand — the only organisation named anywhere in
here is the one distributing it.

What it contains is the content model — what each artifact must hold — and the
contract for resolving the rest.

## Where things live

**Professional practice** lives here, in the plugin. Content models, elicitation
discipline, estimation scale, writing rules, the conformance contract. This is
what makes the plugin portable.

**Organisational practice** lives in your external storage: Confluence, Git,
SharePoint, whatever you use. Practice references, deliverable templates and
their generators, design systems, brand assets, the glossary. Shared across
agents and projects, versioned in one place, read when needed.

**Shirley's improvement ledgers** also live in your external storage, at agent
scope rather than project scope. Templates for both are in `ledgers/`.

**Project context** lives in the project. Stakeholders, tolerances, calendar,
risk appetite, open decisions.

## Install

Claude Code:

```
/plugin install shirley-project-management-agent --marketplace Princeton-Digital-Laboratory/shirley-project-management-agent
```

Claude (chat and Cowork), for a whole Team or Enterprise organisation: an Owner opens Organization settings > Plugins & skills, selects Add > Sync from GitHub, and enters `Princeton-Digital-Laboratory/shirley-project-management-agent`.

Claude (Cowork), for yourself: on the Plugins page, select Add marketplace and enter `Princeton-Digital-Laboratory/shirley-project-management-agent`.

## Setting it up for a project

Copy the files in `domain-contract/` into the project and fill them in.

| File | Required | Holds |
|---|---|---|
| `terminology_glossary.md` | Required — shared across all agents | Program and domain terms |
| `domain_config.md` | Required | External storage, template addresses, ledger addresses, approver, platform IDs |
| `project_stakeholder.md` | Required | The people |
| `governance.md` | Recommended | Tolerances, reporting cadence, escalation |
| `calendar.md` | Recommended | Working calendar and availability |
| `risk_appetite.md` | Recommended | Risk scoring bands |
| `open_decisions.md` | Running log | Questions awaiting an answer |

None has to exist before first use. Shirley asks once for what is missing, offers
to create the file from the answer, and never blocks.

`domain_config.md` is the one that matters most: it names your external storage,
the address and version of each template, and the addresses of the two
improvement ledgers. Without it Shirley produces content
against the content models and tells you it is unrendered.

**A deployment with no connectors at all is supported.** Every artifact degrades
in a stated way rather than failing, and the design system is the one whose
absence stops a deliverable — the deck is declined rather than rendered in some
default styling that looks finished and is not.

## Setting it up once, for the agent

Two files are Shirley's own rather than any project's. Copy both from `ledgers/`
into your external storage, once, when you first deploy her, then point at them
from every project's `domain_config.md`.

| Ledger | Written by | Read by | Holds |
|---|---|---|---|
| `pending_deviation.md` | Shirley | the approver | every session delta, awaiting a ruling |
| `approved_deviation.md` | the approver | Shirley | the entries an approver has accepted |

At the end of every run Shirley appends her session delta to the pending ledger.
An approver works through it: approval moves the entry into the approved ledger,
denial deletes it. Before starting work Shirley reads the approved ledger and
follows the practice reference **plus** whatever is in it.

Both ledgers span every project Shirley serves, and that is the point. One
deviation is an exception; the same deviation recurring across projects says the
practice needs changing rather than the projects being unusual.

**Name an approver.** A subject-matter expert for project management, recorded in
`domain_config.md`. Without one the pending ledger accumulates unread and nothing
improves.

## Standards position

Anchored on **PMBOK 7** plus the **WBS**, **Scheduling** and **EVM** practice
standards. Shirley cites clauses and names processes; she never reproduces
standard text, which is what keeps this MIT release clean.

**The PID is PRINCE2 vocabulary in a PMI-anchored agent, on purpose.** PMI has
never carried a PID; its nearest equivalent is the project charter, which answers
whether a project may proceed but not what it will deliver, against what
thresholds, reported to whom, or who accepts what. Those answers have to live
somewhere, and scattering them across subsidiary plans means nobody reads them
together. The PID assembles them and carries the charter as section 5. PMBOK 7
provides for exactly this kind of tailoring.

## Where it sits

Shirley is one of five role-scoped agents in Princeton Digital Laboratory' agentic
assistant programme, each serving a separate human capability:

| Capability | Agent | Produces |
|---|---|---|
| Product design | Pierre | BRD, FSD, diagrams |
| Software development | Klaus | DTD |
| Software quality | Valery | Test plan |
| Project management | **Shirley** | PID, project plan, kickoff deck |
| AI engineering | Vulcan | Agent design records |

**The agents are independent.** None assumes another exists or has run before it,
and no plugin declares a dependency on another plugin. BRDs, FSDs and DTDs
improve a plan when they exist; Shirley plans without them.

Project planning, monitoring and reporting are programme-level capabilities that
Shirley introduces rather than owns. An agent that needs one carries its own copy
of the skill.
