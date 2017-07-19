Special Thanx to @[LaravelDaily](https://github.com/LaravelDaily/laravel-roles-permissions-manager)

# Roles
...
# Permissions
...
# Menu
...
# User
- add to `App\User` model
```php
// Mutator for Password
public function setPasswordAttribute($value)
{
    $this->attributes['password'] = app('hash')->needsRehash($value) ? Hash::make($value) : $value;
}
```
...
# Page
...