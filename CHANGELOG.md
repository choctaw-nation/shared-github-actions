# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [2.0.2] - 2026-12-16

### Changed

- Updated WP Engine deploy to v4 (`wpengine/github-action-wpe-site-deploy@9192d288134986f65e5b13c49d41fdaf7f30e56d # v4.0.0`)

## [2.0.1] - 2026-12-14

### Fixed

- Typescript checks only runs when TS is present

## [2.0.0] - 2026-12-14

### Added

- Reusable Node.js, PHP, and Playwright composite actions to centralize runtime configuration, dependency installation, and caching.
- Dependabot configuration for GitHub Actions and npm dependencies, with a seven-day update cooldown.
- Local workflow validation using actionlint, ShellCheck, and zizmor.
- Automated workflow linting and security auditing through GitHub Actions.
- ShellCheck validation of inline shell scripts within composite actions.
- Lockfile-managed npm installation for reproducible CI environments.
- Configurable PHP version matrix with opt-in forward compatibility testing.
- MySQL service health checks for PHPUnit tests.
- Deployment concurrency controls grouped by destination.
- Optional base commit SHA for manual repository validation.

### Changed

- Standardized shared JavaScript tooling on Node.js 26 and npm 12.
- Standardized PHPCS and PHPUnit testing on PHP 8.4, with optional PHP 8.5 compatibility testing.
- Updated validation, testing, and deployment workflows to use shared composite actions.
- Adopted GitHub's self-repository (`$/`) syntax for shared action and workflow references.
- Replaced mutable branch references with commit SHA comparisons for changed-file detection.
- Replaced third-party GitHub release publishing with the native GitHub CLI.
- Standardized PHPUnit coverage generation on the baseline PHP version.
- Replaced Playwright's `node_modules` cache with npm dependency caching.
- Standardized the PHPUnit database service on MySQL 8.4 LTS.
- Improved build artifact handling and validation across deployment workflows.

### Deprecated

- `lint-if-changed.yml` in favor of `validate.yml`. Existing consumers remain supported during the migration period, with deprecation warnings emitted during workflow execution.

### Removed

- Redundant npm dependency installation steps in repository validation.
- Playwright browser binary caching.
- Manual Composer installation from the PHPUnit workflow.
- Authenticated Git fetch operations used for changed-file detection.
- Redundant test failure propagation and coverage directory copying steps.

### Fixed

- Unquoted shell variables that could cause unintended word splitting and globbing.
- Incorrect handling of Git failures during changed-file detection.
- Changed-file detection for fork-based pull requests and unusual filenames.
- Validation and linting behavior when running outside a pull request.
- Composer dependency installation occurring before the target PHP version was configured.
- Playwright system dependencies being skipped when cached browser binaries were restored.
- Release tag validation to prevent publishing artifacts against an unrelated commit.
- Missing comparison commit handling during development and release validation.

### Security

- Pinned external GitHub Actions dependencies to full commit SHAs.
- Pinned the MySQL service image to an immutable SHA-256 digest.
- Restricted workflow permissions according to the principle of least privilege.
- Scoped repository write permissions to release and coverage publishing jobs.
- Disabled persistent Git credentials during checkout.
- Eliminated unsafe expression interpolation in shell scripts, except for explicitly supported trusted legacy commands.
- Restricted Playwright authentication secrets to the test execution step.
- Disabled npm lifecycle scripts during installation of the shared npm runtime.
- Verified actionlint executable integrity using SHA-256 checksums.
- Prohibited direct GitHub expression interpolation in composite action shell scripts.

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
