The core of numpy array is ```ndarray``` object i.e., n-dimensional array of homogenous datatypes.  

Specifications of numpy array :  
- It has fixed size at creation (non-dynamic)
- All elements are required to be of same datatypes

Important attributes for ndarray object :  
- `ndarray.ndim` --> the number of axes (dimensions) of the array.
- `ndarray.shape` --> a tuple indicating size of the array in each dimension for ex., (n,m)
- `ndarray.size` --> the total number of elements of the array. for ex., n x m
- `ndarray.dtype` --> object describes the type of elements in the array
- `ndarray.itemsize` --> a size in bytes of element present in array

**Array Creation :**  
- `var = np.array()`
  - it takes a sequence of numbers as an argument
  - deduces dtype based on the elements present in the sequence
  - we can also specify dtype using argument *dtype=* for ex., dtype=np.complex128
- `var = np.zeros()`
  - create an array of zeros
  - takes a shape as the argument for ex. (n,m)
  - dtype=float (default is np.float64)
- `var = np.ones()`
  - create an array of ones
  - takes a shape as the argument
  - dtype=float by default
- `var = np.empty()`
  - create an array of random number depends of state of the memory
  - default dtype=float
  - it also takes shape as the argument
- `var = np.arange()`
  - create an array of sequence of numbers
  - Syntax : ```np.arange(start,stop,step,dtype=None)```
  - start, stop and step can be int or float values but for float values we have to be careful it sometimes include the last or exclude the last and act unpredictable for that we use `np.linspace()`.
  - it creates 1D array always we have to use .reshape() to shape it
- `var = np.linspace()`
  - it also gives 1D array
  - Syntax : ```np.linspace(start,stop,num=50,endpoint=True,retstep=False,dtype=None)```
  - The numpy.linspace() function creates a 1D NumPy array of evenly spaced numbers over a specified interval, where you specify the exact number of elements you want rather than the step size.
  - endpoint=True means include the last value otherwise exclude
  - retstep=True means it returns a tuple (samples,step)
  - dtype defaults to float64 even if start and stop are integers
endpoint is calculated as : (stop - start) / num - 1 by including else divide by num instead num - 1.

**Printing Arrays :**  
When you print an array, NumPy displays it in a similar way to nested lists, but with the following layout:  
  - the last axis is printed from left to right, it always represent columns
  - the second-to-last is printed from top to bottom, it always represent rows
  - the rest are also printed from top to bottom, with each slice separated from the next by an empty line.  
  
using negative indexing,  
columns : axis=-1 (always last)  
rows : axis=-2 (always second to last)  

If an array is too large to be printed, NumPy automatically skips the central part of the array and only prints the corners:  
```python
print(np.arange(10000))
[   0    1    2 ... 9997 9998 9999]

print(np.arange(10000).reshape(100, 100))
[[   0    1    2 ...   97   98   99]
 [ 100  101  102 ...  197  198  199]
 [ 200  201  202 ...  297  298  299]
 ...
 [9700 9701 9702 ... 9797 9798 9799]
 [9800 9801 9802 ... 9897 9898 9899]
 [9900 9901 9902 ... 9997 9998 9999]]
```
  
To disable this behaviour and force NumPy to print the entire array, you can change the printing options using set_printoptions.  
```python 
np.set_printoptions(threshold=sys.maxsize)  # sys module should be imported
```

**Creating arrays with random values :**  
- Create a generator object :
```Python
import numpy as np
rng = np.random.default_rng(num) # generator object
```
to actually get numbers out of it we use following methods :  
1. `rng.random(shape)` : Random floats between 0.0 (inclusive) and 1.0 (exclusive).
2. `rng.integers(low,high,size=(n,m))` : Random whole numbers from low up to high (not including).
3. `rng.normal(loc, scale, size=val)` : Random numbers from a bell curve (loc = mean, scale = std dev).
4. `rng.choice(array, size=val, replace)` : Picks random items from an existing list/array.
5. `rng.shuffle(array)` : Shuffles an array in-place (great for shuffling datasets).

  
