Ideas and thoughts that aren't quite ready for turning into issues.

### Outline object edges
Tags: wireframe, outline, edge
* [Add "crease edge"+"outline" detection shader](https://github.com/kaosat-dev/CoffeeSCad/issues/61)
* [Outline effect](http://stemkoski.github.io/Three.js/Outline.html)
* [Drawing mesh outlines](https://github.com/mrdoob/three.js/issues/2028)
* [Outline rendering of transparent cylinders](http://stackoverflow.com/questions/13785114/outline-rendering-of-transparent-cylinders)
* [How to make a contrast sphere?](http://stackoverflow.com/questions/17028158/three-js-how-to-make-a-contrast-sphere)
* [ThreeJS object outlines and masking](http://stackoverflow.com/questions/18408936/threejs-object-outlines-and-masking)

### Height-based 3D terrain
Tags: terrain, height-map, depth, elevation
* [Terrain building with three.js](http://blog.thematicmapping.org/2013/10/terrain-building-with-threejs.html)
* [Textural terrains with three.js](http://blog.thematicmapping.org/2013/10/textural-terrains-with-threejs.html)

### Map texture on ground / terrain
Tags: texture, material, terrain, tile
* Tiles (like Google Maps) or a single large texture of the area?
 * You need a lot of 256x256 images to cover the visible ground
 * Is there a better approach?
* Need to work out how to keep quality at zoom
* [Textural terrains with three.js](http://blog.thematicmapping.org/2013/10/textural-terrains-with-threejs.html)
* [OpenScienceMap uses vector tiles as map textures](http://www.opensciencemap.org/map/#scale=18,rot=303,tilt=36,lat=51.496,lon=-0.116)
 * Super crisp and loads fast
 * How are they doing this?
* Rendering vector data to (large?) canvas tiles
 * [Vector tiles on OSM](http://wiki.openstreetmap.org/wiki/Vector_tiles)
 * [Rendering styles for OSM](http://wiki.openstreetmap.org/wiki/Rendering)
* [Mike Bostock's vector tiles in D3](http://bl.ocks.org/mbostock/5593150)
* [Render Vector HTML5 maps using CartoDB and Carto as styling language, on top of ModestMaps](https://github.com/Vizzuality/VECNIK)
* [Mike Migurski's vector Mapnik tiles](http://openstreetmap.us/~migurski/vector-datasource/)
* [Rendering vector data to canvas using Kothic JS](https://github.com/kothic/kothic-js)

### Simplify vector outlines on the fly
* [Using something like simplify.js](http://mourner.github.io/simplify-js/)