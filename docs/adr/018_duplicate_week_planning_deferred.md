# ADR-018 - Duplicate Week Planning Deferred

## Status

Accepted

## Context

Historical web ADRs considered duplicate-previous-week behavior. The mobile MVP already has enough scope in local storage, import/export, grocery conversion, pantry subtraction, prep aggregation, and backup/restore.

Duplicating weeks introduces edge cases around copied assignments, stale generated outputs, pantry context, and user expectations for what should carry forward.

## Decision

Duplicate-previous-week behavior is not part of the mobile MVP.

For MVP:

- users create or open a week directly
- meal assignments are managed explicitly within that week
- grocery and prep outputs are generated from the current week inputs only
- no duplicate-week command is required

Recipe duplication remains in scope. This ADR only defers duplicating whole weekly plans.

## Consequences

Positive:

- keeps the first mobile workflow smaller
- avoids duplicate-week snapshot edge cases
- can be added later without invalidating the current data model

Negative:

- users cannot accelerate recurring plans by cloning a prior week in MVP
- repeated week planning remains more manual until a later release

