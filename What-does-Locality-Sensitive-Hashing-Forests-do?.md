Before digging into more technical detail on the implementation of LSH forest, I thought it would be useful to provide an insightful illustration on how the best candidates are selected from the fitted data points.

For this task, I decided to use a randomly generated dataset of the sample size of 10000 in the two dimensional space. The reason of using two dimensions is that it is convenient to depict the vectors in 2D space and the a normal human being can easily grasp the idea of convergence in a 2D space. 

Following configuration of the LSH forest has been selected for this illustration. 

* Number of trees = 1
* Maximum hash length = 32
* c = 1
* lower bound hash length at termination = 4
* Expecting number of neighbors = 10

You can get an idea of these parameters from my previous article on the LSH forest[previous article on the LSH forest]({% post_url 2014-06-01-lsh-forest-with-sorted-arrays-and-binary-search %})