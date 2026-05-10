# ADR-005 - Ingredient Identity Normalization

## Status

Accepted

## Context

The app must recognize the same ingredient across recipes, pantry items, grocery items, conversion profiles, and prep tasks. User-entered names vary by capitalization, pluralization, punctuation, and wording.

## Decision

Ingredient identity is based on a normalized ingredient key.

The system derives `normalized_ingredient_key` from the entered display name using deterministic rules such as:

- lowercase
- trim whitespace
- normalize basic punctuation
- remove simple plural suffixes where safe
- map common starter-profile aliases where explicitly defined

The original display name is stored and displayed to the user.

The normalized key is used for:

- grocery aggregation
- pantry matching
- ingredient profile lookup
- purchase preference lookup
- recipe entry suggestions

## Consequences

Positive:

- avoids duplicate grocery rows from trivial text differences
- improves pantry subtraction reliability
- gives starter profiles stable keys

Negative:

- normalization remains imperfect
- profile aliases and user overrides must be versioned and tested

