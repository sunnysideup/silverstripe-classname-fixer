# Breaking changes: 5 -> main

Compared: `5` (7c75059) -> `main` (a33d663), generated 2026-12-07.

## Summary

The `main` branch targets Silverstripe framework 6 and converts the `ClassNameFixer` build task to the Silverstripe 6 command-line task API (options instead of URL query variables).

## Breaking changes

### PHP

- `Sunnysideup\ClassNameFixer\ClassNameFixer::run($request)` is removed and replaced by `execute(InputInterface $input, PolyOutput $output): int` (protected). Code that called `->run($request)` directly will break. Call the task through `sake` or use `->run($input, $output)` from the framework's new base class.
- New public method `getOptions()` defines the task inputs; the task now reads `--for-real`, `--dry-run` and `--verbosity` from the console input. URL parameters such as `?for-real=1`, `?dry-run=1` and `?verbosity=vv` are no longer read by this module's code. Use `--for-real`, `--dry-run` and `--verbosity=vv` instead (unconfirmed whether the web endpoint `/dev/tasks/check-class-names` still exists in Silverstripe 6).
- The task's CLI name is now defined by `protected static string $commandName = 'check-class-names'`. The old `private static $segment` is removed. Run it with `sake tasks:check-class-names --for-real` instead of `sake dev/tasks/check-class-names for-real=1`.
- Property types changed: `$title` is now `protected string`, `$description` is now `protected static string`, `$is_enabled` is now `private static bool`. Subclasses that redeclare them without these types or static-ness will cause fatal errors.
- `flushNow()` no longer calls `DB::alteration_message()`. It writes to a `PolyOutput` and does nothing if the task has not been executed (no output set). Subclasses or callers using `flushNow()` / `flushNowLine()` outside `execute()` will see no output. Message types are mapped to console styles (new protected `styleTagsForType()`).
- New protected property `$output` (`?PolyOutput`).
- Config key `other_fields_to_check` now uses `ElementalArea::class`. The value is the same string, but `dnadesign/silverstripe-elemental` classes are now referenced directly (unconfirmed impact if Elemental is not installed; the class constant still resolves as a string).

### Composer

- `silverstripe/framework` requirement changed from `^5.0` to `^6.0`. The module can no longer be installed on Silverstripe 5 sites. Upgrade the site to Silverstripe 6 (which also needs a PHP version that framework 6 requires) before switching.
