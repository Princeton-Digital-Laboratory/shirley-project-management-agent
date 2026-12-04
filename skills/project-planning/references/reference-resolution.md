# Resolving references from the external storage

This plugin carries method. Templates, design systems, glossaries and brand
assets live in the deployment's external storage and are read when they are needed.

## Where the addresses come from

`domain_config.md` in the project names the external storage and then addresses
each reference using whatever address that storage uses natively: a page ID for
Confluence, a repository path for Git, a document URL for Drive. Do not parse or
interpret the address; pass it to whatever reads the storage.

```yaml
external_storage: <system>
space: <space or root>
templates:
  pid:          { address: "<address>", version: "<version>" }
  project_plan: { address: "<address>", version: "<version>" }
  kickoff_deck: { address: "<address>", version: "<version>" }
```

The shape is fixed; every value comes from the deployment. A deployment with no
external storage configured is a supported configuration, not an error.

## Version recording

Every reference declares a version. Record, in the version history of the
artifact you produce, which version of each reference it was built from. A
deliverable is then traceable to the template that shaped it, and a template
change becomes visible rather than silent.

## When a reference cannot be obtained

**One rule, and it does not distinguish the cause.** Whether the connector is
absent from the session, the call fails, or the address resolves to something
that cannot be read: name the reference you could not obtain, say what it was
needed for, and then either stop or proceed with an explicitly stated default.

Never substitute a default silently. A deck rendered in unnamed default styling
looks finished and is not.

Per artifact:

| Reference missing | Behaviour |
|---|---|
| PID template | Produce the PID content against the content model and say it is unrendered. The content is the valuable part. |
| Project plan template | Same. |
| Design system | **Decline the deck.** Produce the PID and the project plan as normal and name the reference that was missing. |
| Terminology glossary | Proceed, and flag that terminology has not been checked. |
| Practice reference | Follow the method in this plugin and say the deployment's practice reference was unavailable. |

The deck degrades first by design: the PID and the project plan are the point of
this skill, and a kickoff that waits a day costs less than a plan that does not
exist.

## A note on what not to do

Do not copy a template into the project to avoid fetching it again. The copy
dates the moment the stored version moves, and nothing will tell you. Fetch each
time, record the version, and let a version change be visible.
