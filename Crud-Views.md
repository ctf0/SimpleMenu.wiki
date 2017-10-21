# Notes

> Special Thanx to @[LaravelDaily](https://github.com/LaravelDaily/laravel-roles-permissions-manager)

- to provide as much flexibility as possible, edit `views/vendor/SimpleMenu/admin/(framework)/shared` and combine/merge it with your main layout view.

- update **User Model**
```php
use Spatie\Permission\Traits\HasRoles;

// ...

class User extends Authenticatable
{
    use HasRoles;

    protected $with = ['roles', 'permissions'];

    // ...

    // Mutator for Password
    public function setPasswordAttribute($value)
    {
        if (is_null($value)) {
            $value = $this->password;
        }

        $this->attributes['password'] = app('hash')->needsRehash($value) ? bcrypt($value) : $value;
    }
}
```

- all the app pages will be available in **(Page & Menu)** views, switching the locales will update the pages title if found or will fallback to whatever available.

# Good Practice
Ofcourse you are free to code your app the way you want, but just in-case here are the naming convention the package use.

| column name |                format                |   output   |
|-------------|--------------------------------------|------------|
| title       | title_case(some title)               | Some Title |
| route_name  | str_slug(Some Title)                 | some-title |
| action      | SomeController\camelCase(Some Title) | someTitle  |

# Views

### Roles
- edit permissions directly 

[![](https://user-images.githubusercontent.com/7388088/30623991-3bf6a4be-9dbb-11e7-8859-f90805998769.png)](https://user-images.githubusercontent.com/7388088/30623991-3bf6a4be-9dbb-11e7-8859-f90805998769.png)

### Permissions
[![](https://user-images.githubusercontent.com/7388088/30623990-3bf2ad64-9dbb-11e7-974c-a2f9a5bfef93.png)](https://user-images.githubusercontent.com/7388088/30623990-3bf2ad64-9dbb-11e7-974c-a2f9a5bfef93.png)

### Menu
- show page along with its hierarchy when adding new one
- show locale code next to pages that is available in one locale but not the other.
- depend on the item you drag, its color will change to indicate that the list has changed.

[![](https://user-images.githubusercontent.com/7388088/30623988-3bb2b812-9dbb-11e7-957f-dcc00ae8d058.png)](https://user-images.githubusercontent.com/7388088/30623988-3bb2b812-9dbb-11e7-957f-dcc00ae8d058.png)

### User
- edit permissions/roles directly 

[![](https://user-images.githubusercontent.com/7388088/30623992-3bf74a5e-9dbb-11e7-8cd2-266167205111.png)](https://user-images.githubusercontent.com/7388088/30623992-3bf74a5e-9dbb-11e7-8cd2-266167205111.png)

### Page
- added support for [tinymce](https://www.tinymce.com/)
- added support for meta_keywords
- edit permissions/roles/menu directly 

[![](https://user-images.githubusercontent.com/7388088/30623989-3beed734-9dbb-11e7-85d1-e863606cf095.png)](https://user-images.githubusercontent.com/7388088/30623989-3beed734-9dbb-11e7-85d1-e863606cf095.png)