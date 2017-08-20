# Notes

> Special Thanx to @[LaravelDaily](https://github.com/LaravelDaily/laravel-roles-permissions-manager)

- to provide as much flexibility as possible, edit `views/vendor/SimpleMenu/admin/(framework)/shared` and combine/merge it with your main layout view.

- update **User Model**
```php
<?php

namespace App;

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

___

# Roles
- edit permissions directly 

![](https://cl.ly/0k2I0i012h27/roles.png)
# Permissions
![](https://cl.ly/3V2x1z0s3U1W/perms.png)
# Menu
- added support for page re-order
- added support for removing page or page-nest
- added support for adding new pages to the menu
- dis-allow self nesting/duplication inside the same page list
- show page along with its hierarchy when adding new one
- show locale code next to pages that is available in one locale but not the other.

![](https://cl.ly/1H1N2i0y1h0d/menus.png)
# User
- edit permissions/roles directly 

![](https://cl.ly/0d3h3C3s2X2N/users.png)
# Page
- added support for [tinymce](https://www.tinymce.com/)
- added support for menu assigning.
- show menu names
- show multi-locales availability
- show template name
- show route name
- edit permissions/roles/menu directly 

![](https://cl.ly/1p2X252D2a0B/pages.png)