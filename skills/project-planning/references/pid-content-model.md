# PID content model

What the PID must contain. Five sections plus front matter.

The *form* it takes — Word, Confluence pages, a Google Doc, markdown in Git — is
a deployment decision, set by the template named in `domain_config.md`. This file
is what must be in it whatever that form is.

Keep the heading text and the table column orders exactly as written. Monitoring
finds things by heading and by column position, and a renamed heading silently
breaks it.

## Front matter

**Document control** — a two-column Field/Value table: project name, project
manager, project sponsor, business case (a link; the PID does not restate it),
PID version, PID date, status.

**Version history** — version, date, author, what changed, approved by. Also
records which template and design system versions the document was built from.

## 1 Project definition

- **1.1 Vision** — the high-level scope in prose. One or two paragraphs. This is
  the text the kickoff deck quotes verbatim and every BRD derives from.
- **1.2 Objectives and desired outcomes** — ID / Objective / How success is
  judged. The third column is what makes an objective checkable a year later.
- **1.3 Out of scope** — ID / Out of scope / Why, and where it goes instead.
  Scope grows through BRDs, so there must be a line for an increment to cross.
- **1.4 Interfaces and external dependencies** — ID / Interface or dependency /
  Direction / Owner / Needed by.

## 2 Constraints and assumptions

- **2.1 Constraints** — ID / Type / Constraint / What it does to the plan.
  Financial and timing first. A constraint cannot be changed; a preference is
  not a constraint.
- **2.2 Assumptions** — ID / Assumption / If it proves false / Owner. Each is a
  risk that has not been written down yet.

## 3 Methodology

- **3.1 Delivery approach** — prose. Where the predictive skeleton ends and
  iteration begins. This is what later decides whether a slipping task is a
  variance or a sprint outcome.
- **3.2 Deliverables** — ID / Deliverable / Description / Acceptance criteria /
  Owner / Target / Link. **Authoritative.** The project plan tracks state against
  this table and never redefines it. Link is filled in as each deliverable comes
  into existence; 4.4 says where it will land.
- **3.3 Milestones** — ID / Milestone / Date / Deliverables covered / Owner.
  Authoritative; the project plan mirrors them. Milestones are also the phase
  structure — there is no separate lifecycle section.
- **3.4 Tailoring** — Practice / Tailored how / Why. What the standard method
  says to do that this project deliberately is not doing.

## 4 Governance

- **4.1 Project management team** — Role / Name / Organisation / Responsibility.
- **4.2 RACI** — Activity / one column per role. Exactly one A per row.
  Deliverable acceptance belongs here as its own rows; there is no separate
  acceptance-authority table.
- **4.3 Stakeholders** — Name / Role / Organisation / Interest / Influence /
  Engagement approach. Mirrored by the project plan's stakeholder tab; keep the
  name forms identical.
- **4.4 Repositories** — Repository / Platform / **Format** / What lives there /
  Access / Owner. As few as possible, normally two: one for code, one for
  documentation. Any third carries its reason. Anything held somewhere not in
  this table is not project documentation.

  **This table decides the publishing adapter**, so the platform entry must be
  specific — the platform and the space or site within it, not "the wiki" — and
  the Format column
  must say what form a document takes there: a page, a .docx, a spreadsheet,
  markdown. A platform without a format leaves publishing to guess.
- **4.5 Tolerances** — Dimension / Tolerance / Measured against / Escalate to.
  Schedule, cost, scope, quality.
- **4.6 Reporting** — Report / Audience / Cadence / Owner / Built from /
  **Published where**. A cadence with no destination is a report nobody can find.
- **4.7 Change control** — prose. Who approves what at which size, and whether
  approval re-baselines or is absorbed.
- **4.8 Escalation path** — Level / Trigger / Goes to / Response expected within.
  An escalation path with no response time is a suggestion.

## 5 Charter

The charter is part of the PID, not a separate artifact. It is what the kickoff
presents and signing it authorises the project.

- **5.1 Authority to proceed** — what is being authorised, and the PM's delegated
  authority and where it stops.
- **5.2 Sign-off** — Name / Role / Signature / Date.
- **5.3 Kickoff record** — completed at kickoff: date, attendees, charter
  accepted (yes / no / with conditions), conditions or actions.

## Conformance contract

Monitoring reads the PID back. Any template used to render it must honour all of
the following, or it is rejected rather than parsed on a best-effort basis:

1. **The deliverable register (3.2) is a table with an acceptance criteria
   column.** Criteria in prose cannot be counted.
2. **Milestones (3.3) are a table with a date column** carrying the baseline
   date.
3. **Tolerances (4.5) are labelled as tolerances** and give a measurable
   threshold per dimension.
4. **Section numbering follows this document.** Headings are the index.
5. **Table column orders are fixed** as written above.
6. **Real document structure** — headings that are headings, tables that are
   tables. No layout drawn by hand, and no output that flattens structure away.

A PID delivered as a flat PDF, or rewritten freehand, does not conform. Say so
rather than attempting to read it.

## Authoring conventions

Guidance text is marked for the author to delete. Placeholders use a single
consistent marker, so every one can be found with one search. A template whose placeholders are invisible ships half-finished
documents.
