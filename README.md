# Divengine PHP Matrix

[![Latest Stable Version](https://poser.pugx.org/divengine/matrix/v)](https://packagist.org/packages/divengine/matrix) [![Total Downloads](https://poser.pugx.org/divengine/matrix/downloads)](https://packagist.org/packages/divengine/matrix) [![Latest Unstable Version](https://poser.pugx.org/divengine/matrix/v/unstable)](https://packagist.org/packages/divengine/matrix) [![License](https://poser.pugx.org/divengine/matrix/license)](https://packagist.org/packages/divengine/matrix) [![PHP Version Require](https://poser.pugx.org/divengine/matrix/require/php)](https://packagist.org/packages/divengine/matrix)

[![Latest Stable Version](https://poser.pugx.org/divengine/matrix/v)](https://packagist.org/packages/divengine/matrix)
[![Total Downloads](https://poser.pugx.org/divengine/matrix/downloads)](https://packagist.org/packages/divengine/matrix)
[![Latest Unstable Version](https://poser.pugx.org/divengine/div/v/unstable)](https://packagist.org/packages/divengine/matrix)
[![License](https://poser.pugx.org/divengine/matrix/license)](https://packagist.org/packages/divengine/matrix)
[![PHP Version Require](https://poser.pugx.org/divengine/matrix/require/php)](https://packagist.org/packages/divengine/matrix)

This dynamic matrix manipulation class in PHP goes beyond conventional operations, offering dynamic calculations and diverse output formats for versatile applications.

It introduces a layer of dynamic logic where cells execute functions, allowing for flexible backend logic. The true power lies in crafting robust backend logic, akin to spreadsheet functionalities tailored for web development. Automatic recalculation is notable, but its strength lies in facilitating complex business logic.

Consider it as a tool for architecting backend logic using a spreadsheet-like paradigm. Dynamic calculations create interconnected matrices, triggering logical events across cells and matrices seamlessly.

The library empowers developers to create responsive systems, adapting to user interactions. Exporting data in various formats, including XML and JSON, extends its utility in web development.

A cell's ability to execute dynamic logic is a game-changer, allowing intricate and adaptable behavior defined by a function. Activating or deactivating cells opens possibilities to tailor business logic on-the-fly.

In essence, Divengine PHP Matrix not only facilitates dynamic recalculations but empowers adaptive backend logic. Its fluid response, driven by cell activation and deactivation, showcases potential in crafting dynamic applications.

The library seamlessly integrates with other divengine/* projects (div, ways, nodes, ajaxmap & orm), forming a comprehensive and non-obtrusive toolkit for PHP developers, enhancing dynamic backend capabilities.

## Requirements

- PHP 8.0 or higher

## Installation

```shell
composer require divengine/matrix
```

## Documentation 

https://divengine.org/

## Examples

See "examples" folder.

## Development

Pull requests to `main` run the unit tests (PHPUnit) and PHPStan in GitHub Actions; both must pass to merge.

```bash
composer install
vendor/bin/phpunit
vendor/bin/phpstan analyse -c phpstan.neon
```

## Releases

A release is a pull request that sets the new `version` in `composer.json` (and `matrix::$version`) and adds its release note, `releases/v<version>.md`. When it is merged into `main`, GitHub Actions publishes the GitHub release `v<version>` with that note and the source archive. See [releases](releases/README.md).
