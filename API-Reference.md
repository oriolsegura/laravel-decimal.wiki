# API Reference

These are the public APIs for v1.0.0. `Decimal` means `OriolSegura\Decimal\Decimal`, and `self` in its signatures is that type. The signatures below are public. Use the descriptive method names in new code. Supported aliases accept the same arguments and have the same behavior as their primary methods.

## Construction and Eloquent

```php
static from(int|self|string $value): self
static parse(null|int|self|string $value): self
static resolve(string $expression): self
static zero(): self
static castUsing(array $arguments): CastsAttributes
```

- `from()` accepts integers, fixed-point and scientific strings, and existing Decimal instances. `parse()` also accepts `null` and returns zero for it. `zero()` constructs canonical zero.
- `resolve()` evaluates the public [expression grammar](https://github.com/oriolsegura/laravel-decimal/wiki/Expressions-and-Collections#expressions). The evaluator and literal parser are internal.
- `castUsing()` is the [Eloquent](https://github.com/oriolsegura/laravel-decimal/wiki/Laravel-Integration) `Castable` entry point. The returned object implements `Illuminate\Contracts\Database\Eloquent\CastsAttributes` and `SerializesCastableAttributes`. The caster has no options.

```php
get(Model $model, string $key, mixed $value, array $attributes): null|Decimal
set(Model $model, string $key, mixed $value, array $attributes): null|string
serialize(Model $model, string $key, mixed $value, array $attributes): null|string
```

`Model` here means `Illuminate\Database\Eloquent\Model`. Eloquent supplies the model, attribute key, value, and current attributes. The getter and setter accept Decimal, integer, decimal string, or null values. The serializer receives the getter's result and produces a canonical string or null. Eloquent invokes these methods as part of the cast lifecycle.

## Arithmetic

```php
plus(int|self|string $other, int|self|string ...$others): self
add(int|self|string $other, int|self|string ...$others): self
sum(int|self|string $other, int|self|string ...$others): self
minus(int|self|string $other): self
take(int|self|string $other): self
subtract(int|self|string $other): self
times(int|self|string $other, int|self|string ...$others): self
mul(int|self|string $other, int|self|string ...$others): self
multiply(int|self|string $other, int|self|string ...$others): self
dividedBy(int|self|string $other, null|int $scale = null): self
div(int|self|string $other, null|int $scale = null): self
inverse(null|int $scale = null): self
inv(null|int $scale = null): self
reciprocal(null|int $scale = null): self
mod(int|self|string $other): self
modulo(int|self|string $other): self
remainder(int|self|string $other): self
negate(): self
neg(): self
abs(): self
```

| Primary method | Supported aliases | Operation |
|---|---|---|
| `plus()` | `add()`, `sum()` | Add one or more operands. |
| `minus()` | `take()`, `subtract()` | Subtract one operand from the receiver. |
| `times()` | `mul()`, `multiply()` | Multiply by one or more operands. |
| `dividedBy()` | `div()` | Divide by the operand. |
| `inverse()` | `inv()`, `reciprocal()` | Divide one by the receiver. |
| `mod()` | `modulo()`, `remainder()` | Remainder of division truncated toward zero. |
| `negate()` | `neg()` | Reverse the sign. |
| `abs()` | | Return the absolute value. |

`$other` is the first or only operand. `$others` supplies additional operands to add or multiply. A `null` division scale selects [automatic precision](https://github.com/oriolsegura/laravel-decimal/wiki/Division-and-Precision), and an integer selects an explicit fractional rounding scale.

## Comparisons and predicates

```php
compare(int|self|string $other): int
cmp(int|self|string $other): int
equals(int|self|string $other): bool
eq(int|self|string $other): bool
doesNotEqual(int|self|string $other): bool
ne(int|self|string $other): bool
greaterThan(int|self|string $other): bool
gt(int|self|string $other): bool
greaterThanOrEqual(int|self|string $other): bool
gte(int|self|string $other): bool
lessThan(int|self|string $other): bool
lt(int|self|string $other): bool
lessThanOrEqual(int|self|string $other): bool
lte(int|self|string $other): bool
static min(int|self|string $value, int|self|string ...$values): self
static max(int|self|string $value, int|self|string ...$values): self
isZero(): bool
isPositive(): bool
isNegative(): bool
isNonNegative(): bool
isPositiveOrZero(): bool
isNonPositive(): bool
isNegativeOrZero(): bool
isInteger(): bool
```

`cmp()` returns `-1` when the receiver is smaller, `0` for equality, and `1` when larger. Its descriptive alias is `compare()`. The comparison primitives `eq()`, `ne()`, `gt()`, `gte()`, `lt()`, and `lte()` have the corresponding descriptive aliases listed above. Static `min()` and `max()` compare the first value with all additional values and return the smallest or largest as a Decimal.

`isPositive()` and `isNegative()` use strict comparisons with zero. `isNonNegative()` (alias `isPositiveOrZero()`) and `isNonPositive()` (alias `isNegativeOrZero()`) include zero. `isInteger()` is true if the canonical scale is zero. `isZero()` checks for the canonical value `0`.

## Rounding and conversions

```php
truncate(int $scale = 0): self
round(int $scale = 0): self
ceil(int $scale = 0): self
floor(int $scale = 0): self
getScale(): int
toString(): string
__toString(): string
jsonSerialize(): string
toInt(): int
toFloat(): float
```

The rounding scale is non-negative and defaults to whole numbers. `truncate()` rounds toward zero, `round()` uses Half-Up, `ceil()` rounds toward positive infinity, and `floor()` rounds toward negative infinity. `getScale()` reports the number of fractional digits in the canonical result.

`toString()`, `__toString()`, and `jsonSerialize()` return the canonical fixed-point string. `toInt()` converts a whole value within the native integer range. `toFloat()` converts to a PHP float with the corresponding precision and range limits.

## Deprecated methods

These signatures remain callable in v1.0.0.

```php
notEquals(int|self|string $other): bool
diff(int|self|string $other): bool
lessThanEqual(int|self|string $other): bool
isStrictlyPositive(): bool
isStrictlyNegative(): bool
roundUp(int $scale = 0): self
```

| Deprecated method | Replacement |
|---|---|
| `notEquals()` | `doesNotEqual()` |
| `diff()` | `doesNotEqual()` |
| `lessThanEqual()` | `lessThanOrEqual()` |
| `isStrictlyPositive()` | `isPositive()` |
| `isStrictlyNegative()` | `isNegative()` |
| `roundUp()` | `ceil()` |

## Collection helper

```text# API Reference

These are the public APIs for v1.0.0. `Decimal` means `OriolSegura\Decimal\Decimal`, and `self` in its signatures is that type. The signatures below are public. Use the descriptive method names in new code. Supported aliases accept the same arguments and have the same behavior as their primary methods.

## Construction and Eloquent

```php
static from(int|self|string $value): self
static parse(null|int|self|string $value): self
static resolve(string $expression): self
static zero(): self
static castUsing(array $arguments): CastsAttributes
```

- `from()` accepts integers, fixed-point and scientific strings, and existing Decimal instances. `parse()` also accepts `null` and returns zero for it. `zero()` constructs canonical zero.
- `resolve()` evaluates the public [expression grammar](https://github.com/oriolsegura/laravel-decimal/wiki/Expressions-and-Collections#expressions). The evaluator and literal parser are internal.
- `castUsing()` is the [Eloquent](https://github.com/oriolsegura/laravel-decimal/wiki/Laravel-Integration) `Castable` entry point. The returned object implements `Illuminate\Contracts\Database\Eloquent\CastsAttributes` and `SerializesCastableAttributes`. The caster has no options.

```text
get(Model $model, string $key, mixed $value, array $attributes): null|Decimal
set(Model $model, string $key, mixed $value, array $attributes): null|string
serialize(Model $model, string $key, mixed $value, array $attributes): null|string
```

`Model` here means `Illuminate\Database\Eloquent\Model`. Eloquent supplies the model, attribute key, value, and current attributes. The getter and setter accept Decimal, integer, decimal string, or null values. The serializer receives the getter's result and produces a canonical string or null. Eloquent invokes these methods as part of the cast lifecycle.

## Arithmetic

```php
plus(int|self|string $other, int|self|string ...$others): self
add(int|self|string $other, int|self|string ...$others): self
sum(int|self|string $other, int|self|string ...$others): self
minus(int|self|string $other): self
take(int|self|string $other): self
subtract(int|self|string $other): self
times(int|self|string $other, int|self|string ...$others): self
mul(int|self|string $other, int|self|string ...$others): self
multiply(int|self|string $other, int|self|string ...$others): self
dividedBy(int|self|string $other, null|int $scale = null): self
div(int|self|string $other, null|int $scale = null): self
inverse(null|int $scale = null): self
inv(null|int $scale = null): self
reciprocal(null|int $scale = null): self
mod(int|self|string $other): self
modulo(int|self|string $other): self
remainder(int|self|string $other): self
negate(): self
neg(): self
abs(): self
```

| Primary method | Supported aliases | Operation |
|---|---|---|
| `plus()` | `add()`, `sum()` | Add one or more operands. |
| `minus()` | `take()`, `subtract()` | Subtract one operand from the receiver. |
| `times()` | `mul()`, `multiply()` | Multiply by one or more operands. |
| `dividedBy()` | `div()` | Divide by the operand. |
| `inverse()` | `inv()`, `reciprocal()` | Divide one by the receiver. |
| `mod()` | `modulo()`, `remainder()` | Remainder of division truncated toward zero. |
| `negate()` | `neg()` | Reverse the sign. |
| `abs()` | | Return the absolute value. |

`$other` is the first or only operand. `$others` supplies additional operands to add or multiply. A `null` division scale selects [automatic precision](https://github.com/oriolsegura/laravel-decimal/wiki/Division-and-Precision), and an integer selects an explicit fractional rounding scale.

## Comparisons and predicates

```php
compare(int|self|string $other): int
cmp(int|self|string $other): int
equals(int|self|string $other): bool
eq(int|self|string $other): bool
doesNotEqual(int|self|string $other): bool
ne(int|self|string $other): bool
greaterThan(int|self|string $other): bool
gt(int|self|string $other): bool
greaterThanOrEqual(int|self|string $other): bool
gte(int|self|string $other): bool
lessThan(int|self|string $other): bool
lt(int|self|string $other): bool
lessThanOrEqual(int|self|string $other): bool
lte(int|self|string $other): bool
static min(int|self|string $value, int|self|string ...$values): self
static max(int|self|string $value, int|self|string ...$values): self
isZero(): bool
isPositive(): bool
isNegative(): bool
isNonNegative(): bool
isPositiveOrZero(): bool
isNonPositive(): bool
isNegativeOrZero(): bool
isInteger(): bool
```

`cmp()` returns `-1` when the receiver is smaller, `0` for equality, and `1` when larger. Its descriptive alias is `compare()`. The comparison primitives `eq()`, `ne()`, `gt()`, `gte()`, `lt()`, and `lte()` have the corresponding descriptive aliases listed above. Static `min()` and `max()` compare the first value with all additional values and return the smallest or largest as a Decimal.

`isPositive()` and `isNegative()` use strict comparisons with zero. `isNonNegative()` (alias `isPositiveOrZero()`) and `isNonPositive()` (alias `isNegativeOrZero()`) include zero. `isInteger()` is true if the canonical scale is zero. `isZero()` checks for the canonical value `0`.

## Rounding and conversions

```php
truncate(int $scale = 0): self
round(int $scale = 0): self
ceil(int $scale = 0): self
floor(int $scale = 0): self
getScale(): int
toString(): string
__toString(): string
jsonSerialize(): string
toInt(): int
toFloat(): float
```

The rounding scale is non-negative and defaults to whole numbers. `truncate()` rounds toward zero, `round()` uses Half-Up, `ceil()` rounds toward positive infinity, and `floor()` rounds toward negative infinity. `getScale()` reports the number of fractional digits in the canonical result.

`toString()`, `__toString()`, and `jsonSerialize()` return the canonical fixed-point string. `toInt()` converts a whole value within the native integer range. `toFloat()` converts to a PHP float with the corresponding precision and range limits.

## Deprecated methods

These signatures remain callable in v1.0.0.

```php
notEquals(int|self|string $other): bool
diff(int|self|string $other): bool
lessThanEqual(int|self|string $other): bool
isStrictlyPositive(): bool
isStrictlyNegative(): bool
roundUp(int $scale = 0): self
```

| Deprecated method | Replacement |
|---|---|
| `notEquals()` | `doesNotEqual()` |
| `diff()` | `doesNotEqual()` |
| `lessThanEqual()` | `lessThanOrEqual()` |
| `isStrictlyPositive()` | `isPositive()` |
| `isStrictlyNegative()` | `isNegative()` |
| `roundUp()` | `ceil()` |

## Collection helper

```php
OriolSegura\sum(array|Arrayable $values, null|Decimal|int|string $initial = null): Decimal
```

`Arrayable` means `Illuminate\Contracts\Support\Arrayable`. Supply decimal values as Decimal objects, integers, or strings in the array or in the result of `toArray()`. The helper ignores keys and treats a null or omitted initial value as zero. See [Expressions and Collections](https://github.com/oriolsegura/laravel-decimal/wiki/Expressions-and-Collections#summing-collections).

## Division constants

| Constant | Default | Meaning |
|---|---:|---|
| `OriolSegura\DIV_SCALE` | 12 | Minimum fractional calculation scale for repeating automatic quotients. |
| `OriolSegura\DIV_PRECISION` | 12 | Minimum significant-digit precision for repeating automatic quotients. |
| `DECIMAL_MIN_DIV_SCALE` | `OriolSegura\DIV_SCALE` | Deprecated global constant for callers. Use `OriolSegura\DIV_SCALE`. |

The package defines each constant only when it is absent. If an application overrides the division defaults, define the namespaced constants before loading Composer's autoloader. Use a non-negative integer scale and a positive integer precision. The divider reads the namespaced constants directly. The deprecated global name is for compatibility when reading the constant.

## Exceptions

All package exceptions below live in `OriolSegura\Decimal\Exceptions` and implement `DecimalException`, a marker interface extending `Throwable`.

| Exception | When it occurs |
|---|---|
| `WrongDecimalFormatException` | A decimal string fails the grammar. Applies to construction, string operands, imported helper values and Eloquent values, and malformed decimal tokens in expressions. |
| `DecimalRepresentationOverflowException` | A well-formed nonzero literal exceeds fixed-point representation limits. It can propagate through the same parsing entry points. |
| `InvalidExpressionException` | `resolve()` encounters invalid expression structure, such as a missing operand or an unbalanced group. |
| `UnknownMathematicalOperatorException` | `resolve()` encounters an unsupported token. |
| `DivisionByZeroException` | The divisor of division or modulus is zero, a reciprocal is taken of zero, or expression evaluation divides by zero. |
| `ScaleCannotBeNegativeException` | An explicit division, reciprocal, or rounding scale is negative. |
| `FractionalValueException` | `toInt()` receives a value with a fractional part. |
| `IntegerOverflowException` | `toInt()` receives a whole number outside the native integer range. |

PHP can raise `TypeError` when a call violates its type signature. The Eloquent getter and setter also reject unsupported values, including floats, with `TypeError`. Storage errors from the database are reported by Laravel or PDO. See [Mathematical Guarantees and Limitations](https://github.com/oriolsegura/laravel-decimal/wiki/Mathematical-Guarantees-and-Limitations) for resource limits.
