# SharedStreets matching GTFS Shapes

## Chunking the GTFS Shapes Improves Matching Results

Running [sharedstreets-js](https://github.com/sharedstreets/sharedstreets-js) _[match](https://github.com/sharedstreets/sharedstreets-js#match)_ on the complete GTFS shapes yields very poor results.

### Complete GTFS Shapes Matching Results

Matches: 22% of complete shapes. (0% of motorways). Note: same results when run without two step road type matching.

```
  🌏  Loading geojson data...
       Matching using car routing rules on motorways only
  ✨  Matching 270 lines...
     loading pre-built car_motorway_only graph from: /home/paul/.shst/cache/graphs/cccf0e0c-603c-3bd8-8ee3-17ba16ca009f/graph.xml.osrm
  ✏️  Writing 270 unmatched lines: data/shst.nonpartitioned/cdta.shapes.motorway.unmatched.geojson

  🌏  Loading geojson data...
       Matching using car routing rules on all streets
  ✨  Matching 270 lines...
     loading pre-built car_all graph from: /home/paul/.shst/cache/graphs/c1d1a206-142f-32c8-81ca-47bb7267a87f/graph.xml.osrm
  ✏️  Writing 7360 matched edges: data/shst.nonpartitioned/cdta.shapes.surface-streets.matched.geojson
  ✏️  Writing 211 unmatched lines: data/shst.nonpartitioned/cdta.shapes.surface-streets.unmatched.geojson

  🌏  Loading geojson data...
       Matching using car routing rules on all streets
  ✨  Matching 211 lines...
     loading pre-built car_all graph from: /home/paul/.shst/cache/graphs/c1d1a206-142f-32c8-81ca-47bb7267a87f/graph.xml.osrm
  ✏️  Writing 1043 matched edges: data/shst.nonpartitioned/cdta.shapes.all-road-types.matched.geojson
  ✏️  Writing 200 unmatched lines: data/shst.nonpartitioned/cdta.shapes.all-road-types.unmatched.geojson
```

### Chunked GTFS Shapes Matching Results

Splitting the GTFS shapes into smaller chunks (using turf's [lineChunk](https://turfjs.org/docs/#lineChunk) function) 
yields much better results.

Matches: 94% of chunked shapes.

```
  🌏  Loading geojson data...
       Matching using car routing rules on motorways only
  ✨  Matching 32921 lines...
     loading pre-built car_motorway_only graph from: /home/paul/.shst/cache/graphs/cccf0e0c-603c-3bd8-8ee3-17ba16ca009f/graph.xml.osrm
  ✏️  Writing 11609 matched edges: data/shst/cdta.shapes.chunked.motorway.matched.geojson
  ✏️  Writing 22988 unmatched lines: data/shst/cdta.shapes.chunked.motorway.unmatched.geojson

  🌏  Loading geojson data...
       Matching using car routing rules on all streets
  ✨  Matching 22988 lines...
     loading pre-built car_all graph from: /home/paul/.shst/cache/graphs/c1d1a206-142f-32c8-81ca-47bb7267a87f/graph.xml.osrm
  ✏️  Writing 52098 matched edges: data/shst/cdta.shapes.chunked.surface-streets.matched.geojson
  ✏️  Writing 3299 unmatched lines: data/shst/cdta.shapes.chunked.surface-streets.unmatched.geojson

  🌏  Loading geojson data...
       Matching using car routing rules on all streets
  ✨  Matching 3299 lines...
     loading pre-built car_all graph from: /home/paul/.shst/cache/graphs/c1d1a206-142f-32c8-81ca-47bb7267a87f/graph.xml.osrm
  ✏️  Writing 3920 matched edges: data/shst/cdta.shapes.chunked.all-road-types.matched.geojson
  ✏️  Writing 1885 unmatched lines: data/shst/cdta.shapes.chunked.all-road-types.unmatched.geojson

```

## 

Some Bus routes go into parking lots. See [CDTA Route 815](route815.pdf).
For this reason, we use *_--tile-hierarchy=8_* when matching GTFS shapes.


## Dividing and Conquering Necessitates Combining

## NOTES

* Per sharedstreets' recommendation, matching is done in two steps: only match against motorways, then only match against then surface street segments. See their [Getting Started](https://sharedstreets.io/getting-started-with-the-sharedstreets-referencing-system/#matching-with-road-classifications) page.

