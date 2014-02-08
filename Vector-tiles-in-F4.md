Given the [following location](http://map.f4-group.com/#lat=51.5026557&lon=-0.0189095&zoom=17&camera.theta=46.94&camera.phi=-66.406):

```
http://map.f4-group.com/#lat=51.5026557&lon=-0.0189095&zoom=17&camera.theta=46.94&camera.phi=-66.406
```

F4 will request features at zoom level 16 (always) from the server using a standard tile-based approach (like Google Maps):

```
http://data.map.f4-group.com/buildings/16/32766/21794?query=%7B%22maxage%22%3A43200%2C%22straightSkeleton%22%3A1%7D

GET /buildings/16/32764/21794?query=%7B%22maxage%22%3A43200%2C%22straightSkeleton%22%3A1%7D HTTP/1.1
Host: data.map.f4-group.com
Connection: keep-alive
Cache-Control: no-cache
Pragma: no-cache
Accept: text/plain, */*; q=0.01
Origin: http://map.f4-group.com
User-Agent: Mozilla/5.0 (Macintosh; Intel Mac OS X 10_9_1) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/32.0.1700.107 Safari/537.36
Referer: http://map.f4-group.com/
Accept-Encoding: gzip,deflate,sdch
Accept-Language: en-GB,en-US;q=0.8,en;q=0.6
```

With a response of (pretty printed):

```
HTTP/1.1 200 OK
X-Powered-By: Express
Access-Control-Allow-Origin: *
Access-Control-Allow-Headers: X-Requested-With, Content-Type, If-None-Match, If-Modified-Since
Cache-Control: public,max-age=43200
Content-Type: application/json; charset=utf-8
ETag: e73a86f1b3ec98f9063a98bec9d6b662
Content-Encoding: gzip
Content-Length: 3445
Accept-Ranges: bytes
Date: Sat, 08 Feb 2014 12:05:56 GMT
X-Varnish: 1810881454 1810834051
Age: 3537
Via: 1.1 varnish
Connection: keep-alive

[
  {
    "osm_id": 187272270,
    "building": "yes",
    "z_order": 0,
    "way_area": 363.046,
    "way": "POLYGON((-1837.19 6710324.21,-1830.91 6710358.08,-1820.49 6710356.15,-1826.89 6710322.29,-1837.19 6710324.21))",
    "final_area": 363.045900001135,
    "centroid": "POINT(-1828.86369080879 6710340.21452588)",
    "parts_quantity": 0,
    "queryType": "polygon"
  },
  {
    "osm_id": 31834101,
    "building": "yes",
    "z_order": 0,
    "way_area": 469.687,
    "way": "POLYGON((-2239.16 6710248.78,-2234.15 6710296.6,-2224.43 6710295.58,-2229.45 6710247.76,-2239.16 6710248.78))",
    "final_area": 469.686599998472,
    "centroid": "POINT(-2231.79705692688 6710272.18405539)",
    "parts_quantity": 0,
    "queryType": "polygon"
  },
  {
    "osm_id": 189217405,
    "building": "yes",
    "name": "Canary Quarter",
    "z_order": 0,
    "way_area": 6885.5,
    "way": "POLYGON((-2368.72 6710029.31,-2344.61 6710029.21,-2338.28 6709900.01,-2229.6 6709904.79,-2229.6 6709898.81,-2225.42 6709897.02,-2220.04 6709874.94,-2249.9 6709876.73,-2361.25 6709872.24,-2368.72 6710029.31))",
    "final_area": 6885.50189993231,
    "centroid": "POINT(-2320.28117370175 6709922.90704771)",
    "parts_quantity": 0,
    "queryType": "polygon"
  },
  {
    "osm_id": 31832222,
    "addr:housenumber": "2",
    "building": "apartments",
    "name": "Discovery Dock East",
    "z_order": 0,
    "way_area": 3795.14,
    "way": "POLYGON((-2079.92 6710447.62,-2074.62 6710475.66,-1995.7 6710460.76,-2010.55 6710382.16,-2039.26 6710387.6,-2029.71 6710438.14,-2079.92 6710447.62))",
    "final_area": 3795.14310000375,
    "centroid": "POINT(-2030.80626738121 6710436.74794967)",
    "addr:street": "South Quay Square",
    "addr:postcode": "E14 9RU",
    "parts_quantity": 0,
    "queryType": "polygon"
  },
  ...
]
```

They also request image tiles for textures:

```
http://tiles1.map.f4-group.com/tiles/Veolia3D_Textured/16/32764/21794.png
```

![](http://tiles1.map.f4-group.com/tiles/Veolia3D_Textured/16/32764/21794.png)

And [query requests](http://data.map.f4-group.com/query/details1?query=%7B%22maxage%22%3A43200%2C%22union%22%3A%7B%2240%22%3A%7B%22landuse%22%3A%22construction%22%7D%2C%2241%22%3A%7B%22%24or%22%3A%7B%22natural%22%3A%5B%22heath%22%2C%22scrub%22%5D%2C%22landuse%22%3A%22plant_nursery%22%7D%7D%2C%2242%22%3A%7B%22%24or%22%3A%7B%22landuse%22%3A%22cemetery%22%2C%22amenity%22%3A%22grave_yard%22%7D%7D%2C%2243%22%3A%7B%22%24or%22%3A%7B%22landuse%22%3A%5B%22forest%22%2C%22orchard%22%5D%2C%22natural%22%3A%5B%22tree%22%2C%22wood%22%2C%22tree_row%22%5D%7D%7D%2C%2244%22%3A%7B%22landuse%22%3A%22vineyard%22%7D%7D%2C%22removeInnerStuff%22%3Atrue%2C%22type%22%3A%5B%22point%22%2C%22line%22%2C%22polygon%22%5D%2C%22intersection%22%3A%22POLYGON(+(-1834.49+6709948.09%2C+-1222.99+6709948.09%2C+-1222.99+6709336.59%2C+-1834.49+6709336.59%2C+-1834.49+6709948.09)+)%22%2C%22format%22%3A%7B%22out%22%3A%22wkt%22%7D%7D) for natural features land use (unsure where the intersect coordinates come from):

```
http://data.map.f4-group.com/query/details1?query=%7B%22maxage%22%3A43200%2C%22union%22%3A%7B%2240%22%3A%7B%22landuse%22%3A%22construction%22%7D%2C%2241%22%3A%7B%22%24or%22%3A%7B%22natural%22%3A%5B%22heath%22%2C%22scrub%22%5D%2C%22landuse%22%3A%22plant_nursery%22%7D%7D%2C%2242%22%3A%7B%22%24or%22%3A%7B%22landuse%22%3A%22cemetery%22%2C%22amenity%22%3A%22grave_yard%22%7D%7D%2C%2243%22%3A%7B%22%24or%22%3A%7B%22landuse%22%3A%5B%22forest%22%2C%22orchard%22%5D%2C%22natural%22%3A%5B%22tree%22%2C%22wood%22%2C%22tree_row%22%5D%7D%7D%2C%2244%22%3A%7B%22landuse%22%3A%22vineyard%22%7D%7D%2C%22removeInnerStuff%22%3Atrue%2C%22type%22%3A%5B%22point%22%2C%22line%22%2C%22polygon%22%5D%2C%22intersection%22%3A%22POLYGON(+(-1834.49+6709948.09%2C+-1222.99+6709948.09%2C+-1222.99+6709336.59%2C+-1834.49+6709336.59%2C+-1834.49+6709948.09)+)%22%2C%22format%22%3A%7B%22out%22%3A%22wkt%22%7D%7D

GET /query/details1?query=%7B%22maxage%22%3A43200%2C%22union%22%3A%7B%2240%22%3A%7B%22landuse%22%3A%22construction%22%7D%2C%2241%22%3A%7B%22%24or%22%3A%7B%22natural%22%3A%5B%22heath%22%2C%22scrub%22%5D%2C%22landuse%22%3A%22plant_nursery%22%7D%7D%2C%2242%22%3A%7B%22%24or%22%3A%7B%22landuse%22%3A%22cemetery%22%2C%22amenity%22%3A%22grave_yard%22%7D%7D%2C%2243%22%3A%7B%22%24or%22%3A%7B%22landuse%22%3A%5B%22forest%22%2C%22orchard%22%5D%2C%22natural%22%3A%5B%22tree%22%2C%22wood%22%2C%22tree_row%22%5D%7D%7D%2C%2244%22%3A%7B%22landuse%22%3A%22vineyard%22%7D%7D%2C%22removeInnerStuff%22%3Atrue%2C%22type%22%3A%5B%22point%22%2C%22line%22%2C%22polygon%22%5D%2C%22intersection%22%3A%22POLYGON(+(-1834.49+6709948.09%2C+-1222.99+6709948.09%2C+-1222.99+6709336.59%2C+-1834.49+6709336.59%2C+-1834.49+6709948.09)+)%22%2C%22format%22%3A%7B%22out%22%3A%22wkt%22%7D%7D HTTP/1.1
Host: data.map.f4-group.com
Connection: keep-alive
Cache-Control: no-cache
Pragma: no-cache
Accept: text/plain, */*; q=0.01
Origin: http://map.f4-group.com
User-Agent: Mozilla/5.0 (Macintosh; Intel Mac OS X 10_9_1) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/32.0.1700.107 Safari/537.36
Referer: http://map.f4-group.com/
Accept-Encoding: gzip,deflate,sdch
Accept-Language: en-GB,en-US;q=0.8,en;q=0.6
```

With a response of (pretty printed):

```
HTTP/1.1 200 OK
X-Powered-By: Express
Access-Control-Allow-Origin: *
Access-Control-Allow-Headers: X-Requested-With, Content-Type, If-None-Match, If-Modified-Since
Content-Type: application/json
Cache-Control: public,max-age=43200
ETag: 966e3dd1ee7bd0b70f3da1bd6940186a
Content-Encoding: gzip
Content-Length: 1061
Accept-Ranges: bytes
Date: Sat, 08 Feb 2014 12:05:59 GMT
X-Varnish: 1810881591 1810834014
Age: 3541
Via: 1.1 varnish
Connection: keep-alive

[
  {
    "queryName": "40",
    "osm_id": 188536168,
    "landuse": "construction",
    "name": "Crossharbour Tower",
    "z_order": 0,
    "way_area": 29525.3,
    "way": "MULTIPOLYGON(((-1754.79621242018 6709860.38658041,-1572.81779125984 6709842.72329753,-1572.65127360825 6709841.88332578,-1571.90225116403 6709840.07172172,-1570.81419455515 6709838.44105414,-1569.42891718691 6709837.0539887,-1567.79965449168 6709835.96382955,-1566.84786377175 6709835.56886553,-1568.90334098066 6709815.47948451,-1572.46878013496 6709791.97291435,-1578.97824433612 6709763.92232728,-1594.44715953753 6709705.0949236,-1594.55763034973 6709705.25521094,-1594.97685750563 6709705.66336024,-1595.4673342682 6709705.98237403,-1596.01040414094 6709706.20011784,-1596.5854101183 6709706.30830925,-1600.4254101183 6709706.64830925,-1601.00733369607 6709706.64316934,-1601.57731630763 6709706.5257756,-1602.1139100476 6709706.30054543,-1602.59692340218 6709705.97595404,-1603.0081810367 6709705.5642155,-1603.33220771617 6709705.08082314,-1603.5568106238 6709704.54396654,-1603.67353816507 6709703.97384712,-1603.6738594729 6709703.9319221,-1612.98 6709704.78,-1622.51 6709705.66,-1622.75495204025 6709709.87815717,-1622.6440508183 6709711.0199871,-1622.64481932611 6709711.60781931,-1622.76020129438 6709712.18421701,-1622.90976902762 6709712.54415817,-1623.1 6709715.82,-1743.55911121654 6709727.07795373,-1740.42259036619 6709761.20543911,-1740.4251561985 6709761.65987255,-1740.14 6709764.18,-1742.91500310381 6709764.42652223,-1743.09340179801 6709764.46324749,-1757.13340179801 6709765.95324749,-1757.71239442361 6709765.95850283,-1758.28161256306 6709765.85243309,-1758.40685344265 6709765.80276774,-1764.6578048737 6709766.35808189,-1754.79621242018 6709860.38658041)),((-1542.68489961836 6709809.22341928,-1543.66 6709782.08,-1545.42135861943 6709760.41641087,-1553.68849363046 6709730.14772433,-1568.56838213524 6709683.81861132,-1572.66254096259 6709674.75132171,-1573.54096918059 6709674.87198493,-1575.58047871524 6709675.15322475,-1571.24313430227 6709693.24024601,-1553.39857966807 6709756.23451458,-1553.31979545572 6709756.52976713,-1548.62979545572 6709775.24976713,-1548.48505497967 6709775.92584563,-1544.92505497967 6709795.90584563,-1544.90848274422 6709796.00154367,-1542.68489961836 6709809.22341928)))",
    "queryType": "polygon"
  }
]
```

Trees:

```
http://data.map.f4-group.com/query/details1?query=%7B%22maxage%22%3A43200%2C%22union%22%3A%7B%2240%22%3A%7B%22landuse%22%3A%22construction%22%7D%2C%2241%22%3A%7B%22%24or%22%3A%7B%22natural%22%3A%5B%22heath%22%2C%22scrub%22%5D%2C%22landuse%22%3A%22plant_nursery%22%7D%7D%2C%2242%22%3A%7B%22%24or%22%3A%7B%22landuse%22%3A%22cemetery%22%2C%22amenity%22%3A%22grave_yard%22%7D%7D%2C%2243%22%3A%7B%22%24or%22%3A%7B%22landuse%22%3A%5B%22forest%22%2C%22orchard%22%5D%2C%22natural%22%3A%5B%22tree%22%2C%22wood%22%2C%22tree_row%22%5D%7D%7D%2C%2244%22%3A%7B%22landuse%22%3A%22vineyard%22%7D%7D%2C%22removeInnerStuff%22%3Atrue%2C%22type%22%3A%5B%22point%22%2C%22line%22%2C%22polygon%22%5D%2C%22intersection%22%3A%22POLYGON(+(-4891.97+6709336.59%2C+-4280.47+6709336.59%2C+-4280.47+6708725.1%2C+-4891.97+6708725.1%2C+-4891.97+6709336.59)+)%22%2C%22format%22%3A%7B%22out%22%3A%22wkt%22%7D%7D

GET /query/details1?query=%7B%22maxage%22%3A43200%2C%22union%22%3A%7B%2240%22%3A%7B%22landuse%22%3A%22construction%22%7D%2C%2241%22%3A%7B%22%24or%22%3A%7B%22natural%22%3A%5B%22heath%22%2C%22scrub%22%5D%2C%22landuse%22%3A%22plant_nursery%22%7D%7D%2C%2242%22%3A%7B%22%24or%22%3A%7B%22landuse%22%3A%22cemetery%22%2C%22amenity%22%3A%22grave_yard%22%7D%7D%2C%2243%22%3A%7B%22%24or%22%3A%7B%22landuse%22%3A%5B%22forest%22%2C%22orchard%22%5D%2C%22natural%22%3A%5B%22tree%22%2C%22wood%22%2C%22tree_row%22%5D%7D%7D%2C%2244%22%3A%7B%22landuse%22%3A%22vineyard%22%7D%7D%2C%22removeInnerStuff%22%3Atrue%2C%22type%22%3A%5B%22point%22%2C%22line%22%2C%22polygon%22%5D%2C%22intersection%22%3A%22POLYGON(+(-4891.97+6709336.59%2C+-4280.47+6709336.59%2C+-4280.47+6708725.1%2C+-4891.97+6708725.1%2C+-4891.97+6709336.59)+)%22%2C%22format%22%3A%7B%22out%22%3A%22wkt%22%7D%7D HTTP/1.1
Host: data.map.f4-group.com
Connection: keep-alive
Cache-Control: no-cache
Pragma: no-cache
Accept: text/plain, */*; q=0.01
Origin: http://map.f4-group.com
User-Agent: Mozilla/5.0 (Macintosh; Intel Mac OS X 10_9_1) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/32.0.1700.107 Safari/537.36
Referer: http://map.f4-group.com/
Accept-Encoding: gzip,deflate,sdch
Accept-Language: en-GB,en-US;q=0.8,en;q=0.6
```

```
HTTP/1.1 200 OK
X-Powered-By: Express
Access-Control-Allow-Origin: *
Access-Control-Allow-Headers: X-Requested-With, Content-Type, If-None-Match, If-Modified-Since
Content-Type: application/json
Cache-Control: public,max-age=43200
ETag: 5ebd972c31678afbf519dc2ebdeac6c7
Content-Encoding: gzip
Content-Length: 11476
Accept-Ranges: bytes
Date: Sat, 08 Feb 2014 12:25:35 GMT
X-Varnish: 1810906888 1810834193
Age: 4710
Via: 1.1 varnish
Connection: keep-alive

[
  {
    "queryName": "43",
    "osm_id": 1735706147,
    "natural": "tree",
    "operator": "London Borough of Southwark",
    "way": "POINT(-4474.49806376186 6709014.44557258)",
    "species": "Platanus X hispanica",
    "queryType": "point"
  },
  {
    "queryName": "43",
    "osm_id": 1735705907,
    "natural": "tree",
    "operator": "London Borough of Southwark",
    "way": "POINT(-4467.03965787975 6708999.69492764)",
    "species": "Mixed Species",
    "queryType": "point"
  },
  {
    "queryName": "43",
    "osm_id": 1735706195,
    "natural": "tree",
    "operator": "London Borough of Southwark",
    "way": "POINT(-4466.68343550926 6709016.91295579)",
    "species": "Platanus X hispanica",
    "queryType": "point"
  },
  {
    "queryName": "43",
    "osm_id": 1735707338,
    "natural": "tree",
    "operator": "London Borough of Southwark",
    "way": "POINT(-4737.10074250663 6709040.26373535)",
    "species": "Platanus X hispanica",
    "queryType": "point"
  },
  {
    "queryName": "43",
    "osm_id": 1735705196,
    "natural": "tree",
    "operator": "London Borough of Southwark",
    "way": "POINT(-4735.70924887191 6708971.32012574)",
    "species": "Fraxinus Pennsylvanica",
    "queryType": "point"
  },
  {
    "queryName": "43",
    "osm_id": 1735724528,
    "natural": "tree",
    "operator": "London Borough of Southwark",
    "way": "POINT(-4735.1637833671 6709302.77687295)",
    "species": "Platanus X hispanica",
    "queryType": "point"
  },
  ...
]
```