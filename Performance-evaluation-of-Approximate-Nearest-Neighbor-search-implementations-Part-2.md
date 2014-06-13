This continues from the post [Performance evaluation of Approximate Nearest Neighbor search implementations - Part 1]({% post_url 2014-05-25-performance-evaluation-of-approximate-nearest-neighbor-search-implementations---part-1 %}). The evaluation about the memory consumption is already completed in that post. In this post, the next two aspects of the evaluation framework, precision and query speed will be discussed. 

When measuring the performance of Approximate nearest neighbor search methods, expressing precision and the query speed independently is less useful as the entire idea of approximating is obtaining the desired precision within a better time period. In order to evaluate precision, an ANN implementation should be able to provide a multiple number of neighbors(rather than just the nearest neighbor). After obtaining all data points in the data set from the ANN method, first few entires in the that neighbors list(ten neighbors in my evaluation tests) are taken as the neighbors of ground truth of that particular ANN method. These set of data points are compared against neighbors retrieved when the number of queried neighbors is varied. Precision tests are adapted from the [tests performed for ANNOY](https://github.com/spotify/annoy/blob/master/examples/precision_test.py).

This precision measure eliminates some of our candidate ANN implementations because those are not capable of producing a multiple number of neighbors. Obtaining multiple neighbors is an essential requirement of for precision tests described above as well the general applications of nearest neighbor search. Therefore, for the precision tests, only [ANNOY](https://github.com/spotify/annoy), [FLANN](http://www.cs.ubc.ca/research/flann/), [KGraph](http://www.kgraph.org/) and LSH Forest are taken into consideration. All evaluation tests, LSH forest implementation and the plots can be found in [this Github repository](https://github.com/maheshakya/Performance_evaluations_ANN).

Before jumping into comparisons, I thought it is imperative to get a notion on the characteristics of the LSH forest implementation. Unlike other ANN implementations, LSH forest provides some user controlled parameters to tune the forest and queries in different scenarios.  

For the entire forest: 

* Number of trees
* Maximum hash length

For queries:

* c : A value which determines the number of candidates chosen into the neighbors set. This acts with the number of trees.
* A lower bound for the maximum depth of hashes considered.


