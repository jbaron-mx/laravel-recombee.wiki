# Configuring Recommendable Data

By default, the entire `toArray` form of a given model will be persisted to Recombee. If you would like to customize the data that is synchronized to the database, you may override the `toRecommendableArray` method on the model:

```php
class User extends Authenticatable
{
    use Recommendable;
    ...

    public function toRecommendableArray()
    {
        return [
            'name' => $this->name,
            'age' => $this->age,
            'active' => $this->active,
        ];
    }
```

Additionally, by default, all data properties will be persisted as string types to Recombee. If you would like to customize the types, you may override the `toRecommendableProperties` method on the model:

> Please visit [Recombee's API docs](https://docs.recombee.com/api.html#add-user-property) for all valid property types.

```php
class User extends Authenticatable
{
    use Recommendable;
    ...

    public function toRecommendableProperties()
    {
        return [
            'name' => 'string',
            'age' => 'int'
            'active' => 'boolean',
        ];
    }
```

# Modifying the Import Query

If you would like to modify the query that is used to retrieve all of your models for batch importing, you may define a `makeAllRecommendableUsing` method on your model. This is a great place to add any eager relationship loading that may be necessary before importing your models:

```php
use  Illuminate\Database\Eloquent\Builder;

class User extends Authenticatable
{
    use Recommendable;
    ...
	
    protected function makeAllRecommendableUsing(Builder $query)
    {
        return $query->with('country');
    }
```