# ADR-013 - Recipe Deletion Behavior

## Status

Accepted

## Context

Recipes can be deleted from the recipe library, but they may already be referenced by weekly meal assignments, grocery snapshots, prep snapshots, and historical plans.

## Decision

Recipe deletion follows a safe lifecycle rule.

If a recipe is not referenced by any weekly meal assignment or generated snapshot, it may be hard-deleted.

If a recipe is referenced, deletion becomes a soft delete:

- the recipe is hidden from new recipe selection flows
- existing week assignments remain valid
- historical and currently assigned weeks may continue to materialize grocery and prep snapshots from the deleted recipe data

If a recipe used by an assigned week is edited, affected generated outputs become stale according to ADR-012.

## Alternatives Considered

Hard delete without checks was rejected because it can break plans and snapshots.

Blocking deletion while assigned was rejected because it creates unnecessary recipe-library friction.

Automatic removal from meal plans was rejected because it would silently change user plans.

## Consequences

Positive:

- protects planner integrity
- prevents broken data references
- keeps historical weeks reproducible

Negative:

- requires soft-delete filtering
- referenced recipe data must remain available

