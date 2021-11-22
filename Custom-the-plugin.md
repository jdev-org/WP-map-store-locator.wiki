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
### 2. Icons size

Insert a value from 1 to 20 to manage all icons size.

This option will apply the same size for each feature icon. By feature, you have to understand one place set in the JSON file (e.g store, building, customer, etc.).

Use a dot to separate decimal value like `0.2`.

### 3. Symbol and type

Type and Symbole fields are usefull to represent a type value with a specific symbol.
For example, we could represent Type1  (restaurant) with a specific Symbol1 (restaurant icon). This allow to show a second Type2 (bar) with a specific Symbol2 icon (other icon to show a bar type).

Currently, only 3 types are availables.

> 1. Get type value from a feature field attribute
> 2. Use full symbol URL from your server or full web icon URL

# Search options

When you select a result, the map will show the location of the result. This location will be display with a specific icon (use previous Icon URL and size to custom this.)

### 1. Icon URL

Full string URL from server or web site. This URL will be use to represent the point style.

### 2. Icon size

Custom the logo or picture size rendering. Use a dot separator for a decimal value.
`Ex: 0.15`

### 3. Max result number

The maximum number of possibility the search could return.
Use a full integer value (`ex: 3`).

### 4. Proximity

Use a value between 0 - 10 to search result by proximity or not. User a doc to separate decimal value.