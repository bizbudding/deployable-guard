# State
Updated: 2026-12-08 by Claude (Opus 5.5)

## Now

2026-12-08: `templates/phpstan.yml` added on `develop` for the fleet PHPStan rollout (plan `~/Plugins/.agents/2026-12-07-fleet-current-plan.md`, M5). `main` gets it once Mike approves the merge. `templates/release.yml` landed on `main` first; `develop` was fast-forwarded to it.

v1.2.0 is released (2026-10-16, `7eaebbc`, tags `v1.2.0` and `v1` pushed). The managed pre-commit runs a machine's own pre-commit first, and a new managed commit-msg hook runs its commit-msg, when `git config deployable-guard.extraHooks` names a folder of them. On Mike's Mac it points at the mai-sites-ops hooks, which refuse client and server names. Unset or missing, nothing extra runs.

## Next

1. Rollout done 2026-10-16: every `mai-*` plugin with the guard is on v1.2.0 and pushed to `develop`, plus mai-favorites and mai-arena-disqus, which got it new. Not on it: mai-content-areas (pre-release, builds from local path repos), mai-sellers-json (being archived), mai-user-post (unfinished).

## Blocked / waiting on

Nothing.

## Verify

```sh
composer install && vendor/bin/phpunit
```

Expect 20 tests passing.

## Gotchas

- `~/LocalPackages/deployable-guard` is an older clone, two commits behind. Work here, in `~/Plugins/deployable-guard`.
- A library is recognised from the committed `installed.json` by requiring the loader, so `check` works in CI, where untracked files do not exist.
- `installed.php` changes two lines on every `composer install` or `update` (the plugin's own git commit). `composer dump-autoload` does not touch it.
