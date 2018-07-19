> # Notes
>
> - to provide as much flexibility as possible, edit `views/vendor/SimpleMenu/admin/shared` and combine/merge it with your main layout view.
>
> - for `users/roles/permissions` the delete button is "disabled" because removing any will lock the current user out, however you can change that easily under the index view of each one.
>
> - all the pages will be available in both **(Page & Menu)** views, switching the locales will update the pages title if found or will fallback to whatever available.
>
> - pages now have soft delete support which will work as expected with menus, except for nesting which will be reseted.

<br>

## Pagination

currently we list all the model data as they are "without any pagination" but as the data start to grow this wont be ideal, so to solve that we just need to change the index method of the controller

  + create new controller ex.`php artisan make:controller PagesController`
  + go to `config/simpleMenu.php` and change the item controller to the newly created ex.
    ```php
    'controllers'=> [
        'pages' => '\App\Http\Controllers\PagesController',
    ]
    ```
  + make `PagesController` extends the original & add a new method `index()` with
    + not all the controllers `index()` are the same, so make sure to check the original first
    ```php
    use ctf0\SimpleMenu\Controllers\Admin\PagesController as SMPagesController;

    class PagesController extends SMRolesController
    {
        public function index()
        {
            $pages = $this->paginate($this->cache->tags('sm')->get('pages'));

            return view("{$this->adminPath}.pages.index", compact('pages'));
        }
    }
    ```

  + add to index view
    ```blade
    {{ $pages->links('vendor.pagination.bulma') }}
    ```

<br>

## User Avatar & Page Cover

atm we don't do any operations to the uploaded file & this is intentionally so you are free to decide how you want to save the image, so if you need to do any extra work on the input plz follow this points

 + create new controller ex.`php artisan make:controller ExampleController`
 + go to `config/simpleMenu.php` and change the item controller to the newly created
    ```php
    'controllers'=> [
        'pages' => '\App\Http\Controllers\ExampleController',
    ]
    ```
 + make `ExampleController` extends the original & add a new method `getImage()` with any logic you want to do on the image in here, ex.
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

<br>

## Good Practice

Ofcourse you are free to code your app the way you want, but just in-case here is some guidance to make things easier to remember.

| column name |                format                |   output   |
|-------------|--------------------------------------|------------|
| title       | title_case(some title)               | Some Title |
| route_name  | str_slug(Some Title)                 | some-title |
| action      | SomeController@camelCase(Some Title) | someTitle  |

<br>

# Views

### User
[![](https://user-images.githubusercontent.com/7388088/36959401-70827a2a-204a-11e8-982f-e745f84bc809.jpg)](https://user-images.githubusercontent.com/7388088/36959401-70827a2a-204a-11e8-982f-e745f84bc809.jpg)

### Roles
[![](https://user-images.githubusercontent.com/7388088/36959399-705142ca-204a-11e8-86d7-f9bd2dd3fe28.jpg)](https://user-images.githubusercontent.com/7388088/36959399-705142ca-204a-11e8-86d7-f9bd2dd3fe28.jpg)

### Permissions
[![](https://user-images.githubusercontent.com/7388088/36959398-701f13e0-204a-11e8-9d7c-e4a2614b252f.jpg)](https://user-images.githubusercontent.com/7388088/36959398-701f13e0-204a-11e8-9d7c-e4a2614b252f.jpg)

### Page
- support soft-deleteing
- support editing page controller directly from view
- support adding icon

[![](https://user-images.githubusercontent.com/7388088/36959397-6feeed64-204a-11e8-8ab0-00f3cb29a160.jpg)](https://user-images.githubusercontent.com/7388088/36959397-6feeed64-204a-11e8-8ab0-00f3cb29a160.jpg)

### Menu
- support editing menu page directly

[![](https://user-images.githubusercontent.com/7388088/36959396-6fbe4664-204a-11e8-8ce7-3d6f10209012.jpg)](https://user-images.githubusercontent.com/7388088/36959396-6fbe4664-204a-11e8-8ce7-3d6f10209012.jpg)