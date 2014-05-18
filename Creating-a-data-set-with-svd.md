This is the second article on my Google Summer of Code project and this follows from my previous post about the description about my project: Approximate nearest neighbor search using Locality sensitive hashing. Here, I will elaborate how I created my data set for prototyping, evaluating and bench marking purposes in the project. I have used [Singular value decomposition](http://en.wikipedia.org/wiki/Singular_value_decomposition) on the [MovieLens 1M](http://grouplens.org/datasets/movielens/) data to create this sample data set.

## MovieLens 1M data

[GroupLens Research](http://grouplens.org/) is and organization publishes research articles in conferences and journals primarily in the field of computer science, but also in other fields including psychology, sociology, and medicine. It has collected and made available rating data sets from the [MovieLens](http://movielens.org) web site. The data sets were collected over various periods of time, depending on the size of the set.

MovieLens 1M data set contains 1,000,209 anonymous ratings of approximately 3,900 movies made by 6,040 MovieLens users who joined MovieLens in 2000. After extracting the compressed content, there will be following files at your hand:

* ratings.dat : Contains user IDs, movie IDs, ratings on 5 star scale and time stamp.
* movies.dat  : Contains movie IDs, titles and genres.
* users.dat   : Contains user IDs, genders, ages, ocupations and zip-codes.

More information about this can be found in the [README](http://files.grouplens.org/datasets/movielens/ml-1m-README.txt). 

## A brief explanation about singular value decomposition and its' role in machine learning

Singular value decomposition is a matrix factorization method. The general equation can be expressed as follows.

$$X = USV^T$$

Suppose \\(X\\) has \\(n\\) rows and \\(d\\) columns. \\(U\\) is a matrix whose dimensions are \\(n \times n\\), \\(V\\) is another matrix whose dimensions are \\(d \times d\\), and \\(S\\) is a matrix whose dimensions are \\(n \times d\\), the same dimensions as \\(X\\). 

What is 