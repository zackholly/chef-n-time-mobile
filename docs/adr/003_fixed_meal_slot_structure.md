# ADR-003 - Fixed Meal Slot Structure

## Status

Accepted

## Context

The mobile MVP needs a simple weekly planning model that is predictable on a phone and sufficient for grocery and prep generation. Historical web docs used fixed meal slots.

## Decision

The MVP uses fixed daily meal slots:

- breakfast
- lunch
- dinner

Each meal assignment references one recipe, one week, one meal date, and one meal slot.

Snacks, custom meal labels, and multiple recipes per slot are deferred. A later release may add flexible meal sections if the fixed model proves too limiting.

## Consequences

Positive:

- simple planner UI
- predictable grocery and prep inputs
- easier import/export and backup restore
- lower schema complexity

Negative:

- users cannot create custom slots in MVP
- complex meals may require notes or recipe duplication until a richer planner exists

