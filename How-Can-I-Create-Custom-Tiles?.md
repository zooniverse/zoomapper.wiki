Creating custom .mbtiles for a mapping library like [Leaflet](https://leafletjs.com/) to consume may seem daunting, but there are many tools available to make the process easy and painless.

## Steps

The steps below outline how to create custom vector tiles for a particular use case: taking lat/lng coordinates that correspond to polygons, converting that to a custom map layer of shapes, merging that with an existing base map, and creating a new .mbtiles layer.

1. (If converting data into vector shapes) Parse lat/lng data into GeoJSON using a [script](https://github.com/zooniverse/Data-digging/blob/master/scripts_ProjectExamples/mapping_viz_tools/merge_coords.py)
1. Convert GeoJSON from previous step into MbTiles with [Tippecanoe](https://github.com/mapbox/tippecanoe)  
  Command will probably look something like `tippecanoe -o Kelp.mbtiles Kelp.json`. Keep in mind, the name of the JSON file will determine the layer name of the coordinates from the first step
1. Download base map tiles from [OpenMapTiles](https://openmaptiles.com/downloads/planet/)
    - As of this writing, base map layers are free to download for open-source projects, and are otherwise available for purchase
1. Filter out unnecessary laters (optional)  
    - You can use [tile-join](https://github.com/mapbox/tippecanoe#tile-join) to remove unwanted layers from a tileset. Ex: Use [tileserver-gl](https://github.com/maptiler/tileserver-gl) to examine your downloaded tiles (`tileserver-gl downloaded.mbtiles`). Looking at the "data" option, you may notice many unnecessary layers in that tile set. Let's say you only want to retain the "water" layer. You can do this with the `tile-join -l water -o filtered.mbtiles downloaded.mbtiles` command, which will create a new tile set with only the "water" layer.
1. Use Tippecanoe’s [tile-join](https://github.com/mapbox/tippecanoe#tile-join) to merge tiles created in step 2 above with base map tiles downloaded in step 3
    - TODO: the `tile-join` command causes the vector layer created from GeoJSON to only be visible at certain zoom levels. Still trying to figure out what is causing this.
1. Test out your .mbtiles using [tileserver-gl](https://github.com/maptiler/tileserver-gl)
    - I recommend using the command-line tool to test everything looks as expected.
    - You can also use this tool to make sure your .mbtiles appear as expected for any other steps in this process

## Additional Info:
- [Custom Vector Tiles from GeoJSON](https://openmaptiles.org/docs/generate/custom-vector-from-shapefile-geojson/)
    - More info about creating custom vector and raster tiles available at the link above
- [Mapbox studio](https://studio.mapbox.com/) (login required)  
    - Great resource with some tools that allow editing map styles. Might not be helpful for this project, but a good resource nonetheless