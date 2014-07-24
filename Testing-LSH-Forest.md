There are two types of tests to perform in order to ensure the correct functionality the LSH Forest.

1. Tests for individual functions of the LSHForest class.
2. Tests for accuracy variation with parameters of implementation.

scikit-learn provides a nice set testing tools for this task. It is elaborated in the [utilities for developers](http://scikit-learn.org/stable/developers/utilities.html) section. I have used following assertions which were imported from `sklearn.utils.testing`.

1. `assert_array_equal`
2. `assert_equal`
3. `assert_raises'

## Testing individual functions

### Testing `fit` function

Requirement of this test is to ensure that the fit function does not work without the necessary arguments provision and it produces correct attributes in the class object(in the sense of dimensions of arrays).

Suppose we initialize a LSHForest as `lshf = LSHForest()`

If the estimator is not fitted with a proper data, it will produce a value error and it is testes as follows:
{% highlight python %}
    # Test whether a value error is raised when X=None
    assert_raises(ValueError, lshf.fit, None)
{% endhighlight %}
