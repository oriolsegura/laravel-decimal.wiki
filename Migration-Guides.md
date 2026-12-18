# Migration Guides

## Upgrade from v0.12.0 to v1.0.0

Apply the changes that match your application's input and rounding policies.

### Zero and sign predicates

In v0.12.0, both `isPositive()` and `isNegative()` included zero. In v1.0.0, both use strict comparisons. Replace inclusive checks with `isNonNegative()` or `isNonPositive()`. If you already used the strict predicates, replace `isStrictlyPositive()` with `isPositive()` and `isStrictlyNegative()` with `isNegative()`.

```php
use OriolSegura\Decimal\Decimal;

$zero = Decimal::zero();
// v0.12.0: $zero->isPositive() and $zero->isNegative() both returned true.
var_export($zero->isPositive()); // false
var_export($zero->isNegative()); // false
var_export($zero->isNonNegative()); // true
var_export($zero->isNonPositive()); // true
```

`isPositiveOrZero()` and `isNegativeOrZero()` are aliases for the new inclusive predicates.

### Nullable construction

In v0.12.0, `Decimal::from(null)` emitted a deprecation and returned zero. In v1.0.0 it raises `TypeError`. Use `parse()` when null means zero. If `null` means missing in your domain, check it before constructing a `Decimal`. Nullable Eloquent casts continue to preserve `null`.

```php
use OriolSegura\Decimal\Decimal;

$value = null;
// v0.12.0: Decimal::from($value) returned zero with a deprecation.
echo Decimal::parse($value)->toString(); // '0'
$optional = $value === null ? null : Decimal::from($value);
```

### Lossless integer conversion

In v0.12.0, `toInt()` used PHP's integer cast. It could truncate a fractional value or return an inexact result for a value outside the integer range. v1.0.0 raises `FractionalValueException` for fractional values and `IntegerOverflowException` for whole values outside the native range.

```php
use OriolSegura\Decimal\Decimal;

$value = Decimal::from('3.9');
// v0.12.0: $value->toInt() returned 3.
// v1.0.0: $value->toInt() throws FractionalValueException.
echo $value->truncate()->toInt(); // 3

$large = Decimal::from((string) PHP_INT_MAX . '0');
// v0.12.0: $large->toInt() used PHP's native cast.
// v1.0.0: $large->toInt() throws IntegerOverflowException.
$exact = $large->toString();
```

### Automatic division precision

v0.12.0 rounded automatic division at the larger of the operands' scales and the division scale constant. v1.0.0 computes terminating results exactly and adjusts the scale of repeating results to preserve significant digits. A small quotient can gain digits or become nonzero. This also applies to the reciprocal methods and to `/` in `Decimal::resolve()`.

```php
use OriolSegura\Decimal\Decimal;
use const OriolSegura\DIV_SCALE;

$dividend = Decimal::from(1);
$divisor = Decimal::from('10000000000000');

// v0.12.0: $dividend->dividedBy($divisor) returned '0' with the default constant.
echo $dividend->dividedBy($divisor)->toString(); // '0.0000000000001'

$legacyScale = max($dividend->getScale(), $divisor->getScale(), DIV_SCALE);
echo $dividend->dividedBy($divisor, scale: $legacyScale)->toString(); // '0'
```

For calculations that must use the previous scale, call `dividedBy()` or `inverse()` with the explicit scale. Expression division uses automatic precision, so move that step out of an expression when it needs an explicit scale.

### Expression validation

v0.12.0 removed spaces before tokenization and could accept adjacent values. For example, `Decimal::resolve('1 2')` returned `12`. v1.0.0 throws `InvalidExpressionException` for that input. Validate expression generators and make the intended operation explicit.

```php
use OriolSegura\Decimal\Decimal;

// v0.12.0: Decimal::resolve('1 2') silently concatenated the digits.
// v1.0.0: write a single literal for twelve or an operator between operands.
echo Decimal::resolve('12')->toString(); // '12'
echo Decimal::resolve('1 + 2')->toString(); // '3'
```

Use explicit multiplication for adjacent groups or a coefficient followed by a group. Use `0 - (...)` for a negated group. For new input, scientific literals such as `1e-3` are supported in both factories and expressions. [Expressions and Collections](https://github.com/oriolsegura/laravel-decimal/wiki/Expressions-and-Collections)

### Deprecated aliases

The old calls still work in v1.0.0. Update them when touching affected code.

| Before | After |
|---|---|
| `$value->isStrictlyPositive()` | `$value->isPositive()` |
| `$value->isStrictlyNegative()` | `$value->isNegative()` |
| `$value->notEquals($other)` | `$value->doesNotEqual($other)` |
| `$value->diff($other)` | `$value->doesNotEqual($other)` for inequality. Use `$value->minus($other)` if you intended subtraction. |
| `$value->lessThanEqual($other)` | `$value->lessThanOrEqual($other)` |
| `$value->roundUp($scale)` | `$value->ceil($scale)` |
| `DECIMAL_MIN_DIV_SCALE` | `OriolSegura\DIV_SCALE` |

### Collection totals

`OriolSegura\sum()` now handles empty and associative inputs as an additive reduction over the values. Review application workarounds for empty input and key normalization. With an empty input the helper returns the initial `Decimal`, or zero when that value is omitted or `null`. [API Reference](https://github.com/oriolsegura/laravel-decimal/wiki/API-Reference#collection-helper)
