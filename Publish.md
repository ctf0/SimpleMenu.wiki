* migrations (`pages`, `menus`, `menu_page`)
* seeds (examples)
* views (***Navigation***)
    + `SimpleMenu::menu.example` for displaying the menu list.
        + internally we get all the available ***menuNames*** and its corresponding pages then we check if there is a view file equal to the menu name ex.`menu.hero` & if not we use `menu.example` instead, also in the view file you will get 2 variables

            + $PAGES    : all the menu pages
            + $menuName : in case you want to do something depend on menuName.

    + `SimpleMenu::menu.partials.r_params` to resolve route params across several views [Check](https://github.com/ctf0/SimpleMenu/wiki/Usage#update-07152017-v120).

    + `SimpleMenu::menu.partials.nested` to render the ancestors of each menu item.

    + `SimpleMenu::breadCrumb` to display the current page breadCrumbs. "[getAncestors](https://github.com/gazsp/baum#accessing-the-ancestrydescendancy-chain)"
      + with each route you'll have a `$breadCrumb` variable available for you, so in your **layout** view you can add
        ```php
        @if (isset($breadCrumb) && count($breadCrumb))
            @include('SimpleMenu::breadCrumb', ['items' => $breadCrumb])
        @endif
        ```

    + `SimpleMenu::langSwitcher` to display the supported locales while resolving the route params during redirection.

---

* views (***Crud***)
    + check `routes/Admin.php` for routes.
    + `resources/assets/vendor/SimpleMenu`
        + `Vue.component('PageComp', require('./../vendor/SimpleMenu/js/components/pages.vue'));`
        + `Vue.component('MenuComp', require('./../vendor/SimpleMenu/js/components/menus.vue'));`
        + `Vue.component('MenuChild', require('./../vendor/SimpleMenu/js/components/_nested.vue'));`
        + `@import "../vendor/SimpleMenu/sass/style";`
    + `resources/lang/vendor/SimpleMenu`.
    + for styling we use ***bulma*** so install it aswell, or
    
        > <u>Use another Framework</u>
        >
        > - duplicate `views/vendor/SimpleMenu/admin/bulma` and rename it to the framework you want ex.`bootstrap`
        > - set `framework` under `config/simpleMenu` to the framework name ex.`bootstrap`
        > - start editing the new files.
        >
        > after you are done, maybe you can send me a PR so everyone else can benefit from it :trophy: