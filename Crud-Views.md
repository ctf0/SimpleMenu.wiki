Special Thanx to @[LaravelDaily](https://github.com/LaravelDaily/laravel-roles-permissions-manager)

- to provide as much flexibility as possible, edit `views/vendor/SimpleMenu/pages/(framework)/shared` and combine/merge it with your main layout view.

- for routes, check `root folder/routes/Admin.php`.

- to avoid confusion, pages are showing up according to the currently active locale, for example **"fr"** so you will get only the pages where `title.fr != null`.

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