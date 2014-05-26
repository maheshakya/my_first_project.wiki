This typifies the official instigation of my GSoC project. In my [previous post]({% post_url 2014-05-18-preparing-a-bench-marking-data-set-using-singula-value-decomposition-on-movielens-data %), I have discussed how to create the bench marking data set which will be used from here on. 
I will discuss how the evaluation framework is designed to evaluate the performance of the existing approximate nearest neighbor search implementations. For this evaluation, I have chosen the following implementations:

* Spotify [ANNOY](https://github.com/spotify/annoy)
* [FLANN](http://www.cs.ubc.ca/research/flann/) 
* [KGraph](http://www.kgraph.org/)
* [nearpy](http://nearpy.io/)
* [lshash](https://pypi.python.org/pypi/lshash/0.0.4dev)


## Evaluation framework