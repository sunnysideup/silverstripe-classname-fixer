# Changelog

## [Unreleased] — from start to 7c75059 (2026-11-29)

### Added
- Initial release of the Class Name Fixer build task (`check-class-names`). It scans every DataObject table, including its `_Live` and `_Versions` variants, for `ClassName` values that no longer match an existing class and repairs them in bulk.
- Broken values are resolved by matching the short class name, then the table name, then a table-name suffix. Legacy underscore-style names (e.g. `Some_Old_Class`) are also matched to their modern equivalent (`SomeOldClass`). Ambiguous matches are never guessed.
- If no match is found, a `ClassName` column falls back to the best-guess class for that table (`Page` for page types). Other class-reference columns are set to NULL instead, because guessing there is unsafe.
- A follow-up sweep covers every text column with "class" in its name, such as `OwnerClassName` and `ParentClass`. It re-applies the renames it was confident about earlier, so bare legacy values like `Member` are fixed everywhere. It also reports suspicious values it could not fix automatically, plus "manual check" candidates.
- The set of extra columns checked per class is configurable through `other_fields_to_check`. By default it covers `ElementalArea.OwnerClassName` and `SiteTreeLink.ParentClass`.
- Safe by default: the task is a dry run unless `for-real=1` is passed. `dry-run=1` always wins. `verbosity` can be set to `v`, `vv` or `vvv` for more detail.
- Reports timing per table and lists the slowest tables at the end. It also warns when a class appears to use a full-class-name table, and recommends setting `$table_name` explicitly.
- Optionally widens `ClassName` columns to `VARCHAR(255)` on real runs, so that long class names fit.
- Module scaffolding from the Silverstripe module template: CI workflows, issue and PR templates, coding standards and static analysis config, contributing guide, licence, README and a short quick-start doc.

### Changed
- Updated to work with Silverstripe 5 (`silverstripe/framework ^5.0`). The task was reworked in later commits for Symfony Console-style integration and now reads options from the request more carefully.

### Fixed
- Several clean-up passes after the initial commit. The final change makes the task handle a missing request safely.

### Dependencies
- Added: `silverstripe/framework` `^5.0` (the only requirement).

### ⚠️ Review carefully
- **Data-modifying task:** on a real run it issues bulk `UPDATE` statements on class-name columns across many tables, including versioned tables. Back up the database and run a dry run first.
- **Schema change:** on real runs, `ClassName` columns are altered to `VARCHAR(255)`. Errors from this are silently ignored.
- **Data loss:** unresolvable values in non-`ClassName` columns are set to NULL. Unresolvable `ClassName` values are replaced with a best-guess class, which may be wrong.
- **Docs mismatch:** the quick-start doc uses `--dryrun`, `--forreal` and a doubled `sake sake`, but the task actually reads `dry-run` and `for-real`. Following the docs could give unexpected results.
- **Database support:** the task uses MySQL-specific queries (`SHOW TABLES`, `SHOW COLUMNS`, `MODIFY`), so it won't work on other databases.
- **Branding:** `composer.json` requires only Silverstripe 5, so check compatibility before using it on Silverstripe 6.
