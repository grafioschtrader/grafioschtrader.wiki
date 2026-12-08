## Internationalization
> The binding rules live in
> [`backend/CLAUDE.md` → NLS](https://github.com/grafioschtrader/grafioschtrader/blob/master/backend/CLAUDE.md#nls--message-properties-placement)
> and
> [`frontend/CLAUDE.md` → Translation](https://github.com/grafioschtrader/grafioschtrader/blob/master/frontend/CLAUDE.md#translation--i18n--the-backend-is-the-only-source).
> If they disagree with this page, they win.

GT is available in English and German. Since GitHub issue #214 **the back end is the single source
of every user interface text** — around 1900 keys, roughly half of them German. The front end has no
translation files at all; `src/assets/i18n/` no longer exists. It loads
`GET /api/globalparameters/properties/{language}` as ngx-translate's only source.

So: adding a label to a dialog means adding a key to a backend properties file.

## The four files
Which pair a key belongs to is decided by the layer of the **consuming code** — including front-end
code:

| Consuming code | Properties pair |
|---|---|
| `grafiosch-base`, `grafiosch-server-base`, and front-end code under `src/app/lib/**` | `backend/grafiosch-base/src/main/resources/i18n/messages.properties` + `messages_de.properties` |
| `grafioschtrader-common`, `grafioschtrader-server`, and the rest of the front end | `backend/grafioschtrader-common/src/main/resources/message/messages.properties` + `messages_de.properties` |

Getting this wrong is invisible in the full application and breaks the standalone Grafiosch server,
which then renders raw keys. `node scripts/nls-tool.mjs check` verifies it, and is meant to run in
CI.

Both languages are always updated together. A German text that is legitimately identical to the
English one must be listed in the module's `nls-en-reuse.txt`, otherwise the guard treats it as a
forgotten translation.

## Key naming
| Category | Format | Example |
|---|---|---|
| Field labels | `word.word`, dot-separated lowercase | `transaction.type` |
| Error messages | `gt.domain.desc` or `domain.desc` | `gt.cashaccount.amount.calc` |
| Enum translations | the exact Java constant name | `ACCUMULATE` |
| Global parameter descriptions | `gt.param` / `g.param` | `gt.max.portfolio` |

The `g.` / `gt.` split follows the module that owns the key, as everywhere else in the back end.

`NlsKeyMapper` translates a stored key into the key the client uses, by four ordered rules — a `c.`
prefix marks a client-only key and is stripped, `g.`/`gt.`/`UDF_` keys pass through unchanged, one
allow-listed nested namespace is split on its first dot, and everything else is upper-cased with
dots turned into underscores. Because rule 4 is idempotent, an `UPPER_SNAKE` key survives unchanged.

→ [Backend-frontend key correspondence](https://github.com/grafioschtrader/grafioschtrader/blob/master/backend/CLAUDE.md#backend-frontend-key-correspondence)

## Placeholders
Never mix the two dialects on one key:

- `{{name}}` — ngx-translate, for texts the browser resolves.
- `{0}` — `MessageFormat`, for texts the server resolves. In these, **every single quote must be
  doubled**.

## Encoding — UTF-8 without BOM
All four files must be saved as **UTF-8 without a BOM**. The German files contain
`ä ö ü Ä Ö Ü ß`, and an editor writing the wrong encoding turns them into `�`: `f�r` instead of
`für`, `W�hrung` instead of `Währung`. Corruption of this kind has to be repaired by hand from the
word context.

`NlsBundleGuardTest` decodes all four with a strict UTF-8 decoder and fails the build on an invalid
byte, a `U+FFFD` or a BOM — so the problem is caught at build time rather than in the user
interface. Still, prefer targeted edits over rewriting a whole file, especially with an editor or a
tool whose encoding behaviour you have not verified.

## Guard tests
These run with `mvn test` and fail the build:

| Test | Checks |
|---|---|
| `NlsBundleGuardTest` / `NlsBaseBundleGuardTest` | English/German key parity, duplicate keys, legal key characters, UTF-8 without BOM, placeholder dialect, `nls-en-reuse.txt` |
| `NlsMappingCollisionTest` | no two keys map to the same client key, in either language |
| `NlsModuleOwnershipTest` | no key defined in both modules unless intended |
| `NlsModulePrecedenceTest` | the application bundle overrides the library bundle |
| `NlsKeyMapperTest` | the four mapping rules, including locale-independent upper-casing |

→ [Guards](https://github.com/grafioschtrader/grafioschtrader/blob/master/backend/CLAUDE.md#guards)

## Working on texts
Set `g.nls.cache.seconds` to a small value in a development profile to edit texts without restarting
the server.

`scripts/nls-tool.mjs` holds the tooling from the issue #214 migration. Only the `check` subcommand
is permanent; the others operated on the front-end translation files that no longer exist and are
kept for reference. The key mapping is deliberately **not** reimplemented in the script — it lives
in `grafiosch.nls.NlsKeyMapper` and is exported by `NlsInventoryTest`, so run that test first if you
need the inventory.
