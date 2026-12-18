# Getting Started

Use Laravel Decimal when decimal inputs and results must retain their exact digits. Supply integers or decimal strings and keep values as Decimal objects or strings through calculations, persistence, and serialization.

## Requirements

- PHP `^8.2`, which accepts PHP 8.2 and later PHP 8.x releases.
- The PHP BCMath extension (`ext-bcmath`).
- Illuminate Contracts and Database 11, 12, or 13. In a Laravel application these match the framework major. Each Laravel major has its own PHP requirements. The [compatibility matrix](https://github.com/oriolsegura/laravel-decimal/wiki/Development-and-Contribution#compatibility-matrix) lists the combinations tested by this repository.

## Installation

```bash
composer require oriolsegura/laravel-decimal
```

In a standalone Composer project, load `vendor/autoload.php` before using the package. Laravel already loads the Composer autoloader.

## Quick start

```php
use OriolSegura\Decimal\Decimal;

$amount = Decimal::from('19.99');
$total = $amount->times(2)->plus('0.02');

echo $total->toString(); // '40'
echo $amount->toString(); // '19.99'
```

Decimal is immutable. Assign each result you plan to use. The canonical string omits redundant zeros, so the exact result above serializes as `40`.

Continue with [Working with Decimals](https://github.com/oriolsegura/laravel-decimal/wiki/Working-with-Decimals) or [Laravel Integration](https://github.com/oriolsegura/laravel-decimal/wiki/Laravel-Integration). Upgrading an existing app? See [Migration Guides](https://github.com/oriolsegura/laravel-decimal/wiki/Migration-Guides).
