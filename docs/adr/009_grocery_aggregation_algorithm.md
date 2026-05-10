# ADR-009 - Grocery Aggregation Algorithm

## Status

Accepted

## Context

Grocery generation must be deterministic, pantry-aware, and safe around unit conversion. Without a locked calculation order, implementations may produce inconsistent results.

## Decision

Grocery generation follows this sequence:

1. Retrieve all recipe assignments for the selected week.
2. Collect ingredients from assigned recipes only.
3. Scale each ingredient quantity by `planned_servings / recipe.servings` for that assignment.
4. Normalize ingredient identity.
5. Attach ingredient profiles when available.
6. Convert each scaled recipe quantity to a canonical unit when possible.
7. Partition compatible demand by normalized ingredient key, canonical unit, and compatible conversion profile.
8. Sum quantities within each partition.
9. Load matching pantry items.
10. Convert pantry quantities to the demand canonical unit when possible.
11. Subtract pantry after demand aggregation.
12. Clamp resulting quantity to zero minimum.
13. Omit zero-quantity buy rows or display them as "no need to buy" according to UI needs.
14. Choose purchase unit.
15. Convert remaining demand into purchase unit when safe.
16. Apply purchase rounding.
17. Choose a deterministic display category.
18. Sort by category and display name.
19. Persist the grocery list as a generated snapshot.

Manual-review items are created when required conversions are unknown or unsafe. They preserve source recipe demand, pantry quantities, attempted conversion path, and a human-readable reason.

Category is display metadata, not a quantity aggregation key. Compatible ingredient demand must not remain split only because source categories differ. When categories conflict after safe aggregation, choose display category using ingredient profile category, majority source category, first source category by deterministic source order, then `other`.

## Alternatives Considered

Ad hoc aggregation during UI rendering was rejected because calculation logic would become fragmented and hard to test.

Inventory subtraction before aggregation was rejected because it introduces inconsistent intermediate states.

## Consequences

Positive:

- deterministic grocery behavior
- easier automated testing
- safer pantry subtraction

Negative:

- some duplicate-looking items remain separate when conversion is unsafe
- display category conflicts require deterministic resolution
