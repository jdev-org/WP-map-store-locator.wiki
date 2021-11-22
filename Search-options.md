![](https://github.com/jdev-org/WP-map-store-locator/blob/master/doc/img/searchbar.png)

If you need to display many points on the map (e.g customers, store), you maybe have to search them around a location.
This is a dedicated part to set the search options correctly.

_Example :_

> A potential customer needs to locate the store around his friends city. By the search, he could search and find many stores.

### Icon URL

Set a string URL to display the selected result on the map.

> You could use a complete SVG path (not easy)


### Icon size

A value between 0 - 1 to change scale icon size. Use a dot for decimal value.

### Results number

This integer value will limit the response number.

See [photon API](https://github.com/komoot/photon) to get more details about the `limit` param.

### location bias

This field describes how much the prominence of a result should still be taken into account. Sensible values go from 0.0 (ignore prominence almost completely) to 1.0 (prominence has approximately the same influence).

See [photon API](https://github.com/komoot/photon) to get more details about the `location_bias_scale ` param.



### Example

Here, we have search `Rennes` location and found many stores !
![](https://github.com/jdev-org/WP-map-store-locator/blob/master/doc/img/search_result.PNG)
