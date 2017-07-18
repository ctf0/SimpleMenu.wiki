* migrations (`pages`, `menus`, `menu_page`, `page_permissions`)
* seeds (examples)
* views
    + `SimpleMenu::menu.example` for displaying the menu list.
        + internally we get all the available ***menuNames*** and its corresponding pages then we check if there is a view file equal to the menu name ex.`menu.hero` & if not we use `menu.example` instead, also in the view file you will get 2 variables

            + $PAGES    : all the menu pages
            + $menuName : in case you want to do something depend on menuName.

    + `SimpleMenu::menu.partials.r_params` to resolve route params across several views [Check](https://github.com/ctf0/SimpleMenu/wiki/Usage#update-07152017).

    + `SimpleMenu::menu.partials.nested` to render the ancestors of each menu item.

    + `SimpleMenu::breadCrump` to display the current page breadCrumps. "[getAncestors](https://github.com/gazsp/baum#accessing-the-ancestrydescendancy-chain)"
      + with each route you'll have a `$breadCrump` variable available for you, so in your **layout** view you can add
        ```php
        @if (isset($breadCrump) && count($breadCrump))
            @include('SimpleMenu::breadCrump', ['items' => $breadCrump])
        @endif
        ```

    + `SimpleMenu::langSwitcher` to display the supported locales while resolving the route params during redirection.
