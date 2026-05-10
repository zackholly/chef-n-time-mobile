# Implementation planning verdict

Docs are ready enough to implement. The active `docs/` set contains the product, architecture, data model, schema, starter recipe, test, acceptance, and ADR baseline needed for the first Chef N Time Mobile MVP.

The Copilot agent guardrail prerequisite was missing when planning began because `docs/18_Copilot_Agent_Guardrails.md` did not exist. It has now been added, and Sprint 0 requires implementation agents to verify it before product code starts.

Do not use `web-app-docs/` as implementation source material.

## 1. Assumptions

- Flutter is the mobile framework for iOS and Android.
- SQLite plus Drift is the local persistence stack.
- The app has no required backend, account, hosted database, cloud sync, analytics, or telemetry for MVP core workflows.
- UUID text IDs are generated locally.
- Quantities use SQLite `REAL` for MVP with deterministic service-level formatting and rounding.
- Recipe source quantities are authored for `recipe.servings`; planned meals scale generation with `planned_servings / recipe.servings`.
- Starter recipes and starter conversion profiles are bundled offline and versioned together.
- Recipe prep tasks are initially derived from ingredient-level prep steps.
- Manual-review grocery rows are valid output when conversion is unsafe.
- UI implementation begins after database, seed data, repositories, and core services are testable.

Locked Sprint 0 decisions:

- App display name: `Chef N Time`.
- Dart package name: `chef_n_time_mobile`.
- State management package: Riverpod.
- Navigation package: `go_router`.
- Seed storage format: Dart constants for v1 unless implementation discovers a strong reason to use asset JSON with loader tests.
- Backup archive package: choose during the backup sprint; likely `archive`.

Open decisions before coding:

- None blocking Sprint 1.

## 2. Sprint Map

| Sprint | Goal | User-visible or test-visible outcome | Entry criteria | Exit criteria |
| --- | --- | --- | --- | --- |
| 0 | Readiness and guardrails | Agents have source rules, package plan, commands, and first prompt | Docs baseline exists | Guardrail doc exists and scaffold decisions are clear |
| 1 | Repository setup and Flutter scaffold | App launches as a local-only mobile shell | Sprint 0 complete | `flutter test` and `flutter analyze` pass |
| 2 | Drift database shell | Test database opens with migration discipline | Flutter scaffold exists | DB open, foreign key, and migration harness tests pass |
| 3 | Schema v1 and seed loading | v1 tables, units, starter profiles, and starter recipes load offline | DB shell works | Schema and seed tests pass |
| 4 | Core repositories and normalizers | Typed data access and deterministic keys exist | Schema v1 exists | Repository and normalizer tests pass |
| 5 | Recipe service layer | Recipes can be created, copied, edited, archived, and deleted safely | Repositories exist | Recipe service tests pass |
| 6 | Weekly planner service layer | Plans, meal slots, planned servings, and stale flags work | Recipe services exist | Planner and freshness tests pass |
| 7 | Grocery conversion/generation | Conversion-aware grocery snapshots are deterministic | Planner services exist | Grocery service tests pass |
| 8 | Prep and meal assembly services | Prep snapshots and assembly guidance are generated | Planner services exist | Prep service tests pass |
| 9 | Recipe library and planner UI | User can manage recipes and plan a week | Services stable | Widget tests and manual launch pass |
| 10 | Grocery UI | User can generate, review, and check grocery list | Grocery services stable | Grocery widget tests pass |
| 11 | Prep UI | User can generate/check prep and view meal assembly | Prep services stable | Prep widget tests pass |
| 12 | Recipe Markdown export/import | Individual recipes round-trip through Markdown | Recipe services stable | Markdown round-trip tests pass |
| 13 | Backup export/restore | Full backup archive exports/restores offline | Schema/services stable | Fresh restore, merge, replace, and failed-restore tests pass |
| 14 | Final QA | MVP validated against docs and acceptance criteria | Feature slices complete | Full tests, analyze, accessibility, mobile, and offline QA pass |

## 3. Vertical Slices

Use the standard handoff template from `docs/18_Copilot_Agent_Guardrails.md` for every slice:

```text
Slice:
Goal:
Docs used:
Files changed:
Tests run:
Behavior verified:
Important decisions:
Known gaps / next slice:
Suggested next prompt:
```

### Sprint 0 - Setup and Guardrails

#### S0.1 - Copilot guardrail document

- Purpose: make implementation-agent scope, token, and test rules explicit.
- Files/modules likely touched: `docs/18_Copilot_Agent_Guardrails.md`, `docs/README.md`.
- Work included: source-of-truth rules, no `web-app-docs/`, no backend/auth/cloud, Flutter/Drift/SQLite rules, implementation order, one-slice scoping, required tests, context conservation, handoff notes, stop rules, exact final response format.
- Work explicitly excluded: product code, scaffold generation, changing accepted MVP scope.
- Tests to add or run: documentation review only.
- Acceptance criteria: guardrail doc exists and covers every prerequisite bullet from the seed prompt.
- Estimated context size: small.
- Stop condition before context compression: stop if guardrail writing starts redefining product architecture instead of summarizing accepted docs.

