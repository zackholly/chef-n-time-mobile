# Local-First Architecture

## Decision

Chef N Time Mobile should be built as a local-first mobile application. The phone is the primary source of truth.

The mobile MVP architecture is:

- Flutter mobile app for iOS and Android
- local SQLite database
- deterministic application services running on-device
- bundled starter data
- import/export through local files and native share sheets
- no required backend for core workflows

## Superseded Web Assumptions

The mobile app supersedes the hosted web-only architecture from `web-app-docs`.

Do not carry forward:

- required user accounts
- server as source of truth
- route-driven web page architecture
- backend-only grocery/prep generation
- share-link-only recipe sharing
- old web layout structure

Carry forward:

- modular domain boundaries
- structured ingredients
- structured prep tasks
- week-scoped planning
- explicit generated snapshots
- stale detection and regeneration

## Recommended Runtime Shape

### Mobile Client

The client owns:

- UI
- local database reads/writes
- grocery generation
- prep generation
- import/export
- backup/restore
- local privacy boundary

### Local Database

Use SQLite through a migration-capable Flutter persistence layer. Drift is the preferred database access layer for the MVP.

Requirements:

- durable on-device storage
- schema migrations
- transactional writes
- predictable query behavior
- exportable database contents

### Application Services

Keep domain logic outside UI components.

Recommended services:

- `IngredientNormalizer`
- `UnitConversionService`
- `GroceryGenerationService`
- `PrepGenerationService`
- `WeekFreshnessService`
- `RecipeExportService`
- `BackupRestoreService`

## Offline Behavior

The app must work when the device has no network connection.

Offline must support:

- opening the app
- viewing recipes
- editing recipes
- planning meals
- editing pantry
- generating grocery lists
- generating prep lists
- checking grocery/prep items
- exporting recipe files
- exporting backups

## Optional Future Cloud

Cloud sync is deferred.

If cloud sync is added later, it must not change the core ownership model:

- local database remains usable without cloud
- user can still export all data
- sync must be optional
- conflict handling must be explicit

## Source vs Snapshot

Preserve the web MVP's useful split:

Source data:

- recipes
- recipe ingredients
- prep tasks
- pantry items
- weekly plans
- meal assignments

Generated snapshots:

- grocery list snapshots
- grocery list items
- prep list snapshots
- prep task snapshots
- prep task meal links

The app should not silently regenerate grocery or prep lists on every edit. It should mark snapshots stale and offer clear regenerate actions.

Week freshness rules:

- `week_start_date` is the canonical week identity.
- Week calculation uses the user's configured week start day and the device/user timezone.
- Any edit to an assigned recipe or its ingredients/prep tasks marks affected grocery and prep snapshots stale.
- Pantry is global current state.
- Pantry edits may mark the active/current week grocery snapshot stale.
- Pantry edits must not automatically mark historical weeks stale.
- Pantry edits do not mark prep snapshots stale.
- Regeneration creates a new snapshot version and resets checkbox/completion state on that new version.

Prep meal-kit guidance is derived from prep task meal links. Do not add a standalone meal-kit entity for the mobile MVP.

## Recommended Tech Constraints

The build tool may choose the mobile stack, but the implementation must support:

- iOS and Android
- local SQLite persistence
- file import/export
- native share sheet
- dark mode and light mode
- accessible tap targets
- deterministic unit tests for conversion and generation
