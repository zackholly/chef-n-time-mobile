# ADR-004 - Structured Ingredient Data Model

## Status

Accepted

## Context

Ingredients power:

- grocery aggregation
- pantry subtraction
- purchase-unit conversion
- category grouping
- prep task generation
- recipe export/import

Free-text ingredient strings are readable, but they cannot reliably support these operations.

## Decision

Recipe ingredients are stored as structured records.

Minimum fields:

- display name
- normalized ingredient key
- quantity
- recipe unit code
- category code
- optional preparation note
- optional conversion profile reference

The original display name remains user-visible. Structured fields power generation and import/export behavior.

## Consequences

Positive:

- reliable ingredient aggregation
- safer unit conversion
- predictable pantry matching
- useful recipe Markdown export with structured metadata

Negative:

- recipe entry requires more structure than a plain note
- import must tolerate imperfect external Markdown files

