# Prerequisits

The first thing you need is your database at Recombee and the corresponding secret key. Create a free instant account at [recombee.com](https://www.recombee.com/), if you don’t have one yet.

**This package requires:**
- **[PHP 8.0+](https://php.net/releases/)**
- **[Laravel 8.0+](https://github.com/laravel/laravel)**

# Installation

You can install the package via composer:

```bash
composer require jbaron-mx/laravel-recombee
```

After installing, you should publish the configuration file with:

```bash
php artisan vendor:publish --tag="laravel-recombee-config"
```

# Setup

Set your Recombee `database`, `token`, and `region` settings within your application's `.env` file:

```bash
RECOMBEE_DATABASE="my-store"
RECOMBEE_TOKEN="token"
RECOMBEE_REGION="us-west"
```

Add your Eloquent models to `config/recombee.php`:
```php
'user' => App\Models\User::class,
'item' => App\Models\Item::class,
```

Finally, apply the `Baron\Recombee\Recommendable` trait to your `User` and `Item` models:

```php
use Baron\Recombee\Recommendable;

class User extends Authenticatable
{
    use Recommendable;
    ...
```

```php
use Baron\Recombee\Recommendable;

class Item extends Model
{
    use Recommendable;
    ...
```