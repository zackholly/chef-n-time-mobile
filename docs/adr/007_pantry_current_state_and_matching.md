# ADR-007 - Pantry Current-State and Matching

## Status

Accepted

## Context

Pantry inventory is used to adjust grocery quantities, but the mobile MVP is not a full pantry ledger or automatic cooking-consumption tracker.

## Decision

Pantry inventory is persistent user-global current state.

Pantry items store:

- display name
- normalized ingredient key
- quantity
- pantry unit code
- category code
- preferred purchase unit code
- optional conversion profile reference

When generating grocery lists:

- match pantry to demand by normalized ingredient key
- convert pantry and demand to the same canonical unit only when safe
- subtract pantry after demand aggregation
- clamp deficits to zero
- create manual-review output if pantry exists but cannot be safely compared

Pantry edits may mark the active/current week grocery snapshot stale, but must not automatically stale historical weeks or prep snapshots.

## Alternatives Considered

Automatic pantry deduction during cooking was rejected for MVP because it requires detailed meal completion tracking and would turn the product into a real-time inventory system.

## Consequences

Positive:

- simple pantry model
- supports pantry-aware shopping
- preserves historical week stability

Negative:

- pantry data may drift if users do not update it
- no historical pantry ledger in MVP

