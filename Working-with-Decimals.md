# Working with Decimals

## Construction and parsing

`Decimal::from()` accepts an integer, a decimal string, or another `Decimal` object. It returns an existing `Decimal` as-is. Use `Decimal::parse()` when `null` should become zero, or `Decimal::zero()` to construct zero directly. Pass numeric text from forms or JSON strings directly to the factory to preserve its digits.

After trimming outer whitespace, a string must match this grammar, using ASCII digits.

```text
[+-]?[0-9]+(\.[0-9]+)?([eE][+-]?[0-9]+)?
```

The integer part is mandatory, and a decimal point requires at least one following digit. Scientific notation uses `e` or `E` with an optionally signed integer exponent. Leading zeros, an explicit positive sign, and signed zero exponents are accepted. Examples of invalid literals include `.5`, `1.`, `1e+`, `1e2.5`, `1e -3`, `1,25`, `NaN`, and `Infinity`.

```php
use OriolSegura\Decimal\Decimal;

echo Decimal::from(' +001.2500E-2 ')->toString(); // '0.0125'
echo Decimal::from('-0.00e100')->toString(); // '0'
echo Decimal::parse(null)->toString(); // '0'
```

The canonical representation is fixed-point text with at least one integer digit, no explicit plus sign, and no redundant leading integer or trailing fractional zeros. Every zero becomes `0`. `getScale()` counts the digits after the decimal point in that representation. For example, `1.2500` has scale 2 and `100` has scale 0. See [Mathematical Guarantees and Limitations](https://github.com/oriolsegura/laravel-decimal/wiki/Mathematical-Guarantees-and-Limitations) for expansion limits and input validation.

## Arithmetic

Arithmetic methods accept the same operands as `from()`. Use `plus()`, `minus()`, and `times()` for exact addition, subtraction, and multiplication. Addition and multiplication accept additional operands. `mod()` returns the remainder of division truncated toward zero. A nonzero remainder has the dividend's sign. Use `negate()` to reverse a sign and `abs()` to take the absolute value.

```php
use OriolSegura\Decimal\Decimal;

echo Decimal::from('10.5')->plus(2, '0.25')->times(2)->toString(); // '25.5'
echo Decimal::from('-5.5')->mod(2)->toString(); // '-1.5'
```

See [Division and Precision](https://github.com/oriolsegura/laravel-decimal/wiki/Division-and-Precision) for quotients and reciprocals, and [Expressions and Collections](https://github.com/oriolsegura/laravel-decimal/wiki/Expressions-and-Collections) for the expression evaluator and the collection helper.

## Comparisons and sign predicates

Use `equals()` and `doesNotEqual()` for value equality, and `greaterThan()`, `greaterThanOrEqual()`, `lessThan()`, or `lessThanOrEqual()` for ordering. `compare()` returns `-1`, `0`, or `1`. The comparison uses the full decimal values. `Decimal::min()` and `Decimal::max()` accept one or more operands and return a Decimal.

`isPositive()` means greater than zero and `isNegative()` means less than zero. Use `isNonNegative()` and `isNonPositive()` for inclusive checks. `isZero()` checks canonical zero, and `isInteger()` checks whether the value is a whole number, independently of whether it fits into a PHP integer.

## Rounding and truncation

The optional non-negative scale is the number of fractional places used in the calculation. It defaults to zero. Canonical strings still remove any trailing zeros.

| Method | Direction | Result for `-1.25` at scale 1 |
|---|---|---|
| `round()` | Half-up, with ties away from zero | `-1.3` |
| `truncate()` | Toward zero | `-1.2` |
| `floor()` | Toward negative infinity | `-1.3` |
| `ceil()` | Toward positive infinity | `-1.2` |

## Conversions and serialization

`toString()`, interpolation, and string casts return the same fixed-point representation. `json_encode()` outputs a JSON string so a decoder can preserve all the digits. `toInt()` requires a whole number within `PHP_INT_MIN` and `PHP_INT_MAX`. Use `truncate()` or another rounding method first if your application needs an explicit fractional conversion. `toFloat()` opts into the precision and range limits of PHP floats.

```php
use OriolSegura\Decimal\Decimal;

echo Decimal::from('-1.25')->truncate()->toInt(); // -1
echo json_encode(Decimal::from('1.250e-2'), JSON_THROW_ON_ERROR); // '"0.0125"'
```

See the [API Reference](https://github.com/oriolsegura/laravel-decimal/wiki/API-Reference) for return types, exceptions, and aliases.
