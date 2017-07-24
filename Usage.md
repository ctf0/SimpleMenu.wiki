- ***for language switcher.***
`SimpleMenu::getUrl($langCode)`
    ```blade
    {{ SimpleMenu::getUrl('en') }}
    ```

- ***for resolving routes & params for the menu list.***
`SimpleMenu::getRoute($pageRouteName, $params = null)`
    ```php
    @php
        // same as "route($page->route_name)"
        $route = SimpleMenu::getRoute($page->route_name);

        // resolve routes with params
        $route = SimpleMenu::getRoute($page->route_name, [
            'about'      => ['name'=>'hello'],
            'contact-us' => ['name'=>'there'],
        ]);
    @endphp
    ```

- ***for automatic menu list render.***
`SimpleMenu::render($pages, $menuClasses = null, $routeParams = null)`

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

- ***for retrieving any page params*** like (**template, title, body, desc, breadCrumb**) use `extract(SimpleMenu::getRouteData('the-route-name'));`

> or
> - if you followed the naming convention as in [Good Practice](https://github.com/ctf0/SimpleMenu/wiki/Crud-Views#good-practice) and you are inside the `page action method`, you can instead use `extract(SimpleMenu::getRouteData(kebab_case('theCurrentMethodName')));`
>
>    | method name |          format         | output = route_name |
>    |-------------|-------------------------|---------------------|
>    | contactUs   | kebab_case('contactUs') | contact-us          |

---

### Update 07/15/2017 [v1.2.0](https://github.com/ctf0/SimpleMenu/releases/tag/v1.2.0)

- ***in case*** you have a route located in more than one place ex.**(top menu, footer menu, breadcrumb)** then

    >**1-** add `@include('SimpleMenu::menu.partials.r_params')` to your views.
    >
    >**2-** to use with links, ex.
    >
    > `SimpleMenu::urlRouteCheck()` same as `request()->url() == SimpleMenu::urlRoute()`
    > ```blade
    ><a href="{{ SimpleMenu::urlRoute() }}" class="{{ SimpleMenu::urlRouteCheck() ? 'is-active' : '' }}">
    >    {{ $page->title }}
    ></a>
    >```
    >
    >**3-** because this is a partial, it means you can send any params just like normal [docs](https://laravel.com/docs/5.4/blade#including-sub-views)
