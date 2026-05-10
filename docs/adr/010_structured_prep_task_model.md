# ADR-010 - Structured Prep Task Model

## Status

Accepted

## Context

The weekly prep list should help the user batch similar work across meals. A flat checklist or raw instruction parser would fail that core product goal.

## Decision

Recipe prep tasks are stored as structured records.

Minimum fields:

- display text
- action text
- target text
- normalized task key
- category code
- optional recipe ingredient reference
- optional quantity
- optional unit code
- quantity source

Prep generation aggregates equivalent tasks by normalized task key. The normalized task key should incorporate the action, target ingredient/prep component, category, and any structured quantity/unit data needed to avoid unsafe merges.

When quantities are available, prep generation must produce a total prep quantity only when source quantities are safe to add. If equivalent tasks have mixed units or missing/ambiguous quantities, the app still aggregates the task but preserves a per-meal source quantity breakdown instead of inventing a total.

When a recipe is assigned with planned servings different from the recipe's base servings, prep generation scales structured prep quantities by `planned_servings / recipe.servings` before aggregation. The recipe's stored prep task quantities are not mutated.

Examples:

```text
Slice 3 onions - Stir Fry, Fajitas, Philly Cheesesteak Sandwiches
Slice bell peppers - quantity review: Stir Fry needs 1 whole, Fajitas needs 2 cups sliced
```

The UI may let users edit friendly text, but the stored task must remain structured enough for deterministic aggregation.

## Alternatives Considered

Raw instruction parsing was rejected because it would require unreliable NLP for MVP.

No aggregation was rejected because it weakens the weekly prep value proposition.

## Consequences

Positive:

- deterministic prep aggregation
- supports meal-kit guidance
- easier prep generation tests

Negative:

- recipe entry requires structured prep data
- normalization must be conservative to avoid merging different tasks
