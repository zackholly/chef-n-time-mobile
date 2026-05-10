# ADR-011 - Derived Meal-Kit Guidance

## Status

Accepted

## Context

The product concept includes helping users assemble practical meal kits during weekly prep. A standalone `MealKit` entity would add schema, UI, completion, and lifecycle complexity before the MVP proves the workflow.

## Decision

Meal-kit guidance is derived, not stored as a standalone entity.

Meal-kit composition is inferred from:

- weekly meal assignments
- recipe ingredients
- structured prep tasks
- generated prep task meal links

Generated prep tasks display the meals they support. The prep experience must make it clear which prepared components belong to which meals.

Example:

```text
Slice onions - Stir Fry, Fajitas, Philly Cheesesteak Sandwiches
```

The prep experience must also support a derived meal assembly view. This view groups prepared components by planned meal using `PrepTaskMealLink` rows.

Example:

```text
Chicken Fajitas
- sliced onion
- sliced bell peppers
- seasoned chicken
```

The MVP must not add a standalone `MealKit` entity unless a later ADR proves the prep-task meal-link model cannot support the required guidance.

## Consequences

Positive:

- simpler database schema
- fewer UI states
- supports practical assembly guidance

Negative:

- no persistent kit completion object
- no meal-kit analytics in MVP
