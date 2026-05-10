# ADR-006 - Unit Conversion and Purchase Units

## Status

Accepted

## Context

The web MVP aggregated ingredients only when units matched exactly. The mobile app needs better grocery behavior because users often cook from recipes in one unit, track pantry in another, and buy groceries in another.

Example:

- recipe: `1 tsp salt`
- pantry: `2 lb salt`
- purchase: `lb`

## Decision

The mobile app supports constrained, deterministic unit conversion.

The model separates:

- recipe unit
- pantry unit
- purchase unit
- canonical calculation unit

Conversions are allowed only when:

- units are mathematically compatible, or
- an ingredient profile provides a trusted conversion

If no trusted conversion exists, the app creates a manual-review grocery item. The app must not guess silently.

## Consequences

Positive:

- grocery lists better match real shopping behavior
- pantry subtraction becomes more useful
- users avoid duplicate purchases for pantry staples

Negative:

- starter ingredient profiles are required
- conversion and rounding tests are required early
- some items will still need manual review

## Supersedes

This ADR supersedes the old "aggregate only matching units" rule as the final mobile grocery behavior. Exact unit matching remains valid as the simplest conversion case.

