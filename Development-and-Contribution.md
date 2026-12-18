# Development and Contribution

## Local environment

Clone the [source repository](https://github.com/oriolsegura/laravel-decimal), use the development branch for upcoming changes, and install the Composer development dependencies.

```bash
composer install
composer test
```

Use PHP with BCMath, mbstring, and PDO SQLite for local testing. Enable PCOV or Xdebug for coverage and mutation testing. Use a PHP version compatible with the development dependencies selected by Composer. The isolated compatibility jobs resolve dependencies separately for each supported environment.

## Test organization

- `tests/Unit` covers Decimal operations, expression evaluation, caster contracts, exception messages, and pure helpers.
- `tests/Integration` covers Laravel collections and Eloquent casting, dirty tracking, persistence, and serialization. Database-backed Eloquent tests use Testbench.
- `tests/Fixtures` holds the shared models and DTOs.
- `benchmarks/` contains PHPBench fixtures for construction and division. Performance measurements run separately from deterministic tests.

Use final test classes, public snake_case methods returning `void`, and PHPUnit's `#[Test]` attribute. For independent cases, use public static camelCase methods ending in `Provider`, named datasets, and `#[DataProvider]`.

Treat tests as part of implementation. Cover normal results, mathematical boundaries, invalid input, exceptions, and relevant combinations. Determine expected values independently, assert precise canonical strings and normalized scales, and use inputs that distinguish plausible incorrect algorithms. Add regression tests for defects. Favor deterministic behavior over timing assertions. Review related code coverage and mutation results as well as the actual contract.

```bash
composer test
vendor/bin/phpunit --list-tests
vendor/bin/phpunit --testsuite Unit
vendor/bin/phpunit --testsuite Integration
composer test-f division_by_one_reuses_existing_instance
```

## Compatibility matrix

The existing PHP/Laravel matrix runs 11 combinations. The matrix includes PHP 8.6. A check in the table identifies a combination exercised by the matrix.

| PHP | Laravel 11 | Laravel 12 | Laravel 13 |
|---|---|---|---|
| 8.2 | ✓ | ✓ | |
| 8.3 | ✓ | ✓ | ✓ |
| 8.4 | ✓ | ✓ | ✓ |
| 8.5 | | ✓ | ✓ |
| 8.6 | | | ✓ |

```bash
composer test-matrix
```

The script uses Docker and builds isolated PHP images, then resolves the appropriate Testbench and Laravel versions. It records the results in `test-matrix.log`. The [Database Integration Testing](https://github.com/oriolsegura/laravel-decimal/wiki/Database-Integration-Testing) page describes the separate eight-job database matrix and test database isolation.

## Quality checks

```bash
composer validate --strict
composer format
composer lint
composer analyse
composer test-c
composer test-c-html
composer test-i
```

- Laravel Pint formats and checks the repository's PHP style.
- PHPStan with Larastan analyses source, helpers, tests, and benchmarks at level 10, targeting PHP 8.2.
- PHPUnit with a coverage driver reports executed lines. The HTML report is written under `coverage-report/`.
- Infection uses mutations of production source to test the effectiveness of the assertions. Review escaped mutants individually, including equivalent mutations, and record any limitations or timeouts. Its reports are under `infection/`.

Keep performance analysis in [Benchmarking](https://github.com/oriolsegura/laravel-decimal/wiki/Benchmarking). Record measured results and conditions in an issue or pull request so comparisons are reproducible.

## Continuous integration

GitHub Actions runs the PHP/Laravel test matrix, the database matrix, code style, static analysis, coverage, and mutation testing. The matrices expose the aggregate checks `Tests passed` and `Database Integration passed`. Code coverage produces a report artifact and publishes to Codecov on master. Mutation results are published to the Infection dashboard on master. Benchmarks are run on demand for performance investigations.

See the [Actions page](https://github.com/oriolsegura/laravel-decimal/actions) for workflow results.

## Contributing

Use the [issue tracker](https://github.com/oriolsegura/laravel-decimal/issues) to discuss a change and its intended behavior. Keep the patch focused, preserve exact arithmetic and public contracts, and follow the existing source style and testing conventions. Run the relevant tests and linters, report actual validation results, and describe compatibility or precision implications in the pull request.

API and behavior changes need matching documentation. Follow [Documentation Maintenance](https://github.com/oriolsegura/laravel-decimal/wiki/Documentation-Maintenance) to coordinate the stable documentation with releases.
