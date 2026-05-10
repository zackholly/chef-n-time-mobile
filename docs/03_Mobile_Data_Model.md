# Mobile Data Model

## Purpose

This document defines the conceptual local data model for the mobile MVP. It adapts the web MVP's source-and-snapshot model for on-device storage and adds unit conversion, purchase units, and import/export metadata.

## Core Entities

### AppMetadata

Stores local app state.

Fields:

- `schema_version`
- `created_at`
- `last_migration_at`
- `device_install_id`
- `default_week_start_day`
- `preferred_measurement_system`
- `timezone`
- `pantry_revision`

### Recipe

User-owned recipe or bundled starter-copy.

Fields:

- `id`
- `title`
- `summary_note`
- `cuisine`
- `instructions`
- `servings`
- `prep_time_minutes`
- `cook_time_minutes`
- `meal_type`
- `source_recipe_id`
- `is_bundled_template`
- `is_archived`
- `is_deleted`
- `created_at`
- `updated_at`

Rules:

- bundled templates are read-only
- users edit personal copies
- deleted recipes remain available for historical snapshots when needed
- initial recipe entry should require title, servings, instructions, and at least one structured ingredient
- ingredient quantities are authored for the recipe's base `servings`
- summary note, cuisine, prep time, cook time, and meal type may be optional in the first schema

### RecipeIngredient

Structured ingredient attached to a recipe.

Fields:

- `id`
- `recipe_id`
- `sort_order`
- `display_name`
- `normalized_ingredient_key`
- `quantity`
- `recipe_unit_code`
- `category_code`
- `preparation_note`
- `prep_step_text`
- `conversion_profile_id`

Notes:

- `display_name` is the ingredient item name shown to the user.
- `preparation_note` may hold compact ingredient form, such as `sliced`.
- `prep_step_text` may hold a user-facing prep instruction, such as `Slice onions thinly`.
- Recipe prep tasks can be generated or maintained from `prep_step_text` when the MVP recipe editor does not expose a separate prep-task section.

### RecipePrepTask

Structured prep task attached to a recipe.

Fields:

- `id`
- `recipe_id`
- `sort_order`
- `display_text`
- `action_text`
- `target_text`
- `normalized_task_key`
- `category_code`
- `recipe_ingredient_id`
- `quantity`
- `unit_code`
- `quantity_source`
- `aggregation_note`

Notes:

- `quantity` and `unit_code` are optional because not every prep task has a measurable amount.
- When `recipe_ingredient_id` is present, prep generation may derive prep quantity from the linked ingredient.
- `quantity_source` records whether the quantity was explicitly entered, derived from a linked ingredient, or unavailable.
- Prep quantity must only be summed when units and task identity are structurally compatible.
- MVP recipe entry may create these rows from ingredient prep steps rather than from a separate prep-task editor.

### IngredientProfile

Local canonical ingredient profile used for conversions and purchase behavior.

Fields:

- `id`
- `normalized_ingredient_key`
- `display_name`
- `category_code`
- `default_purchase_unit_code`
- `default_pantry_unit_code`
- `density_grams_per_ml`
- `unit_weight_grams`
- `preferred_rounding_rule`
- `confidence_level`
- `is_user_defined`
- `updated_at`

Notes:

- not every ingredient needs a profile
- conversions are allowed only when the profile supports them
- user-defined profiles must be clearly marked

### UnitDefinition

Controlled unit list.

Fields:

- `unit_code`
- `display_name`
- `unit_family`
- `base_unit_code`
- `to_base_factor`

Unit families:

- count
- mass
- volume
- package
- ambiguous

### PantryItem

Current pantry state.

Fields:

- `id`
- `display_name`
- `normalized_ingredient_key`
- `quantity`
- `pantry_unit_code`
- `category_code`
- `preferred_purchase_unit_code`
- `conversion_profile_id`
- `updated_at`

### WeeklyPlan

Week-scoped planning container.

Fields:

- `id`
- `week_start_date`
- `timezone`
- `input_revision`
- `grocery_is_stale`
- `prep_is_stale`
- `active_grocery_snapshot_id`
- `active_prep_snapshot_id`
- `created_at`
- `updated_at`

Rules:

- `week_start_date` is the canonical week identity.
- Week calculation uses `default_week_start_day` and the user's/device timezone.
- One local weekly plan should exist per `week_start_date`.
- `input_revision` increments when meal assignments change or when any assigned recipe field, ingredient row, or prep task row changes.
- Pantry edits can mark the active/current week grocery output stale but must not automatically stale historical weeks.

### WeeklyMealAssignment

Recipe assigned to a specific day and meal slot.

Fields:

