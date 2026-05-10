# Implementation Plan Seed Prompt

Use this prompt in a fresh chat stream to create a detailed implementation plan for Chef N Time Mobile.

```text
You are acting as a senior Flutter mobile architect, local-first data architect, test strategist, and implementation planning lead.

Your task is to create a highly detailed implementation plan for Chef N Time Mobile.

Primary source of truth:

1. `docs/`
   - Treat this folder as the active implementation baseline.
   - Read `docs/README.md` first.
   - Read all product, architecture, data model, schema, starter recipe, guardrail, acceptance criteria, and ADR docs.
   - Do not treat `web-app-docs/` as implementation source material.

Important baseline decisions:

- Flutter mobile app for iOS and Android.
- Local-first by default.
- SQLite with Drift preferred for typed local persistence and migrations.
- No required account, backend, hosted database, or cloud service for core MVP.
- User-owned data with full export and restore.
- Recipe sharing through Markdown files.
- Full backup through a versioned archive.
- Source-vs-snapshot model for grocery and prep outputs.
- Recipe base servings plus per-meal planned servings.
- Grocery and prep generation must scale quantities by `planned_servings / recipe.servings`.
- Grocery conversion must be deterministic and must never silently guess unsafe conversions.
- Prep generation must support safe total quantities, source breakdowns, meal links, and derived meal assembly guidance.
- Starter recipes and starter conversion profiles are required and versioned together.

Critical docs to read:

1. `docs/README.md`
2. `docs/00_Mobile_Product_Vision.md`
3. `docs/01_Mobile_MVP_Scope.md`
4. `docs/02_Local_First_Architecture.md`
5. `docs/03_Mobile_Data_Model.md`
6. `docs/04_Ingredient_Units_And_Purchasing_Model.md`
7. `docs/05_Recipe_File_Format.md`
8. `docs/06_Data_Ownership_Privacy_And_Backup.md`
9. `docs/07_Mobile_UX_Guardrails.md`
10. `docs/08_Mobile_Screen_Map.md`
11. `docs/09_Grocery_Aggregation_And_Conversion_Rules.md`
12. `docs/10_Testing_And_Red_Team_Checklist.md`
13. `docs/11_Opus_Build_Guardrails.md`
14. `docs/13_Mobile_Functional_Requirements_And_Acceptance_Criteria.md`
15. `docs/15_Initial_Database_Schema_And_Migration_Plan.md`
16. `docs/16_Starter_Recipe_Seed_Set.md`
17. `docs/adr/README.md`
18. all ADRs in `docs/adr/`

Prerequisite entry criteria:

Before producing the implementation plan, verify that a dedicated Copilot agent guardrail document exists for implementation work.

Expected file:

- `docs/18_Copilot_Agent_Guardrails.md`

If that file does not exist, the implementation plan must include a Sprint 0 prerequisite task to create it before any product implementation begins.

The Copilot agent guardrail document must tell implementation agents how to conserve tokens and context. It should include at minimum:

- read order and source-of-truth docs
- no `web-app-docs/` implementation dependency
- no backend/auth/cloud for MVP core
- Flutter/Drift/SQLite stack rules
- implementation order
- how to keep work scoped to one vertical slice
- required tests before marking a slice complete
- rules for not re-reading the entire docs set every turn
- rules for summarizing prior sprint context into compact handoff notes
- rules for avoiding broad refactors
- rules for stopping before context compression
- exact final response format expected from an implementation agent

Planning constraints:

- Break the work into sprints.
- Each sprint must contain vertically testable slices.
- A vertical slice means the work produces a runnable or testable increment across the relevant layers, not just isolated files.
- Slices must be large enough to prove behavior with tests, but small enough to complete in a single model context window.
- Avoid slices that require context-window compression.
- Assume each implementation chat should finish one slice or a very small group of tightly related slices.
- Do not create giant "build all schema" or "build all UI" tasks if they cannot be completed and verified in one context window.
- Prefer service and database tests before broad UI.
- Every slice must have explicit acceptance checks and test commands or test categories.
- Every slice must name likely files/modules to touch.
- Every slice must define what not to touch.
- Every slice must produce a compact handoff summary for the next chat.

Required implementation order:

1. repository setup and Flutter scaffold
2. Drift database shell and migration discipline
3. schema v1 and seed-data loading
4. core repositories and normalizers
5. recipe creation/editing service layer
6. weekly planner and planned-serving scaling service layer
7. grocery conversion/generation service layer
8. prep generation and meal assembly service layer
9. recipe library and planner UI
10. grocery UI
11. prep UI
12. recipe Markdown export/import
13. backup export/restore
14. final QA, accessibility, and offline validation

Output format:

Start with:

- "Implementation planning verdict"
- whether docs are ready enough to implement
- whether the Copilot agent guardrail prerequisite is satisfied or must be added

Then provide:

1. "Assumptions"
   - concise list of implementation assumptions
   - include any open decisions that must be resolved before coding

2. "Sprint Map"
   - sprint number
   - sprint goal
   - user-visible or test-visible outcome
   - entry criteria
   - exit criteria

3. "Vertical Slices"
   For each sprint, list slices with:
   - slice ID
   - slice title
   - purpose
   - files/modules likely touched
   - work included
   - work explicitly excluded
   - tests to add or run
   - acceptance criteria
   - estimated context size: small, medium, or large
   - stop condition before context compression
   - handoff note template

4. "Sprint 0 Setup"
   Include:
   - Copilot agent guardrail doc creation or verification
   - Flutter scaffold decision
   - package list
   - project folder structure
   - lint/test command setup

5. "Testing Strategy by Sprint"
   - database migration tests
   - service tests
   - widget tests where useful
   - integration/manual checks
   - export/import round-trip tests

6. "Context-Window Management Rules"
   - how each implementation chat should start
   - what docs to read for each slice
   - what not to re-read
   - how to produce handoff summaries
   - when to stop and ask for a new chat

7. "Definition of MVP Implementation Done"
   - concrete checklist tied to docs and acceptance criteria

8. "Recommended First Implementation Prompt"
   - exact prompt to start Sprint 0 Slice 1 in a new coding chat

Be detailed and practical. The goal is not a vague roadmap. The goal is a build plan that can be handed to implementation agents slice by slice without losing the product architecture, wasting tokens, or letting a context window compress mid-slice.
```

