# Opus Build Guardrails

## Instruction Summary

Use these guardrails when asking Opus 4.7 or another implementation agent to build the mobile application.

## Build the Mobile Product, Not the Web Layout

The existing `web-app-docs` folder is historical reference only.

Carry forward functional intent:

- recipe management
- weekly planning
- pantry-aware grocery generation
- prep generation
- source data vs snapshot outputs

Do not carry forward:

- old page layouts
- web route structure
- hosted-backend dependency
- required login
- web admin screens
- share-link-first model

## Architecture Rules

- Build mobile-only for iOS and Android using Flutter.
- App must work offline.
- Use local SQLite or equivalent durable local database.
- Prefer Drift for typed SQLite access and migrations.
- No required backend for core features.
- Keep domain logic in services, not UI components.
- Use explicit generate/regenerate commands for grocery and prep snapshots.
- Maintain schema migrations from the beginning.
- Use canonical `week_start_date` derived from the user/device timezone and configured week start day.
- Prep meal-kit behavior is derived from prep task meal links; do not add a standalone meal-kit entity for MVP.

## Implementation Order

Build in this order:

1. schema, migrations, repositories, and domain services
2. recipe library and weekly planner
3. grocery generation and shopping UI
4. prep generation and meal assembly UI
5. recipe export/import and full backup/restore

Do not begin broad UI implementation before the local schema, migration runner, seed data, and core generation services are testable.

## Data Ownership Rules

- User data lives locally by default.
- No account required for core use.
- Export all data from Settings.
- Restore data from backup.
- Share individual recipes as Markdown.
- Never silently upload recipe, pantry, grocery, or prep data.
- Backup and restore must use a documented versioned archive format.
- Import must preview, validate, and require explicit merge or replace confirmation.
- Failed restore must leave existing local data unchanged.

## Grocery and Conversion Rules

- Recipes define base servings; meal assignments define planned servings for expected guests.
- Scale recipe ingredient quantities by `planned_servings / recipe.servings` before grocery conversion, aggregation, pantry subtraction, and rounding.
- Never mutate recipe source quantities when scaling a planned meal.
- Model recipe unit, pantry unit, and purchase unit separately.
- Convert only through exact unit rules or trusted ingredient profiles.
- Unknown conversions must create manual-review items.
- Manual-review items must preserve source recipe quantities, pantry quantities, attempted conversions, and the review reason.
- Do not merge, hide, or silently convert incompatible recipe, pantry, or purchase units.
- Grocery aggregation must not use category as a quantity aggregation key unless a later ADR explicitly changes that rule.
- When compatible source ingredients have conflicting categories, aggregate the quantity and choose display category deterministically.
- Pantry subtraction happens after recipe demand aggregation.
- Pantry is user-global current state.
- Pantry edits may stale the active/current week grocery snapshot, but must not stale historical weeks automatically.
- Purchase rounding happens after pantry subtraction.
- Bundled starter recipes must be covered by starter conversion profiles or tested manual-review cases.
- Starter recipes and starter conversion profiles must be versioned together.
- Ingredient profile, unit definition, or purchase preference changes must mark affected active/current grocery snapshots stale.
- Conversion behavior must be unit tested.

## Prep and Meal Assembly Rules

- Prep generation must aggregate equivalent structured tasks.
- Prep generation must scale safe prep quantities by `planned_servings / recipe.servings`.
- Prep generation must show total prep quantity when source quantities and units can be safely summed.
- Prep generation must preserve per-meal source quantity breakdowns when total quantity is unsafe or unavailable.
- Prep task meal links must point to weekly meal assignments, not only recipes.
- Prep UI must support both task-centric batching and derived meal assembly guidance from prep task meal links.
- Do not add a standalone `MealKit` entity for MVP.

## Snapshot Freshness Rules

- Any edit to an assigned recipe or its ingredients/prep tasks must mark affected grocery and prep snapshots stale.
- Grocery and prep snapshots remain viewable while stale.
- Regeneration creates a new snapshot version and resets checkbox/completion state on the new version.
- Pantry edits do not mark prep snapshots stale.

## UX Rules

- Design for modern mobile, not responsive desktop.
- Use native mobile navigation patterns.
- Grocery mode should be one-handed and store-friendly.
- Prep mode should be readable in a kitchen.
- Recipe editing should be structured but not spreadsheet-like.
- Initial recipe editing should center on title, summary note, cuisine, instructions, and ingredient rows with item, quantity, unit, category, and optional prep step.
- Recipe editing must include base servings.
- Meal assignment UI must allow planned servings to be adjusted for expected guests.
- Support light and dark mode.
- Do not build a marketing landing page.

## MVP Exclusions

Do not build these unless explicitly requested later:

- cloud sync
- required auth
- admin panel
- social feed
- recipe marketplace
- nutrition tracking
- AI meal planning
- barcode scanning
- grocery delivery integration
- household collaboration

## Definition of Done

The build is not done until:

- app launches offline
- user can create a recipe
- user can plan a week
- user can edit pantry
- user can generate grocery list with conversion-aware pantry subtraction
- user can generate prep list
- prep list aggregates equivalent tasks, shows safe total quantities, and preserves meal links
- user can view derived meal assembly guidance
- user can export a recipe as Markdown
- user can export and restore all data
- key generation and conversion logic has tests
