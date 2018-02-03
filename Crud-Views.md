# Notes

- to provide as much flexibility as possible, edit `views/vendor/SimpleMenu/admin/(framework)/shared` and combine/merge it with your main layout view.

- for `users/roles/permissions` the delete button is "disabled" because removing any will lock the current user out, however you can change that easily under the index view of each one.

- all the pages will be available in both **(Page & Menu)** views, switching the locales will update the pages title if found or will fallback to whatever available.

- pages now have soft delete support which will work as expected with menus, except for nesting which will be reseted.

## User Avatar & Page Cover

atm we don't do any operations to the uploaded file & this is intentionally so you are free to decide how you want to save the image, so if you need to do any extra work on the input plz follow this points
 + create new controller ex.`php artisan make:controller ExampleController`
 + go to `config/simpleMenu.php` and change the `controllers` controller to the newly created
    ```php
    'controllers'=> [
        // add namespace after `App\Http\Controllers\`
        'pages' => 'ExampleController',
    ]
    ```
 + make `ExampleController` extends the original.
 + add a new method `getImage()` and add any operation logic you want to do on the image in here, ex
    ```php
    use ctf0\SimpleMenu\Controllers\Admin\PagesController;
    
    class ExampleController extends PagesController 
    {
        protected function getImage($img)
        {
            // https://davidwalsh.name/data-uri-php
            $imageData = base64_encode(file_get_contents($img->getPath()));
            $src       = 'data: ' . $img->getMimeType() . ';base64,' . $imageData;

            return $src;
        }
    }
    ```

## Good Practice

Ofcourse you are free to code your app the way you want, but just in-case here are the naming convention the package use.

| column name |                format                |   output   |
|-------------|--------------------------------------|------------|
| title       | title_case(some title)               | Some Title |
| route_name  | str_slug(Some Title)                 | some-title |
| action      | SomeController@camelCase(Some Title) | someTitle  |

<br>

# Views

### Page
- index
    + edit permissions/roles/menu directly 
    + show page full url
    + show page middlewares
    + added support to multi items delete
    + added support for column sorting
    + added search

- create/edit
    + added support for meta_keywords
    + added support for adding a cover
    + added support for adding extra middlewares
    + controller is now fully dynamic, add any namespace you want
    + template is now fully dynamic, add anything ex.`abc.xyz` or `vendor::xyz`
    + added support for editing the page controller directly from the browser.

[![](https://user-images.githubusercontent.com/7388088/30623989-3beed734-9dbb-11e7-85d1-e863606cf095.png)](https://user-images.githubusercontent.com/7388088/30623989-3beed734-9dbb-11e7-85d1-e863606cf095.png)

### Menu
- index
    + added support to multi items delete
    + added search

- create/edit
    + show the page along with its nested hierarchy when adding it to menu
    + depend on the item you drag, its color will change to indicate that the list has changed.

[![](https://user-images.githubusercontent.com/7388088/30623988-3bb2b812-9dbb-11e7-957f-dcc00ae8d058.png)](https://user-images.githubusercontent.com/7388088/30623988-3bb2b812-9dbb-11e7-957f-dcc00ae8d058.png)

### User
- index
    + edit permissions/roles directly
    + added support for column sorting
    + added support to multi items delete
    + added search

- create/edit
    + added support for adding an avatar

[![](https://user-images.githubusercontent.com/7388088/30623992-3bf74a5e-9dbb-11e7-8cd2-266167205111.png)](https://user-images.githubusercontent.com/7388088/30623992-3bf74a5e-9dbb-11e7-8cd2-266167205111.png)

### Roles
- edit permissions directly 
- added support for column sorting
- added support to multi items delete
- added search

[![](https://user-images.githubusercontent.com/7388088/30623991-3bf6a4be-9dbb-11e7-8859-f90805998769.png)](https://user-images.githubusercontent.com/7388088/30623991-3bf6a4be-9dbb-11e7-8859-f90805998769.png)

### Permissions
- added support for column sorting
- added support to multi items delete
- added search

[![](https://user-images.githubusercontent.com/7388088/30623990-3bf2ad64-9dbb-11e7-974c-a2f9a5bfef93.png)](https://user-images.githubusercontent.com/7388088/30623990-3bf2ad64-9dbb-11e7-974c-a2f9a5bfef93.png)
