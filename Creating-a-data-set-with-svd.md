This is my second article on my Google Summer of Code project and this follows from the my previous post about description about my project: Approximate nearest neighbor search using Locality sensitive hashing. Here, I will elaborate how I created my data set for prototyping, evaluating and bench marking purposes in the project. I have used [Singular value decomposition](http://en.wikipedia.org/wiki/Singular_value_decomposition) on the [MovieLens 1M](http://grouplens.org/datasets/movielens/) data to create this sample data set.

## MovieLens 1M data

[GroupLens Research](http://grouplens.org/) is and organization publishes research articles in conferences and journals primarily in the field of computer science, but also in other fields including psychology, sociology, and medicine. It has collected and made available rating data sets from the [MovieLens](http://movielens.org) web site. The data sets were collected over various periods of time, depending on the size of the set.

MovieLens 1M data set contains 1,000,209 anonymous ratings of approximately 3,900 movies made by 6,040 MovieLens users who joined MovieLens in 2000.