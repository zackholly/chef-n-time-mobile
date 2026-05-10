# ADR-019 - Flutter Local SQLite Stack

## Status

Accepted

## Context

Chef N Time Mobile is a local-first mobile app for iOS and Android. The implementation needs one codebase, native-feeling UI, offline-first storage, deterministic services, file import/export, and durable schema migrations.

## Decision

Build the mobile MVP with Flutter and Dart.

Use local SQLite as the durable app database. Prefer Drift for the database access layer because it provides:

- typed Dart query APIs
- explicit migrations
- testable repositories and services
- support for SQLite constraints and transactions
- a good fit for local-first mobile persistence

Recommended packages:

- `drift`
- `sqlite3_flutter_libs`
- `path_provider`
- `share_plus` or platform share APIs
- file picker/document APIs as needed for import and restore

## Implementation Sequence

Build in this order:

1. schema, migrations, repositories, and domain services
2. recipe library and weekly planner
3. grocery generation and shopping UI
4. prep generation and meal assembly UI
5. recipe export/import and full backup/restore

## Consequences

Positive:

- one mobile codebase for iOS and Android
- strong fit for local-first/offline workflows
- type-safe database access
- migration discipline from the start

Negative:

- Flutter-specific UI and platform integration skills are required
- native platform affordances need care to feel right on both iOS and Android
- future native-only integrations may require platform channels

## Guardrail

Do not add a hosted backend, required auth, or remote database to satisfy core MVP storage. Flutter owns the local app experience; SQLite owns core data durability.

