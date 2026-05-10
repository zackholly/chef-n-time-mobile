# ADR-017 - Mobile Ingredient Category Taxonomy

## Status

Accepted

## Context

Ingredient categories support grocery grouping, prep grouping, pantry browsing, and recipe entry. Historical web docs used a smaller category set. The mobile app needs a category set that fits grocery shopping on phones while staying small enough for MVP.

## Decision

The mobile MVP uses this canonical category set:

- `produce`
- `meat`
- `dairy`
- `pantry`
- `spices`
- `herbs`
- `sauce`
- `marinade`
- `grain`
- `frozen`
- `bakery`
- `canned`
- `other`

Rules:

- recipe ingredients, pantry items, grocery items, and prep tasks use controlled category values
- `other` is the fallback for ambiguous ingredients
- free-text categories are out of scope for MVP
- category sorting may be fixed in code for MVP

## Consequences

Positive:

- consistent grocery and prep grouping
- avoids category drift from historical web docs
- covers common mobile shopping groups without custom taxonomy work

Negative:

- some ingredients may fit multiple categories
- future user-defined category work would require migration or mapping

## Supersedes

This ADR supersedes historical web category lists for the mobile MVP.

