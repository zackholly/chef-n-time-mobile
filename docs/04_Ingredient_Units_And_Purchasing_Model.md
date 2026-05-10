# Ingredient Units and Purchasing Model

## Purpose

The mobile app must improve on the web MVP's unit handling. Recipes, pantry inventory, and grocery purchasing often use different units.

Example:

- recipe calls for `1 tsp salt`
- pantry has `2 lb salt`
- grocery store sells salt by `lb`

The app needs a safe model for this without silently making bad food math.

## Three Unit Contexts

### Recipe Unit

The unit used inside a recipe ingredient.

Examples:

- `1 tsp salt`
- `2 cups rice`
- `1 whole onion`
- `500 g chicken`

### Pantry Unit

The unit the user uses to track what they already have.

Examples:

- `2 lb salt`
- `1 kg rice`
- `3 whole onions`
- `0.5 bottle olive oil`

### Purchase Unit

The unit the grocery list should use for buying.

Examples:

- `1 lb salt`
- `2 lb chicken`
- `1 bag rice`
- `3 whole onions`

## Canonical Unit Concept

The app may convert quantities through a canonical unit.

Recommended canonical units:

- mass -> grams
- volume -> milliliters
- count -> each

Example:

`1 tsp salt -> 6 g -> 0.013 lb`

Then the grocery list can compare against pantry salt stored in pounds.

## Conversion Profile

Some conversions require ingredient-specific knowledge.

Safe generic conversions:

- `3 tsp = 1 tbsp`
- `16 tbsp = 1 cup`
- `1000 g = 1 kg`
- `16 oz = 1 lb`

Ingredient-specific conversions:

- `1 tsp table salt ~= 6 g`
- `1 cup uncooked rice ~= 185 g`
- `1 cup flour ~= 120 g`

Count conversions:

- `1 onion = 1 whole`
- `1 clove garlic = 1 clove`

Package conversions:

- `1 can tomatoes = 14.5 oz`, only if the profile says so
- `1 bag rice = 5 lb`, only if user or starter data defines it

## Confidence Levels

Each conversion profile should have a confidence level:

- `exact`: mathematical unit conversion
- `standard`: common culinary estimate
- `user_defined`: user-specified preference
- `unknown`: conversion not allowed

The grocery generator may only auto-convert when confidence is `exact`, `standard`, or `user_defined`.

## No Silent Guessing

If no trusted conversion exists, the app must not guess.

Instead, the grocery list should show a review item.

Example:

Recipe demand:

- `2 cups spinach`

Pantry:

- `8 oz spinach`

If no spinach volume-to-weight profile exists, show:

- `Spinach - 2 cups needed`
- status: `Review pantry match`

## Purchase Rounding

Purchase quantities should be grocery-friendly.

Examples:

- salt: round up to nearest `0.25 lb` or `1 container`, depending on user preference
- chicken: round up to nearest `0.25 lb`
- onions: round up to whole count
- rice: round up to package or pound if configured

Rounding rules belong to ingredient profiles.

## Pantry Subtraction

Pantry subtraction should happen after recipe demand aggregation and conversion to canonical units.

Example:

Recipes require:

- `1 tsp salt`
- `2 tsp salt`

Aggregate:

- `3 tsp salt`

Convert:

- `3 tsp salt ~= 18 g`

Pantry:

- `2 lb salt ~= 907 g`

Result:

- grocery quantity: `0`

## Purchase Unit Selection

The purchase unit should be selected in this order:

1. user's pantry item purchase unit preference
2. ingredient profile default purchase unit
3. recipe unit, if no conversion is needed
4. manual review

## Required Starter Profiles

The mobile MVP must include starter conversion profiles for common pantry staples used by bundled starter recipes:

- table salt
- kosher salt
- sugar
- all-purpose flour
- rice
- olive oil
- butter
- milk
- chicken breast
- ground beef
- onion
- garlic
- bell pepper
- canned tomatoes

The profile list can be small, but it must be test-covered and versioned with the bundled starter recipe set.

Starter recipe constraint:

- bundled starter recipes should use ingredients and units covered by starter profiles when conversion is expected
- any starter recipe ingredient that cannot be safely converted must produce a tested manual-review grocery item
- starter profiles and bundled recipes should be versioned together so grocery tests remain deterministic

## User Overrides

Users may define or edit conversion preferences later. For MVP, this can be deferred if starter profiles cover the initial recipe set.

When user overrides exist, exports and backups must preserve them.
