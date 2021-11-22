# Map options

This section allow to custom the main map options. This could be usefull to set and display the default location (your store or main building) when the user open the map.

### 1. Coordinates

Insert you coordinate with this format lon,lat.

`ex: -383178.82,6243567.56`

If you don't know them :
> * go to [dogeo](https://app.dogeo.fr/Projection/#/point-to-coords) web site 
> * clic on the map (your location)
> * select EPSG:3857 on the right side panel
> * on the right bottom, copy the coordinates without spaces and separate with a coma

### 2. Zoom

Insert a value from 1 to 20 to manage the default zoom level. Use a dot for a decimal value.

`ex: 6`

### 3. Url web site

Literally, insert the URL web site you want to display. When a user will click on the logo, he will be redirect to this URL.

`ex: https://jdev.fr`

# Tooltip and location options

This is the main tooltip options display when a user click onto the logo.

### 1. Title

The main title like your store name or whatever you want.

### 2. Description

A short description of the point located.

### 3. Logo or picture

Full URL (string) of the picture to display on the map location. 
This icon will be located on the previous coordinates.

`Ex: https://mywebsite/images/logo.png`

### 4. Picture size
Custom the logo or picture size render. Use a dot separator for a decimal value.

`Ex: 0.15`

### 5. HTML infos

Insert a custom HTML content to replace others infos by this.

**Example :**
```
<h2>JDev</h2>
This is Our building. <br><br>
15 rue des Frères Tilly, 22700 Perros-Guirec.<br><br>
Contact us : <a href="mailto:contact@jdev.fr">contact@jdev.fr</a>
<br><br>
<a HREF="https://jdev.fr" target="_blank">jdev.fr</a>
```

# Dataset options

### 1. File URL

To display some points like store or customers, you will need a file with a position for all of them.
By default, we work with the JSON format.

Find a model here after the first extension install (or click on the link under the field) :
`mywebsite/wp-content/plugins/map-store-location/assets/data/clients.json`

This file is also available [here](https://github.com/jdev-org/WP-map-store-locator/blob/master/assets/data/clients.json).

# Search options