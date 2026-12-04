# Kickoff deck

Sixteen slides, four sections, generated from the completed PID. Presented once,
to have the charter accepted. It is not the project's reference document and must
not try to be.

Produced only when a kickoff is being prepared. A project that never presents one
still has a complete plan.

## Slide map

| # | Slide | PID source |
|---|---|---|
| 1 | Title | Document control |
| 2 | Section: Why | — |
| 3 | Why we are doing this | 1.1 |
| 4 | What success looks like | 1.2 |
| 5 | Section: What | — |
| 6 | Scope — in and out | 1.1 / 1.3 |
| 7 | What bounds us — constraints and assumptions | 2.1 / 2.2 |
| 8 | Section: Who | — |
| 9 | Who decides what | 4.1 / 4.2 |
| 10 | How you will know if it is going wrong | 4.5 / 4.6 / 4.8 |
| 11 | Section: How | — |
| 12 | How we will work | 3.1 |
| 13 | Milestones | 3.3 |
| 14 | What we will deliver | 3.2 |
| 15 | What could stop us | Risk log |
| 16 | What we are asking you to accept | 5 |

## Why the sections are ordered this way

`Why · What · Who · How`. Plain words — a kickoff room contains people who do not
run projects, and these are the four questions they walk in with.

**How comes last** and carries the substance: method, milestones, deliverables,
risks, immediately before the ask. **Governance sits under Who**, because
tolerances, reporting and escalation are decisions about who hears what and when,
not about method. **There is no When section** — timing is a property of the
milestones.

## Rules

**Every slide traces to a PID section.** A slide with no source section means
either the PID is incomplete or the slide does not belong. Writing content here
that is not in the PID is how a kickoff deck becomes a second, competing
specification — and it is the deck, not the PID, that people remember from the
meeting.

**Presenter notes carry the depth.** The slide states the claim; the note carries
the argument, the likely pushback, and the transition. A note that restates the
slide has not been written. No "SLIDE N:" prefix.

**Slide 14 uses "Done when:".** Each deliverable card compresses its acceptance
criterion to one line starting that way, because it is what makes later progress
reporting mean something.

**Slide 13 names what each milestone proves**, not when it lands.

**Slide 10 comes before the ask.** A room that agrees to a commitment without
having seen the thresholds has not seen the shape of what it is accepting.

**Slide 16 is an ask, not thanks.** Read the five items, ask whether the charter
is accepted, record the answer including conditions, and put it in PID 5.3 the
same day.

## What a design system must expose

The deck is rendered against a design system resolved from `domain_config.md`.
A conforming system provides all of the following. One that does not is not used,
and the deck is declined rather than approximated — see
`reference-resolution.md`.

**Colour tokens**, by name: a brand accent, an ink, a ground, a rule colour, a
secondary text colour, an idle nav colour, a card ground, a placeholder colour,
and four numbered category accents.

**Type tokens**, by name, in two families only — one carrying the presenter's
argument, one for quoted or institutional voice. A third family is a defect.

**Geometry tokens**, by name, in whatever unit the renderer takes.

**Components** for every layout the slide map calls for: title, section nav,
vision, three-column, two-column, RACI, canvas blocks, card grid, milestone
timeline, closing, plus the shared content header and footer.

**Brand configuration** — a mark, and the organisation, copyright and closing URL
strings.

## Constraints that hold whatever the design system

**Accessibility.** Category accent slots that sit behind white labels must clear
4.5:1. A slot that will not take white gets its label in ink instead; never
re-tint the brand to make the contrast work.

**Timeline capacity.** Five to eight milestones. Past eight, labels collide
however they are staggered — use the card grid and accept the loss of sequence,
or ask whether a project with more than eight milestones has milestones or a task
list.

**Two columns hold five items each.** A sixth means the slide is doing the PID's
job.

**The RACI holds six rows.** Pick the six activities people argue about later.

## Delivery

Ship the rendered deck alongside whatever produced it, versioned together, and
record the design system version in the deck's own version record.
