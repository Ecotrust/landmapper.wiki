# Adding Layers to LandMapper

## Taxlot Data
Shapefile serving just fine on Edgar - move to Leonato's Tilestache server

## Slope Data
Raster Data - reading up on how to configure Tilestache to support: [https://gis.stackexchange.com/questions/77205/using-tilestache-and-leaflet-to-display-rasters-in-native-projection](https://gis.stackexchange.com/questions/77205/using-tilestache-and-leaflet-to-display-rasters-in-native-projection)

Data already copied into place - Tilestache is not yet configured or running.

## Soil Data
### NRCS Web Soil Survey
We still need to find an appropriate source for this data. The current source is USDA's tool here:
[https://websoilsurvey.sc.egov.usda.gov/App/WebSoilSurvey.aspx](https://websoilsurvey.sc.egov.usda.gov/App/WebSoilSurvey.aspx)

Here is what the URL looks like for pulling image data, and what gets returned:
[https://websoilsurvey.sc.egov.usda.gov/MapImages/jx5cpdtk5rzzuhf3ldwnrquu/msImage_20170713_13454101220_22.png](https://websoilsurvey.sc.egov.usda.gov/MapImages/jx5cpdtk5rzzuhf3ldwnrquu/msImage_20170713_13454101220_22.png)

### CA Soil Resource
Could try to harvest from this Google Apps projects:
[https://casoilresource.lawr.ucdavis.edu/gmap/](https://casoilresource.lawr.ucdavis.edu/gmap/)

Here is an example WMS request:
[https://casoilresource.lawr.ucdavis.edu/cgi-bin/mapserv?map=/soilmap2/website//gmap/mapunit_wms.map&layers=ssurgo&mode=tile&tilemode=gmap&tile=5300+12577+15](https://casoilresource.lawr.ucdavis.edu/cgi-bin/mapserv?map=/soilmap2/website//gmap/mapunit_wms.map&layers=ssurgo&mode=tile&tilemode=gmap&tile=5300+12577+15)

Here is an example query for soil data details:
[https://casoilresource.lawr.ucdavis.edu/gmap/get_mapunit_data.php?lat=44.04385887551581&lon=-123.02387237548828](https://casoilresource.lawr.ucdavis.edu/gmap/get_mapunit_data.php?lat=44.04385887551581&lon=-123.02387237548828)