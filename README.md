# Class Name Fixer for Silverstripe

[![Build Status](https://travis-ci.org/sunnysideup/silverstripe-classname-fixer.svg?branch=master)](https://travis-ci.org/sunnysideup/silverstripe-classname-fixer)
[![Scrutinizer Code Quality](https://scrutinizer-ci.com/g/sunnysideup/silverstripe-classname-fixer/badges/quality-score.png?b=master)](https://scrutinizer-ci.com/g/sunnysideup/silverstripe-classname-fixer/?branch=master)
[![codecov.io](https://codecov.io/github/sunnysideup/silverstripe-classname-fixer/coverage.svg?branch=master)](https://codecov.io/github/sunnysideup/silverstripe-classname-fixer?branch=master)

[![Latest Stable Version](https://poser.pugx.org/sunnysideup/classname-fixer/version)](https://packagist.org/packages/sunnysideup/classname-fixer)
[![License](https://poser.pugx.org/sunnysideup/classname-fixer/license)](https://packagist.org/packages/sunnysideup/classname-fixer)
[![Monthly Downloads](https://poser.pugx.org/sunnysideup/classname-fixer/d/monthly)](https://packagist.org/packages/sunnysideup/classname-fixer)

## TL;DR

Run (dry run is the default):

```shell
vendor/bin/sake tasks:check-class-names
```

To apply the changes, run:

```shell
vendor/bin/sake tasks:check-class-names --for-real
```

## Requirements

See [composer.json](composer.json) for details.

### Suggested modules

See [composer.json](composer.json) for details.

## Installation

```shell
composer require sunnysideup/classname-fixer
```

### Configuration

In the `_config` folder you will find the `classname-fixer.yml.example`
file that shows options for the configuration of this module.

We recommend that you:

1. copy these `classname-fixer.yml.example` files into your
   `app/_config` folder (where available - otherwise search for `private static $` in the module to see what can be configured)
2. remove the .example extension,
3. delete the lines you do not care about, and
4. adjust the configurations that you would like to use.

## Contributing

We welcome any contributions.
See [CONTRIBUTING.md](CONTRIBUTING.md) for more details.

## Paid assistance

You can pay us to create an improved / adapted version of this module for your own projects.
Please contact us if you like to find out more: [www.sunnysideup.co.nz](https://www.sunnysideup.co.nz).
For example, we can write tests for this module.

## Author

Sunny Side Up Ltd.

## Looking for Silverstripe Modules?

To find other modules, please visit [ssmods.com](https://ssmods.com/).
