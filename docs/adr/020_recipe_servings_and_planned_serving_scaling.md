# ADR-020 - Recipe Servings and Planned Serving Scaling

## Status

Accepted

## Context

Recipes are authored for a base number of servings, but weekly plans may need different quantities depending on how many people are eating that meal.

Example:

- recipe serves 4
- planned dinner expects 2 guests
- grocery and prep demand should use half the recipe quantities

## Decision

Each recipe must define a base serving count.

Each weekly meal assignment stores planned servings for that specific meal slot. The default planned servings value is the recipe's base serving count at assignment time, but the user may change it based on expected guests.

Generation scale:

```text
serving_scale = planned_servings / recipe.servings
```

Grocery generation applies `serving_scale` to recipe ingredient quantities before conversion, aggregation, pantry subtraction, and purchase rounding.

Prep generation applies `serving_scale` to structured prep quantities when those quantities are safe to scale. Prep tasks without meaningful quantities still aggregate by task key and preserve meal links.

## Consequences

Positive:

- recipes remain reusable for different household sizes
- grocery quantities better match the actual plan
- prep quantities can reflect expected guests where safe

Negative:

- generation services must account for per-assignment scaling
- fractional scaled quantities may require rounding at purchase time
- prep tasks without quantities still need source breakdowns rather than invented totals

## Guardrail

Never mutate the recipe's base ingredient quantities when a meal assignment is scaled. Scaling is a planning/generation concern, not a recipe-editing side effect.

