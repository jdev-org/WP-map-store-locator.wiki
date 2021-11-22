To display some many points on the map, we need to get the features (store, building, restaurant, others...) from a JSON file.


### Field file URL

JSON File URL from web or server to load features.

See [the default example](https://raw.githubusercontent.com/jdev-org/WP-map-store-locator/master/assets/data/clients.json) to construct your own file.

Points needs to be projected with the SRS [EPSG:4326](https://epsg.io/4326).

### Icon size

A value between 0 - 1 to change scale icon size. Use a dot for decimal value.

### Types fields

A type value should be a attribute feature value.

_Example :_

> From the client.json example file, we need to display many icon according to a specific type of feature. So, the field to get the type is named code_categorie`. For rennes feature, the type value will be `CHR`.`

So, a type field value is the feature field name to display.
