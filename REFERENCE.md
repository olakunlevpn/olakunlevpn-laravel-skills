# Laravel Coding Standards -- Detailed Reference

Complete code examples for every pattern in SKILL.md. Use this as a lookup when you need to see the full implementation of a rule.

## Control Flow

Always return early. Happy path comes last. No else blocks.

```php
// correct
public function process(Order $order): void
{
    if ($order->isPaid()) {
        return;
    }

    if ($order->isExpired()) {
        throw OrderException::expired($order->id);
    }

    $order->charge();
}

// wrong
public function process(Order $order): void
{
    if (! $order->isPaid()) {
        if (! $order->isExpired()) {
            $order->charge();
        } else {
            throw OrderException::expired($order->id);
        }
    }
}
```

## Late Static Binding

Always `static`, never `self` for anything that could be subclassed.

```php
// correct
public static function create(array $attributes): static
{
    return static::query()->create($attributes);
}

// wrong
public static function create(array $attributes): self
{
    return self::query()->create($attributes);
}
```

## Interface + Config + Factory Triangle

Every swappable component follows this exact pattern. The interface defines the contract, config points to the implementation, factory resolves it.

```php
// Config
'models' => [
    'order' => \App\Models\Order::class,
],

// Service Provider
$this->app->bind(OrderContract::class, function ($app) {
    return $app->make($app->config['shop.models.order']);
});

// Factory
class OrderFactory
{
    public static function create(): OrderContract
    {
        $class = config('shop.models.order');

        if (! is_subclass_of($class, OrderContract::class)) {
            throw InvalidConfiguration::modelIsNotValid($class);
        }

        return app($class);
    }
}
```

## Trait Composition

Traits compose each other. The end user adds one trait and gets everything.

```php
trait HasPermissions
{
    public static function bootHasPermissions(): void
    {
        static::deleting(function (Model $model) {
            $model->permissions()->detach();
        });
    }

    public function permissions(): MorphToMany { /* ... */ }
    public function givePermissionTo(string|Permission ...$permissions): static { /* ... */ }
}

trait HasRoles
{
    use HasPermissions;

    public static function bootHasRoles(): void { /* ... */ }
    public function roles(): MorphToMany { /* ... */ }
    public function assignRole(string|Role ...$roles): static { /* ... */ }
}

class User extends Model
{
    use HasRoles;
}
```

## Static Factory Constructors on Exceptions

Never throw raw exceptions with string messages. Always use named static constructors.

```php
class OrderDoesNotExist extends InvalidArgumentException
{
    public static function create(string $name): static
    {
        return new static(__("Order with name `{$name}` does not exist."));
    }

    public static function withId(int $id): static
    {
        return new static(__("Order with id `{$id}` does not exist."));
    }
}

throw OrderDoesNotExist::create('premium');
throw OrderDoesNotExist::withId(42);
```

## Input Polymorphism

Accept every reasonable input type. Normalize internally with `match(true)`.

```php
public function assignRole(string|int|array|Role|Collection|BackedEnum ...$roles): static
{
    $roles = collect($roles)
        ->flatten()
        ->map(function ($role) {
            return match (true) {
                $role instanceof BackedEnum => $this->findById($role->value),
                $role instanceof Role => $role,
                is_int($role) => $this->findById($role),
                is_string($role) => $this->findByName($role),
            };
        });

    return $this;
}
```

## Fluent Builder

Complex operations use fluent builders. Every setter returns `static`. A terminal method performs the action.

```php
$model->addMedia($file)
    ->usingName('Photo')
    ->usingFileName('photo.jpg')
    ->withCustomProperties(['key' => 'value'])
    ->preservingOriginal()
    ->toMediaCollection('images');
```

## Pipeline Pattern

Complex creation or transformation uses ordered, pluggable stages.

```php
DataPipeline::create()
    ->into(static::class)
    ->through(AuthorizeDataPipe::class)
    ->through(MapPropertiesDataPipe::class)
    ->through(ValidatePropertiesDataPipe::class)
    ->through(CastPropertiesDataPipe::class)
    ->process($payload);
```

## Observer for Side Effects

File I/O, cache invalidation, conversion triggers, cleanup -- these belong in Observers, not in the model itself.

```php
// correct
class MediaObserver
{
    public function deleted(Media $media): void
    {
        app(Filesystem::class)->removeAllFiles($media);
    }
}

// wrong
class Media extends Model
{
    protected static function booted(): void
    {
        static::deleted(function (Media $media) {
            // file operations inside model
        });
    }
}
```

## Action Classes

Single-purpose classes in `Actions/` with one `execute()` method. Config-swappable.

```php
class PerformConversionAction
{
    public function execute(Media $media, Conversion $conversion): void
    {
        // single responsibility
    }
}
```

## Full Model Example

Shows every model pattern in one class: guarded, config-driven tables, constructor defaults, custom collection, computed attributes, scopes in pairs, finder trio.

