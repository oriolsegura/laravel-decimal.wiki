# Mathematical Guarantees and Limitations

## Accuracy

- Addition, subtraction, multiplication, comparison, and the truncated-division remainder operate on decimal values without binary floating-point conversions.
- Automatic division represents terminating quotients exactly. Repeating quotients honor the fractional-scale and significant-digit policy before normalization. Explicit-scale division uses half-up rounding at the requested scale. [Division and Precision](https://github.com/oriolsegura/laravel-decimal/wiki/Division-and-Precision)
- Conversion to a native integer is lossless when the value is whole and in the native range. A fractional value raises `FractionalValueException`. A whole number outside that range raises `IntegerOverflowException`. Native float conversion can round, overflow to infinity, or underflow to zero.

## Scientific notation and representation

Scientific literals follow the [decimal grammar](https://github.com/oriolsegura/laravel-decimal/wiki/Working-with-Decimals#construction-and-parsing). Construction shifts the decimal point using string operations, so a supported scientific literal has exactly the same canonical value and scale as its fixed-point equivalent. Arithmetic and serialization use the expanded form.

An arbitrary-precision Decimal can exceed the native integer value range. For a nonzero coefficient, the parser checks whether the exponent, shifted decimal point position, and required scale and fixed-point length fit the native integer calculations. It throws `DecimalRepresentationOverflowException` when these calculations are unrepresentable. A well-formed zero coefficient normalizes to `0` even with an exponent outside the native range. Malformed strings raise `WrongDecimalFormatException`.

## Resource and storage limits

A compact literal can expand into a very large string. A length that fits a native integer can still exceed available memory. Large coefficients and high scales also increase BCMath processing time and temporary allocation. Automatic division reduces the fraction and extracts factors of its denominator, so its work depends on the operands as well as result length. Explicit-scale division can avoid automatic scale determination when the application already has a rounding policy.

For untrusted input, enforce an input-length limit and an expansion budget before constructing a Decimal. Validate the literal's grammar, check exponent magnitude as text before converting it, and bound the potential integer and fractional lengths. For untrusted expressions, apply those bounds to literals and limit the expression size and the work allowed for evaluation. Choose application limits based on your data and resource budget.

Database column bounds and PDO fetch types apply separately. For exact persistence, choose a text column large enough for the canonical string or a native exact numeric column that can hold the application range and scale. [Database Storage](https://github.com/oriolsegura/laravel-decimal/wiki/Database-Storage)