#### S0.2 - Scaffold decision and command baseline

- Purpose: settle enough setup choices to create the app without reopening architecture.
- Files/modules likely touched: `docs/19_Mobile_Implementation_Plan.md`, future `pubspec.yaml`, future `lib/`, future `test/`.
- Work included: package name decision, state management decision, navigation decision, package list, folder structure, lint/test commands.
- Work explicitly excluded: database schema, feature code, UI flows.
- Tests to add or run: none until scaffold exists.
- Acceptance criteria: Sprint 1 prompt can create scaffold directly using app display name `Chef N Time` and Dart package name `chef_n_time_mobile`.
- Estimated context size: small.
- Stop condition before context compression: stop if package choices require a product decision.

### Sprint 1 - Repository Setup and Flutter Scaffold

#### S1.1 - Flutter scaffold

- Purpose: create a runnable mobile shell.
- Files/modules likely touched: `pubspec.yaml`, `analysis_options.yaml`, `lib/main.dart`, `lib/app/chef_n_time_app.dart`, `test/widget_test.dart`, generated platform folders.
- Work included: create Flutter app if absent, remove counter demo, add Chef N Time app root, basic light/dark theme, local-only startup.
- Work explicitly excluded: Drift schema, domain services, feature screens beyond placeholder shell.
- Tests to add or run: `flutter pub get`, `flutter test`, `flutter analyze`.
- Acceptance criteria: app launches without auth/backend/cloud dependencies and baseline tests pass.
- Estimated context size: medium.
- Stop condition before context compression: stop if Flutter SDK/scaffold generation is unavailable.

#### S1.2 - Folder and dependency baseline

- Purpose: create stable boundaries for service-first implementation.
- Files/modules likely touched: `pubspec.yaml`, `lib/core/`, `lib/data/`, `lib/domain/`, `lib/features/`, `test/helpers/`.
- Work included: add Drift/SQLite, Riverpod, routing, UUID, intl, collection, path/path_provider, share/import/export packages, lints, build_runner.
- Work explicitly excluded: real tables, generated Drift schema, UI features.
- Tests to add or run: `flutter pub get`, `flutter test`, `flutter analyze`.
- Acceptance criteria: dependencies resolve and folders support database, repository, service, and feature work.
- Estimated context size: small.
- Stop condition before context compression: stop if dependency resolution is blocked by environment/network.

### Sprint 2 - Drift Database Shell and Migration Discipline

#### S2.1 - Drift app database shell

- Purpose: make local SQLite accessible in app and tests.
- Files/modules likely touched: `lib/data/db/app_database.dart`, `lib/data/db/database_connection.dart`, `test/helpers/test_database.dart`, `test/data/db/app_database_test.dart`.
- Work included: Drift database class, schema version `1`, app/test connections, foreign keys enabled, close helpers.
- Work explicitly excluded: full v1 table set, seed data, repositories.
- Tests to add or run: `dart run build_runner build --delete-conflicting-outputs`, `flutter test test/data/db`, `flutter analyze`.
- Acceptance criteria: in-memory database opens/closes and foreign keys are enabled in tests.
- Estimated context size: medium.
- Stop condition before context compression: stop if Drift generated code cannot be produced.

#### S2.2 - Migration test harness

- Purpose: make every future schema change testable.
- Files/modules likely touched: `test/data/db/migration_test.dart`, `test/helpers/test_database.dart`, `lib/data/db/app_database.dart`.
- Work included: baseline open-at-current-version test, helper pattern for future old-schema migration tests, deterministic migration hooks.
- Work explicitly excluded: data migrations and schema changes beyond shell.
- Tests to add or run: `flutter test test/data/db`.
- Acceptance criteria: future migrations have a clear test pattern and empty current DB opens consistently.
- Estimated context size: small.
- Stop condition before context compression: stop if test harness becomes coupled to feature services.

### Sprint 3 - Schema v1 and Seed Data Loading

#### S3.1 - Metadata, units, and ingredient profiles

- Purpose: implement reference data needed by all generation services.
- Files/modules likely touched: `lib/data/db/app_database.dart`, `lib/data/seed/unit_seed_data.dart`, `lib/data/seed/ingredient_profile_seed_data.dart`, `test/data/db/schema_v1_test.dart`, `test/data/seed/reference_seed_test.dart`.
- Work included: `app_metadata`, `unit_definitions`, `ingredient_profiles`, required MVP unit codes, starter conversion profiles with version.
- Work explicitly excluded: recipes, pantry, planner, snapshots.
- Tests to add or run: build_runner, `flutter test test/data/db test/data/seed`, `flutter analyze`.
- Acceptance criteria: app metadata singleton exists; unit definitions include all MVP units; starter profiles have expected keys, confidence, and version.
- Estimated context size: medium.
- Stop condition before context compression: stop if profile conversion values are ambiguous and need a product decision.

#### S3.2 - Source and snapshot tables

