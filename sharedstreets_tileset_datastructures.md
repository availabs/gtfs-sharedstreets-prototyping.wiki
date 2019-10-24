# The Datastructures in the SharedStreets Tileset

The [sharedstreets-js](https://github.com/sharedstreets/sharedstreets-js) matcher
caches the sharedstreets geometry and reference tiles to _~/.shst/cache/tiles/osm/planet-181224_.
The corresponding metadata and intersection tiles are available from the [SharedStreets API](https://github.com/sharedstreets/sharedstreets-api).

The metadata contained in these tiles enables relating the matcher output to back to the 
original OSM network Ways and Nodes.

The tiles are in protobuf format. 
The Node.js [sharedstreets-pbf](https://github.com/sharedstreets/sharedstreets-pbf) project parses these tiles.
See [tileSetToNDJSON](https://github.com/availabs/npmrds-osm-conflation/blob/ca38676c112a64b99cc8df245dbe9b96da5b4392/bin/data_transforming/tileSetToNDJSON) for an example of this tool in use.

Below are JSON samples from the parsed tileset file types.

## reference tiles

```json
{
  "locationReferences": [
    {
      "intersectionId": "88519e79defc287dfa2a1ade9f1f4cb7",
      "lon": -79.720499,
      "lat": 42.281185,
      "outboundBearing": 330,
      "distanceToNextRef": 6838
    },
    {
      "intersectionId": "149d1592d7f7d5f6bc4b108a23e88787",
      "lon": -79.720957,
      "lat": 42.281695,
      "inboundBearing": 319
    }
  ],
  "id": "36bdf21f37181679263c0edf2fa6f05e",
  "geometryId": "5d9fd76c70f4b1b7c71a7f8845694157",
  "formOfWay": "Other"
}
```

## geometry tiles

```json
{
  "lonlats": [
    -79.739039,
    42.2649392,
    -79.73931680000001,
    42.2651741
  ],
  "id": "818d199c6aa1ea9472a351c49a4ea942",
  "fromIntersectionId": "36f36402e8bfd8681ed92c2f13a7660d",
  "toIntersectionId": "988be16c2c31be55830a84e138bd62e2",
  "forwardReferenceId": "8f510cc2997e944b068a2799ec638151",
  "backReferenceId": "f39aa235a203340e0e523f118c5201e5",
  "roadClass": "Service"
}
```

## metadata tiles

```json
{
  "gisMetadata": [],
  "geometryId": "818d199c6aa1ea9472a351c49a4ea942",
  "osmMetadata": {
    "waySections": [
      {
        "nodeIds": [
          "5754153333",
          "5754162591"
        ],
        "wayId": "607083273",
        "roadClass": "Service",
        "oneWay": false,
        "roundabout": false,
        "link": false,
        "name": ""
      }
    ],
    "name": ""
  }
}
```

## intersection tiles

```json
{
  "inboundReferenceIds": [
    "16efb4cc5d6a6388bb194406d456c31d",
    "fc59734dc6988995ab3832cbf01138df",
    "9b4cc0d2a6a638b72c712a37afde8c13"
  ],
  "outboundReferenceIds": [
    "6ef3502d937a1a5c9ffddc5ca638b3b9",
    "f9101168d69c6234aaf8239503cd1fb3",
    "c0d660b52f05d51cc14a45631db2581f"
  ],
  "id": "80107464c868bcd9a9c8b7056814e7a0",
  "nodeId": "5222590923",
  "lon": -79.78760390000001,
  "lat": 42.2306393
}
```
