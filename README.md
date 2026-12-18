# Omnisend for Ninja Forms Add-On

WordPress add-on plugin that connects Ninja Forms submissions to [Omnisend](https://www.omnisend.com/) so form contacts can be synced for email and SMS marketing.

WordPress.org plugin: https://wordpress.org/plugins/omnisend-for-ninja-forms-add-on/

## Requirements

- WordPress 4.7 or later
- PHP 7.4 or later
- [Ninja Forms](https://wordpress.org/plugins/ninja-forms/)
- [Omnisend](https://wordpress.org/plugins/omnisend/) plugin (installed, active, and connected)

## Repository Structure

- `omnisend-for-ninja-forms/`: Distributable plugin source
  - `class-omnisend-ninjaformsaddon-bootstrap.php`: Plugin bootstrap entrypoint
  - `includes/`: Ninja Forms actions, builders, factories, mappers, providers, services, and validators
  - `css/`, `js/`, `images/`: Frontend and admin assets
  - `readme.txt`: WordPress.org plugin readme and changelog
- `.wordpress-org/`: WordPress.org directory assets

## Development

### PHP Linting

PHP code follows [WordPress Coding Standards](https://github.com/WordPress/WordPress-Coding-Standards) configured in `phpcs.xml`.

```shell
composer install
./vendor/bin/phpcs -s omnisend-for-ninja-forms
```

To auto-fix coding standard issues:

```shell
./vendor/bin/phpcbf omnisend-for-ninja-forms
```

You can also run `./lint.sh check` or `./lint.sh fix`.

## License

GPLv3 or later. See `omnisend-for-ninja-forms/readme.txt` for details.
