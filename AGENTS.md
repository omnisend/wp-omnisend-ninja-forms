# AGENTS.md

Guidance for coding agents working in this repository.

## Project Overview

WordPress add-on plugin integrating Ninja Forms with Omnisend via the core Omnisend plugin's `Omnisend\SDK\V1` PHP SDK.

## Repository Layout

- `omnisend-for-ninja-forms/`: Distributable WordPress plugin directory
  - `class-omnisend-ninjaformsaddon-bootstrap.php`: Plugin header and bootstrap
  - `includes/Actions/`: Ninja Forms submission action handlers
  - `includes/Builder/`, `includes/Factory/`, `includes/Mapper/`: Payload construction and mapping
  - `includes/Provider/`, `includes/Service/`, `includes/Validator/`: Data providers, services, and validation
  - `css/`, `js/snippet.js`, `images/`: Frontend and admin assets
  - `readme.txt`: WordPress.org plugin readme and changelog
- `.wordpress-org/`: WordPress.org directory assets
- `phpcs.xml`: PHPCS ruleset based on WordPress Coding Standards

## Commands

Run from the repository root:

- Install dev dependencies: `composer install`
- Lint PHP: `./vendor/bin/phpcs -s omnisend-for-ninja-forms`
- Auto-fix PHP style: `./vendor/bin/phpcbf omnisend-for-ninja-forms`
- Validate Composer files: `composer validate --strict`

## Conventions and Gotchas

- Maintain PHP 7.4+ and WordPress 4.7+ compatibility.
- `./lint.sh` runs `composer update`, which can modify `composer.lock`. Prefer running `./vendor/bin/phpcs` directly after `composer install`, or revert unintended `composer.lock` changes.
- Always guard calls to the core Omnisend plugin (`Omnisend\SDK\V1\Omnisend`) and Ninja Forms so the site does not fatal if either dependency is inactive or disconnected.
- Follow WordPress security practices: sanitize inputs, escape outputs, verify nonces and capabilities.
- Keep changes focused and minimal. Never commit secrets or credentials.