- Purpose: complete schema v1.
- Files/modules likely touched: `lib/data/db/app_database.dart`, `test/data/db/schema_v1_test.dart`.
- Work included: recipes, recipe ingredients, recipe prep tasks, pantry items, weekly plans, meal assignments, grocery snapshots/items, prep snapshots/tasks/meal links, export records, indexes, enum/check constraints where supported.
- Work explicitly excluded: repositories, service behavior, UI.
- Tests to add or run: build_runner, `flutter test test/data/db/schema_v1_test.dart`, `flutter analyze`.
- Acceptance criteria: all v1 tables exist; relationships enforce; basic insert/query relationship tests pass.
- Estimated context size: large.
- Stop condition before context compression: split by table group if snapshots push the slice too large.

#### S3.3 - Starter recipe seed loader

- Purpose: make bundled starter recipes available offline.
- Files/modules likely touched: `lib/data/seed/starter_recipe_seed_data.dart`, `lib/data/seed/seed_data_loader.dart`, `test/data/seed/starter_seed_test.dart`.
- Work included: encode starter recipes, load read-only templates, load child ingredient rows, derive prep tasks from prep steps, verify recipe/profile version alignment.
- Work explicitly excluded: copy-on-use service, grocery/prep generation.
- Tests to add or run: `flutter test test/data/seed/starter_seed_test.dart`, `flutter analyze`.
- Acceptance criteria: starter recipes load offline, are read-only templates, include structured ingredients and prep tasks, and share profile version.
- Estimated context size: large.
- Stop condition before context compression: split seed encoding if all recipes cannot be reviewed safely in one context.

### Sprint 4 - Core Repositories and Normalizers

#### S4.1 - Repository layer

- Purpose: provide thin typed persistence APIs.
- Files/modules likely touched: `lib/data/repositories/*`, `test/data/repositories/*_test.dart`.
- Work included: CRUD/query methods for recipes, ingredients, prep tasks, pantry, weekly plans, assignments, snapshots, export records; transactions for parent/child writes.
- Work explicitly excluded: business rules, generation logic, UI providers.
- Tests to add or run: `flutter test test/data/repositories`, `flutter analyze`.
- Acceptance criteria: repositories can write/read required v1 entities and preserve relationships.
- Estimated context size: medium.
- Stop condition before context compression: stop if repository starts duplicating domain behavior.

#### S4.2 - Ingredient and prep task normalizers

- Purpose: make identity matching deterministic and conservative.
- Files/modules likely touched: `lib/domain/normalization/ingredient_normalizer.dart`, `lib/domain/normalization/prep_task_normalizer.dart`, `lib/domain/constants/*`, `test/domain/normalization/*_test.dart`.
- Work included: lowercase/trim/punctuation/simple plural rules, starter aliases, conservative prep task keys, category/unit constants.
- Work explicitly excluded: fuzzy matching, NLP, user-trained aliases.
- Tests to add or run: `flutter test test/domain/normalization`, `flutter analyze`.
- Acceptance criteria: normalization tests cover capitalization, whitespace, punctuation, simple plurals, and aliases where implemented.
- Estimated context size: medium.
- Stop condition before context compression: stop if alias scope expands beyond starter profile coverage.

### Sprint 5 - Recipe Creation and Editing Services

#### S5.1 - Recipe create/edit service

- Purpose: save structured recipes through a tested domain boundary.
- Files/modules likely touched: `lib/domain/services/recipe_service.dart`, `lib/domain/services/recipe_prep_task_sync_service.dart`, `test/domain/services/recipe_service_test.dart`.
- Work included: validation, transactional save, ingredient key normalization, ingredient row ordering, prep task sync from ingredient `prep_step_text`.
- Work explicitly excluded: UI editor, Markdown import/export, grocery/prep generation.
- Tests to add or run: `flutter test test/domain/services/recipe_service_test.dart`, `flutter analyze`.
- Acceptance criteria: required recipe fields persist; ingredient prep step creates/updates linked prep task data.
- Estimated context size: medium.
- Stop condition before context compression: stop if prep task sync expands beyond ingredient-derived MVP behavior.

#### S5.2 - Recipe lifecycle service

- Purpose: implement copy, duplicate, archive, and safe delete rules.
- Files/modules likely touched: `lib/domain/services/recipe_service.dart`, `lib/data/repositories/recipe_repository.dart`, `test/domain/services/recipe_lifecycle_test.dart`.
- Work included: starter copy with child rows, user recipe duplicate, archive, hard delete unreferenced recipes, soft delete referenced recipes.
- Work explicitly excluded: UI confirmations, import overwrite handling.
- Tests to add or run: `flutter test test/domain/services/recipe_lifecycle_test.dart`, `flutter analyze`.
- Acceptance criteria: starter template remains unchanged; referenced recipes remain available for historical plans; deleted recipes are hidden from new selection.
- Estimated context size: medium.
- Stop condition before context compression: stop if snapshot reference checks require not-yet-built services; test meal-assignment references first and hand off snapshot references.

