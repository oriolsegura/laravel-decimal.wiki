# Database Storage

- **Portable exact round trips.** Use a text column large enough for the
  expanded fixed-point value. Eloquent stores Decimal's canonical string and
  hydrates it without floating-point conversion. Choose native exact numeric
  columns when you need database-side numeric sorting, comparisons, or arithmetic.
- **MySQL, MariaDB, and PostgreSQL.** Use `DECIMAL(p,s)` or `NUMERIC(p,s)` with
  room for the largest integer part and the greatest fractional scale your
  application needs. The tested PDO configurations return strings, including
  any fractional padding. The Decimal caster removes padding during hydration.
  The database can round extra fractional digits at write time. MySQL and
  MariaDB in strict mode, and PostgreSQL, reject integer overflow for the
  tested column. [MySQL rounding](https://dev.mysql.com/doc/refman/8.4/en/precision-math-rounding.html) · [MariaDB DECIMAL](https://mariadb.com/docs/server/reference/data-types/numeric-data-types/decimal) · [PostgreSQL numeric types](https://www.postgresql.org/docs/17/datatype-numeric.html)
- **SQLite.** A declared `DECIMAL` column has NUMERIC affinity. SQLite may
  store a whole number as an integer and a fraction as an approximate REAL.
  With native PDO fetch types, the caster accepts the integer and rejects the
  PHP float. Converting that float to a string cannot recover precision already
  lost during storage. Use TEXT affinity for exact fractional persistence.
  [SQLite type affinity](https://www.sqlite.org/datatype3.html)

## Native column limits

The database sets its own numeric limits independently of Decimal's representation. A declared `DECIMAL(p,s)` with ordinary non-negative scale uses `p` as total precision and `s` as fractional places. The integer part has room for `p - s` digits.

| Engine | Declared precision limit | Scale |
|---|---:|---|
| MySQL 8.4 | 65 | 0–30, at most the precision. [MySQL limits](https://dev.mysql.com/doc/refman/8.4/en/precision-math-decimal-characteristics.html) |
| MariaDB 11.4 | 65 | 0–38, at most the precision. [MariaDB limits](https://mariadb.com/docs/server/reference/data-types/numeric-data-types/decimal) |
| PostgreSQL 17 | 1,000 | PostgreSQL also supports negative or greater-than-precision scales and unconstrained NUMERIC, subject to engine-specific limits. [PostgreSQL limits](https://www.postgresql.org/docs/17/datatype-numeric.html) |

Use ordinary finite values for Decimal-backed attributes. PostgreSQL NUMERIC can also represent special values such as NaN or infinity, which the Decimal literal parser rejects.

## Validated configurations

The integration suite validates exact TEXT round trips on runner-provided SQLite, MySQL 8.4 LTS, MariaDB 11.4 LTS, and PostgreSQL 17. On the three server engines it also verifies exact storage within a native `DECIMAL(50,24)` or equivalent `NUMERIC(50,24)`, including raw string hydration, scale padding, canonical zero, midpoint rounding away from zero, and integer-capacity errors. On SQLite it verifies native PDO integer and float fetches from a NUMERIC column, and float rejection on attribute access and serialization.

See [Database Integration Testing](https://github.com/oriolsegura/laravel-decimal/wiki/Database-Integration-Testing) for the PHP/Laravel combinations and local setup. See [Laravel Integration](https://github.com/oriolsegura/laravel-decimal/wiki/Laravel-Integration) for cast behavior.
