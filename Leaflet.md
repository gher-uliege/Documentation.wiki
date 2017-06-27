[Leaflet](http://leafletjs.com/) is an open-source JavaScript library
for mobile-friendly interactive maps.

### Base layers

Issue a command such as:
```javascript
L.tileLayer('http://{s}.tile.osm.org/{z}/{x}/{y}.png', {
    attribution: '&copy; <a href="http://osm.org/copyright">OpenStreetMap</a> contributors'
}).addTo(map);
```
Available layers (simply copy the javascript code corresponding to the layer):   
https://leaflet-extras.github.io/leaflet-providers/preview/

More info:    
http://leafletjs.com/reference-1.0.3.html#tilelayer

### WMS

Straightforward if you have a Web Map Service.    
Example with [SOCIB](https://www.socib.es) salinity from operational model

```javascript
var wmopWMS = "http://thredds.socib.es/thredds/wms/operational_models/oceanographical/hydrodynamics/model_run_aggregation/wmop/wmop_best.ncd";
var wmopTemperatureLayer = L.tileLayer.wms(wmopWMS, {
				layers: 'salt',
}).addTo(map)
```
More info:    
http://leafletjs.com/reference-1.0.3.html#tilelayer-wms

### GeoJSON layers

#### From shape files

-   Download files from [GADM](http://www.gadm.org/download)
-   Open the shape file with [QGIS](http://www.qgis.org/en/site/)
-   Click on **Layer** / **Save as...** and in the window chose
    EPSG:4326 (WGS84) as the **Selected CRS**.

![qgisconversion](https://user-images.githubusercontent.com/11868914/27580222-48df7846-5b2a-11e7-82f0-6ed1aa8c9d6f.png)