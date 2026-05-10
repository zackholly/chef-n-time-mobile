# ADR-001 - User-Owned Data and No Required Cloud

## Status

Accepted

## Context

Chef N Time Mobile promises that the user owns their recipes, pantry, plans, grocery lists, prep lists, preferences, and generated snapshots. The app must remain useful without a remote account or network connection.

## Decision

Chef N Time Mobile will not require cloud services for core use.

The app must support:

- local data storage
- offline operation
- full data export
- full data restore
- individual recipe export
- individual recipe import

Accounts, telemetry, hosted feedback, and cloud sync are deferred optional capabilities.

## Consequences

Positive:

- strong user trust
- simple privacy promise
- no lock-in for recipes
- app remains useful without network

Negative:

- user must manage backup unless optional sync is added later
- multi-device workflows are deferred
- support/debugging may rely on user-exported diagnostics

## Guardrail

No implementation should make recipe, pantry, plan, grocery, prep, backup, or restore data dependent on a remote service unless a later ADR explicitly changes this decision.

