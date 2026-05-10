# Recipe File Format

## Purpose

Recipes should be easy to export, read, edit, and share outside the app.

The preferred share format is Markdown with YAML frontmatter.

File extension:

- `.md`

## Design Goals

- human-readable
- app-importable
- stable across iOS, Android, and desktop
- friendly to email, text, AirDrop, Nearby Share, cloud drives, and file backups
- preserves enough structure for grocery and prep generation

## Markdown Recipe Format

Example:

```md
---
app: chef-n-time
schema_version: 1
id: 8b24f9f4-7f7a-49d5-81f1-cc1d5532c0b4
title: Chicken Fajitas
summary_note: Weeknight skillet fajitas with sliced peppers and onions.
servings: 4
prep_time_minutes: 20
cook_time_minutes: 25
meal_type: dinner
cuisine: Tex-Mex
categories:
  - dinner
created_at: 2026-05-09T00:00:00Z
updated_at: 2026-05-09T00:00:00Z
---

# Chicken Fajitas

## Ingredients

- 1 lb chicken breast | category: meat | key: chicken_breast
- 2 whole bell peppers | category: produce | key: bell_pepper | prep: sliced
- 1 whole onion | category: produce | key: onion | prep: sliced
- 1 tsp salt | category: spices | key: table_salt

## Prep

- Slice bell peppers | category: produce | key: slice|bell_pepper
- Slice onion | category: produce | key: slice|onion
- Season chicken | category: meat | key: season|chicken_breast

## Cook

1. Heat skillet over medium-high heat.
2. Cook chicken until browned and cooked through.
3. Add vegetables and cook until tender.

## Notes

Good with tortillas, rice bowls, or salad.
```

## Required Frontmatter

- `app`
- `schema_version`
- `title`
- `servings`

## Recommended Frontmatter

- `id`
- `summary_note`
- `prep_time_minutes`
- `cook_time_minutes`
- `meal_type`
- `cuisine`
- `categories`
- `created_at`
- `updated_at`

## Ingredient Line Format

Human-readable ingredient first, structured metadata second.

Pattern:

```text
- {quantity} {unit} {name} | category: {category} | key: {normalized_key} | prep: {optional_note} | prep_step: {optional_step}
```

Import behavior:

- parse quantity, unit, and name when possible
- prefer explicit `key` metadata when present
- fall back to normalizer when `key` is missing
- preserve raw text if parsing is incomplete
- import `prep_step` as the ingredient-level prep step and, when possible, create a linked structured prep task
- interpret ingredient quantities as quantities for the recipe's base `servings`

## Prep Task Line Format

Pattern:

```text
- {display text} | category: {category} | key: {normalized_task_key}
```

## Export Rules

- Recipe export must not require internet access.
- Export should use the native share sheet.
- Exported Markdown should be readable without the app.
- Import should show a preview before saving.
- Import should never overwrite an existing recipe without confirmation.

## Full-Fidelity Backup

Markdown is preferred for recipe sharing.

For full app backup, use a structured archive:

- `manifest.json`
- `chef-n-time-backup.json`
- optional recipe `.md` files

The backup format should preserve:

- recipes
- ingredients
- prep tasks
- pantry items
- weekly plans
- grocery snapshots
- prep snapshots
- ingredient profiles
- user conversion preferences

Minimum structured backup JSON should include top-level arrays for recipes, recipe ingredients, recipe prep tasks, pantry items, weekly plans, meal assignments, grocery snapshots/items, prep snapshots/tasks/meal links, ingredient profiles, unit definitions, and export records. The backup archive ADR is the source of truth for restore validation, merge, replace, and version handling.

Minimum manifest fields:

- app name
- backup format version
- app schema version
- export timestamp
- source device or install identifier
- entity counts

Restore rules:

- validate manifest and schema version before writing
- show import preview before mutation
- support fresh-install restore
- require explicit merge or replace confirmation when local data exists
- remap conflicting IDs during merge while preserving relationships
- perform restore transactionally where supported
- leave existing local data unchanged if validation or write fails
