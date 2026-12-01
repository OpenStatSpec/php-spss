# Changelog

## 3.2.1 (2026-12-01)

- Fixed the weight variable index written by `Writer` for typed datasets. SPSS expects the 1-based 8-byte slot of the weight variable, but the writer used `VariableMetadata::$dictionaryIndex` or the logical position, so a weight placed after a string wider than 8 bytes pointed at the wrong slot and was lost on reading. The writer now counts slots from the written dictionary and no longer reads `dictionaryIndex` for this.
- No runtime API changes.

## 3.2.0 (2026-11-09)

- Restored PHP 8.3 support. The minimum had been raised to 8.4.1 with the v3 tooling update, but the library only used three PHP 8.4 constructs (`new` without parentheses in two places and `array_all()`); these are replaced with PHP 8.3 equivalents without behaviour changes.
- CI adds a PHP 8.3 lowest-dependency job that runs syntax checks and the full test suite with PHPUnit 12.5. Development tooling, static analysis and coverage/mutation gates stay on PHP 8.4+ with PHPUnit 13.
- No runtime API or SAV/ZSAV format changes.

## 3.1.2 (2026-11-09)

- Fixed the very long string record (type 7, subtype 14): every `NAME=WIDTH` entry, including the last one, now ends with NUL + tab as SPSS and PSPP write it. IBM SPSS Statistics previously ignored the record and showed each 252-byte segment of a string wider than 255 bytes as a separate variable (`NAME_A`, `NAME_B`, ...).
- Updated development tooling: PHPUnit 13.4.6, PHP-CS-Fixer 3.95.29, Infection 0.35.10, Rector 2.8.4 and PHPStan 2.3.5, and resolved the `symfony/filesystem` advisory in the development lock file.
- No runtime API changes.

## 3.0.4 (2026-09-07)

- Updated development tooling: PHPUnit 13.3.1, PHP-CS-Fixer 3.95.22, Infection 0.35.2, Rector 2.6.3, and PHPStan 2.2.9.
- Removed a deprecated PHPUnit option from the branch-coverage runner so the release gate remains compatible with PHPUnit 13.3 and the lowest supported dependencies.
- No runtime API or SAV/ZSAV format changes.

## 3.0.3 (2026-08-03)

- Removed legacy package replacement metadata and remaining legacy project references from the active distribution.

## 3.0.2 (2026-07-31)

- Moved active maintenance to the independent `OpenStatSpec/php-spss` repository.
- Published the codec as `openstatspec/spss-sav`, while keeping the stable `SPSS\` PHP namespace.
- Preserved the original author attribution during the repository migration.

## 3.0.1 (2026-07-31)

- Made fixed-width strings byte-safe in the target file encoding, with complete-character truncation, correct declared lengths, and space padding for variable and value labels.
- Corrected bytecode compression for integer-valued floats, signed zero, fractional compression biases, and non-UTF-8 string payloads in SAV and ZSAV files.
- Added the explicit, strict `Utils::parseSpssDateTime()` helper for supported SPSS DATE, TIME, and DATETIME text forms; numeric cells are never converted implicitly.
- Added focused regression and mutation coverage for buffer boundaries, target encodings, long-string metadata, compressed opcodes, and date/time validation.

## 3.0.0 (2026-07-26)

- Raised the minimum PHP version to 8.4.1.
- Upgraded the test suite from PHPUnit 7 to PHPUnit 13.
- Added PHPStan 2 level 6 analysis with strict and PHPUnit-specific rules.
- Added PHP-CS-Fixer 3, Rector 2, parallel syntax linting, Composer validation, and dependency vulnerability auditing.
- Replaced Travis CI with a GitHub Actions PHP 8.4/8.5 and lowest-dependency matrix.
- Added a versioned pre-push hook that runs the complete QA suite locally.
- Added weekly Dependabot updates for Composer and GitHub Actions.
- Modernized the codebase for PHP 8.4 and removed PHP 8.5 deprecations.
- Added an immutable typed Dataset API that preserves supported file, variable, value-label, missing-value, set, and attribute metadata.
- Added complete SAV and zlib-compressed ZSAV semantic round trips, including UTF-8 very-long strings and display metadata.
- Added bidirectional R/haven SAV and ZSAV interoperability tests.
- Added malformed-input fuzzing and bounded memory/resource regression tests.
- Added line, branch, and Infection mutation gates to CI and the versioned pre-push hook.

## 2.2.2

2021-01

* Compatibility: is_countable (PHP 7 >= 7.3.0, PHP 8) (upstream PR #58)

## 2.2.1

2020-12

* Fix date writer (upstream PR #55)

## 2.2.0

2020-06

+ Fixed bugs
+ Improved tests
+ Code refactored
+ Added linters

## 2.1.*

2018-10

+ Full code refactory
+ Fixes many bugs
+ Updates Testing/developer environment (phpunit 7+)
+ Examples added
+ Tests added
