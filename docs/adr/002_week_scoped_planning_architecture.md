# ADR-002 - Week-Scoped Planning Architecture

## Status

Accepted

## Context

The application revolves around a repeating weekly workflow:

Recipes -> Weekly Plan -> Grocery List -> Prep List -> Cook -> Pantry -> Next Week.

Multiple features depend on a specific planning week:

- meal assignments
- grocery snapshots
- prep snapshots
- stale-state tracking
- historical plan review

The pantry is not week-owned history. It is global current-state user data.

## Decision

Planning entities and generated outputs are scoped to a `WeeklyPlan` identified by canonical `week_start_date`.

Week-scoped entities include:

- weekly plans
- weekly meal assignments
- grocery snapshots
- grocery snapshot items
- prep snapshots
- prep task snapshots
- prep task meal links

Global user data includes:

- recipes
- starter recipe templates
- pantry items
- ingredient profiles
- unit definitions
- backup/export metadata

## Consequences

Positive:

- clear lifecycle for weekly planning
- deterministic weekly snapshot materialization
- historical weeks can remain stable
- easier reasoning about stale generated outputs

Negative:

- week identity must be passed through planning, grocery, and prep flows
- implementation must carefully separate week-scoped plans from global pantry state

