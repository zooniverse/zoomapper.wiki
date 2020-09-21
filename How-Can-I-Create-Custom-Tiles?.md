Creating custom .mbtiles for a mapping library like [Leaflet](https://leafletjs.com/) to consume may seem daunting, but there are many tools available to make the process easy and painless.

## Steps

The steps below outline how to create custom vector tiles for a particular use case: taking lat/lng coordinates that correspond to polygons, converting that to a custom map layer of shapes, merging that with an existing base map, and creating a new .mbtiles layer.

1. (If converting data into vector shapes) Parse lat/lng data into GeoJSON using a script
1. Convert GeoJSON from previous step into MbTiles with [Tippecanoe](https://github.com/mapbox/tippecanoe)  
  Command will probably look something like `tippecanoe -o Kelp.mbtiles coordinates.json`. Keep in mind, the name of the output mbtiles file will determine the layer name of the coordinates from the first step
1. Download base map tiles from [OpenMapTiles](https://openmaptiles.com/downloads/planet/)
    - As of this writing, base map layers are free to download for open-source projects, and are otherwise available for purchase
1. Use Tippecanoe’s [tile-join](https://github.com/mapbox/tippecanoe#tile-join) to merge tiles created in step 2 above with base map tiles downloaded in step 3
1. You can edit joined tiles from the previous step using [Mapbox studio](https://studio.mapbox.com/) (login required).
    - This allows you to edit all aspects of the map, including what layers are visible and the colors of different items on the map
    - Once you're satisfied with how the tiles look, export them from Mapbox studio (from header, select "Styles", choose your style, then click "Share" at the top, then scroll down to download the .zip).
1. Test out your .mbtiles using [tileserver-gl](https://github.com/maptiler/tileserver-gl)
    - I recommend using the command-line tool to test everything looks as expected.
    - You can also use this tool to make sure your .mbtiles appear as expected for any other steps in this process

## Additional Info:
- [Custom Vector Tiles from GeoJSON](https://openmaptiles.org/docs/generate/custom-vector-from-shapefile-geojson/)
    - More info about creating custom vector and raster tiles available at the link above