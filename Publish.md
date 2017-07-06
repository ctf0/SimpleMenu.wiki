* migrations (`pages`, `menus`, `menu_page`, `page_permissions`)
* seeds (examples)
* views
    + `SimpleMenu::breadCrump` to display the current page breadCrumps. "[getAncestors](https://github.com/gazsp/baum#accessing-the-ancestrydescendancy-chain)"
      + in each route you'll have a `$breadCrump` variable available for you, so in your **layout** view you can add
        ```php
        @if (isset($breadCrump) && count($breadCrump))
            @include('SimpleMenu::breadCrump', ['items' => $breadCrump])
        @endif
        ```
        
    + `SimpleMenu::menu.example` for displaying the menu list.
        + internally we get all the available ***menuNames*** and its corresponding pages then we check if there is a view file equal to the menu name ex.`menu.hero` & if not we use `menu.example` instead, also in the view file you will get 2 variables

            + PAGES    : all the menu pages
            + menuName : in case you want to do something depend on menuName.

    + `SimpleMenu::langSwitcher` to display the supported locales while resolving the route params during redirection.