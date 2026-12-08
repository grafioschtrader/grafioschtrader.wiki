## Frontend guidelines
> The binding rules live in
> [`frontend/CLAUDE.md`](https://github.com/grafioschtrader/grafioschtrader/blob/master/frontend/CLAUDE.md).
> This page explains what they are for and links into them. If the two disagree, the repository file
> wins.

Angular 22, TypeScript 6.0, Optimus UI 2. See also [Coding guidelines](Coding-Guidelines).

## Keep business logic out of the front end
The front end displays and formats; it does not decide. Calculations, validation and option lists
belong into the back end, where they are covered by tests and shared by every client. What is
allowed in the front end is limited to presentation concerns — sorting a loaded table, toggling a
field, assembling a request.

→ [Minimal business logic in frontend](https://github.com/grafioschtrader/grafioschtrader/blob/master/frontend/CLAUDE.md#minimal-business-logic-in-frontend)

## Component separation
**Never put a form and a table into the same component.** Split into a parent holding the
`dynamic-form` and a summary display, and a child table extending `TableConfigBase`. For dropdowns
and checkboxes use `dynamic-form` with `{nonModal: true}` rather than raw Optimus UI `p-select` or
`p-checkbox` — otherwise the field does not participate in the form machinery.

→ [Component separation](https://github.com/grafioschtrader/grafioschtrader/blob/master/frontend/CLAUDE.md#component-separation-form-inputs--table)

## Tables and trees
Components using an Optimus UI `p-table` or tree **must** extend one of the GT base classes
(`TableConfigBase` and its relatives). They provide column configuration, filtering, translation,
column visibility and the stored user layout. A hand-rolled table looks the same on the first day
and diverges from the rest of the application on every day after.

**All displayed values are formatted through `ColumnConfig` + `DataType` + `getValueByPath()`.**
Raw Angular pipes (`| number`, `| date`, `| percent`, `| currency`) must not be used: they ignore the
user's locale settings and the instrument-specific precision that GT derives from the data type. For
a value outside a table, build a config with `ShowRecordConfigBase.createColumnConfig()`.

Prefer `addColumnFeqH` over `addColumn` — it derives the header key from the field name and keeps
the two from drifting apart.

→ [Mandatory base class inheritance](https://github.com/grafioschtrader/grafioschtrader/blob/master/frontend/CLAUDE.md#mandatory-base-class-inheritance)
· [Always use GT data types](https://github.com/grafioschtrader/grafioschtrader/blob/master/frontend/CLAUDE.md#always-use-gt-data-types-for-value-formatting)
· [Prefer addColumnFeqH](https://github.com/grafioschtrader/grafioschtrader/blob/master/frontend/CLAUDE.md#prefer-addcolumnfeqh-over-addcolumn)

A tree table needs its `ColumnConfig.width` bound as `min-width` as well; under `table-layout: auto`
a width alone is only a suggestion.

## Dialogs
There is a base class hierarchy for dialogs — `SimpleEditBase`, `SimpleEntityEditBase<T>`,
`SimpleDynamicEditBase<T>` — and a selection guide for choosing between them. Two recurring mistakes:

- **Every `DialogService.open(...)` must be closable.** Omitting `closable: true` produces a dialog
  the user cannot dismiss.
- The `i18nRecord` argument of `super()` takes the AppSettings constant converted with
  `toUpperCaseWithUnderscore()`. A plain `.toUpperCase()` on a PascalCase constant drops the
  underscores and silently misses the NLS key.

→ [Dialog components](https://github.com/grafioschtrader/grafioschtrader/blob/master/frontend/CLAUDE.md#dialog-components)
· [Checklist for creating new dialog components](https://github.com/grafioschtrader/grafioschtrader/blob/master/frontend/CLAUDE.md#checklist-for-creating-new-dialog-components)

## Forms
Use the `DynamicFieldHelper` **HeqF** methods by default — they derive the header key from the field
name. Use a textarea rather than an input for anything with `maxLength > 80`. Conditional required
and enable/disable behaviour has standard helper methods and a defined subscription lifecycle; do not
wire it by hand.

→ [DynamicFieldHelper methods](https://github.com/grafioschtrader/grafioschtrader/blob/master/frontend/CLAUDE.md#dynamicfieldhelper-methods)
· [Conditional field dependencies](https://github.com/grafioschtrader/grafioschtrader/blob/master/frontend/CLAUDE.md#conditional-field-dependencies-required--enabledisable)

Where an edit dialog only reflects an entity, prefer generating it from the backend entity
definition instead of declaring the fields twice — the config has to be built synchronously in the
dialog's `ngOnInit`.

→ [Generate edit forms from backend entity definitions](https://github.com/grafioschtrader/grafioschtrader/blob/master/frontend/CLAUDE.md#generate-edit-forms-from-backend-entity-definitions-issue-27)

## Buttons
In Optimus UI 2 the `icon` attribute on `<p-button>` and `pButton` is **deprecated**. Set the icon with
the `pButtonIcon` directive.

→ [Optimus UI button patterns](https://github.com/grafioschtrader/grafioschtrader/blob/master/frontend/CLAUDE.md#optimus-ui-button-patterns-optimus-ui-2x)

Component-level `::ng-deep` padding rules lose the cascade against the Optimus UI preset tokens and are
dead on a fresh load — judge spacing only after a full reload, never after a hot-module replacement.

## Texts
**There are no translation files in the front end.** `src/assets/i18n/` no longer exists. Every user
interface text comes from a backend `messages*.properties` file and is delivered to the client at
runtime (GitHub issue #214). Adding a label therefore means adding a backend key — see
[Internationalization](Internationalization).

→ [Translation / i18n](https://github.com/grafioschtrader/grafioschtrader/blob/master/frontend/CLAUDE.md#translation--i18n--the-backend-is-the-only-source)

## Menus
Components that contribute to the global menu implement `IGlobalMenuAttach`. Nested components need
the `consumedGT` event guard, otherwise a child consumes the event its parent was waiting for.

→ [IGlobalMenuAttach interface pattern](https://github.com/grafioschtrader/grafioschtrader/blob/master/frontend/CLAUDE.md#iglobalmenuattach-interface-pattern)

## Enums mirrored from the backend
Some enums exist on both sides. Change them together in one commit; a guard test checks the pairs.

→ [Enums mirrored from the backend](https://github.com/grafioschtrader/grafioschtrader/blob/master/frontend/CLAUDE.md#enums-mirrored-from-the-backend)

## The standalone Grafiosch host
`src/grafiosch-host/` is a second Angular application containing only the framework layer, served
with `npm run start:grafiosch` on port 4201 against `grafiosch-test-integration` on 8081. If a
feature belongs to the reusable layer, it has to work there too.

→ [The standalone Grafiosch host](https://github.com/grafioschtrader/grafioschtrader/blob/master/frontend/CLAUDE.md#the-standalone-grafiosch-host-srcgrafiosch-host)

## Testing
Vitest covers pure functions only — there is no TestBed or DOM testing. Behaviour is covered by the
Playwright end-to-end suite. See [Testing](Testing).
