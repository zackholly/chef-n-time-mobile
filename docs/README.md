# Chef N Time Mobile Documentation

Status: Draft mobile application guardrails

This folder is the active documentation baseline for the mobile-only version of Chef N Time.

The prior web MVP documentation has been moved to `web-app-docs` and should be treated as historical reference. The mobile application should preserve the functional intent of the web MVP, but it should not copy the old web page layouts, hosted-web architecture, or account-first assumptions.

## Product Direction

Chef N Time Mobile is a local-first cooking workflow app for people who want to plan meals, shop efficiently, prep once, and cook quickly during the week.

The app should feel like a modern native mobile application for both iPhone and Samsung/Android phones. It should be designed around the phone as the primary environment, not a squeezed version of the old web app.

## Non-Negotiable Guardrails

- Mobile-only MVP.
- Local-first by default.
- No required account for core use.
- User data lives on the phone.
- User can export all data.
- Recipes can be shared as human-readable files.
- Grocery aggregation supports recipe units, pantry units, and purchase units.
- Unknown unit conversions never guess silently.
- The source-vs-snapshot model from the web MVP should be retained.
- Old web layouts are not binding.

## Recommended Reading Order

1. [Mobile Product Vision](00_Mobile_Product_Vision.md)
2. [Mobile MVP Scope](01_Mobile_MVP_Scope.md)
3. [Local-First Architecture](02_Local_First_Architecture.md)
4. [Mobile Data Model](03_Mobile_Data_Model.md)
5. [Ingredient Units and Purchasing Model](04_Ingredient_Units_And_Purchasing_Model.md)
6. [Recipe File Format](05_Recipe_File_Format.md)
7. [Data Ownership, Privacy, and Backup](06_Data_Ownership_Privacy_And_Backup.md)
8. [Mobile UX Guardrails](07_Mobile_UX_Guardrails.md)
9. [Mobile Screen Map](08_Mobile_Screen_Map.md)
10. [Grocery Aggregation and Conversion Rules](09_Grocery_Aggregation_And_Conversion_Rules.md)
11. [Testing and Red Team Checklist](10_Testing_And_Red_Team_Checklist.md)
12. [Opus Build Guardrails](11_Opus_Build_Guardrails.md)
13. [Documentation Red Team Seed Prompt](12_Documentation_Red_Team_Seed_Prompt.md)
14. [Mobile Functional Requirements and Acceptance Criteria](13_Mobile_Functional_Requirements_And_Acceptance_Criteria.md)
15. [Documentation Red Team Second Pass Seed Prompt](14_Documentation_Red_Team_Second_Pass_Seed_Prompt.md)
16. [Initial Database Schema and Migration Plan](15_Initial_Database_Schema_And_Migration_Plan.md)
17. [Starter Recipe Seed Set](16_Starter_Recipe_Seed_Set.md)
18. [Implementation Plan Seed Prompt](17_Implementation_Plan_Seed_Prompt.md)
19. [Copilot Agent Guardrails](18_Copilot_Agent_Guardrails.md)
20. [Mobile Implementation Plan](19_Mobile_Implementation_Plan.md)
21. [Architecture Decision Records](adr/README.md)

## Relationship to `web-app-docs`

Carry forward these ideas from the web MVP:

- recipes as structured data
- week-scoped planning
- grocery list snapshots
- prep list snapshots
- pantry-aware shopping
- recipe sharing through copy semantics
- explicit generate/regenerate actions
- pantry as global current state
- derived meal-kit guidance through prep task meal links
- safe recipe deletion for historical plans

Supersede these web MVP assumptions:

- hosted web-only delivery
- required account and session model
- backend as the source of truth
- web page layout and route structure
- no unit conversion engine
- share links as the primary recipe sharing mechanism
- admin panels and feedback administration

## Final Sanity Pass Status

The active `docs/` set now contains the preserved mobile-relevant product, architecture, data model, ADR, starter recipe, and implementation planning decisions. The `web-app-docs` folder is no longer required as an implementation source of truth and can be archived or deleted once any desired historical backup has been made.

The red-team seed prompt files remain in this folder as review artifacts. They are not implementation requirements. The implementation seed prompt remains as a planning artifact; the active implementation plan and agent guardrails are the implementation handoff documents.
