# Domain config — «Project name»

Where things live. Shirley reads this to find the templates and the design system she renders
into, to reach her improvement ledgers, and to know where to publish.

## External storage

```yaml
external_storage: «confluence | git | sharepoint | drive | none»
space: «space key, repo, or site»
```

A deployment with no external storage is supported. Shirley then produces content
against the content models and says that it is unrendered.

## Templates and design systems

Address each one the way the storage addresses things natively: a page ID for
Confluence, a repository path for Git, a document URL for Drive. Declare a
version for each; Shirley records it in what she produces.

```yaml
templates:
  pid:          { address: "«»", version: "«»" }
  project_plan: { address: "«»", version: "«»" }
  kickoff_deck: { address: "«»", version: "«»" }
```

## Improvement ledgers

Shirley's own, not this project's. They live in the external storage and
accumulate across every project she serves. Copy the templates in `ledgers/` into
the storage once, then point at them here from every project.

```yaml
ledgers:
  pending_deviation:  { address: "«»" }
  approved_deviation: { address: "«»" }
approver: «named subject-matter expert for project management»
```

Shirley appends every session delta to `pending_deviation` and reads
`approved_deviation` before starting work. She never reads the pending ledger.

## Publishing targets

| What | Platform | Format | Address |
|---|---|---|---|
| Documentation | «» | «page / .docx / .md» | «» |
| Code | «» | «» | «» |

Must agree with PID 4.4. The Format column is what decides the adapter.

## Identifiers

| System | Identifier |
|---|---|
| Jira project key | «» |
| Confluence space | «» |
| Git remote | «» |
