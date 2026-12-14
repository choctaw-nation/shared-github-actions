# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added

- Reusable Node.js and PHP composite actions to centralize runtime configuration, dependency installation, and caching.
- Dependabot configuration for GitHub Actions and npm dependencies, with a seven-day update cooldown.
- Local workflow validation using actionlint, ShellCheck, and zizmor.
- Lockfile-managed npm installation for reproducible CI environments.

### Changed

- Standardized JavaScript workflows on Node.js 26 and npm 12.
- Updated PHP coding standards and repository validation workflows to use shared composite actions.
- Pinned checkout and shared setup action dependencies to full commit SHAs.
- Adopted GitHub's self-repository (`$/`) syntax for shared action and workflow references.
- Consolidated PHPCS branch fetching into a single Git operation.

### Fixed

- Unquoted shell variables that could cause unintended word splitting and globbing.
- PHPCS script injection vulnerabilities caused by direct expression interpolation.
- PHPCS Git error handling to prevent silently skipped validation.

### Security

- Restricted PHPCS workflow permissions to read-only repository access.
- Disabled persistent Git credentials in PHPCS and repository validation workflows.
- Scoped PHPCS Git authentication to the change detection step.
- Disabled npm lifecycle scripts during installation of the shared npm runtime.

## [1.8.0] - 2026-04-10

- Added: `phpcs` includes a custom path for running composer installs from places _other_ than the root (/public) folder
- Updated: `phpcs` uses default branches

## [1.7.2] - 2026-04-09

- Fixed: Updated composer install path to theme dir for proper deployment to WP Engine

## [1.7.1] - 2026-04-08

- Fixed: Passed additional flags to default "deploy" to WP Engine sites (per [action readme](https://github.com/wpengine/github-action-wpe-site-deploy/tree/main/?tab=readme-ov-file))

## [1.7.0] - 2026-04-06

- Added: `with_autoload` flag now supported on theme deploys to WP Engine
- Added: `node_version` flag now supported on node actions
- Added: `php_version` input now supported

## [1.6.0] - 2026-03-31

- Updated: Node uses `lts/*`

## [1.5.0] - 2026-03-11

- Added: Better logic to try to use built assets instead of re-building assets every time
- Added: PHPUnit tests workflow
- Added: deploy-release (for plugins) now supports autoloading.
- Updated: Actions use latest versions (`@main` or `@master`)

## [1.4.1] - 2026-02-11

- Reset `deploy` to use `ubuntu-latest` for cheaper actions (un-does 1.1.2 change)

## [1.4.0] - 2025-12-11

- Added: New optional flag for `phpcs` arg to pass PHP value (default "latest")
- Fixed: potential bug in phpcs yml file (removed trailing `'`).

## [1.3.0] - 2025-10-20

- Added: New, optional "Flags" argument to pass rsync flags to [`wpe-site-deploy` action](https://github.com/wpengine/github-action-wpe-site-deploy)
- Tweak: Focus `wpe deploy` action to the theme folder **only**

## [1.2.0] - 2025-08-27

- Added: New "lint-if-changed" shared action to lint style/js files!
- Updated: "Checkout" action bumped to v5
- Updated: PHPCS code checks only run if `composer.json` file exists and PHP files were changed
- Updated: Swapped `composer_json_check` from Github Env to step OUTPUTS for uniformity with `check-php-files`

## [1.1.3] - 2025-08-08

- Add check if composer.json file exists to PHPCS

## [1.1.2] - 2025-08-08

- Add a cache-busting mechanism for npm deps.
- Force `npm ci` to run on macos-latest for highest compatibility with current dev systems.

## [1.1.1]

- Update Deploy to Github Release to trim whitespace from the Version variable.

## [1.1.0]

- Add "Deploy to Github Release" for plugins
- Add caching for npm dependencies!

## [1.0.0]

- Init actions!
