Welcome to the eo-river wiki!

# File Specs

## water-mask.geojson

1. Geometry: MultiPolygon
2. Properties: none


## network.geojson

1. Geometry: Polyline
2. Properties: branch_id, from_node_id, to_node_id

```
{
  "type": "FeatureCollection",
  "columns": {
    "branch_id": "Long",
    "from_node_id": "Long",
    "to_node_id": "Long",
    "system:index": "String"
  },
  "features": [
    {
      "type": "Feature",
      "geometry": {
        "geodesic": true,
        "type": "LineString",
        "coordinates": [
          [
            -125.0848388671875,
            39.85915479295669
          ],
          [
            -125.068359375,
            39.75999140525313
          ],
          [
            -125.18234252929688,
            39.68605343225984
          ],
          [
            -125.0813859909423,
            39.56977506496732
          ],
          [
            -124.925537109375,
            39.66491373749128
          ],
          [
            -124.85687255859375,
            39.63319206567459
          ],
          [
            -124.81292724609375,
            39.595106849951904
          ],
          [
            -124.77996826171875,
            39.53793974517628
          ],
          [
            -124.7772216796875,
            39.499802162332884
          ]
        ]
      },
      "id": "0",
      "properties": {
        "branch_id": 0,
        "from_node_id": 0,
        "to_node_id": 1,
      }
    }
  ]
}
```

## network-properties.geojson

1. Geometry: Point
2. Properties: branch_id, distance, p1, p2, p3, ...

```
{
  "type": "FeatureCollection",
  "columns": {
    "branch_id": "Long",
    "discharge": "Long",
    "offset": "Long",
    "system:index": "String",
    "width": "Long"
  },
  "features": [
    {
      "type": "Feature",
      "geometry": {
        "geodesic": true,
        "type": "Point",
        "coordinates": [
          -125.08364774941016,
          39.851997049723934
        ]
      },
      "id": "0",
      "properties": {
        "branch_id": 0,
        "discharge": 100,
        "offset": 0,
        "width": 1
      }
    },
    {
      "type": "Feature",
      "geometry": {
        "geodesic": true,
        "type": "Point",
        "coordinates": [
          -125.08126625889965,
          39.83768152672669
        ]
      },
      "id": "1",
      "properties": {
        "branch_id": 0,
        "discharge": 100,
        "offset": 0,
        "width": 1
      }
    },
    {
      "type": "Feature",
      "geometry": {
        "geodesic": true,
        "type": "Point",
        "coordinates": [
          -125.07888576101885,
          39.82336595505798
        ]
      },
      "id": "2",
      "properties": {
        "branch_id": 0,
        "discharge": 100,
        "offset": 0,
        "width": 1
      }
    },
    {
      "type": "Feature",
      "geometry": {
        "geodesic": true,
        "type": "Point",
        "coordinates": [
          -125.07650625485363,
          39.80905033476281
        ]
      },
      "id": "3",
      "properties": {
        "branch_id": 0,
        "discharge": 100,
        "offset": 0,
        "width": 1
      }
    }
  ]
}
```