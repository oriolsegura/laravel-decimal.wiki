# Division and Precision

Use `$value->dividedBy($divisor)` for a quotient and `$value->inverse()` for its reciprocal. Both accept an optional `scale` argument. Zero divisors, including a zero value passed to `inverse()`, raise `DivisionByZeroException`.

## Automatic division

With the scale omitted or `null`, the result follows one of two paths.

- A terminating quotient is exact. After reducing the fraction, its denominator has only factors of two and five. The required scale also accounts for the operands' differing scales.
- A repeating quotient uses Half-Up Rounding. Its calculation scale is at least the largest of the two operand scales and `OriolSegura\DIV_SCALE`. It also allows enough places for `OriolSegura\DIV_PRECISION` significant digits.

Both constants default to 12. For a nonzero repeating quotient, let `e` be the decimal exponent of its absolute value, meaning the power of ten obtained by rounding the base-10 logarithm down. The significant-digit term in the scale formula is `DIV_PRECISION - e - 1`. The library computes the exponent from decimal digits using exact string operations. With the defaults, automatic division keeps nonzero quotients nonzero.

```php
use OriolSegura\Decimal\Decimal;

echo Decimal::from(1)->dividedBy('1099511627776')->toString(); // '0.0000000000009094947017729282379150390625'
echo Decimal::from(1)->dividedBy('30000000000000')->toString(); // '0.0000000000000333333333333'
```

In the second example the calculation uses 25 fractional places, including 13 leading fractional zeros. The configured floors apply to the calculation. Canonicalization can remove trailing zeros, so `getScale()` can report a smaller scale.

## Explicit scale

Pass a non-negative integer scale to control how many places are used for Half-Up Rounding. Ties round away from zero, and sufficiently small nonzero values can round to canonical zero.

```php
use OriolSegura\Decimal\Decimal;

echo Decimal::from(2)->dividedBy(3, scale: 2)->toString(); // '0.67'
echo Decimal::from('-1.25')->dividedBy(1, scale: 1)->toString(); // '-1.3'
echo Decimal::from(1)->dividedBy('1e13', scale: 12)->toString(); // '0'
```

The `/` operator in `Decimal::resolve()` always uses automatic precision. See [API Reference](https://github.com/oriolsegura/laravel-decimal/wiki/API-Reference#division-constants) for configuration defaults and [Migration Guides](https://github.com/oriolsegura/laravel-decimal/wiki/Migration-Guides) to reproduce the previous calculation scale.
