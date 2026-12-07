# Path Composer Plugin

[![CI](https://github.com/ping-localhost/path-composer-plugin-lib/actions/workflows/main.yaml/badge.svg)](https://github.com/ping-localhost/path-composer-plugin-lib/actions/workflows/main.yaml)
[![PHP](https://img.shields.io/badge/PHP-8.4%2B-777BB4?logo=php&logoColor=white)](https://www.php.net/supported-versions.php)
[![License](https://img.shields.io/github/license/ping-localhost/path-composer-plugin-lib)](LICENSE)

A Composer plugin that exposes the absolute project root and Composer vendor
directory as PHP constants.

## About this fork

This repository is a maintained fork of
[Hostnet's original path-composer-plugin-lib](https://github.com/hostnet/path-composer-plugin-lib).
The original package was published by Hostnet; this fork is maintained under
the `ping-localhost` namespace to keep the package and its dependencies current.

## Why use this?

Packages sometimes need paths relative to the application that installed them.
Deriving those paths from a package's own location is fragile: dependencies can
be nested differently, and Composer's `vendor-dir` can be customized.

This plugin writes a `Path` class during Composer's autoload dump, using the
configured vendor directory and the install-time working directory. Consumers
can then read those paths directly instead of recalculating them at runtime.

## Installation

Install with Composer:

```sh
composer require ping-localhost/path-composer-plugin-lib
```

Composer 2.2 and later require plugins to be explicitly allowed. If Composer
does not prompt to allow this plugin, add it to your project's
`config.allow-plugins`:

```json
{
    "config": {
        "allow-plugins": {
            "ping-localhost/path-composer-plugin-lib": true
        }
    }
}
```

## Usage

```php
<?php

namespace MyVendor\MyApp;

use PingLocalhost\Component\Path\Path;

$vendorDir = Path::VENDOR_DIR;
$projectRoot = Path::BASE_DIR;
```

`VENDOR_DIR` reflects Composer's configured `vendor-dir`. `BASE_DIR` is the
working directory from which Composer generated the autoloader.

## PHP support

We support PHP branches in
[active support](https://www.php.net/supported-versions.php), so the runtimes
we target continue to receive regular bug and security fixes.

The minimum PHP version is 8.4. CI tests PHP 8.4, 8.5, and 8.6.

## License

MIT
