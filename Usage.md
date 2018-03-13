## Views

- ***for language switcher.***
`SimpleMenu::getUrl($langCode)`
    ```blade
    {{ SimpleMenu::getUrl('en') }}
    ```
<br>

- ***for resolving routes & params for the menu list.*** <br>
`SimpleMenu::getRoute($pageRouteName, $params = null)`
    ```blade
    @php
        // same as "route($page->route_name)"
        SimpleMenu::getRoute($page->route_name);

        // resolve routes with params
        SimpleMenu::getRoute($page->route_name, [
            'about'      => ['name'=>'hello'],
            'contact-us' => ['name'=>'there'],
        ]);
    @endphp

    // to resolve url
    <a href="{{ SimpleMenu::routeUrl() }}">{{ $page->title }}</a>

    // to style the active link
    <a href="{{ SimpleMenu::routeUrl() }}" 
       class="{{ SimpleMenu::isActiveRoute() ? 'is-active' : '' }}">
       {{ $page->title }}
    </a>
    ```

    + ***in case*** you have a route located in more than one place <br>
ex.**(top menu, footer menu, breadcrumb)** <br>
or you simply need a centralized place to add the above code, then

        >**1-** add `@include('SimpleMenu::menu.partials.r_params')` to your views. [example](https://github.com/ctf0/SimpleMenu/blob/master/src/resources/views/menu/example.blade.php)
        >
        >**2-** because this is a partial, you can send any params just like normal [docs](https://laravel.com/docs/5.4/blade#including-sub-views)
<br>

- ***for automatic menu list render.*** <br>
`SimpleMenu::render($pages, $menuClasses = null, $routeParams = null)`
    + [here](https://github.com/ctf0/SimpleMenu/wiki/Publish#views) is where `$PAGES` come from 

    ```php
    // the $menuClasses could be
    // "null" for not including any classes
    // "config" for using the ones under "simpleMenu.listClasses"
    // or added manually as below
    {!! SimpleMenu::render (
        $PAGES,
        ['ul' => 'menu-list', 'li' => 'list-item', 'a' => 'is-active'],
        [
          'contact-us' => ['name'=>'test']
        ]
    ) !!}
    ```
<br>

- ***for retrieving page params*** <br>
like (**template, title, body, desc, meta, cover, breadCrumb, middlewares, roles, permissions**) <br>
use `extract(SimpleMenu::getRouteData('the-route-name'));`

> - if you followed the naming convention as in [Good Practice](https://github.com/ctf0/SimpleMenu/wiki/Crud-Views#good-practice) and you are inside a page method, you can instead use `extract(SimpleMenu::getRouteData(kebab_case('theCurrentMethodName')));`
>
>    | method name |          format         | output = route_name |
>    |-------------|-------------------------|---------------------|
>    | contactUs   | kebab_case('contactUs') | contact-us          |
>
> - also to make sure you get a clean route middleware, combine/merge the <u>middlewares, roles, permissions</u> through
>   ```php
>   array_filter(array_flatten([$middlewares, $roles, $permissions]));
>   ```
<br>

## MiddleWares

- the package automatically register 4 middlewares to handle all the routes but incase you want to use them anywhere else, they are
    - `localizationRedirect`
    - `localeSessionRedirect`
    - `role:roleName`
    - `perm:permName`


## Events
- in case you are using some package that caches the response and you need to invalidate the cache when any of the package **CRUD** operations is fired, you can listen to
    + `sm-menus.cleared`
    + `sm-pages.cleared`
    + `sm-users.cleared`
    + `sm-perms.cleared`

    or in one go through
    ```php
    Event::listen('sm-*', function () {
        // do something
    });
    ```

## Models

all the models the package use are cached, which you can access through

- pages: `app('cache')->tags('sm')->get('pages')`
- menus: `app('cache')->tags('sm')->get('menus')`
- users: `app('cache')->get('sm-users')`