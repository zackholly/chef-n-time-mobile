# Data Ownership, Privacy, and Backup

## Principle

The user's cooking data belongs to the user.

The mobile MVP must be usable without a cloud account and without a network connection.

## Local Data Ownership

The app stores user data locally on the device.

Local data includes:

- recipes
- pantry inventory
- weekly plans
- grocery lists
- prep lists
- ingredient profiles
- purchase preferences
- backups/import history

## No Required Account

Core functionality must not require:

- email signup
- password
- third-party login
- server session
- subscription identity

Optional future sync may require an account, but local use must remain available.

## Export All Data

The user must be able to export all app data.

The export should:

- be initiated from Settings
- work offline
- create a portable file
- include a schema version
- include a backup format version and manifest
- preserve user conversion preferences
- preserve user-created recipes and pantry data
- preserve weekly plans, grocery snapshots, prep snapshots, ingredient profiles, and purchase preferences
- be importable into a fresh install

## Restore From Backup

The app must support importing a backup.

Restore behavior:

- show preview before import
- validate schema version
- validate backup format version and entity relationships
- validate required top-level archive keys
- validate enum values, unit codes, category codes, and non-negative quantities
- warn if importing will merge or replace data
- remap conflicting IDs during merge while preserving relationships
- do not silently delete existing local data
- leave existing data unchanged if validation or restore fails
- report import errors clearly

## Recipe-Level Sharing

Individual recipes should be shareable as Markdown files.

Sharing should:

- use the native share sheet
- work without account creation
- preserve structured fields where possible
- allow the recipient to import as an independent copy

## Privacy Guardrails

The mobile MVP should not collect analytics, recipes, pantry contents, or grocery lists by default.

If telemetry is ever added later:

- it must be opt-in
- it must not include recipe contents by default
- it must be documented
- it must be disabled without breaking the app

## Data Loss Guardrails

Destructive actions must be recoverable or confirmed.

Recommended rules:

- archive recipes before permanent deletion
- warn before deleting recipes used in historical plans
- never clear pantry automatically after shopping
- never overwrite all data during import without explicit confirmation
