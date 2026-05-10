# ADR-015 - Recipe Export Markdown Format

## Status

Accepted

## Context

Users should be able to share recipes without required cloud accounts, hosted share links, or another Chef N Time user account.

The format should be readable by humans and importable by the app.

## Decision

Individual recipe export uses Markdown files with YAML frontmatter.

File extension:

- `.md`

The Markdown body is human-readable. The YAML frontmatter and inline metadata preserve enough app structure for import.

Importing a recipe creates an independent local copy unless the user explicitly confirms an overwrite or merge behavior supported by a later design.

## Consequences

Positive:

- easy to share through native mobile share sheets
- readable outside the app
- works with email, text, AirDrop, Nearby Share, and cloud drives
- can be imported back into the app

Negative:

- Markdown parsing must tolerate imperfect files
- full-fidelity backup still needs a structured archive
- external edits may remove metadata

## Supersedes

This ADR supersedes share-link-first recipe sharing for the mobile MVP. Share links may be reconsidered later as an optional cloud feature.