```php
class Order extends Model implements OrderContract
{
    protected $guarded = [];

    public function __construct(array $attributes = [])
    {
        $attributes['guard_name'] ??= config('auth.defaults.guard');

        parent::__construct($attributes);

        $this->guarded[] = $this->primaryKey;
        $this->table = config('shop.table_names.orders') ?: parent::getTable();
    }

    public function newCollection(array $models = []): OrderCollection
    {
        return new OrderCollection($models);
    }

    protected function total(): Attribute
    {
        return Attribute::get(fn () => $this->items->sum('price'));
    }

    public function items(): HasMany
    {
        return $this->hasMany(config('shop.models.order_item'));
    }

    public function scopeStatus(Builder $query, string $status): Builder
    {
        return $query->where('status', $status);
    }

    public function scopeWithoutStatus(Builder $query, string $status): Builder
    {
        return $query->where('status', '!=', $status);
    }

    public static function create(array $attributes): static
    {
        if (static::query()->where('reference', $attributes['reference'])->exists()) {
            throw OrderAlreadyExists::create($attributes['reference']);
        }

        return static::query()->create($attributes);
    }

    public static function findByName(string $name): static { /* ... */ }
    public static function findById(int $id): static { /* ... */ }
    public static function findOrCreate(string $name): static { /* ... */ }
}
```

## Config File

Block comments with full sentences. Sensible defaults. Everything configurable.

```php
return [
    /*
     * The model used for orders. You may replace this with your own
     * model that implements the OrderContract interface.
     */
    'models' => [
        'order' => \App\Models\Order::class,
        'item' => \App\Models\OrderItem::class,
    ],

    /*
     * Table names for all package tables. Change these if you need
     * to avoid conflicts with existing tables.
     */
    'table_names' => [
        'orders' => 'orders',
        'order_items' => 'order_items',
    ],

    /*
     * Set to true to enable event dispatching. Disabled by default
     * for performance.
     */
    'events_enabled' => false,

    /*
     * Cache configuration for order lookups.
     */
    'cache' => [
        'expiration_time' => \DateInterval::createFromDateString('24 hours'),
        'key' => 'orders.cache',
        'store' => 'default',
    ],
];
```

## Service Provider

Declarative API. Minimal manual binding. Let the framework do the work.

```php
class ShopServiceProvider extends PackageServiceProvider
{
    public function configurePackage(Package $package): void
    {
        $package
            ->name('laravel-shop')
            ->hasConfigFile()
            ->hasMigrations(['create_orders_table', 'create_order_items_table'])
            ->hasCommands([
                CacheResetCommand::class,
            ]);
    }

    public function packageRegistered(): void
    {
        $this->app->scoped(OrderMapper::class);
        $this->app->singleton(OrderRegistrar::class);
    }

    public function packageBooted(): void
    {
        $this->app->bind(
            OrderContract::class,
            fn ($app) => $app->make(config('shop.models.order'))
        );
    }
}
```

## Event

Simple data-carrying classes. Constructor promotion. Past tense naming.

```php
class OrderHasBeenPaidEvent
{
    use SerializesModels;

    public function __construct(
        public Order $order,
    ) {}
}
```

## Migration

Anonymous class. Table names from config.

```php
return new class extends Migration
{
    public function up(): void
    {
        Schema::create(config('shop.table_names.orders'), function (Blueprint $table) {
            $table->id();
            $table->string('reference')->unique();
            $table->string('status')->index();
            $table->nullableMorphs('customer');
            $table->json('properties')->nullable();
            $table->timestamps();
        });
    }
};
```

## Testing with Pest

### Pest.php

```php
uses(TestCase::class)->in(__DIR__);
```

### Test Naming

```php
it('can create an order', function () { /* ... */ });
it('throws an exception when order already exists', function () { /* ... */ });
test('sync error does not detach permissions', function () { /* ... */ });
```

### Assertions

```php
expect($order)
    ->status->toEqual('paid')
    ->total->toBe(1000)
    ->items->toHaveCount(3);

expect(fn () => Order::create(['reference' => 'existing']))
    ->toThrow(OrderAlreadyExists::class);

expect($result)->not->toBeNull();
```

### Base TestCase

```php
use Orchestra\Testbench\TestCase as Orchestra;

class TestCase extends Orchestra
{
    protected function setUp(): void
    {
        parent::setUp();
    }

    protected function getPackageProviders($app): array
    {
        return [ShopServiceProvider::class];
    }

    protected function getEnvironmentSetUp($app): void
    {
        config()->set('database.default', 'sqlite');
        config()->set('database.connections.sqlite', [
            'driver' => 'sqlite',
            'database' => ':memory:',
        ]);
    }
}
```

### Performance Assertions

```php
DB::enableQueryLog();
// ... operations
DB::disableQueryLog();
expect(DB::getQueryLog())->toHaveCount(2);
```
