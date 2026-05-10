# Mobile MVP Scope

## Goal

Build a mobile-only Chef N Time MVP that lets a user keep recipes locally, plan a week, generate grocery and prep lists, account for pantry inventory, and export/share their data.

## Must-Have Features

### 1. Local Recipe Library

Users can create, edit, duplicate, archive, delete, import, and export recipes.

Required recipe fields:

- title
- servings
- summary note
- cuisine, optional
- instructions
- structured ingredients

Ingredients must include:

- item
- normalized ingredient key
- quantity
- recipe unit
- category
- prep step, optional

Structured prep tasks may be derived from ingredient prep steps for MVP. The data model still supports explicit prep task rows because weekly prep aggregation and meal assembly guidance need stable structured task data.

### 2. Starter Recipes

The app must ship with a small bundled starter recipe set. Starter recipes are read-only templates until copied into the user's personal library.

No network request should be required to access starter recipes.

Starter recipes must be versioned with starter conversion profiles. Any starter ingredient that expects conversion must either be covered by a trusted starter profile or intentionally produce a tested manual-review grocery item.

The initial starter set is defined in [Starter Recipe Seed Set](16_Starter_Recipe_Seed_Set.md).

### 3. Weekly Planner

Users can assign recipes to a week.

The planner should support:

- breakfast, lunch, dinner slots
- repeated recipes
- empty slots
- quick replacement
- planned servings per meal assignment based on expected guests
- clear stale-state prompts when a grocery or prep snapshot is outdated

The layout should be redesigned for mobile. It should not copy the old web calendar page.

### 4. Pantry

Users can record pantry inventory manually.

Pantry items should support:

- display name
- normalized ingredient key
- quantity
- pantry unit
- category
- optional purchase unit preference

The pantry is current-state inventory, not a full transaction ledger.

### 5. Grocery List Generation

The app generates a weekly grocery snapshot from planned recipes and pantry inventory.

The list should:

- scale recipe quantities by planned servings for each meal assignment
- aggregate ingredients across planned recipes
- convert quantities when trusted conversion rules exist
- subtract pantry inventory
- express remaining demand in purchase-friendly units
- group by grocery category
- support check-off while shopping
- preserve generated snapshot state until regenerated

### 6. Weekly Prep List

The app generates a prep snapshot from planned recipes.

The list should:

- scale prep quantities by planned servings where safe
- aggregate identical prep tasks
- show which meals need each task
- group tasks by useful prep category
- support check-off during prep
- preserve snapshot state until regenerated
- provide meal-kit guidance through task-to-meal links

The mobile MVP should not include a standalone meal-kit entity. Meal-kit guidance is derived from prep tasks and their linked planned meals.

### 7. Recipe Export and Sharing

Users can export a recipe as Markdown.

The export should:

- be readable outside the app
- include structured metadata in YAML frontmatter
- preserve title, summary note, cuisine, instructions, ingredients, and derived prep task structure
- support import back into the app

### 8. Full Data Export and Restore

Users can export all app data for backup.

The backup format should be structured and importable. It may be a single archive containing JSON data plus Markdown recipe exports.

The backup must include a manifest, schema version, backup format version, user preferences, ingredient profiles, unit preferences, weekly plans, grocery snapshots, prep snapshots, and enough relationship data to restore on a fresh install.

### 9. Mobile Settings

Settings should include:

- export all data
- import backup
- default week start day
- preferred measurement system
- pantry and purchase unit preferences
- privacy/data ownership explanation
- app schema version

## Nice-to-Have Later

- optional cloud sync
- recipe import from URLs
- OCR from photos
- barcode scanning
- ingredient alias learning
- grocery store aisle ordering
- household sharing
- nutrition analysis
- AI-assisted planning
- widgets
- watch companion views

## Out of Scope for Mobile MVP

- required account creation
- backend-managed recipe library
- web admin panel
- feedback admin system
- share links as the only sharing mechanism
- server-side grocery generation
- real-time collaboration
- social discovery

## Success Criteria

The MVP is successful when a user can:

- create or import recipes
- plan a week on their phone
- generate a sensible grocery list
- have pantry quantities reduce what they need to buy
- share a recipe as a portable file
- export and restore their data
- use the grocery list comfortably in a store
- use prep output to support a practical 2-hour weekly prep session
- cook prep-friendly planned meals in roughly 20-30 minutes during the week
