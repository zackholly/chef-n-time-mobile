# Grocery Aggregation and Conversion Rules

## Purpose

This document defines deterministic grocery generation for the mobile app.

The output must be understandable, testable, and safe. Conversion should improve shopping behavior without silently inventing uncertain quantities.

Manual-review items are first-class grocery output. They must not be hidden, dropped, merged into converted items, or converted by fallback guesses.

## Inputs

Grocery generation reads:

- selected weekly plan
- weekly meal assignments
- recipe ingredients for assigned recipes
- recipe base servings
- planned servings on each meal assignment
- pantry items
- ingredient profiles
- unit definitions
- user purchase preferences

## Outputs

Grocery generation writes:

- `GroceryListSnapshot`
- `GroceryListItem` rows
- conversion status and notes
- required, pantry, and purchase quantities where available
- source quantity breakdowns for manual-review and conversion explanation
- manual-review reasons when conversion or pantry matching is unsafe

## Algorithm

1. Load assigned recipes for the selected week.
2. Collect all recipe ingredients from assigned recipes.
3. Calculate serving scale for each assignment: `planned_servings / recipe.servings`.
4. Scale each recipe ingredient quantity by the assignment serving scale.
5. Normalize ingredient identity.
6. Attach ingredient profiles when available.
7. Convert each scaled recipe quantity to a canonical unit when possible.
8. Group compatible demand by normalized ingredient key, canonical unit, and compatible conversion profile.
9. Load matching pantry items.
10. Convert pantry quantities to the same canonical unit when possible.
11. Subtract pantry quantity from required quantity.
12. Clamp negative results to zero.
13. Choose purchase unit.
14. Convert remaining demand into purchase unit when possible.
15. Apply purchase rounding.
16. Choose a deterministic display category.
17. Mark uncertain items as manual review.
18. Persist the generated snapshot.

## Serving Scale Rules

Recipe ingredient quantities are authored for the recipe's base servings. Each weekly meal assignment supplies planned servings for the expected guests.

Generation must multiply each source ingredient quantity by:

```text
planned_servings / recipe.servings
```

Scaling happens before unit conversion, aggregation, pantry subtraction, and purchase rounding.

Do not write scaled quantities back to the recipe. Scaling belongs to the generated snapshot and source breakdowns.

## Aggregation Rules

Category is display metadata, not a quantity aggregation key.

Compatible demand should not remain split only because two source rows use different categories. If category values conflict after otherwise safe aggregation, choose display category in this priority:

1. ingredient profile category
2. majority source category among contributing rows
3. first source category by meal/date/sort order
4. `other`

### Same unit

If ingredient key and unit match exactly, aggregate directly.

Example:

- `1 tsp salt`
- `2 tsp salt`

Result:

- `3 tsp salt`

### Compatible units

If units are compatible through exact unit conversion, aggregate through canonical units.

Example:

- `1 tbsp olive oil`
- `3 tsp olive oil`

Result:

- `2 tbsp olive oil`

### Ingredient-specific conversion

If conversion requires ingredient-specific knowledge, use the ingredient profile.

Example:

- `1 tsp table salt`
- profile: `1 tsp = 6 g`

Result:

- may compare against pantry salt stored as `lb`

### No conversion

If units cannot be safely converted, do not merge them.

Create a manual-review grocery item.

Manual-review items must preserve:

- contributing recipe names or assignment references
- original recipe quantities and units
- matching pantry quantities and units, if any
- attempted conversion path, if any
- reason conversion was rejected

## Pantry Matching Rules

Pantry can subtract from demand only when:

- normalized ingredient key matches
- both quantities can be represented in the same canonical unit
- conversion profile allows the conversion

If pantry exists but cannot be converted, show review state.

## Purchase Unit Rules

Use purchase unit in this priority:

1. pantry item purchase preference
2. ingredient profile default purchase unit
3. recipe unit if no conversion is needed
4. manual-review fallback

## Rounding Rules

Apply rounding after pantry subtraction.

Examples:

- count items round up to whole numbers
- meat may round up to nearest `0.25 lb`
- spices may round up to container or configured unit
- package units round up to whole packages

Rounding rule should be visible in code and test-covered.

## Display Rules

Each grocery item should be able to explain itself.

Recommended display details:

- item name
- purchase quantity
- purchase unit
- category
- checked state
- optional "from pantry" details
- optional conversion review note

Example:

```text
Salt - no need to buy
Required: 18 g
Pantry: 2 lb
```

Manual review example:

```text
Spinach - review quantity
Recipes need: 2 cups
Pantry has: 8 oz
No trusted cup-to-ounce conversion for spinach.
```

## Staleness Rules

Mark grocery snapshot stale when:

- meal assignment changes
- planned servings on a meal assignment changes
- assigned recipe changes
- recipe ingredient changes
- pantry changes after grocery generation
- ingredient profile used by the snapshot changes
- purchase unit preference changes
- unit definition used by the snapshot changes

Do not auto-regenerate silently. Show the user that regeneration is available.

Pantry staleness scope:

- pantry is global current state
- pantry edits may mark the active/current week grocery snapshot stale
- pantry edits must not automatically mark historical weeks stale
- pantry edits do not mark prep snapshots stale

## Test Cases Required

- same-unit aggregation
- volume-to-volume conversion
- mass-to-mass conversion
- tsp salt to lb pantry subtraction
- pantry covers all demand
- pantry covers partial demand
- unknown conversion creates manual-review item
- purchase rounding after subtraction
- repeated recipe in same week
- deleted or archived recipe already in historical plan
