LSH forest is a promising, novel and alternative method introduced in order to alleviate the drawbacks from which vanilla LSH suffers. I assume you have a passable idea of what LSH means. If not, I suggest you to refer to this: [Locality-sensitive hashing](http://en.wikipedia.org/wiki/Locality-sensitive_hashing). LSH forest has a theoretical guarantee of its' suggested improvements. For more information, refer to the published paper: [LSH Forest: Self-Tuning Indexes for Similarity Search](http://ilpubs.stanford.edu:8090/678/1/2005-14.pdf)

In general, the data structure used to implement LSH forest is a [prefix tree](http://en.wikipedia.org/wiki/Trie)(trie). In this article, I will elaborate how to implement it with sorted arrays and binary search. This will reduce the complexity involved with a separate data structure(such as a tree).

## How it is done

This implementation follows every design aspect suggested in the LSH forest paper except the data structure. LSH_forest is a class which has the initialization method as follows:
{% highlight python %}
    def __init__(self, max_label_length = 32, number_of_trees = 5):
        self.max_label_length = max_label_length
        self.number_of_trees = number_of_trees
        self.random_state = np.random.RandomState(seed=1)
{% endhighlight %}
numpy has been used and imported as `np`. Variable names are as same as the names in the paper. 

In a normal LSH based nearest neighbor search, there are two main operations. 

1. Building index
2. Queries

### Building index

First stage of building index is hashing the data point in the data set passed into the function. [Random projection](http://en.wikipedia.org/wiki/Locality-sensitive_hashing#Random_projection) has been used as the hashing algorithm(It belongs to LSH family).


### Acronyms

1. LSH : Locality Sensitive Hashing