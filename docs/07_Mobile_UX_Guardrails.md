# Mobile UX Guardrails

## Direction

Design Chef N Time Mobile as a modern native mobile app. Do not reproduce the old web app page layouts.

The old docs define functional intent. They do not define the mobile visual design.

## Product Feel

The app should feel:

- calm
- capable
- fast
- modern
- personal
- practical in a kitchen or grocery store

It should not feel like:

- a marketing landing page
- a desktop dashboard squeezed onto a phone
- a spreadsheet
- a social recipe feed
- an admin console

## Navigation

Recommended primary navigation:

- Today or Week
- Recipes
- Grocery
- Prep
- Pantry or Settings

Use a bottom tab bar or similarly native mobile navigation pattern.

Avoid deep web-style sidebar navigation.

## Mobile Interaction Principles

- Optimize for one-handed use.
- Keep common actions within thumb reach.
- Use large tap targets.
- Support light and dark mode.
- Use native pickers where they make sense.
- Prefer sheets, drawers, and focused editors over full desktop-style forms.
- Avoid dense tables.
- Avoid multi-column layouts on phones.
- Keep the grocery list readable while walking through a store.
- Keep prep mode readable while the phone is on a counter.

## Visual Design Guardrails

- Use restrained cards only for repeated items or focused objects.
- Do not nest cards inside cards.
- Do not use old web page sections as mobile screens.
- Use icons for common actions.
- Keep typography compact and readable.
- Do not rely on hover states.
- Do not use oversized hero sections.
- Avoid decorative blobs, abstract gradients, or generic food stock imagery as the core UI.
- UI should adapt naturally to iPhone and Samsung/Android screen sizes.

## Grocery Mode

Grocery mode should be optimized for shopping.

Expected behavior:

- category grouping
- large checkboxes
- sticky progress or remaining count
- quick collapse/expand by category
- stale-list warning when needed
- clear manual-review items for uncertain conversions

## Prep Mode

Prep mode should be optimized for cooking setup.

Expected behavior:

- task check-off
- meal references per task
- derived meal assembly guidance by planned meal
- grouping by prep type or ingredient category
- readable text from arm's length
- no clutter from planning controls

## Recipe Editing

Recipe editing should be structured without feeling heavy.

Use focused sections:

- basics
- ingredients
- prep
- cook
- notes

Ingredient entry should make units and categories easy to select.

The app should help users use consistent ingredient names without forcing a complex taxonomy workflow.

## Empty States

Empty states should help the user act immediately.

Examples:

- import a recipe
- create a recipe
- copy starter recipes
- plan the week

Avoid long explanatory empty states.

## Accessibility

Minimum expectations:

- dynamic type support where practical
- accessible labels for icons
- sufficient color contrast
- tap targets large enough for mobile use
- app usable in light and dark mode
