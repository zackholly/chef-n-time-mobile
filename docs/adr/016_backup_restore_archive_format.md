# ADR-016 - Backup and Restore Archive Format

## Status

Accepted

## Context

Chef N Time Mobile is local-first and does not require an account or cloud sync. The user must still be able to move their data to another device and recover from data loss.

Markdown is the recipe sharing format, but full app backup needs a complete structured archive.

## Decision

Full data export uses a versioned backup archive.

Minimum archive contents:

- `manifest.json`
- `chef-n-time-backup.json`
- optional `recipes/*.md` exports for human-readable recipe copies

`manifest.json` must include:

- app name
- backup format version
- app schema version
- export timestamp
- source device/install identifier
- entity counts

`chef-n-time-backup.json` must include:

- app metadata and preferences
- recipes
- recipe ingredients
- recipe prep tasks
- pantry items
- weekly plans
- meal assignments
- grocery snapshots and items
- prep snapshots, tasks, and meal links
- ingredient profiles
- unit definitions or referenced unit version
- user-defined conversion and purchase preferences

Minimum top-level JSON shape:

```json
{
  "format_version": 1,
  "schema_version": 1,
  "exported_at": "2026-05-09T00:00:00Z",
  "app_metadata": {},
  "preferences": {},
  "unit_definitions": [],
  "ingredient_profiles": [],
  "recipes": [],
  "recipe_ingredients": [],
  "recipe_prep_tasks": [],
  "pantry_items": [],
  "weekly_plans": [],
  "weekly_meal_assignments": [],
  "grocery_list_snapshots": [],
  "grocery_list_items": [],
  "prep_list_snapshots": [],
  "prep_task_snapshots": [],
  "prep_task_meal_links": [],
  "export_records": []
}
```

Restore validation order:

1. validate archive readability
2. validate `manifest.json`
3. validate supported backup format version
4. validate supported app schema version or available migration path
5. validate required top-level keys
6. validate entity IDs and relationships
7. validate enum values, unit codes, category codes, and non-negative quantities
8. preview entity counts, conflicts, and destructive replace impact

Restore behavior:

- validate manifest and schema version before writing
- show a preview of imported entity counts and conflicts
- support fresh-install restore
- require explicit confirmation for merge or replace
- never silently delete existing local data
- perform restore transactionally where supported
- leave existing data unchanged if validation or write fails

ID conflict behavior:

- fresh install may preserve IDs
- merge imports must remap conflicting IDs and preserve relationships
- imported recipes are independent local records
- imported backups must not require remote server IDs

Merge behavior:

- existing local data remains unless the user explicitly chooses replace
- conflicting imported IDs are remapped before write
- relationship references are updated to remapped IDs
- imported starter-template references may remain as source metadata, but restore must not require the original app bundle to contain that starter recipe

Replace behavior:

- requires explicit confirmation after preview
- writes the replacement data transactionally where supported
- must not delete existing data until validation succeeds
- must leave existing data unchanged if any write fails

Unsupported version behavior:

- newer unsupported backup format versions must be rejected with a clear message
- older supported versions may be migrated before preview
- failed migration must leave existing data unchanged

## Consequences

Positive:

- user ownership promise is testable
- restores can be validated before mutation
- backups remain portable across iOS, Android, and desktop storage

Negative:

- import logic must handle schema versioning and conflicts
- archive tests are required early

## Guardrail

An implementation is not build-ready until backup export and restore round-trip tests pass on a fresh local database.
