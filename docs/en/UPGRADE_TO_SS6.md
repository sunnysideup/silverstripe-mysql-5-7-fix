# Upgrade to Silverstripe CMS 6

## Requirements

⚠️ BREAKING CHANGE: Silverstripe 4 and 5 are no longer supported.

- `composer.json`: `silverstripe/framework` changed from `^4.0 || ^5.0` to `^6.0`.
- Projects on SS4/SS5 must stay on the previous module release, or upgrade to SS6 first.

🚨 **CRITICAL REVIEW REQUIRED: No source code (including `_config.php`) was changed. The only change is the version constraint. The accompanying review (`docs/en/FINAL_REVIEW.md`) reports no incompatibilities, but it is a manual read-through, not a test run. Run your own test suite and a `dev/build` against SS6 with MySQL before relying on this module.**

🚨 **RISKY: This module is a MySQL 5.7 workaround. Confirm it is still needed on SS6 and on your MySQL/MariaDB version. SS6 may handle the underlying issue itself, which could make the module redundant or conflicting.**

## Other changes

- `.gitignore`: added `.agents/`. No impact on consumers.
