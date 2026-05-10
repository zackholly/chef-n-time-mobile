# ADR-008 - Grocery Snapshot Generation

## Status

Accepted

## Context

The grocery list is derived from ingredients across all recipes assigned to a weekly meal plan. Live recalculation or incremental mutation would make shopping state unpredictable.

## Decision

The system generates a full grocery snapshot only when the user explicitly generates or regenerates the grocery list for a week.

Materialization process:

1. Load the selected weekly plan.
2. Collect recipe ingredients from assigned meals.
3. Scale ingredient quantities by each assignment's planned servings.
4. Normalize ingredient identity.
5. Apply allowed conversions and profile lookups.
6. Aggregate demand.
7. Subtract pantry where safe.
8. Create a grocery snapshot record.
9. Create grocery snapshot item records.

If a grocery snapshot already exists for the week, regeneration creates a new active version and marks the previous active version inactive. Checklist state is tied to the snapshot version and resets on regeneration.

## Consequences

Positive:

- deterministic grocery output
- simpler testing and debugging
- shopping checkboxes do not mutate unexpectedly

Negative:

- the list may become stale after planner, planned serving, recipe, pantry, ingredient profile, unit definition, or purchase preference edits
- the user must explicitly regenerate to update it
