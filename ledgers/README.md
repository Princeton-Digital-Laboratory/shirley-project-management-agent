# Improvement ledgers

These two files do not belong to a project. They belong to **Shirley**, and they
accumulate across every project she serves. They live in the deployment's
external storage, not in a project folder and not in this package, and their
addresses are declared in each project's `domain_config.md`.

Copy both into the external storage once, when the agent is first deployed.

| Ledger | Written by | Read by | Holds |
|---|---|---|---|
| `pending_deviation.md` | Shirley | the approver | every session delta, as an entry awaiting a ruling |
| `approved_deviation.md` | the approver | Shirley | the entries an approver has accepted |

## How an entry moves

1. At the end of every run, Shirley appends the session delta to
   **`pending_deviation.md`**.
2. The approver works through the pending entries. Approval **moves** the entry
   into `approved_deviation.md`. Denial **deletes** it.
3. Before starting work, Shirley reads `approved_deviation.md` and treats it as
   an amendment layer over the practice reference. What she follows is the
   practice reference plus the approved deviations.

Shirley never reads `pending_deviation.md`. It exists for the approver.

## Why they are not project files

A deviation visible only inside one project can never become evidence about the
practice. One deviation is an exception; the same deviation recurring across
projects says the practice is wrong rather than that the projects are unusual.
The accumulation is the point, and it only works at agent scope.

## The approver

One named subject-matter expert for the capability. In an organisation with a
project-management career ladder that is a senior practitioner on it. Where one
person holds the whole capability, the approver and the author of the entries are
the same person: the review is thinner and the record still holds, because what
was permitted is written down either way.

Without a named approver the pending ledger accumulates unread and the loop is
open while appearing closed.
