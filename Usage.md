- ***for language switcher.***
`SimpleMenu::getUrl($langCode)`
    ```blade
    {{ SimpleMenu::getUrl('en') }}
    ```

- ***for resolving routes & params for the menu list.*** `SimpleMenu::getRoute($pageRouteName, $params = null)`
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
    <a href="{{ SimpleMenu::urlRoute() }}"></a>

    // to style the active link
    // same as "request()->url() == SimpleMenu::urlRoute()"
    <a href="" class="{{ SimpleMenu::urlRouteCheck() ? 'is-active' : '' }}"></a>
    ```

    + #### Update 07/15/2017 [v1.2.0](https://github.com/ctf0/SimpleMenu/releases/tag/v1.2.0)

        > ***in case*** you have a route located in more than one place ex.**(top menu, footer menu, breadcrumb)** or you simply need a centralized place to add the above code, then
        >
        >**1-** add `@include('SimpleMenu::menu.partials.r_params')` to your views.
        >
        >**2-** because this is a partial, you can send any params just like normal [docs](https://laravel.com/docs/5.4/blade#including-sub-views)

- ***for automatic menu list render.*** `SimpleMenu::render($pages, $menuClasses = null, $routeParams = null)`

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
### MiddleWares
- the package automatically register 4 middlewares to handle all the routes but incase you want to use them anywhere else, they are
    - `localizationRedirect`
    - `localeSessionRedirect`
    - `role:roleName`
    - `perm:permName`