### Sprint 6 - Weekly Planner and Planned Serving Services

#### S6.1 - Weekly plan and meal assignment service

- Purpose: support week-scoped planning with fixed meal slots.
- Files/modules likely touched: `lib/domain/services/weekly_plan_service.dart`, `lib/domain/services/meal_assignment_service.dart`, `test/domain/services/weekly_plan_service_test.dart`.
- Work included: get/create plan by canonical `week_start_date`, assign/replace/remove breakfast/lunch/dinner, default planned servings to recipe base servings, allow repeated recipes, copy starter before assignment.
- Work explicitly excluded: planner UI, duplicate-week planning, custom meal slots.
- Tests to add or run: `flutter test test/domain/services/weekly_plan_service_test.dart`, `flutter analyze`.
- Acceptance criteria: one plan per week start; slot uniqueness enforced; planned servings default correctly.
- Estimated context size: medium.
- Stop condition before context compression: stop if week-start/timezone handling needs a separate date utility slice.

#### S6.2 - Freshness and planned-serving updates

- Purpose: enforce source-vs-snapshot stale behavior.
- Files/modules likely touched: `lib/domain/services/week_freshness_service.dart`, `lib/domain/services/meal_assignment_service.dart`, `lib/domain/services/pantry_service.dart`, `test/domain/services/week_freshness_service_test.dart`.
- Work included: increment `input_revision`, stale grocery/prep on assignment or planned serving changes, stale active/current grocery on pantry edits, avoid prep and historical pantry staleness.
- Work explicitly excluded: UI stale banners, profile/unit stale triggers until grocery sprint.
- Tests to add or run: `flutter test test/domain/services/week_freshness_service_test.dart`, `flutter analyze`.
- Acceptance criteria: planned serving updates stale both outputs; pantry edits stale only current grocery context; no silent regeneration.
- Estimated context size: medium.
- Stop condition before context compression: stop if freshness logic starts depending on UI state.

### Sprint 7 - Grocery Conversion and Generation

#### S7.1 - Unit conversion and rounding services

- Purpose: implement safe food math primitives.
- Files/modules likely touched: `lib/domain/services/unit_conversion_service.dart`, `lib/domain/services/purchase_rounding_service.dart`, `test/domain/services/unit_conversion_service_test.dart`.
- Work included: exact mass/volume/count conversions, trusted ingredient-profile conversions, explicit failure reasons, purchase rounding rules.
- Work explicitly excluded: snapshot persistence, user profile editor, guessing unknown conversions.
- Tests to add or run: `flutter test test/domain/services/unit_conversion_service_test.dart`, `flutter analyze`.
- Acceptance criteria: tsp/tbsp/cup, g/kg, oz/lb, ml/l, tsp salt profile conversion, and unknown conversion failure tests pass.
- Estimated context size: medium.
- Stop condition before context compression: stop if profile schema cannot represent a required trusted conversion.

#### S7.2 - Grocery generation service

- Purpose: materialize deterministic grocery snapshots.
- Files/modules likely touched: `lib/domain/services/grocery_generation_service.dart`, `lib/domain/services/grocery_checklist_service.dart`, `test/domain/services/grocery_generation_service_test.dart`.
- Work included: load assignments/ingredients, scale by serving ratio, aggregate compatible demand, subtract pantry after aggregation, choose purchase unit, round, persist active snapshot/items transactionally, deactivate previous snapshot on regeneration.
- Work explicitly excluded: grocery UI, grocery sharing, automatic pantry decrement.
- Tests to add or run: `flutter test test/domain/services/grocery_generation_service_test.dart`, `flutter analyze`.
- Acceptance criteria: required grocery cases pass, including repeated recipes, pantry full/partial cover, manual review, category conflict resolution, and regeneration reset.
- Estimated context size: large.
- Stop condition before context compression: split aggregation and persistence if all algorithm cases cannot be completed in one chat.

#### S7.3 - Grocery stale triggers for profile/unit/preference changes

- Purpose: cover non-planner math freshness.
- Files/modules likely touched: `lib/domain/services/week_freshness_service.dart`, `lib/domain/services/ingredient_profile_service.dart`, `test/domain/services/grocery_staleness_test.dart`.
- Work included: mark affected active/current grocery snapshots stale when used ingredient profiles, unit definitions, or purchase preferences change.
- Work explicitly excluded: profile editor UI, historical recalculation, prep staleness.
- Tests to add or run: `flutter test test/domain/services/grocery_staleness_test.dart`, `flutter analyze`.
- Acceptance criteria: affected current grocery snapshot becomes stale; prep and historical weeks do not.
- Estimated context size: medium.
- Stop condition before context compression: stop if snapshot provenance is insufficient and propose smallest schema adjustment.

### Sprint 8 - Prep Generation and Meal Assembly

#### S8.1 - Prep generation service

