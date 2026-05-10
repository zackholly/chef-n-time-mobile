# Documentation Red Team Seed Prompt

Use this prompt before deleting `web-app-docs` and before starting the mobile app build.

```text
You are acting as a senior product architect, mobile application architect, local-first data architect, and red-team reviewer.

Critically review `web-app-docs/` as historical prior art and `docs/` as the active mobile app baseline. Determine whether anything from the web docs must be preserved before deleting them, and whether the mobile docs are sufficient to start a build.

The mobile app must be mobile-only, modern native UX, local-first, no required account, user-owned/exportable data, Markdown recipe sharing, and conversion-aware grocery generation using recipe units, pantry units, and purchase units.

Do not preserve old web layouts, hosted-backend assumptions, required auth, admin panels, web routes, social features, marketplace features, grocery delivery, nutrition tracking, or AI meal planning in MVP scope.

Pay special attention to local-first data ownership, export/import, recipe file format, backup/restore, unit conversion, grocery aggregation, pantry subtraction, prep generation, source-vs-snapshot behavior, mobile UX, testing, and build readiness.

Return:

1. a concise verdict
2. severity-ranked findings
3. missing mobile docs or sections
4. web docs content to preserve before deletion
5. web assumptions to explicitly supersede
6. exact build-agent guardrail updates
7. an ordered patch plan
```

