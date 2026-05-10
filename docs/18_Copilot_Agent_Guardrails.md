# Copilot Agent Guardrails

Status: Required implementation prerequisite

Use this document at the start of every implementation chat for Chef N Time Mobile. Its job is to keep agents scoped, test-first, and out of context-window trouble.

## Source of Truth

Implementation source material lives in `docs/`.

Read `docs/README.md` first. Do not use `web-app-docs/` as implementation source material. That folder is historical reference only and must not drive architecture, UI layout, data storage, authentication, routing, or deployment choices.

Core baseline:

- Flutter mobile app for iOS and Android.
- Local-first by default.
- SQLite through Drift is the preferred persistence stack.
- No required backend, hosted database, account, auth, cloud sync, telemetry, or remote service for MVP core workflows.
- User data is local, exportable, and restorable.
- Individual recipe sharing uses Markdown.
- Full backup uses a versioned archive.
- Grocery and prep outputs use source-vs-snapshot generation.
- Recipe source quantities are authored for recipe base servings.
- Weekly meal assignments store planned servings.
- Grocery and prep generation scale by `planned_servings / recipe.servings`.
- Unknown or unsafe grocery conversions must become manual-review output, never silent guesses.
- Prep generation must preserve safe totals, source breakdowns, meal links, and derived meal assembly guidance.
- Starter recipes and starter conversion profiles are versioned together.

## Standard Read Order

For Sprint 0 or any architecture-changing work, read:

1. `docs/README.md`
2. `docs/11_Opus_Build_Guardrails.md`
3. `docs/13_Mobile_Functional_Requirements_And_Acceptance_Criteria.md`
4. `docs/15_Initial_Database_Schema_And_Migration_Plan.md`
5. `docs/adr/README.md`
6. The ADRs directly relevant to the slice

For normal implementation slices, do not re-read the entire docs set. Read:

1. `docs/18_Copilot_Agent_Guardrails.md`
2. The current implementation handoff note, if one exists
3. The sprint/slice section from the implementation plan
4. Two to four relevant source docs or ADRs for the slice
5. Existing code and tests for the modules being touched

## Relevant Docs by Work Type

Foundation and scaffold:

- `docs/02_Local_First_Architecture.md`
- `docs/11_Opus_Build_Guardrails.md`
- `docs/adr/000_mobile_only_local_first_architecture.md`
- `docs/adr/001_user_owned_data_no_required_cloud.md`
- `docs/adr/019_flutter_local_sqlite_stack.md`

Database and migrations:

- `docs/03_Mobile_Data_Model.md`
- `docs/15_Initial_Database_Schema_And_Migration_Plan.md`
- `docs/adr/002_week_scoped_planning_architecture.md`
- `docs/adr/003_fixed_meal_slot_structure.md`
- `docs/adr/017_mobile_ingredient_category_taxonomy.md`

Starter data:

- `docs/16_Starter_Recipe_Seed_Set.md`
- `docs/04_Ingredient_Units_And_Purchasing_Model.md`
- `docs/adr/014_starter_recipe_copy_model.md`

Recipe and planner services:

- `docs/01_Mobile_MVP_Scope.md`
- `docs/03_Mobile_Data_Model.md`
- `docs/13_Mobile_Functional_Requirements_And_Acceptance_Criteria.md`
- `docs/adr/004_structured_ingredient_data_model.md`
- `docs/adr/005_ingredient_identity_normalization.md`
- `docs/adr/012_snapshot_regeneration_and_freshness.md`
- `docs/adr/013_recipe_deletion_behavior.md`
- `docs/adr/020_recipe_servings_and_planned_serving_scaling.md`

Grocery services:

- `docs/04_Ingredient_Units_And_Purchasing_Model.md`
- `docs/09_Grocery_Aggregation_And_Conversion_Rules.md`
- `docs/10_Testing_And_Red_Team_Checklist.md`
- `docs/adr/006_unit_conversion_and_purchase_units.md`
- `docs/adr/007_pantry_current_state_and_matching.md`
- `docs/adr/008_grocery_snapshot_generation.md`
- `docs/adr/009_grocery_aggregation_algorithm.md`
- `docs/adr/020_recipe_servings_and_planned_serving_scaling.md`

