- Broadcasting tells us how numpy performs operations on array of different shapes
- NumPy operations are usually done on pairs of arrays on an element-by-element basis.
  in simplest case, the two arrays must have same shape
  ```numpy
  import numpy as np
  a = np.array([1.0, 2.0, 3.0])
  b = np.array([2.0, 2.0, 2.0])
  a * b
  array([2.,  4.,  6.])
  ```
- The simplest broadcasting example occurs when an array and a scalar value are combined in an operation :
  ```numpy
  import numpy as np
  a = np.array([1.0, 2.0, 3.0])
  b = 2.0
  a * b
  array([2.,  4.,  6.])
  ```
in above examples, both gives same result but second one is more efficient in space and computation power as it takes less space than
first where B is an array and in second it is a scalar.  

**General Broadcasting rules :**  
When operating on two arrays, NumPy compares their shapes element-wise. It starts with the rightmost dimension and works its way left.  
Two dimensions are compatible when,  
1. they are equal, or
2. one of them is 1.
If these conditions are not met, a ```ValueError: operands could not be broadcast together``` exception is thrown, indicating that
the arrays have incompatible shapes.

- The resulting array will have the same number of dimensions as the input array with the greatest number of dimensions, where the size of
  each dimension is the largest size of the corresponding dimension among the input arrays. Note that missing dimensions are assumed to
  have size one.  

**Broadcastable arrays :**  
- A set of arrays is called “broadcastable” to the same shape if the above rules produce a valid result.
- for more understandable example, visit [Broadcastable arrays](https://numpy.org/doc/stable/user/basics.broadcasting.html#broadcastable-arrays)


Broadcasting is a powerful tool for writing short and usually intuitive code that does its computations very efficiently in C. However, 
there are cases when broadcasting uses unnecessarily large amounts of memory for a particular algorithm. In these cases, it is better 
to write the algorithm’s outer loop in Python. This may also produce more readable code, as algorithms that use broadcasting tend to 
become more difficult to interpret as the number of dimensions in the broadcast increases.

np.ix_() function :  
- broadcasting can be achieved using this function without changing the dimensions explicitly.
  ```numpy
  rows = np.array([0, 3], dtype=np.intp)
  columns = np.array([0, 2], dtype=np.intp)
  rows[:, np.newaxis]
  array([[0],
       [3]])
  x[rows[:, np.newaxis], columns]
  array([[ 0,  2],
       [ 9, 11]])
  ```
  using ix_ function it can be simplified to,
  ```numpy
  x[np.ix_(rows, columns)]
  array([[ 0,  2],
       [ 9, 11]])
  ```
- this function can be used in both boolean and integer array indexing. 
  
