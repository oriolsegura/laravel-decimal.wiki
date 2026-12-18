# Database Integration Testing

The database workflow runs the same Eloquent integration suite on each of the following engines in two environments, PHP 8.2 / Laravel 11 and PHP 8.6 / Laravel 13.

| Engine | Version | PDO extension |
|---|---|---|
| SQLite | Runner-provided | `pdo_sqlite` |
| MySQL | 8.4 LTS | `pdo_mysql` |
| MariaDB | 11.4 LTS | `pdo_mysql` |
| PostgreSQL | 17 | `pdo_pgsql` |

GitHub Actions starts Docker services for the three database servers. The eight jobs run independently, with the aggregate `Database Integration passed` check succeeding when the matrix succeeds. This workflow is separate from the [PHP/Laravel matrix](https://github.com/oriolsegura/laravel-decimal/wiki/Development-and-Contribution#compatibility-matrix).

## Run locally

```bash
vendor/bin/phpunit tests/Integration/Eloquent
```

SQLite in memory is the default when `DECIMAL_TEST_DB_DRIVER` is unset.
For another engine, provision a dedicated, disposable database reserved for
this test suite. The suite creates and drops its fixture table. Enable
`pdo_mysql` or `pdo_pgsql` for the PHP CLI.

```bash
DECIMAL_TEST_DB_DRIVER=pgsql \
DECIMAL_TEST_DB_DATABASE=decimal \
DECIMAL_TEST_DB_USERNAME=decimal \
DECIMAL_TEST_DB_PASSWORD=decimal \
vendor/bin/phpunit tests/Integration/Eloquent
```

Server driver names are `mysql`, `mariadb`, and `pgsql`. The host defaults to
`127.0.0.1` and can be set with `DECIMAL_TEST_DB_HOST`. The port defaults to
`3306` for MySQL and MariaDB or `5432` for PostgreSQL and can be set with
`DECIMAL_TEST_DB_PORT`. The username defaults to `decimal`. The test account
must be able to create and drop the `decimal_test_products` fixture table.
Connection errors fail the run for the selected driver. Engine-specific cases
are skipped only when they target a different engine.

Database-backed tests share the Testbench `DatabaseTestCase`. It validates the active PDO driver and checks the server version to distinguish MySQL from MariaDB. Tests covering unsaved models use PHPUnit directly.

For the behaviors validated by this suite, see [Database Storage](https://github.com/oriolsegura/laravel-decimal/wiki/Database-Storage).
