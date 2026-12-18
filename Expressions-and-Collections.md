# Expressions and Collections

## Expressions

`Decimal::resolve(string $expression)` parses decimal literals, parentheses, and the binary operators `+`, `-`, `*`, and `/`. Multiplication and division bind more tightly than addition and subtraction. Operators at equal precedence evaluate left to right. Parentheses group subexpressions, and division uses [automatic precision](https://github.com/oriolsegura/laravel-decimal/wiki/Division-and-Precision).

A literal uses the [fixed-point and scientific syntax](https://github.com/oriolsegura/laravel-decimal/wiki/Working-with-Decimals#construction-and-parsing). A single unary `+` or `-` may precede a literal, including after a binary operator. For example, `10 - -2` is valid. Whitespace can separate tokens, including a unary sign and its literal. Keep the coefficient and exponent together in scientific notation.

Repeated unary signs, a sign before a group, adjacent operands, implicit multiplication, names, and function calls are outside the grammar. Write `0 - (2 + 3)` for a negated group and `2 * (3 + 4)` for multiplication by a group. See the [API exceptions](https://github.com/oriolsegura/laravel-decimal/wiki/API-Reference#exceptions) for invalid expressions, malformed literals, unsupported tokens, and division by zero.

```php
use OriolSegura\Decimal\Decimal;

echo Decimal::resolve('(10.5 + 2) * -1.5 / 2')->toString(); // '-9.375'
echo Decimal::resolve('1e-3 + 2e-3')->toString(); // '0.003'

$base = Decimal::from(100);
$taxRate = Decimal::from('0.21');
echo Decimal::resolve("$base + ($base * $taxRate)")->toString(); // '121'
```

## Summing collections

`OriolSegura\sum()` accepts an array or a Laravel `Arrayable`, including a `Collection`. Pass the decimal values themselves as integers, strings, or `Decimal` objects. Keys are ignored. The initial value defaults to zero when omitted or `null`. Empty inputs return the parsed initial value.

```php
use Illuminate\Support\Collection;
use function OriolSegura\sum;

$prices = new Collection(['first' => '10.05', 'second' => '5.70']);

echo sum($prices, initial: '0.25')->toString(); // '16'
echo sum([], initial: '2.50')->toString(); // '2.5'
```

The instance method `$total->sum($value, ...$others)` is an alias for `plus()` and requires at least one operand. Use the collection helper for associative or potentially empty input. [API Reference](https://github.com/oriolsegura/laravel-decimal/wiki/API-Reference)
