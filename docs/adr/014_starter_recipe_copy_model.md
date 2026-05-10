# ADR-014 - Starter Recipe Copy Model

## Status

Accepted

## Context

The app should not start with an empty recipe library. Historical web docs defined system recipes with copy-on-use semantics, but also assumed authenticated users and admin APIs. The mobile MVP needs the copy semantics without the hosted admin model.

## Decision

The mobile app ships a small bundled starter recipe set as read-only templates.

Starter recipes:

- are available offline
- are versioned with the app bundle or starter data pack
- are versioned with starter ingredient profiles
- use the same structured ingredient and prep task model as user recipes
- should be covered by starter ingredient profiles or tested manual-review cases
- are not edited in place by the user

When a user assigns or customizes a starter recipe, the app creates a full personal copy:

- new recipe record
- copied ingredient records
- copied prep task records
- `source_recipe_id` or equivalent link back to the starter template

Meal assignments reference the user's personal copy. Edits and deletes affect only the copy.

## Supersedes

This ADR preserves the web ADR copy-on-use principle for system recipes while superseding hosted admin routes, authenticated catalog assumptions, and server-owned system recipe storage.

## Consequences

Positive:

- new users have useful content immediately
- copy-on-use preserves user control and snapshot stability
- grocery and prep generation need no special shared-template logic

Negative:

- starter recipe updates do not automatically update user copies
- starter templates and conversion profiles must be versioned together
