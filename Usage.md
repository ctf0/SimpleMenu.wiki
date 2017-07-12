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
    * if you have any routes with params within the `breadCrumb view` you will have to include them in that view as well as above. "if you know a way to share route params across all views, plz msg me"

- ***for automatic menu list render.*** 
`SimpleMenu::render($pages, $menuClasses = null, $routeParams = null, $url)`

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
        ],
        request()->url()
    ) !!}
    ```