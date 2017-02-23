# Blick utilities

## Responsive menu
We have designed and developed a responsive menu that, without any html modification, changes its behavior from desktop to mobile devices.
![Desktop menu](http://i64.tinypic.com/wmif4m.png)
![Mobile menu](http://i66.tinypic.com/2v93g41.png)

Unfortunately, this menu still requires some configuration to work properly.

* Firstly, you need to modify src/styl/partials/navbar.styl to customize the colours, margins and sizes of the elements (all the lines that need to be modified are commented with // Change).
* You need to manually find the optimal resolution for this change to happen, by using your developer tools.
* Once that you have found the optimal resolution, you need to edit both src/styl/partials/navbar.styl and src/js/menu.js to set that resolution inside media the proper media query.

## AJAX forms