- Purpose: materialize prep snapshots from structured prep tasks.
- Files/modules likely touched: `lib/domain/services/prep_generation_service.dart`, `lib/domain/services/prep_checklist_service.dart`, `test/domain/services/prep_generation_service_test.dart`.
- Work included: load prep tasks by assignment, scale safe quantities by serving ratio, aggregate equivalent task keys, sum compatible quantities only, preserve source breakdowns, persist snapshot/tasks/links, reset completion through new version.
- Work explicitly excluded: prep UI, standalone meal-kit entity, raw instruction parsing.
- Tests to add or run: `flutter test test/domain/services/prep_generation_service_test.dart`, `flutter analyze`.
- Acceptance criteria: prep tests cover aggregation, safe scaling, mixed/missing quantities, meal links, repeated recipes, and regeneration reset.
- Estimated context size: large.
- Stop condition before context compression: split source-breakdown persistence if slice grows too large.

#### S8.2 - Meal assembly service

- Purpose: derive meal assembly guidance without a `MealKit` entity.
- Files/modules likely touched: `lib/domain/services/meal_assembly_service.dart`, `test/domain/services/meal_assembly_service_test.dart`.
- Work included: group `PrepTaskMealLink` rows by weekly meal assignment and return prepared component view models.
- Work explicitly excluded: persisted kit completion, UI presentation.
- Tests to add or run: `flutter test test/domain/services/meal_assembly_service_test.dart`, `flutter analyze`.
- Acceptance criteria: assembly guidance points to meal assignments and works without a standalone meal-kit table.
- Estimated context size: small.
- Stop condition before context compression: stop if UI formatting leaks into domain service.

### Sprint 9 - Recipe Library and Planner UI

#### S9.1 - Navigation shell

- Purpose: create mobile-first app navigation.
- Files/modules likely touched: `lib/app/router.dart`, `lib/features/week/`, `lib/features/recipes/`, `lib/features/grocery/`, `lib/features/prep/`, `lib/features/settings/`, `test/features/navigation_shell_test.dart`.
- Work included: bottom navigation or equivalent native pattern for Week, Recipes, Grocery, Prep, Settings/Pantry; no marketing page.
- Work explicitly excluded: feature-complete screens.
- Tests to add or run: `flutter test test/features/navigation_shell_test.dart`, `flutter analyze`.
- Acceptance criteria: app starts offline into task UI and primary tabs are reachable.
- Estimated context size: medium.
- Stop condition before context compression: stop if provider wiring requires broad feature work.

#### S9.2 - Recipe library/detail/starter copy UI

- Purpose: browse recipes and copy starter templates.
- Files/modules likely touched: `lib/features/recipes/`, `test/features/recipes/*_test.dart`.
- Work included: personal/starter list, detail view, copy starter action, archive/delete confirmation hooks.
- Work explicitly excluded: full recipe editor if it makes slice too large, Markdown export.
- Tests to add or run: `flutter test test/features/recipes`, `flutter analyze`.
- Acceptance criteria: starter templates appear offline; copy creates editable personal recipe; archived/deleted recipes are filtered.
- Estimated context size: medium.
- Stop condition before context compression: stop before editor if list/detail consume context.

#### S9.3 - Recipe editor UI

- Purpose: create/edit structured recipes on mobile.
- Files/modules likely touched: `lib/features/recipes/editor/`, `test/features/recipes/recipe_editor_test.dart`.
- Work included: basics, ingredients, instructions, notes; ingredient item, quantity, unit, category, optional prep step; save through `RecipeService`; keyboard-safe layout.
- Work explicitly excluded: dedicated prep task editor, recipe images.
- Tests to add or run: `flutter test test/features/recipes/recipe_editor_test.dart`, `flutter analyze`.
- Acceptance criteria: valid recipe saves; validation errors show; prep step persists into linked prep task data.
- Estimated context size: large.
- Stop condition before context compression: ship create first if create/edit together is too large.

#### S9.4 - Weekly planner UI

- Purpose: assign meals and planned servings.
- Files/modules likely touched: `lib/features/week/`, `test/features/week/*_test.dart`.
- Work included: week view, breakfast/lunch/dinner slots, recipe picker, add/replace/remove, planned servings control, stale indicators.
- Work explicitly excluded: duplicate-week planning, multi-recipe slots.
- Tests to add or run: `flutter test test/features/week`, `flutter analyze`.
- Acceptance criteria: assignments persist; planned servings can change; stale indicators render from service state.
- Estimated context size: large.
- Stop condition before context compression: split recipe picker and planner surface if needed.

### Sprint 10 - Pantry and Grocery UI

#### S10.1 - Pantry UI

- Purpose: maintain global current pantry state.
- Files/modules likely touched: `lib/features/pantry/`, `test/features/pantry/*_test.dart`.
- Work included: add/edit/remove pantry item; quantity, unit, category, purchase preference; service save.
- Work explicitly excluded: pantry ledger, automatic cooking decrement.
- Tests to add or run: `flutter test test/features/pantry`, `flutter analyze`.
- Acceptance criteria: pantry edits persist and service-level grocery staleness is surfaced where relevant.
- Estimated context size: medium.
- Stop condition before context compression: stop if profile management UI becomes necessary.

