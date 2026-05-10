# ADR-000 - Mobile-Only Local-First Architecture

## Status

Accepted

## Context

The historical web MVP assumed a hosted web application with backend routes, authentication, and a managed relational database. The mobile product direction is different:

- mobile-only
- local data ownership
- offline core workflows
- exportable recipes and backups
- no required account

## Decision

Chef N Time Mobile will be built as a local-first mobile application.

Core architecture:

- native mobile app for iOS and Android
- local SQLite database or equivalent durable local persistence
- on-device grocery and prep generation
- on-device import/export
- bundled starter recipes and conversion profiles
- no required backend for core workflows

## Consequences

Positive:

- users own their data
- core workflows work offline
- no backend dependency for MVP
- better fit for grocery store and kitchen use

Negative:

- future multi-device sync requires a later design
- import/export quality becomes critical
- local migrations must be handled carefully

## Supersedes

This ADR supersedes hosted-web-only delivery, backend-as-source-of-truth, and account-first assumptions from the web MVP.