- `id`
- `weekly_plan_id`
- `meal_date`
- `weekday_index`
- `meal_slot`
- `recipe_id`
- `recipe_title_cache`
- `planned_servings`
- `created_at`
- `updated_at`

Rules:

- `planned_servings` defaults to the recipe's base `servings` when assigned.
- The user may change `planned_servings` for the expected guests at that meal.
- Grocery and prep generation scale recipe ingredient and prep quantities by `planned_servings / recipe.servings`.
- Changing `planned_servings` marks grocery and prep snapshots stale when snapshots already exist.

### GroceryListSnapshot

Generated grocery output for a week.

Fields:

- `id`
- `weekly_plan_id`
- `version_number`
- `source_input_revision`
- `source_pantry_revision`
- `generated_at`
- `is_active`
- `is_stale`

### GroceryListItem

Generated grocery line.

Fields:

- `id`
- `grocery_list_snapshot_id`
- `category_code`
- `display_name`
- `normalized_ingredient_key`
- `quantity_required_canonical`
- `canonical_unit_code`
- `quantity_in_pantry_canonical`
- `quantity_to_buy`
- `purchase_unit_code`
- `conversion_status`
- `conversion_note`
- `source_quantity_breakdown`
- `manual_review_reason`
- `is_checked`
- `sort_order`

Conversion status values:

- `converted`
- `same_unit`
- `manual_review`
- `no_conversion_available`

### PrepListSnapshot

Generated prep output for a week.

Fields:

- `id`
- `weekly_plan_id`
- `version_number`
- `source_input_revision`
- `generated_at`
- `is_active`
- `is_stale`

### PrepTaskSnapshot

Generated prep task.

Fields:

- `id`
- `prep_list_snapshot_id`
- `category_code`
- `display_text`
- `normalized_task_key`
- `quantity_total`
- `unit_code`
- `quantity_status`
- `source_quantity_breakdown`
- `is_completed`
- `sort_order`

Quantity status values:

- `summed`
- `not_applicable`
- `manual_review`
- `mixed_units`

Rules:

- Use `summed` only when source task quantities are safe to add.
- Use `not_applicable` for tasks without meaningful quantities, such as "make sauce" when no amount is known.
- Use `manual_review` or `mixed_units` when similar tasks aggregate but total quantity cannot be safely calculated.
- `source_quantity_breakdown` preserves per-meal source quantities for review and meal assembly guidance.

### PrepTaskMealLink

Connects generated prep task to planned meals.

Fields:

- `id`
- `prep_task_snapshot_id`
- `weekly_meal_assignment_id`
- `meal_date_cache`
- `meal_slot_cache`
- `recipe_title_cache`
- `component_display_text`
- `component_quantity`
- `component_unit_code`

Notes:

- Meal-kit guidance is derived from `PrepTaskSnapshot` plus `PrepTaskMealLink`.
- A meal assembly view can be derived by grouping `PrepTaskMealLink` rows by `weekly_meal_assignment_id`.
- Component fields cache the prepared component needed by that meal so the user can see what belongs in each meal without a standalone `MealKit` entity.
- Do not add a standalone `MealKit` entity for the mobile MVP.

### ExportRecord

Tracks local exports for user visibility and diagnostics.

Fields:

- `id`
- `export_type`
- `file_name`
- `schema_version`
- `created_at`

## Controlled Enums

### Meal slots

- `breakfast`
- `lunch`
- `dinner`

### Meal types

- `breakfast`
- `lunch`
- `dinner`
- `snack`
- `other`

### Ingredient categories

This is the canonical mobile MVP category set. It supersedes smaller historical web category sets.

- `produce`
- `meat`
- `dairy`
- `pantry`
- `spices`
- `herbs`
- `sauce`
- `marinade`
- `grain`
- `frozen`
- `bakery`
- `canned`
- `other`

### Initial unit codes

Count:

- `whole`
- `piece`
- `clove`
- `slice`

Volume:

- `tsp`
- `tbsp`
- `cup`
- `fl_oz`
- `ml`
- `l`

Mass:

- `g`
- `kg`
- `oz`
- `lb`

Package:

- `can`
- `jar`
- `bag`
- `box`
- `package`
- `bottle`

Ambiguous:

- `pinch`
- `dash`
- `to_taste`

## Data Model Guardrails

- Use UUIDs or stable local IDs.
- All user data must be exportable.
- Generated grocery and prep outputs are snapshots, not live views.
- Ingredient conversion results should be stored on grocery snapshot items for transparency.
- Manual-review grocery items must preserve source recipe demand, pantry quantities, attempted conversions, and human-readable review reasons.
- Do not require server IDs in the local schema.
- Backups must not depend on server IDs and must support fresh-install restore.
- Do not model cloud sync in the MVP schema unless the user explicitly requests it later.