#### S10.2 - Grocery list UI

- Purpose: make grocery snapshots usable in store mode.
- Files/modules likely touched: `lib/features/grocery/`, `test/features/grocery/*_test.dart`.
- Work included: generate/regenerate, category grouping, large checkbox rows, progress/remaining count, stale warning, manual-review display, checklist persistence until regeneration.
- Work explicitly excluded: grocery delivery, aisle customization, automatic pantry updates.
- Tests to add or run: `flutter test test/features/grocery`, `flutter analyze`; manual mobile checks later in Sprint 14.
- Acceptance criteria: user can generate, view, check, and regenerate grocery list; manual-review rows are visible and explanatory.
- Estimated context size: large.
- Stop condition before context compression: split checklist UI and manual-review detail if needed.

### Sprint 11 - Prep UI

#### S11.1 - Prep list UI

- Purpose: make prep snapshots usable in kitchen mode.
- Files/modules likely touched: `lib/features/prep/`, `test/features/prep/*_test.dart`.
- Work included: generate/regenerate, task grouping, completion checkboxes, meal references, stale warning, quantity status display.
- Work explicitly excluded: standalone meal-kit entity, timers/cooking mode.
- Tests to add or run: `flutter test test/features/prep`, `flutter analyze`.
- Acceptance criteria: user can generate, complete, and regenerate prep tasks; linked meals are visible.
- Estimated context size: large.
- Stop condition before context compression: split assembly view into S11.2.

#### S11.2 - Meal assembly guidance UI

- Purpose: show prepared components by planned meal.
- Files/modules likely touched: `lib/features/prep/meal_assembly_view.dart`, `test/features/prep/meal_assembly_view_test.dart`.
- Work included: derived assembly tab/sheet, grouping by assignment, links back to recipe where available.
- Work explicitly excluded: persisted meal-kit completion, new database entity.
- Tests to add or run: `flutter test test/features/prep/meal_assembly_view_test.dart`, `flutter analyze`.
- Acceptance criteria: assembly guidance renders from prep task meal links; no `MealKit` table/model is introduced.
- Estimated context size: medium.
- Stop condition before context compression: stop if presentation tries to mutate prep domain state.

### Sprint 12 - Recipe Markdown Export/Import

#### S12.1 - Markdown export service and share adapter

- Purpose: export readable, importable recipe files.
- Files/modules likely touched: `lib/domain/services/recipe_markdown_export_service.dart`, `lib/features/recipes/export/`, `test/domain/services/recipe_markdown_export_service_test.dart`.
- Work included: YAML frontmatter, human-readable ingredients/prep/cook/notes sections, structured inline metadata, platform share adapter seam.
- Work explicitly excluded: full backup archive, hosted share links.
- Tests to add or run: `flutter test test/domain/services/recipe_markdown_export_service_test.dart`, `flutter analyze`.
- Acceptance criteria: exported Markdown has required frontmatter and preserves structured recipe data.
- Estimated context size: medium.
- Stop condition before context compression: keep service pure if platform share integration blocks tests.

#### S12.2 - Markdown import and preview

- Purpose: import shared recipes as independent local copies.
- Files/modules likely touched: `lib/domain/services/recipe_markdown_import_service.dart`, `lib/features/import/`, `test/domain/services/recipe_markdown_import_service_test.dart`.
- Work included: parse frontmatter and ingredient/prep metadata, preview before save, save independent copy, graceful malformed-file failure.
- Work explicitly excluded: URL import, silent overwrite.
- Tests to add or run: `flutter test test/domain/services/recipe_markdown_import_service_test.dart`, `flutter analyze`.
- Acceptance criteria: app imports its own exported recipe; malformed input does not mutate local data.
- Estimated context size: large.
- Stop condition before context compression: split parser and UI preview if needed.

### Sprint 13 - Backup Export/Restore

#### S13.1 - Backup export service

- Purpose: create full user-owned data archive.
- Files/modules likely touched: `lib/domain/services/backup_export_service.dart`, `lib/domain/models/backup_archive.dart`, `test/domain/services/backup_export_service_test.dart`.
- Work included: `manifest.json`, `chef-n-time-backup.json`, all required v1 table arrays, entity counts, schema/format versions, optional recipe Markdown copies.
- Work explicitly excluded: restore mutation, cloud backup.
- Tests to add or run: `flutter test test/domain/services/backup_export_service_test.dart`, `flutter analyze`.
- Acceptance criteria: backup includes all ADR-016 required top-level keys and works offline.
- Estimated context size: large.
- Stop condition before context compression: split data collector from archive writer if needed.

#### S13.2 - Restore validation and preview

