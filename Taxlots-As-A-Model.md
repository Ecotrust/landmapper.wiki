# Taxlots from PostGIS

1. Create model in landmapper models.py file
    * Import PolygonFeature from feature.models
      * All taxlots will be polygons, so no need to mess with other Geometries
      * Actually, MultiPolygon may be possible... ignoring for now
    * Borrow heavily from mp-drawing/drawing/models.py AOI
    * manage.py makemigrations landmapper (done already if you see landmapper/migrations/0001...)
    * manage.py migrate landmapper
2. Read taxlots shapefile(s) into DB
    * [Here's a good example](https://gis.stackexchange.com/a/41802) with links to more docs
    * SRID is 3857
3. Create OpenLayers 2 'control' to send ajax query request on click
4. Create view to return geojson (and other attrs, maybe) given x,y coords in 3857 (or 4326 if necessary)