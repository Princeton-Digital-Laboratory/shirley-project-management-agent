# Project file contract

Shirley holds professional practice. These files hold the facts about one project, and they live
in that project — never in the plugin. None must exist before first use: ask once
for what is missing, offer to create the file from the answer, and never block.

The test, borrowed from Pierre: **if you find yourself editing the plugin to make
it work for a new project, that fact belongs in the project instead.**

Copy the files in this folder into the project and fill them in.

Seven files. Two things that used to sit here — the session delta log and the
approved deviations — are no longer project files. They are Shirley's own
improvement ledgers, they live in the external storage, they accumulate across
every project she serves, and their addresses are declared in `domain_config.md`.
See `ledgers/`.

| File | Required | Holds |
|---|---|---|
| `terminology_glossary.md` | Required — shared across all agents | Program and domain terms |
| `domain_config.md` | Required | The external storage, template addresses, ledger addresses, platform IDs |
| `project_stakeholder.md` | Required | The people |
| `governance.md` | Recommended | Tolerances, reporting cadence, escalation |
| `calendar.md` | Recommended | Working calendar and availability |
| `risk_appetite.md` | Recommended | Scoring bands |
| `open_decisions.md` | Running log | Questions awaiting an answer |

## Shared across the programme

**`terminology_glossary.md`** — the correct-term authority. Shared with Pierre,
Klaus and Valery. Do not fork it, do not write a Shirley-specific copy.

If the project licenses PMI's Lexicon or an equivalent, that is where it goes.
The plugin never carries it.

## Shirley's own

**`domain_config.md`** — the external storage and what lives in it: the address
and declared version of the PID template, the project plan template and the
kickoff design system, the addresses of the two improvement ledgers, the named
approver, and platform identifiers for publishing. This is what makes the adapter
concrete. PID 4.4 names the platform and its format; this file carries the
addresses.

**`project_stakeholder.md`** — name, role, organisation, interest, influence,
engagement approach. Mirrors PID 4.3 and feeds the project plan's stakeholder
tab; keep the name forms identical across all three or the resource list breaks.

**`governance.md`** — variance tolerances by dimension, reporting cadence and
audiences, escalation levels and response times. Feeds PID 4.5, 4.6 and 4.8. If
the organisation has standing thresholds, they live here and the PID inherits
them rather than each project inventing its own.

**`calendar.md`** — working calendar, public holidays, resource availability in
FTE, known absences. Used when turning estimates into dates.

**`risk_appetite.md`** — the scoring bands and what the organisation treats as
acceptable. The default is High=3 / Medium=2 / Low=1 with 6+ High, 3–4 Medium;
override it here rather than in the template.

## Running log

**`open_decisions.md`** — unresolved questions awaiting the PM or sponsor. Add to
it whenever an elicitation ends without an answer. This one is Shirley's own, not
shared with the other agents: each capability is staffed by different people, so
their open questions cannot be one shared set.

## What moved out

The session delta and the approved deviations are now ledgers at agent scope, in
`ledgers/`. A deviation visible only inside one project can never become evidence
about the practice, so the accumulation has to cross projects. Their addresses go
in `domain_config.md`.
