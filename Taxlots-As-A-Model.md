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

# Using Planning Unit Grid Approach
1. copy shapefiles locally
2. Copy necessary scripts from PEW-EFH
    * process_..._grid.sh
    * ..._field_map.json
    * translate.py
    * validate_fields.py
3. Update process script and field map to reflect shapefile
4. Update model to reflect field map
5. Run process script
    * issue here - resulting shapefile is missing all inserts - may need to delete it and re-run.
    * resulting /tmp file looks good, though (at 3.1 GB... yeesh) - attempting to run it.
6. Import resulting .sql file