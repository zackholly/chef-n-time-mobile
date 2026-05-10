# Mobile Product Vision

## Purpose

Chef N Time Mobile helps busy home cooks turn recipes into a practical weekly cooking system:

Recipes -> Plan -> Pantry -> Grocery -> Prep -> Cook -> Repeat

The mobile app should feel personal, fast, and owned by the user. It is not a recipe marketplace, social network, nutrition tracker, or grocery delivery product.

## Product Promise

Plan your meals, know what to buy, prep once, and cook quickly all week, with your recipes and data stored on your phone and exportable whenever you want.

## Target User

The primary user is a busy professional or household cook who:

- cooks several meals per week
- wants fewer weeknight decisions
- wants grocery shopping to be faster
- wants to reduce duplicate pantry purchases
- wants recipes they can keep, edit, export, and share
- does not want their personal cooking system locked behind a cloud account

## Mobile-First Reframe

The prior web MVP proved the functional workflow. The mobile app should not reproduce old page layouts. It should reinterpret the workflow for a native phone context:

- thumb-friendly navigation
- quick add/edit flows
- grocery mode that works one-handed in a store
- prep mode that works on a counter while cooking
- native share sheet for recipes and backups
- offline operation as the default state
- modern iOS and Android visual conventions

## Core Jobs

The app must help users:

- create and manage recipes
- plan meals for a week
- record useful pantry inventory
- generate a pantry-aware grocery list
- convert recipe quantities into purchase-friendly grocery quantities
- generate a weekly prep checklist
- export and share recipes
- back up and restore their personal data

## Mobile MVP Success Targets

The first mobile MVP should preserve the historical product performance intent while adapting it to native mobile:

- a user can plan a useful week in roughly 3 minutes once recipes exist
- weekly grocery shopping plus prep remains practical for a 2-hour prep session
- planned meals support weeknight cooking in roughly 20-30 minutes when recipes are prep-friendly
- grocery and prep screens remain usable in real store and kitchen contexts, not only at a desk

## Product Principles

### User data belongs to the user

The user must be able to use the core app without an account. Their recipes, pantry, plans, grocery lists, and prep lists are stored locally and can be exported.

### Structure where it matters

Ingredients, quantities, units, prep tasks, pantry items, and snapshots need structure because they power grocery and prep generation.

### Human-readable sharing

Recipes should be easy to share outside the app. Markdown with structured frontmatter is the preferred recipe share format because it is readable by humans and parsable by the app.

### No silent food math

Ingredient conversion must be deterministic. If the app cannot safely convert a quantity, it should show a review state instead of making a hidden guess.

### Modern mobile, not mobile web

The application should use mobile patterns that feel native on iPhone and Samsung/Android devices. The old screen map is reference material for product intent only.

## Explicit Non-Goals

The mobile MVP should not include:

- social feeds
- recipe ratings or comments
- required cloud sync
- grocery delivery integrations
- nutrition and macro tracking
- AI meal planning
- barcode scanning
- household collaboration
- restaurant or takeout planning
- multi-device real-time sync

These can be revisited after the local-first cooking workflow is excellent.
