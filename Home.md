Welcome to the eo-river wiki!

# File Specs

## water-mask.geojson

1. Geometry: MultiPolygon
2. Properties: none

## network.geojson

1. Geometry: Polyline
2. Properties: branch_id, from_node_id, to_node_id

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