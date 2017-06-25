* models (`ctf0\SimpleMenu\Models\Menu` & `ctf0\SimpleMenu\Models\Page`)
* migrations (`pages`, `menus`, `menu_page`, `page_permissions`)
* seeds (examples)
* views
    + `SimpleMenu::breadCrump` to display the current page breadCrumps.
      + in each route you'll have a `$breadCrump` variable available for you, so in your **layout** view you can add
        ```php
        @if (isset($breadCrump) && count($breadCrump))
            <div class="column">
                @include('SimpleMenu::breadCrump', ['items' => $breadCrump])
            </div>
        @endif
        ```
        
    + `SimpleMenu::menu.example` for manually formatting the menu list the way you want.
        + internally we get all the available ***menuNames*** and it corresponding pages then we check if there is a view file equal to the menu name ex.`menu.hero` & if not we use `menu.example` instead, also in the view file you will get 2 variables

            + PAGES    : all the menu pages
            + menuName : to make sure each menu item have its correct descendants.

    + `SimpleMenu::langSwitcher` to display the supported locales while resolving the route Params during redirection.