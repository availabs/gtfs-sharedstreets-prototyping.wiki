# The Datastructures in the SharedStreets Match Output

The [sharedstreets-js](https://github.com/sharedstreets/sharedstreets-js) matcher outputs GeoJSON FeatureCollection files. 
The features in these files have the following structure.

```json
{
  "type": "Feature",
  "properties": {
    "shstReferenceId": "722ea26470aae2d2a1fcf3496f74b1e9",
    "shstGeometryId": "d85f77b86653273dc82df1d4d22939fb",
    "shstFromIntersectionId": "bb0baa73e510a3a32e709583e97aca18",
    "shstToIntersectionId": "59fbf78a4cfa56c96341fd91025c24df",
    "gisReferenceId": "3ea73661f52461075d5131b450f0b2da",
    "gisGeometryId": "57a997d719a995c1fcff9e44eba6e8fa",
    "gisTotalSegments": 2,
    "gisSegmentIndex": 2,
    "gisFromIntersectionId": "a3339899725d9ddb7bf28993d8e03d11",
    "gisToIntersectionId": "c36530948dccbdacaf71dab3a3500c36",
    "startSideOfStreet": "left",
    "endSideOfStreet": "left",
    "sideOfStreet": "left",
    "score": 5.44,
    "matchType": "hmm",
    "pp_shape_id": "1140258",
    "pp_seg_idx": 7,
    "pp_seg_num": 108
  },
  "geometry": {
    "type": "LineString",
    "coordinates": [
      [
        -73.7464293,
        42.640563300000004
      ],
      [
        -73.74626570102359,
        42.640640287955435
      ]
    ]
  }
}
```
