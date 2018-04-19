In order to configure the connector to work with geospatial data in different formats, we need to use the layer descriptor sections of the service descriptor to specify what the geometry data looks like and what indexes to uses.

The layer descriptor can have a `geometry` property with one of the following configurations. In all of them, the `type` can be set to "Point", "Polygon" or "Linestring" as that is what Koop currently supports. Set the type to "Point" for documents with single or multiple points.

__Note:__ If no `geometry` property is present the connector will assume the geometry data are formatted as GeoJSON.

__Note:__ The only coordinate system currently supported is "wgs84" or "wgs84/double" as Koop requires the results to be in WGS84 so additional logic will be required to translate from the other coordinate reference systems.

## GeoJSON (default)
```
"geometry" : {
  "type" : "Point",
  "format" : "geojson",
  "coordinateSystem" : "wgs84|wgs84/double|etrs89|etrs89/double|raw|raw/double"
}
```
## GML
```
"geometry" : {
  "type" : "Point",
  "format" : "gml",
  "coordinateSystem" : "wgs84|wgs84/double|etrs89|etrs89/double|raw|raw/double"
}
```
## KML
```
"geometry" : {
  "type" : "Point",
  "format" : "kml",
  "coordinateSystem" : "wgs84|wgs84/double|etrs89|etrs89/double|raw|raw/double"
}
```
## RSS
```
"geometry" : {
  "type" : "Point",
  "format" : "rss",
  "coordinateSystem" : "wgs84|wgs84/double|etrs89|etrs89/double|raw|raw/double"
}
```
## MCGM
```
"geometry" : {
  "type" : "Point",
  "format" : "mcgm",
  "coordinateSystem" : "wgs84|wgs84/double|etrs89|etrs89/double|raw|raw/double"
}
```
## Any
```
"geometry" : {
  "type" : "Point",
  "format" : "any",
  "coordinateSystem" : "wgs84|wgs84/double|etrs89|etrs89/double|raw|raw/double"
}
```
When the `format` is set to "any", the following query will be used 

## Custom
If the geospatial data is not in one of the above common formats, use the "custom" type and list the index(es) that should be used.

```
"geometry" : {
  "type" : "Point",
  "format" : "custom",
  "coordinateSystem" : "wgs84|wgs84/double|etrs89|etrs89/double|raw|raw/double",

  "indexes" : {
    "element" : [
      {
        "namespaceUri" : "",
        "localname" : "location",
        "coordinateSystem" : "wgs84",
        "pointFormat" : "point|lon-lat-point"
      }
    ],
    "elementChild" : {
      "parentNamespaceUri" : "",
      "parentLocalname" : "location",
      "namespaceUri" : "",
      "localname" : "point",
      "coordinateSystem" : "wgs84",
      "pointFrmat" : "point"
    },
    "elementPair" : [
      {
        "parentNamespaceUi": "",
        "parentLocalname": "location",
        "latitudeNamespaceUri": "",
        "latitudeLocalname": "lat",
        "longitudeNamespaceUri": "",
        "longitudeLocalname": "lon",
      }
    ],
    "elementAttributePair" : [
      {
        "parentNamespaceUri" : "",
        "parentLocalname" : "location",
        "latitudeNamespaceUri" : "",
        "latitudeLocalname" : "lat",
        "longitudeNamespaceUri" : "",
        "longitudeLocalname" : "lon",
        "coordinateSystem" : "wgs84"
      }
    ],
    "path" : [
      {
        "pathExpression" : "//geometry[type = \"Point\"]//array-node(\"coordinates\")",
        "coordinateSystem" : "wgs84",
        "pointFormat" : "long-lat-point"
      }
    ]
  }
}
```