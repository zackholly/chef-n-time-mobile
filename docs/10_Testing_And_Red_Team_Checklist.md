# Testing and Red Team Checklist

## Purpose

This checklist defines the risks that must be tested before the mobile MVP is considered build-ready.

## Unit Tests

### Ingredient Normalization

Test:

- capitalization
- whitespace
- punctuation
- simple plurals
- common aliases if implemented

### Unit Conversion

Test:

- tsp to tbsp
- tbsp to cup
- g to kg
- oz to lb
- ml to l
- ingredient-specific tsp salt to grams
- unknown conversion fails safely

### Grocery Generation

Test:

- scales ingredient quantities by planned servings before aggregation
- aggregates ingredients across recipes
- handles repeated recipes
- subtracts pantry after aggregation
- clamps at zero
- chooses purchase unit correctly
- rounds purchase quantity correctly
- aggregates compatible ingredients even when source categories conflict
- resolves display category deterministically
- marks manual review when conversion is unknown
- persists snapshot output

### Prep Generation

Test:

- aggregates equivalent tasks
- scales safe prep quantities by planned servings
- sums prep quantities only when units and structured task identity are compatible
- preserves per-meal source quantity breakdowns when totals are unsafe
- links tasks to meal assignments
- derives meal assembly guidance from prep task meal links
- handles repeated recipes
- preserves checkbox state until regeneration
- resets checkbox state after regeneration

### Import and Export

Test:

- recipe export creates valid Markdown
- recipe import previews fields
- import preserves ingredients and units
- malformed Markdown fails gracefully
- backup export includes all required data
- backup restore into fresh install works
- backup merge previews conflicts and preserves relationships
- failed restore leaves existing data unchanged

## Mobile QA

Test on:

- small iPhone viewport
- large iPhone viewport
- Samsung/Android phone viewport
- light mode
- dark mode
- offline mode

Validate:

- no desktop-style overflow
- no tiny tap targets
- no text clipping in common controls
- grocery list is usable one-handed
- prep list is readable from counter distance
- recipe editor remains usable with keyboard open

## Red Team Scenarios

### Data Ownership

- Can the user use the app without an account?
- Can the user export all data?
- Can a backup restore on a clean install?
- Does any core workflow fail without network?

### Conversion Safety

- Does the app ever silently guess an unknown conversion?
- Can the user see why an item needs manual review?
- Are starter conversion profiles test-covered?

### Stale Snapshots

- Does editing a planned recipe mark grocery and prep stale?
- Does editing any field, ingredient row, or prep task row on an assigned recipe mark affected outputs stale?
- Does changing planned servings on a meal assignment mark grocery and prep stale?
- Does editing pantry mark grocery stale?
- Does editing pantry avoid staling historical weeks?
- Does editing pantry avoid staling prep snapshots?
- Does changing ingredient profile, unit definition, or purchase unit preference mark grocery stale?

### Recipe Sharing

- Is exported Markdown readable outside the app?
- Can the app import its own exported recipe?
- Does import create an independent copy?

### Destructive Actions

- Are recipe deletes confirmed?
- Can historical plans still render deleted recipes?
- Does import avoid silent overwrite?

## Build Readiness Bar

Before implementation moves beyond MVP foundation:

- core schema is migrated locally
- grocery generation tests pass
- conversion tests pass
- recipe export/import round trip passes
- backup restore passes
- backup merge and failed-restore tests pass
- stale snapshot tests cover assigned recipe edits and pantry scope
- no required backend exists for core app startup
