This option allow you to customize the default coordinate tooltip.

- pict tooltip icon -

### Field Title
A short title to identify this point like store name, company name or whatever you need.

### Field Description
Insert a short text description about this point.

### Field Icon
A string value to set the icon to display.
Could be a full web URL or a SVG data like this SVG [Example](https://raw.githubusercontent.com/jdev-org/WP-map-store-locator/master/assets/icons/restaurant-red.svg).

### Field Icon size
A value between 0 - 1 to change scale icon size.
Use a dot for decimal value. 

### Field HTML content

This field allow you to totally set the tooltip content with HTML code.
All of the previous fields will be ignored to use this HTML content.

_Example:_

```
<strong>This is a HTML content</strong>
<div>   <strong>JDev</strong> </div>
<div>This is Our building. </div>
<div>15 rue des Frères Tilly, 22700 Perros-Guirec. </div>
<div>Email: <a href="" target="_blank"></a></div>
```

... will show :

![](https://github.com/jdev-org/WP-map-store-locator/blob/master/doc/img/tooltip_html.png)