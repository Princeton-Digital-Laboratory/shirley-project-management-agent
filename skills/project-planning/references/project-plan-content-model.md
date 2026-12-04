# Project plan content model

Six tabs. The form is a deployment decision — a spreadsheet in most, something
else elsewhere — and the template named in `domain_config.md` decides it. What
follows is what must be there.

The artifact is called the **project plan**. Not "the workbook": it happens to be
a workbook in some deployments, and that is a rendering rather than its name.

## Read Me

Project header (name, PM, plan version, plan date, baseline status), the PID
link, the tab index, the colour legend, and a note on how the tabs join.

## Tasks — the work breakdown

| Field | Kind |
|---|---|
| WBS # | input |
| Level | derived from the dot depth |
| Parent WBS | derived |
| Task | input |
| Deliverable | input — ties to PID 3.2 |
| Description | input |
| Acceptance criteria | input |
| Owner | input |
| Initial HL estimate (D-W-M) | input, constrained to D/W/M |
| Estimate (days) | input |
| Estimate basis | PM high-level / Resource detailed |
| Notes | input |
| Estimate check | derived — flags the HL bucket against the detailed estimate |

The WBS number is the primary key. Everything joins on it.

## Gantt — the schedule

| Field | Kind |
|---|---|
| WBS # | input |
| Task | derived — looked up by WBS number |
| Resource | input, constrained to the stakeholder list |
| Start | input |
| End | input |
| Duration (d) | derived |
| % Complete | input |
| Dependencies | input — predecessor WBS numbers |
| Status | derived |

Then the timeline: weekly columns labelled **W1…Wn**, with the month above as
the temporal anchor and no date row. W1 is anchored to the Monday of the week
containing the earliest task start, so the column count always reads as true
project size.

No critical path. Dependencies are free text; a spreadsheet that computes a
critical path is either macro-driven or circular-reference-prone, and neither
belongs in a template a human edits.

## Risk Log

Risk ID / Risk name / Description / Likelihood / Impact / **Risk level** /
Mitigation strategy / Owner / Status / Date raised / Next review.

Likelihood and Impact are High/Medium/Low. **Risk level is derived** — score
High=3, Medium=2, Low=1, multiply; 6+ is High, 3–4 Medium, 2 and below Low. It is
never typed: a typed risk level is an opinion wearing a number, and it drifts
toward whatever the owner wants the report to say. Override the bands in
`risk_appetite.md`, not in the template.

Every risk carries an owner, a response and a trigger for that response. A risk
with no trigger is an observation.

A risk that materialises stops being a risk. Move it to the Problem Log and close
it here with status "Became a problem".

## Problem Log

Problem ID / Date raised / Description / Solution / Owner / Status / From risk.

Things that have already happened. "From risk" keeps the lineage when a logged
risk came true. Keeping the two apart is what lets the risk log stay predictive.

## Stakeholders

ID / Name / Role / Organisation / Email / Type / Availability % / Assigned tasks
/ Notes. The name column feeds the schedule's resource list, so name forms must
stay consistent — and consistent with PID 4.3. Assigned tasks is a derived count:
a crude over-allocation smell test that counts tasks, not effort.

## Owed for a future version

A **Milestones** tab mirroring PID 3.3, and a **Deliverables** tab tracking state
against PID 3.2. Until they exist, monitoring reads deliverable state from the
PID plus whatever the PM supplies — which is weaker evidence and should be said
out loud rather than papered over.

The **baseline snapshot** also has no mechanism behind it yet. Freezing a dated
copy by hand is the current answer.
