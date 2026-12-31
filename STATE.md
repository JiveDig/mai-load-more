# State
Updated: 2026-12-31 by Claude (Opus 5.6)

## Now

0.4.6 is released. It adds the shared PHP guard (`php-guard.php`), which turns the plugin off with a notice on PHP older than 8.2.

- @wordpress/scripts 38. The rebuilt `build/` is identical to the one from 37.
- PHPStan at level 5 with a baseline (mostly Mai Engine functions PHPStan cannot see).

## Next

Nothing planned.

## Blocked / waiting on

- 15 dev-only npm advisories come in through @wordpress/scripts 38.0.1. `npm audit fix` cannot clear them without `--force`. `npm audit --omit=dev` is clean.

## Verify

- `composer install && composer stan` reports no errors.
- No automated tests. By hand on a Mai Engine site: a Mai Post Grid with the `mai-grid-load-more` class shows a Load More button, and clicking it appends the next page (12 to 24 entries with defaults and 24 posts).

## Gotchas

- The plugin has no blocks. It hooks Mai Engine grids and archives; archives opt in with the `mai_load_more_archive_should_run` filter.
- `npm run build` is the production build. Never commit the output of `npm start`.
- A dev `composer install` writes dev packages into `vendor/composer/installed.json`. Run `composer install --no-dev && composer dump-autoload --no-dev` before committing vendor.
