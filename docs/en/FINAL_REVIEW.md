## Fixed
- composer.json: php constraint `>=5.6.0` -> `^8.3` (required by SS6).
- code/ORM/FieldType/JSONText.php: SS6 signatures for `requireField(): void`, `scaffoldFormField`, `scaffoldSearchField`, `setValue` (returns `static`, `$markChanged` added before `$expr`).
- code/Backend/JSONBackend.php: wrong `Exceptions` namespace import -> `Exception`.
- _config/config.yml: Injector class names corrected (`PhpTek\JSONText\...`, `Extension`).

## ⚠️ Upgrade work still to do
- composer.json: `peekmo/jsonpath: *` is unpinned; pin to a tested version.
- tests/: not reviewed for SS6 test API changes (e.g. fixtures, `SapphireTest`).
- code/Extension/JSONTextExtension.php: `onBeforeWrite` reads all POST vars from `Controller::curr()`; verify behaviour on SS6.
