# Mobile Functional Requirements and Acceptance Criteria

## Purpose

This document turns the mobile MVP guardrails into testable behavior. It is the implementation-facing acceptance baseline for the first mobile build.

## Requirements

### MFR-001 - Offline Local Use

The app shall allow core use without an account, backend, or network connection.

Acceptance criteria:

- Given the device is offline, when the user opens the app, then recipes, pantry, weekly plan, grocery list, prep list, import, and export remain usable.
- Given the app has never authenticated to a remote service, when the user creates local data, then the data is stored on-device.

### MFR-010 - Recipe Management

The app shall allow users to create, edit, duplicate, archive, delete, import, and export structured recipes.

Acceptance criteria:

- Given the user creates a recipe with title, servings, summary note, cuisine, instructions, and ingredient rows containing item, quantity, unit, category, and optional prep step, when the recipe is saved, then all structured fields are persisted locally.
- Given an ingredient row has a prep step, when the recipe is saved, then the app can create or update linked structured prep task data for prep generation.
- Given a recipe has been assigned to a week, when the user deletes it, then it is hidden from new selection but remains available for existing plans and regenerated snapshots.
- Given a recipe is exported, when the file is opened outside the app, then it is readable Markdown with YAML frontmatter.
- Given an exported recipe is imported, when the user confirms import, then the app creates an independent copy and does not overwrite an existing recipe without confirmation.

### MFR-020 - Starter Recipes

The app shall include bundled starter recipes as read-only templates.

Acceptance criteria:

- Given the app is offline on first launch, when the user opens starter recipes, then bundled starter recipes are available without network access.
- Given the user copies a starter recipe, when they edit the copy, then the original starter template is unchanged.
- Given the user assigns a starter recipe to a week, when assignment is confirmed, then the app uses a personal editable copy.
- Given starter recipes use convertible ingredients, when grocery generation tests run, then starter conversion profiles cover the conversion or the item produces a tested manual-review result.

### MFR-030 - Weekly Planning

The app shall support week-scoped meal assignments for breakfast, lunch, and dinner.

Acceptance criteria:

- Given a week has empty meal slots, when the user assigns recipes, then assignments are saved for that canonical `week_start_date`.
- Given the user assigns a recipe to a meal slot, when the assignment is created, then planned servings default to the recipe's base servings.
- Given the user expects a different number of guests for a planned meal, when they update planned servings, then grocery and prep outputs for that week are marked stale if snapshots already exist.
- Given a meal assignment changes after grocery or prep generation, when the planner returns, then affected snapshots are marked stale and remain viewable until regenerated.
- Given a recipe repeats within a week, when grocery and prep snapshots are generated, then repeated recipe ingredients and prep tasks are counted for each assignment.

### MFR-040 - Pantry

The app shall maintain pantry inventory as user-global current state, not a transaction ledger.

Acceptance criteria:

- Given the user edits pantry quantity, unit, category, or purchase preference, when pantry is saved, then the latest pantry state is used for future grocery generation.
- Given pantry changes after a grocery snapshot exists for the active week, when the user views that week, then the active week grocery snapshot is marked stale.
- Given historical weeks exist, when pantry changes later, then historical week snapshots are not automatically marked stale.

### MFR-050 - Grocery Generation

The app shall generate explicit grocery snapshots from weekly assignments, recipe ingredients, pantry items, unit definitions, ingredient profiles, and purchase preferences.

Acceptance criteria:

- Given multiple planned recipes use the same ingredient in compatible units, when grocery generation runs, then demand is aggregated before pantry subtraction.
- Given a recipe serves four and a meal assignment is planned for two servings, when grocery generation runs, then that assignment contributes half of the recipe ingredient quantities before aggregation.
- Given pantry quantity can be safely converted to the demand canonical unit, when grocery generation runs, then pantry is subtracted and deficits are clamped to zero.
- Given a required conversion is unknown or unsafe, when grocery generation runs, then the app creates a manual-review item with preserved source quantities and a review reason.
- Given remaining demand is converted to purchase units, when rounding is needed, then rounding happens after pantry subtraction.
- Given otherwise compatible ingredients have conflicting source categories, when grocery generation runs, then the app aggregates the quantity and chooses a deterministic display category.
- Given an ingredient profile, unit definition, or purchase preference used by an active grocery snapshot changes, when the user views the affected current week, then the grocery snapshot is marked stale.
- Given a grocery snapshot is regenerated, when the new snapshot is materialized, then prior checked states do not carry into the new version.

### MFR-060 - Prep Generation

The app shall generate explicit prep snapshots from structured recipe prep tasks.

Acceptance criteria:

- Given multiple meals require equivalent prep tasks, when prep generation runs, then matching tasks aggregate by normalized task key.
- Given a prep task has compatible structured quantity and the meal assignment planned servings differ from recipe base servings, when prep generation runs, then the prep quantity is scaled before aggregation.
- Given aggregated prep tasks have compatible structured quantities and units, when prep generation runs, then the generated task shows the total prep quantity.
- Given aggregated prep tasks have missing, mixed, or unsafe quantities, when prep generation runs, then the generated task preserves the per-meal source breakdown and does not invent a total.
- Given a prep task is shown, when the user expands or inspects it, then linked meals are visible.
- Given the user opens meal assembly guidance, when prep task meal links exist, then the app groups prepared components by planned meal without requiring a standalone meal-kit entity.
- Given a prep snapshot is regenerated, when the new snapshot is materialized, then prior completion states do not carry into the new version.
- Given users need meal-kit guidance, when prep tasks are shown, then meal-kit association is derived from task meal links; no standalone meal-kit entity is required for MVP.

### MFR-070 - Backup and Restore

The app shall export and restore all user-owned data through a versioned backup archive.

Acceptance criteria:

- Given the user exports all data, when the export completes, then the archive includes manifest metadata, schema version, recipes, ingredients, prep tasks, pantry, plans, snapshots, ingredient profiles, preferences, and user-defined conversion settings.
- Given a backup is imported into a fresh install, when the user confirms restore, then all exported data needed for core workflows is usable offline.
- Given a backup is imported into an install with existing data, when the user chooses merge or replace, then the app previews impact and requires explicit confirmation.
- Given restore validation fails, when the user cancels or rejects the import, then existing local data remains unchanged.

### MFR-080 - Mobile UX

The app shall be designed as a modern native mobile experience for iPhone and Android/Samsung phones.

Acceptance criteria:

- Given the grocery list is open in a store-sized viewport, when the user shops one-handed, then category groups, checkboxes, stale warnings, and manual-review items remain readable and tappable.
- Given prep mode is open on a counter, when the user checks tasks, then task text and meal references remain readable.
- Given the keyboard is open during recipe or pantry editing, when fields are edited, then primary controls remain reachable without desktop-style overflow.
