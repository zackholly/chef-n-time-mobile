# Mobile Screen Map

## Purpose

This screen map defines the mobile functional surface. It is not based on the old web page layout.

Screens can be implemented as native screens, tabs, sheets, or flows depending on the chosen mobile framework.

## Primary Screens

### 1. Today / This Week

Purpose:

- show the current week's cooking plan
- expose next actions
- show stale grocery/prep state

Core actions:

- plan meals
- generate or view grocery list
- generate or view prep list
- open tonight's recipe

### 2. Recipes

Purpose:

- browse personal recipes and starter recipes

Core actions:

- create recipe
- import recipe
- open recipe detail
- copy starter recipe
- export recipe

### 3. Recipe Detail

Purpose:

- view a recipe in cook-friendly form

Core actions:

- edit
- duplicate
- share/export
- add to week
- archive/delete

### 4. Recipe Editor

Purpose:

- create or edit structured recipes

Sections:

- basics
- ingredients
- instructions
- notes

Initial MVP recipe entry can keep prep lightweight by collecting prep steps on ingredient rows. A later editor can expose a dedicated prep task section if needed.

### 5. Weekly Planner

Purpose:

- assign recipes to week slots

Core actions:

- add recipe to day/slot
- replace recipe
- remove assignment
- set planned servings for expected guests
- move to grocery
- move to prep

### 6. Pantry

Purpose:

- edit current pantry inventory

Core actions:

- add pantry item
- update quantity
- set pantry unit
- set purchase preference
- remove pantry item

### 7. Grocery List

Purpose:

- shop from generated grocery snapshot

Core actions:

- generate/regenerate
- check items
- collapse category
- review uncertain conversions
- share grocery list as text, optional

### 8. Prep List

Purpose:

- complete batch prep tasks for the week

Core actions:

- generate/regenerate
- check tasks
- view meals linked to a task
- view prepared components grouped by planned meal
- open related recipe

### 9. Import Preview

Purpose:

- preview a recipe or backup before import

Core actions:

- confirm import
- fix missing fields if needed
- cancel import

### 10. Settings / Data

Purpose:

- manage local app preferences and data ownership tools

Core actions:

- export all data
- import backup
- choose week start day
- choose measurement preference
- view schema/app version
- read privacy/data ownership note

## Supporting Sheets and Flows

- ingredient editor sheet
- unit picker
- category picker
- recipe picker
- add-to-week sheet
- conversion review sheet
- export/share sheet
- delete/archive confirmation

## Mobile Layout Rule

The design should be composed around mobile tasks, not web pages.

For example:

- grocery list is a shopping surface, not a report page
- prep list is a kitchen checklist, not an admin table
- planner is a fast assignment flow, not a desktop calendar clone
