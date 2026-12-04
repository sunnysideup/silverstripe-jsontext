# Upgrading to Silverstripe CMS 6

## Requirements

- ⚠️ **BREAKING CHANGE:** PHP must be `^8.3` (was `>=5.6.0`).
- ⚠️ **BREAKING CHANGE:** `silverstripe/framework` must be `^6.0`. Support for 4.x and 5.x is dropped.
- Removed the `phpunit/phpunit` dev requirement (`require-dev` is now empty). Supply PHPUnit via your project or `silverstripe/framework`.

**🚨 CRITICAL REVIEW REQUIRED: `peekmo/jsonpath` is still required as `*`. Pin it to a version tested on SS6/PHP 8.3 before release; the package is old and unmaintained.**

## Namespace changes

⚠️ **BREAKING CHANGE:** Two namespaces were renamed to singular form. Update all `use` statements, type hints and config references.

| Old | New |
|---|---|
| `PhpTek\JSONText\Exceptions\*` | `PhpTek\JSONText\Exception\*` |
| `PhpTek\JSONText\Extensions\JSONTextExtension` | `PhpTek\JSONText\Extension\JSONTextExtension` |

The `code/Exception/` and `code/Extension/` directories now match these namespaces.

## Configuration

- In `_config/config.yml`, the `JSONText` and `JSONTextExtension` Injector classes now use the corrected fully qualified names (`PhpTek\JSONText\...`, no leading backslash, `Extension` namespace).
- ⚠️ **BREAKING CHANGE:** If your project config or `Injector` calls reference `\phptek\JSONText\Extensions\JSONTextExtension`, update them to `PhpTek\JSONText\Extension\JSONTextExtension`.

## API changes (`PhpTek\JSONText\ORM\FieldType\JSONText`)

⚠️ **BREAKING CHANGE:** Method signatures now match the SS6 `DBField`/`DBString` contracts. Update any subclass or override.

| Method | New signature |
|---|---|
| `requireField()` | `requireField(): void` |
| `scaffoldSearchField()` | `scaffoldSearchField(?string $title = null): ?FormField` |
| `scaffoldFormField()` | `scaffoldFormField(?string $title = null, array $params = []): ?FormField` |
| `setValue()` | `setValue(mixed $value, null\|array\|ModelData $record = null, bool $markChanged = true, string $expr = ''): static` |

Details for `setValue()`:

- ⚠️ **BREAKING CHANGE:** A new `$markChanged` parameter sits **before** `$expr`. Any call that passes `$expr` positionally must be updated (use a named argument: `expr: '...'`).
- ⚠️ **BREAKING CHANGE:** Passing `null` now returns `$this` instead of `null`. Remove any code that relies on a `null` return.
- `$markChanged` is passed through to `parent::setValue()`.

## Other

- `.editorconfig` now uses 2-space indentation for `yml, js, json, css, scss`. `.agents/` is git-ignored.

## Outstanding work

**🚨 CRITICAL REVIEW REQUIRED: `tests/` has not been reviewed for SS6 test API changes (fixtures, `SapphireTest` usage). Expect failures until updated.**

**🚨 CRITICAL REVIEW REQUIRED: `JSONTextExtension::onBeforeWrite` reads all POST variables from `Controller::curr()`. This behaviour is unverified on SS6. Test form saves and non-HTTP (CLI, queued job) writes.**
