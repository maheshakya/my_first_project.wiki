In order to get LSH forest approximate nearest neighbor search method into a competitive and useful state **optimization** was a necessity. These optimizations were based on the portions of the LSH forest algorithm and implementation of that algorithm. There are two general cases of bottlenecks where requirement for optimization arises.

1. Memory usage of the data structure.
2. Speed of queries.

Let's discuss these two case separately.

## Optimizations on memory usage