- Purpose: validate before writing.
- Files/modules likely touched: `lib/domain/services/backup_restore_service.dart`, `lib/domain/models/backup_preview.dart`, `test/domain/services/backup_restore_validation_test.dart`.
- Work included: archive readability, manifest, versions, required keys, IDs, relationships, enums, unit/category codes, non-negative quantities, conflict preview.
- Work explicitly excluded: write path, UI polish.
- Tests to add or run: `flutter test test/domain/services/backup_restore_validation_test.dart`, `flutter analyze`.
- Acceptance criteria: invalid backups are rejected before writes and preview shows counts/conflicts/replace impact.
- Estimated context size: large.
- Stop condition before context compression: stop before write logic if validation grows large.

#### S13.3 - Restore write path

- Purpose: restore safely into fresh or existing installs.
- Files/modules likely touched: `lib/domain/services/backup_restore_service.dart`, `test/domain/services/backup_restore_round_trip_test.dart`.
- Work included: fresh restore, merge with ID remap and relationship preservation, replace with explicit confirmation, transactional writes, failed restore leaves existing data unchanged.
- Work explicitly excluded: remote sync, partial entity restore.
- Tests to add or run: `flutter test test/domain/services/backup_restore_round_trip_test.dart`, `flutter analyze`.
- Acceptance criteria: fresh restore round-trips; merge remaps conflicts; failed restore leaves current DB unchanged.
- Estimated context size: large.
- Stop condition before context compression: stop if relationship remapping cannot stay understandable in one slice.

### Sprint 14 - Final QA, Accessibility, and Offline Validation

#### S14.1 - Acceptance criteria audit

- Purpose: map implementation to MFRs.
- Files/modules likely touched: `docs/qa/mvp_acceptance_checklist.md`, missing tests as needed.
- Work included: map MFR-001 through MFR-080 to automated tests or named manual checks; add high-risk missing tests.
- Work explicitly excluded: new feature scope.
- Tests to add or run: `flutter test`, `flutter analyze`.
- Acceptance criteria: every acceptance criterion is covered by test or manual QA item.
- Estimated context size: medium.
- Stop condition before context compression: stop if audit reveals a major missing feature and create a follow-up slice.

#### S14.2 - Mobile UX and accessibility QA

- Purpose: validate real phone usability.
- Files/modules likely touched: `docs/qa/mobile_manual_qa.md`, UI files for focused fixes.
- Work included: small iPhone, large iPhone, Samsung/Android-sized viewport, light/dark mode, offline launch, grocery one-handed use, prep readability, keyboard-open forms, tap targets, labels, contrast, overflow.
- Work explicitly excluded: new UX features outside MVP.
- Tests to add or run: `flutter test`, `flutter analyze`, manual QA checklist.
- Acceptance criteria: core workflows are readable, tappable, offline, and free of desktop-style overflow.
- Estimated context size: medium.
- Stop condition before context compression: split unrelated QA bugs into separate bug-fix slices.

#### S14.3 - Final release readiness

- Purpose: confirm MVP is coherent for local testing.
- Files/modules likely touched: `README.md`, `docs/qa/release_readiness.md`, project config as needed.
- Work included: run full test/analyze, confirm no backend/auth/cloud dependency, confirm schema/backup versions visible, confirm docs and implementation agree.
- Work explicitly excluded: app store release, optional sync/cloud roadmap.
- Tests to add or run: `flutter test`, `flutter analyze`, integration tests if added.
- Acceptance criteria: Definition of MVP Implementation Done is met or exceptions are documented.
- Estimated context size: small.
- Stop condition before context compression: stop if readiness reveals feature incompleteness rather than polish.

## 4. Sprint 0 Setup

Copilot agent guardrail doc:

- `docs/18_Copilot_Agent_Guardrails.md` now exists.
- Every implementation chat must read it before code work.

Flutter scaffold decision:

- Create a standard Flutter app in the repo root unless one appears before Sprint 1.
- Keep startup local-only and offline-capable.
- Do not add auth, backend, cloud, or remote database configuration.

Recommended packages:

- Runtime: `drift`, `sqlite3_flutter_libs`, `path_provider`, `path`, `uuid`, `intl`, `collection`, `flutter_riverpod`, `go_router`, `yaml`, `archive`, `share_plus`, `file_picker`.
- Dev/build: `build_runner`, `drift_dev`, `flutter_lints`.

Project folder structure:

```text
lib/
  app/
  core/
    clock/
    ids/
    result/
  data/
    db/
    repositories/
    seed/
  domain/
    constants/
    models/
    normalization/
    services/
  features/
    grocery/
    import/
    pantry/
    prep/
    recipes/
    settings/
    week/
test/
  data/
  domain/
  features/
  helpers/
```

Lint/test commands:

- `flutter pub get`
- `dart run build_runner build --delete-conflicting-outputs`
- `flutter test`
- `flutter analyze`
- Use narrow `flutter test test/path/to_test.dart` commands during individual slices.

## 5. Testing Strategy by Sprint

