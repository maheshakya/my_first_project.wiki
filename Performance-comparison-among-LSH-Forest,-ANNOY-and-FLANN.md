Finally, it is time to compare performance of Locality Sensitive Hashing Forest(approximate nearest neighbor search implementation in [scikit-learn](http://scikit-learn.org/stable/)), [Spotify Annoy](https://github.com/spotify/annoy) and [FLANN](http://www.cs.ubc.ca/research/flann/). 

## Criteria

Synthetic datasets of different sizes (varying `n_samples` and `n_features`) are used for this evalutation. For each data set, following measures were calculated.

1. Index building time of each ANN (Approximate Nearest Neighbor) implementation.
2. Accuracy of nearest neighbors queries with their query times.

Python code used for this evaluation can be found in this [Gist](https://gist.github.com/maheshakya/b7bcf915c9d5bab89d8d).