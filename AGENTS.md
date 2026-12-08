# MageSuite_MaintenancePage

## Overview

- Module: `MageSuite_MaintenancePage`
- Namespace: `MageSuite\MaintenancePage`
- Package: `creativestyle/magesuite-maintenance-page`
- GitLab repo: `magesuite/maintenance-page`
- Project: reusable MageSuite module
- Depends on:
  - `Magento_Theme`: `\Magento\Theme\Model\Theme\ThemeProvider` and the registered theme list
  - theme-creativeshop (not declared): ships the `src/errors/` folder (`local.xml` with skin `creativeshop` and the `creativeshop/*.phtml` error/503 templates) that this module deploys

## Summary

Deploys the custom error and maintenance (503) pages shipped by frontend themes into `pub/errors/` on every `setup:upgrade`, so the styled maintenance page is in place on every server node without a manual copy. It walks all registered frontend themes from the root to the most derived one, so a child theme's `errors/` files override its parent's. There is no admin config and no custom maintenance-mode switch; enabling maintenance still uses Magento's standard `maintenance:enable` flag file.

## Features

### 1. Error pages deployment on setup:upgrade (MGS-4581, KRG-3326, CAP-300)

- Why: the maintenance page must look the same as the server error page and be present on every node after a deploy
- Entry: `Setup/RecurringData.php` (convention-located recurring data script) calls `Service/ErrorPagesDeployer.php::execute()`
- Logic:
  - sets area `frontend` when the config scope is still `primary` (as during `setup:upgrade`)
  - takes every theme from `\Magento\Framework\View\Design\Theme\ListInterface` whose key does not contain `adminhtml`, sorted by inheritance depth ascending, so children are copied after (and over) their parents (CAP-300)
  - for each theme with an `errors/` folder in its theme files path: copies `errors/local.xml` to `pub/errors/local.xml`, then copies the whole `errors/` tree recursively into `pub/errors/`
- Gotchas:
  - files are only added or overwritten, never removed: a file dropped from a theme stays in `pub/errors/` until deleted by hand
  - the copy of `local.xml` happens twice (once explicitly, once in the recursive copy); harmless
  - with several unrelated frontend themes on the same depth, the last one in list order wins for files they share (e.g. `local.xml`); `pub/errors/` is global, not per website
  - runs on every `setup:upgrade`, also when nothing in the themes changed

## Known inaccuracies

- MGS-4581 asked for a database-driven maintenance mode for multi-node setups; the module only deploys error page files and does not change how maintenance mode is detected
- `etc/module.xml` sequences `Magento_Sales`, but no class uses it

## Tests

- `Test/Integration/Service/ErrorPagesDeployerTest.php`: files from a theme's `errors/` folder (incl. nested dirs) land in `pub/errors/`
- The fixture copies its files into `vendor/magento/theme-frontend-luma/errors` and the rollback deletes that folder plus the copied files in `pub/errors/`
- Uses docblock annotations (`@magentoDataFixture`), not PHP 8 attributes
- `vendor/bin/phing tests:integration -Dfolder=vendor/creativestyle/magesuite-maintenance-page/Test/Integration/` (run as in `mgs-cli`)
- Not covered: override order between parent and child themes