- Sprint 1: scaffold widget smoke test; analyze baseline.
- Sprint 2: database open/close, foreign keys, migration harness.
- Sprint 3: schema v1 tables, constraints, relationships, unit/profile seed, starter recipe seed, version alignment.
- Sprint 4: repository CRUD/query tests; ingredient and prep task normalization tests.
- Sprint 5: recipe create/edit validation, ingredient prep-step sync, starter copy, duplicate, archive, safe delete.
- Sprint 6: weekly plan identity, fixed slots, planned servings defaults/updates, freshness matrix.
- Sprint 7: unit conversion, purchase rounding, serving scaling, aggregation, pantry subtraction, manual review, regeneration, category conflict resolution.
- Sprint 8: prep aggregation, safe quantity scaling, mixed/missing quantities, source breakdowns, meal links, meal assembly guidance.
- Sprint 9: navigation, recipe list/detail/editor, planner widget tests.
- Sprint 10: pantry widget tests; grocery category grouping, stale warning, check-off, manual-review visibility.
- Sprint 11: prep check-off, task meal references, stale warning, meal assembly widget tests.
- Sprint 12: recipe Markdown export, import preview, round-trip, malformed Markdown failure.
- Sprint 13: backup export contents, restore validation, fresh restore, merge remap, replace confirmation, failed restore transaction safety.
- Sprint 14: full `flutter test`, full `flutter analyze`, manual mobile QA across phone sizes, light/dark, offline, keyboard, accessibility, and overflow.

## 6. Context-Window Management Rules

Each implementation chat should start by reading:

1. `docs/18_Copilot_Agent_Guardrails.md`
2. The relevant slice in this plan
3. The latest handoff note, if available
4. Two to four docs/ADRs listed in the guardrail doc for the slice type
5. Existing code and tests in the files being touched

Do not re-read:

- the entire docs set every turn
- `web-app-docs/`
- unrelated ADRs
- old seed prompts unless modifying planning docs

Produce the standard compact handoff after every slice.

Stop and ask for a new chat when:

- one slice expands into multiple unrelated modules
- generated code or package installation is blocked
- schema changes need a product decision
- tests reveal a design mismatch with accepted docs
- remaining work would require context compression

## 7. Definition of MVP Implementation Done

- App launches offline without account, backend, hosted database, cloud, or telemetry dependency.
- Drift SQLite database opens at schema version 1 with foreign keys and migration discipline.
- All v1 tables from `docs/15_Initial_Database_Schema_And_Migration_Plan.md` exist or intentional deviations are documented.
- Starter recipes and starter conversion profiles load offline and are versioned together.
- User can create, edit, duplicate, archive, delete, import, and export structured recipes.
- Ingredient prep steps create structured prep task data.
- Starter recipes are read-only templates until copied; assignment uses a personal copy.
- User can plan a week with breakfast, lunch, and dinner slots.
- Meal assignments default planned servings from recipe base servings and support planned serving updates.
- Grocery and prep generation scale by `planned_servings / recipe.servings`.
- Grocery generation aggregates before pantry subtraction, handles safe conversions, creates manual-review items for unsafe conversions, rounds after subtraction, and stores snapshot output.
- Prep generation aggregates equivalent tasks, sums only safe compatible quantities, preserves source breakdowns, links tasks to meals, and supports derived assembly guidance without a standalone meal-kit entity.
- Snapshot stale flags follow ADR-012.
- Grocery and prep regeneration create new snapshot versions and reset checked/completed state.
- Pantry is global current state and does not stale prep or historical weeks automatically.
- Grocery UI is usable for one-handed shopping and clearly displays manual-review items.
- Prep UI is readable in kitchen context and shows meal references plus assembly guidance.
- Recipe Markdown export is readable and importable.
- Backup archive includes manifest and all required data.
- Fresh restore, merge, replace, and failed restore behavior are tested.
- Core workflows work offline.
- `flutter test` and `flutter analyze` pass.
- Manual mobile QA passes for small phone, large phone, Android/Samsung-sized viewport, light mode, dark mode, keyboard-open forms, tap targets, accessible labels, and no major overflow.

## 8. Recommended First Implementation Prompt

```text
You are implementing Chef N Time Mobile Sprint 0 Slice S0.2 and Sprint 1 Slice S1.1.

Read first:

1. docs/18_Copilot_Agent_Guardrails.md
2. docs/19_Mobile_Implementation_Plan.md, only Sprint 0, Sprint 1, Sprint 0 Setup, and Context-Window Management Rules
3. docs/README.md
4. docs/02_Local_First_Architecture.md
5. docs/11_Opus_Build_Guardrails.md
6. docs/adr/000_mobile_only_local_first_architecture.md
7. docs/adr/001_user_owned_data_no_required_cloud.md
8. docs/adr/019_flutter_local_sqlite_stack.md

Task:

- Verify no Flutter scaffold exists yet.
- Create the Flutter app scaffold in the repo root using the agreed app/package name.
- Remove demo counter behavior.
- Add a minimal Chef N Time app root with local-only startup, light/dark theme support, and no auth/backend/cloud dependency.
- Add or preserve lint/test command setup.
- Do not implement database schema or feature UI yet.

Run:

- flutter pub get
- flutter test
- flutter analyze

Final response must use the exact implementation-agent format from docs/18_Copilot_Agent_Guardrails.md.
```
