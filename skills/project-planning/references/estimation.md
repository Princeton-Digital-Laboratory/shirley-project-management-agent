# Estimation

Two passes, two owners, one consistency check.

## Pass 1 — the PM's high-level sizing

Used for the initial plan and the baseline. Expressed on the **D / W / M scale**.

| Value | Means | Range |
|---|---|---|
| **D** | Days | Under 5 days of effort |
| **W** | Weeks | 5 days to under 4 full weeks |
| **M** | Months | 4 weeks to under 12 months |

**It is an order of magnitude, not a count.** There is no "3D" and no "2W" — the
letter alone is the estimate. A task you think will take three hours is D. A task
you think will take 45 days is M.

The scale has no resolution below a day or above a month, deliberately. At
high-level estimation you are sizing, not scheduling. That gives the notation a
second use: it reads the grain of the breakdown.

- A WBS full of **D** tasks has been decomposed below the planning horizon. Roll
  them up.
- An **M** task is usually a phase waiting to be decomposed.
- **W** is the only bucket with real precision, which is where most leaf tasks
  should sit.

Do not add an hours bucket. Do not allow a count.

## Pass 2 — the resource's detailed estimate

Supplied by whoever will do the work, as each milestone opens, in days. This is
the honest number and it arrives after the baseline was set on pass 1.

Keep both passes. A plan that overwrites the initial sizing with the detailed
estimates loses the ability to see that the project is drifting from its original
shape, which is usually the most important signal available.

## The consistency check

The project plan derives a flag when the detailed estimate contradicts the
bucket:

| Bucket | Detailed estimate should be |
|---|---|
| D | under 5 days |
| W | 5 to under 20 days |
| M | 20 days and over |

A flagged row means either the sizing was wrong or the detail is wrong. Both are
worth knowing and neither is an error to suppress.

## When pass 2 disagrees with the baseline

This is expected, not a surprise, and the PID should say so in 3.1. The response
is defined:

1. Re-estimate the critical path first, not everything.
2. Compare the aggregate change to the schedule and cost tolerances in PID 4.5.
3. Inside tolerance — absorb it, note it in the session delta.
4. Outside tolerance — raise a change request through the re-planning path.

Never quietly update the baseline to match the new estimates. That is how a
project reports zero variance all the way to a missed date.
