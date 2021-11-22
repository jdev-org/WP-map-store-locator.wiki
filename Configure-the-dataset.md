To display some many points on the map, we need to get the features (store, building, restaurant, others...) from a JSON file.


### Field file URL

JSON File URL from web or server to load features.

See [the default example](https://raw.githubusercontent.com/jdev-org/WP-map-store-locator/master/assets/data/clients.json) to construct your own file.

To set a different icon according to a specific type value, don't forget to add a `code_categorie` field for each feature (see [type](https://github.com/jdev-org/WP-map-store-locator/wiki/Configure-the-dataset#types-fields) and [symbol](https://github.com/jdev-org/WP-map-store-locator/wiki/Configure-the-dataset#symbol-fields) property). 

> Points needs to be projected with the SRS [EPSG:4326](https://epsg.io/4326).


### Icon size

A value between 0 - 1 to change scale icon size. Use a dot for decimal value.

### Types fields
Set a specific value of the mandatory `code_categorie` field.
This value will be catch by the plugin and each feature with this value will be display with the same icon (see [symbol](https://github.com/jdev-org/WP-map-store-locator/wiki/Configure-the-dataset#symbol-fields) property).


- pict type symbol

_Example :_

> From the client.json example file, we need to display many icon according to a specific type of feature. So, the field to get the type is named code_categorie. Then, for rennes feature, the type value will be `CHR`.`


### Symbol fields

Each symbol field have a number. This number is usefull to link an icon with a specific type value.

So, `Type1 `value will be display with the `Symbol1` icon. Same for the next `Type2 `with `Symbol2`.

For the symbol, set the full string URL to get the JPEG, PNG, SVG ([see example](https://raw.githubusercontent.com/jdev-org/WP-map-store-locator/master/assets/icons/embassy-orange.svg)) icon from the web or the server.

> You could use entire data SVG definition (not easy)

![](https://github.com/jdev-org/WP-map-store-locator/blob/master/doc/img/type_icon.PNG)