Prep services:

- `docs/03_Mobile_Data_Model.md`
- `docs/10_Testing_And_Red_Team_Checklist.md`
- `docs/adr/010_structured_prep_task_model.md`
- `docs/adr/011_derived_meal_kit_guidance.md`
- `docs/adr/020_recipe_servings_and_planned_serving_scaling.md`

UI:

- `docs/07_Mobile_UX_Guardrails.md`
- `docs/08_Mobile_Screen_Map.md`
- `docs/13_Mobile_Functional_Requirements_And_Acceptance_Criteria.md`

Recipe import/export and backup:

- `docs/05_Recipe_File_Format.md`
- `docs/06_Data_Ownership_Privacy_And_Backup.md`
- `docs/10_Testing_And_Red_Team_Checklist.md`
- `docs/adr/015_recipe_export_markdown_format.md`
- `docs/adr/016_backup_restore_archive_format.md`

## Implementation Order

Build in this order:

1. Repository setup and Flutter scaffold.
2. Drift database shell and migration discipline.
3. Schema v1 and seed-data loading.
4. Core repositories and normalizers.
5. Recipe creation/editing service layer.
6. Weekly planner and planned-serving scaling service layer.
7. Grocery conversion/generation service layer.
8. Prep generation and meal assembly service layer.
9. Recipe library and planner UI.
10. Grocery UI.
11. Prep UI.
12. Recipe Markdown export/import.
13. Backup export/restore.
14. Final QA, accessibility, and offline validation.

Do not start broad UI work before the schema, seed data, repositories, and core service tests are stable.

## Vertical Slice Scope Rules

Each implementation chat should complete one vertical slice or a very small group of tightly related slices.

A vertical slice must produce a runnable or testable increment across relevant layers. For example:

- migration plus migration test
- repository plus service plus service tests
- UI screen wired to a stub or real repository plus widget tests
- export service plus round-trip parser tests

Before editing, identify:

- slice ID and title
- docs read for the slice
- files/modules likely touched
- tests to add or run
- work explicitly excluded

Keep changes inside the slice. Avoid broad refactors, style sweeps, dependency churn, app-wide renames, or opportunistic architecture changes.

## Required Tests Before Marking a Slice Complete

At minimum, run the narrowest relevant command that proves the slice:

- `flutter test test/path/to_specific_test.dart` for targeted tests
- `flutter test` when shared services, schema, or generated code are touched
- `dart run build_runner build --delete-conflicting-outputs` after Drift model changes
- `flutter analyze` after implementation slices that change production code

For UI slices, include widget tests where they can verify behavior without brittle visuals. Manual mobile checks are still required later for small phone, large phone, Android/Samsung-sized viewport, light mode, dark mode, keyboard-open forms, grocery one-handed use, and prep readability.

If a test cannot be run, state exactly why and what remains unverified.

## Token and Context Conservation

Do not re-read the entire docs set every turn. Use the relevant docs by work type above.

Prefer compact local investigation:

- read current files before editing
- inspect nearby tests and patterns
- use `rg` or `rg --files` for search
- summarize findings instead of pasting whole docs into the chat

When the slice touches code already changed in the current branch, read the file first and preserve unrelated user edits.

## Handoff Notes

At the end of every implementation chat, produce a compact handoff note:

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

Keep it short enough for the next agent to read without reloading the full conversation.

## Stop Conditions

Stop and ask for a new chat before context compression when:

- the slice is not complete and remaining work requires broad new context
- schema or service behavior is still ambiguous after reading the relevant docs
- an implementation would require changing MVP guardrails or adding a backend/auth/cloud dependency
- the slice has expanded into multiple unrelated modules
- test failures indicate a design mismatch rather than a local bug
- generated code or package installation is blocked by environment limitations

When stopping, leave the code in a coherent state if possible, run any available narrow tests, and provide a handoff note.

## Final Response Format for Implementation Agents

Use this exact final response shape:

```text
Implemented:
- ...

Verified:
- ...

Not verified:
- ...

Files changed:
- ...

Handoff:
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

If there are no unverified items, write `Not verified: None`.
