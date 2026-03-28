# Laravel Coding Standards

[![GitHub stars](https://img.shields.io/github/stars/olakunlevpn/olakunlevpn-laravel-skills?style=flat-square)](https://github.com/olakunlevpn/olakunlevpn-laravel-skills/stargazers)
[![License: MIT](https://img.shields.io/badge/License-MIT-brightgreen.svg?style=flat-square)](LICENSE.md)

Professional coding standards for building production-grade Laravel applications and packages. These are opinionated rules extracted from years of building and maintaining Laravel packages at scale.

This is an **agent skill** that works with Claude Code, Cursor, Cline, Gemini CLI and 40+ other AI coding agents. Once installed, your agent will follow these standards automatically when writing Laravel code.

## Installation

```bash
npx skills add olakunlevpn/olakunlevpn-laravel-skills
```

That's it. The skill is now active for all your Laravel projects.

## What It Does

Once installed, your AI coding agent will automatically follow battle-tested Laravel conventions when writing code. Here's a taste of what that looks like in practice:

**Exceptions use static factory constructors, not raw strings:**

```php
// what your agent will write
throw OrderDoesNotExist::create('premium');
throw OrderDoesNotExist::withId(42);

// what it will never write
throw new Exception("Order with name premium does not exist");
```

**Early returns, no else blocks:**

```php
// what your agent will write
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
```

**Traits compose each other. Users add one and get everything:**

```php
trait HasRoles
{
    use HasPermissions; // compose internally

    public function assignRole(string|Role ...$roles): static { /* ... */ }
}

// end user adds one trait
class User extends Model
{
    use HasRoles; // gets both roles AND permissions
}
```

**Input polymorphism. Accept anything, normalize internally:**

```php
public function assignRole(string|int|array|Role|Collection|BackedEnum ...$roles): static
{
    $roles = collect($roles)
        ->flatten()
        ->map(fn ($role) => match (true) {
            $role instanceof BackedEnum => $this->findById($role->value),
            $role instanceof Role => $role,
            is_int($role) => $this->findById($role),
            is_string($role) => $this->findByName($role),
        });

    return $this;
}
```

## How to Use

The skill auto-triggers when your agent detects Laravel work. You can also invoke it directly:

**Create a model with all patterns:**
```
Create an Order model with config-driven tables, custom collection, finder trio, and scope pairs
```

**Build a service provider:**
```
Create a PackageServiceProvider for a shop package with config, migrations, and commands
```

**Write exception classes:**
```
Create exception classes for Order not found, Order already exists, and invalid status transition
```

**Create traits:**
```
Create a HasOrders trait that composes HasPayments internally
```

**Write tests:**
```
Write Pest tests for the OrderController with expect() API
```

**Build config file:**
```
Create the config file for the shop package with configurable models, tables, and feature flags
```

**Create an action class:**
```
Create a CreateOrderAction with execute() method that handles validation, creation, and event dispatching
```

The agent will automatically follow all the standards -- static factory exceptions, late static binding, config-driven everything, Pest testing, and the full checklist.

## What's Covered

The skill covers 12 areas of Laravel development:

**PHP Style** -- `declare(strict_types=1)`, typed everything, early returns, no else, `match()` over switch, `static` never `self`, `$guarded` not `$fillable`, minimal comments, no logging

**Architecture** -- Interface + Config + Factory triangle, trait composition, config-driven everything, domain-based directories, container binding strategies

**Naming** -- Models, controllers, events, methods, scopes, finders, checkers, getters, cache invalidation, routes, validation rules

**Design Patterns** -- Static factory exceptions, input polymorphism, fluent builders, pipelines, observers for side effects, action classes, contract + concern pairs

**Models** -- Config-driven tables, constructor defaults, custom collections, computed attributes, finder trio, scope pairs

**Config Files** -- Block comments, sensible defaults, configurable models and tables, feature flags

**Service Providers** -- Declarative PackageServiceProvider API, scoped vs singleton vs bind

**Events** -- Past tense naming, constructor promotion, opt-in via config, domain-scoped

**Migrations** -- Anonymous classes, config-driven table names, stub files

**Testing** -- Pest PHP exclusively, `expect()` fluent API, in-memory SQLite, Orchestra Testbench, `beforeEach()`, query counting

**Dependencies** -- Minimal. No unnecessary packages. PHP 8.2+, current Laravel LTS + latest.

**Version Control** -- kebab-case everything, present tense commits, squash on merge

## Quick Reference

Every rule has a code example in [REFERENCE.md](REFERENCE.md). Here are the ones you'll use most:

**The Interface + Config + Factory triangle:**

```php
// 1. Interface in Contracts/
interface OrderContract { /* ... */ }

// 2. Config key
'models' => ['order' => \App\Models\Order::class]

// 3. Service provider binds via config
$this->app->bind(OrderContract::class, fn ($app) => $app->make(config('shop.models.order')));

// 4. Factory validates and resolves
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

**Testing with Pest:**

```php
it('can create an order', function () {
    $order = Order::create(['reference' => 'test']);

    expect($order)
        ->reference->toEqual('test')
        ->status->toEqual('pending');
});

it('throws when order already exists', function () {
    Order::create(['reference' => 'test']);

    expect(fn () => Order::create(['reference' => 'test']))
        ->toThrow(OrderAlreadyExists::class);
});
```

## Checklist

Before submitting any Laravel code, verify:

- `declare(strict_types=1)` at top
- All methods have typed parameters and return types
- No `else` blocks -- early returns used
- `static` not `self` for late static binding
- `$guarded = []` not `$fillable`
- Exceptions use static factory constructors
- Config-driven model and table references
- Traits compose each other, users add one
- Scopes in positive and negative pairs
- Events are opt-in, past-tense naming
- Tests use Pest `expect()` API
- Zero unnecessary logging
- Minimal comments, self-documenting code

## Files

```
SKILL.md        # Main skill file (loaded by AI agents)
REFERENCE.md    # Detailed code examples for every pattern
rules.json      # Machine-readable rules for project configs
```

## Testing

Install the skill and ask your agent to write any Laravel code. It will follow these standards automatically. Try asking it to create a model, write a test, or build a service provider.

## Contributing

Found a pattern that should be included? Open an issue or submit a pull request. Keep examples generic and framework-focused.

## License

The MIT License (MIT). Please see [License File](LICENSE.md) for more information.
