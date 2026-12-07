# Breaking changes: 5 -> main

Compared: `5` (7c75059) -> `main` (c8cf8c4), generated 2026-12-07.

## Summary

`main` targets Silverstripe framework 6 only and converts the `ClassNameFixer` build task to the Silverstripe 6 command-line task API (`PolyOutput`, Symfony console options).

## Breaking changes

### PHP

- `Sunnysideup\ClassNameFixer\ClassNameFixer::run($request)` is removed. It is replaced by `protected execute(InputInterface $input, PolyOutput $output): int`. Custom subclasses or callers of `run()` will break. Migrate to `execute()` or run the task through sake.
- The task is now invoked by command name, not by URL segment. The static `$segment` is replaced by `protected static string $commandName = 'check-class-names'`. Subclasses overriding `$segment` need to override `$commandName`.
- Typed property changes: `$title` is now `protected string`, `$description` is now `protected static string` (it was non-static), and `$is_enabled` is now `private static bool`. Subclasses redeclaring these without matching types or static-ness will cause fatal errors.
- New `getOptions()` method defines the task inputs. Subclasses with a conflicting method signature will break.
- New `protected ?PolyOutput $output` property.
- `flushNow()` no longer calls `DB::alteration_message()`. It now writes to the `PolyOutput` and does nothing if `execute()` has not set one. Calling `flushNow()` or `flushNowLine()` outside a task run produces no output.
- Message types now map to console styles via the new `styleTagsForType()`. The output format changes from HTML/CLI alteration messages to Symfony console formatting.

### Configuration

- Invocation changes. Query-string parameters `for-real=1`, `dry-run=1` and `verbosity=vvv` are replaced by CLI options `--for-real`, `--dry-run` and `--verbosity=vvv`. Use `sake tasks:check-class-names --for-real` instead of `sake dev/tasks/check-class-names for-real=1`. Scripts and cron jobs must be updated. The `/dev/tasks/check-class-names?for-real=1` URL form is still shown in the docblock, but it is (unconfirmed) whether it works on Silverstripe 6.
- The `other_fields_to_check` config now uses `ElementalArea::class`. The key string is the same, so behaviour is unchanged.

### Composer

- `silverstripe/framework` constraint is raised from `^5.0` to `^6.0`. The module can no longer be installed on Silverstripe 5. Stay on branch `5` for SS5 sites.
- The task also depends on `silverstripe/cms` and `symfony/console` classes. It imports `SilverStripe\CMS\Model\SiteTree`, `SiteTreeLink` and `Page`, but these are not declared in `composer.json` (unchanged from before).
