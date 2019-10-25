# Combining sharedStreets match output for partitioned GTFS shapes

Paritioning the GTFS shapes before passing them to SharedStreets for matching
improves the matching results. (See [SharedStreets matching GTFS Shapes](sharedstreets_gtfs_shape_matching.md))

Matching is still not 100%. SharedStreets still fails to match some shape partitions,
making the SharedStreets matching step a lossy part of the processing pipeline.

The results for partitioned GTFS shapes needs to be combined.



