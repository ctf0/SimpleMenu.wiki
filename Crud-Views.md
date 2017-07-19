Special Thanx to @[LaravelDaily](https://github.com/LaravelDaily/laravel-roles-permissions-manager)

- to provide as much flexibility as possible, edit the `views/vendor/SimpleMenu/pages/(framework)/shared` file and let it extend from your main layout.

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