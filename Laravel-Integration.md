# Laravel Integration

Declare `Decimal::class` as an Eloquent attribute cast. Assign a `Decimal`, an integer, or a decimal string, including a scientific literal. The setter writes canonical fixed-point text. On hydration the getter accepts the stored string or integer and returns a `Decimal`. A nullable attribute preserves `null` in both directions. The caster rejects floats and other unsupported types with `TypeError`.

```php
use Illuminate\Database\Eloquent\Model;
use OriolSegura\Decimal\Decimal;

class Product extends Model
{
    protected $casts = [
        'price' => Decimal::class,
    ];
}

$product = new Product;
$product->price = '19.99';
$product->price = $product->price->plus('5.50');

echo $product->price->toString(); // '25.49'
echo $product->toJson(); // '{"price":"25.49"}'
```

In an application with a matching `products` table, call `$product->save()` to persist the model. `$product->fresh()` loads a new model from the database, including any padding or rounding applied by the database before the cast. With a TEXT column, assignment of an equivalent `Decimal` uses the same canonical storage string. With native DECIMAL or NUMERIC, a freshly hydrated raw value may contain scale padding, so dirty tracking of an equivalent assignment can depend on the raw database representation.

An application migration can use `$table->text('price')->nullable()` for a nullable exact string, or a supported native exact numeric type if the storage range and scale are suitable. Eloquent array and JSON serialization use the canonical string for Decimal attributes and preserve null. The API client should keep decimal fields as strings to preserve their digits.

See [Database Storage](https://github.com/oriolsegura/laravel-decimal/wiki/Database-Storage) for column choices, PDO behavior, and the engines covered by the test suite.
