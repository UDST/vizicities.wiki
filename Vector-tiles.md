Notes and resources for implementing vector tiles:

* [Tracking issue](https://github.com/robhawkes/vizicities/issues/20)
* [Vector tile implementation in F4](https://github.com/robhawkes/vizicities/wiki/Vector-tiles-in-F4)
* [OpenStreetMap wiki on vector tiles](http://wiki.openstreetmap.org/wiki/Vector_tiles)
* [Filtering WFS](http://docs.geoserver.org/latest/en/user/styling/sld-reference/filters.html)
* [OSM-GB WFS vector endpoint for OSM](http://www.osmgb.org.uk/osm-gb-wiki/index.php/WFS)
 * Only retrieving buildings within bounding box:
```
http://www.osmgb.org.uk/ogc/wfs?SERVICE=WFS&VERSION=1.0.0&REQUEST=GetFeature&TYPENAME=OSM-GB-Vector:Polygons27700&SRSNAME=EPSG:27700&outputFormat=json&Filter=<Filter> <And><BBOX><Box srsName='EPSG:27700'><coordinates>447901.707808,337571.014355 453015.418400,341833.260141</coordinates></Box></BBOX> <Not><PropertyIsNull><PropertyName>building</PropertyName></PropertyIsNull></Not></And></Filter>
```
* [OSM-GB WFS vector endpoint for Ordnance Survey](http://www.osmgb.org.uk/osm-gb-wiki/index.php/WFS_for_VMD)
* [Overpass API for OSM](http://wiki.openstreetmap.org/wiki/Overpass_API)
 * [Run and output Overpass API queries in the browser](http://overpass-turbo.eu)
 * [Overpass API queries](http://wiki.openstreetmap.org/wiki/Overpass_API/Language_Guide)
 * [OSM Buildings](http://osmbuildings.org) uses the Overpass API for building outlines and heights (performance seems good)
```
http://overpass-api.de/api/interpreter?data=[out:json];(way[%22building%22](51.51,-0.03,51.5175,-0.015);node(w);way[%22building:part%22=%22yes%22](51.51,-0.03,51.5175,-0.015);node(w);relation[%22building%22](51.51,-0.03,51.5175,-0.015);way(r);node(w););out;
```
* The [Overpass](https://github.com/kekscom/osmbuildings/blob/b582fa44112db8da5e119a6f9ac545f56b2c8963/src/import/OSMXAPI.js) and [GeoJSON](https://github.com/kekscom/osmbuildings/blob/b582fa44112db8da5e119a6f9ac545f56b2c8963/src/import/GeoJSON.js) import scripts for OSM Buildings are useful
* [TileStache: Generate [Topo|Geo]JSON Vector Tiles](http://mattmakesmaps.com/blog/2013/10/09/tilestache-rendering-topojson/)
* [Mapbox vector tiles](https://www.mapbox.com/blog/vector-tiles/)
* Michael Migurski's [vector tile service](http://openstreetmap.us/~migurski/vector-datasource/)
 * [Adapting d3.geo.tile to show OpenStreetMap vector tiles](http://bl.ocks.org/mbostock/5593150)
 * [TopoJSON vector maps from OSM](http://bl.ocks.org/NelsonMinar/5851197)
* [Tutorial project demonstrating making a web map with vector tiles](https://github.com/NelsonMinar/vector-river-map)
* [Converts OSM data to GeoJSON](https://github.com/tyrasd/osmtogeojson)
