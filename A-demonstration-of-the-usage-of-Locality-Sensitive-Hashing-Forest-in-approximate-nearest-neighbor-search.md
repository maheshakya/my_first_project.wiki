This is a demonstration to explain how to use the approximate nearest neighbor search implementation using locality sensitive hashing in [scikit-learn](http://scikit-learn.org/stable/) and to illustrate the behavior of the nearest neighbor queries as the parameters vary. This implementation has an API which is essentially as same as the [NearestNeighbors module](http://scikit-learn.org/stable/modules/generated/sklearn.neighbors.NearestNeighbors.html#sklearn.neighbors.NearestNeighbors) as approximate nearest neighbor search is used to speed up the queries at the cost of accuracy when the database is very large.

There are two main parameters which affect queries in the LSH Forest implementation. 

1. `n_estimators` : Number of trees in the LSH Forest.
2. `n_candidates` : Number of candidates chosen from each tree for distance calculation.

