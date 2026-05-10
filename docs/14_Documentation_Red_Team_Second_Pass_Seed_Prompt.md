# Documentation Red Team Second Pass Seed Prompt

Use this prompt after the first documentation fixes have been applied and before deleting `web-app-docs`.

```text
You are acting as a senior product architect, mobile application architect, local-first data architect, grocery/prep workflow designer, and red-team reviewer.

Your task is to perform a second critical review of the Chef N Time mobile documentation.

Primary source of truth:

1. `docs/`
   - Treat this as the active mobile-only application baseline.
   - Read all files, including `docs/adr/`.

Historical source material:

2. `web-app-docs/`
   - Treat this as historical prior art only.
   - Use it to confirm that important functional intent was preserved.
   - Do not treat old web layouts, hosted architecture, auth model, web routes, admin panels, or share-link assumptions as binding.

Mobile product direction:

- mobile-only app for iPhone and Android/Samsung phones
- modern native mobile UX, not copied web layouts
- local-first by default
- no required account for core use
- user owns 100% of their data
- app data lives natively on the phone
- user can export all data and restore it on another device
- recipes can be exported and shared as human-readable Markdown
- grocery generation supports recipe units, pantry units, and purchase units
- unknown or unsafe unit conversions must never be guessed silently
- functional intent carries forward: recipes, weekly planning, pantry-aware grocery lists, prep lists, source-vs-snapshot generation, and copy semantics for recipes

Special focus for this second pass:

The prep list must be more than a flat checklist. It should help the user use their prep time efficiently by aggregating similar prep work across meals and by helping them assemble practical meal kits.

The prep system should:

- derive a weekly prep list from planned recipes and structured prep tasks
- aggregate equivalent tasks across meals
- show total prep quantity where safe and structured enough to calculate
- show every meal that needs the prepared item
- group prep tasks into useful categories such as marinade, meat, produce, starch, sauce, and other prep
- support meal-kit assembly guidance without requiring a standalone MealKit entity in MVP
- make clear which prepared components belong to which meals
- preserve source-vs-snapshot behavior: generated prep snapshots remain stable until explicitly regenerated

Example:

If stir fry, fajitas, and Philly cheesesteak sandwiches are planned in the same week, and all three require sliced onion and sliced bell pepper, the prep list should produce aggregated tasks like:

- Slice X onions: Stir fry, Fajitas, Philly cheesesteak sandwiches
- Slice X bell peppers: Stir fry, Fajitas, Philly cheesesteak sandwiches

The implementation should not show three separate "slice onion" tasks if they are structurally equivalent and safely aggregatable.

Review goals:

1. Determine whether the current `docs/` set is sufficient to start mobile app implementation.
2. Determine whether the first-pass red-team fixes fully captured the important decisions from `web-app-docs`.
3. Identify any remaining web assumptions that should be explicitly rejected or superseded.
4. Identify contradictions, ambiguous requirements, missing ADRs, missing acceptance criteria, or build-blocking decisions.
5. Pay special attention to:
   - local-first data ownership
   - backup/export/import/restore
   - recipe Markdown export/import
   - backup archive schema and restore conflict handling
   - unit conversion and manual-review grocery behavior
   - grocery aggregation and pantry subtraction
   - prep task aggregation
   - meal-kit assembly guidance
   - source-vs-snapshot behavior
   - stale snapshot rules
   - starter recipes and starter conversion profiles
   - native mobile UX
   - testing and build readiness
6. Recommend the minimum documentation edits needed before implementation begins.

Important constraints:

- Do not recommend copying old web page layouts.
- Do not recommend required auth for MVP core use.
- Do not recommend a hosted backend as the source of truth for MVP core use.
- Do not introduce social, marketplace, grocery delivery, nutrition tracking, or AI meal planning into MVP scope.
- Do not add a standalone MealKit entity unless you can prove the current prep-task meal-link model cannot support MVP meal-kit guidance.
- Keep the MVP lean enough to build, but strict enough that an implementation agent cannot misread the architecture.

Review method:

1. Read `docs/README.md` first.
2. Read all files in `docs/`, including `docs/adr/`.
3. Confirm that `docs/13_Mobile_Functional_Requirements_And_Acceptance_Criteria.md` covers the core mobile behavior.
4. Confirm that the backup/restore, snapshot freshness, and ingredient category ADRs are consistent with the rest of the docs.
5. Read `web-app-docs/README.md`.
6. Sample the historical web docs most relevant to functional intent:
   - product brief
   - MVP scope
   - requirements
   - acceptance criteria
   - architecture
   - data model
   - grocery aggregation ADR
   - inventory matching ADR
   - unit handling ADR
   - structured ingredient ADR
   - prep task ADR
   - derived meal kit ADR
   - snapshot/freshness ADRs
   - red team review notes
7. Compare the active mobile docs against historical prior art and produce a red-team report.

Output format:

Start with a concise verdict:

- "Ready to delete `web-app-docs`"
- "Not ready to delete `web-app-docs`"
- or "Ready after the following documentation fixes"

Then provide findings in severity order:

- Critical: blocks build or risks building the wrong product
- High: likely to cause rework or major ambiguity
- Medium: should clarify before implementation
- Low: polish or useful follow-up

For each finding include:

- severity
- affected file(s)
- issue
- why it matters
- recommended fix

Then provide:

1. "Remaining Missing Mobile Docs or Sections"
   - list exact new docs or sections to add, if any

2. "Remaining Web Docs Content to Preserve Before Deletion"
   - list specific historical decisions, algorithms, or requirements still missing from `docs/`

3. "Web Assumptions Still Needing Explicit Supersession"
   - list old assumptions that should be rejected in the new docs or ADRs

4. "Prep List and Meal-Kit Readiness"
   - state whether the docs clearly require efficient prep aggregation and meal-kit assembly guidance
   - identify any missing data fields, algorithms, grouping rules, examples, or acceptance criteria

5. "Build-Agent Guardrail Updates"
   - provide exact bullet points that should be added to `docs/11_Opus_Build_Guardrails.md`

6. "Recommended Patch Plan"
   - ordered checklist of doc edits to make before implementation

Be critical. Do not rubber-stamp the docs. The goal is to prevent a build agent from accidentally creating a hosted web app, old-layout clone, account-first product, unsafe grocery conversion system, or weak prep list that fails to save the user time.
```
