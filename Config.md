* models (`ctf0\SimpleMenu\Models\Menu` & `ctf0\SimpleMenu\Models\Page`)
* migrations (`pages`, `menus`, `menu_page`, `page_permissions`)
* seeds (examples)
* views
    + `SimpleMenu::breadCrump.example` to display the current page breadCrumps.
    + `SimpleMenu::menu.example` for manually formating the menu list the way you want.
        + internally we get all the available ***menuNames*** and it corresponding pages then we check if there is a view file equal to the menu name ex.`menu.hero` & if not we use `menu.example` instead, in the view file you will get 2 variables

            + PAGES : all the menu pages
            + menuName : to make sure each menu item have its correct descendants.

    + `SimpleMenu::langSwitcher.example` to display the supported locales while resolving the route Params during redirection.
* config (`simpleMenu.php`)

    ```php
    return [
        /*
         * the name of the main route '/',
         * make sure you have a row in ur db with a `route_name = the below`
         */
        'mainRouteName'=> 'home',

        /*
         * the menu list classes to be used for "render()"
         */
        'listClasses' => [
            'ul' => 'menu-list',
            'li' => 'list-item',
            'a'  => 'is-active',
        ],

        /*
         * the var name to share it across views
         */
        'viewVar' => 'menu',

        /*
         * the path where we will save the route list for multiLocal route resolving
         */
        'routeListPath' => storage_path('logs/simpleMenu.php'),

        /*
         * if url is empty (ex.'/') should we use a slugged title instead ?
         */
        'useTitleForUrl' => false,

        /*
         * what happens when a route is available in one locale "en" but not in another "fr"
         * add either 'home' or 'error'
         */
        'unFoundLocalizedRoute' => 'error',

        /*
         * pages controller namespace
         */
        'pagesControllerNS'=> 'App\Http\Controllers',
    ];
    ```