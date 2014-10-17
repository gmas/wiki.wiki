### SRID 3785
* used by Google Maps and Bing
* geometry type, distance calculation returns degrees (ST_DWithin for ex)

### SRID 4326
* geography type, distance calculations use meters
* used geodetic coordinates (longitude, latitude)

### References
http://postgis.net/docs/manual-1.5/ch04.html#PostGIS_Geography  
http://gis.stackexchange.com/questions/26082/what-is-the-difference-between-geometric-and-geographic-columns  
http://gis.stackexchange.com/questions/70665/transforming-from-srid-900913-to-4326-with-postgis  
http://workshops.boundlessgeo.com/postgis-intro/geography.html  
http://gis.stackexchange.com/questions/6681/what-are-the-pros-and-cons-of-postgis-geography-and-geometry-types  