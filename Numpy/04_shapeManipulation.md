- Shape means the number of elements present in each dimension. for ex., (n,m) , (p,q,r), etc.

**Changing the shape of array :**  
```numpy
a.ravel()  # returns the array, flattened
array([3., 7., 3., 4., 1., 4., 2., 2., 7., 2., 4., 9.])
a.reshape(6, 2)  # returns the array with a modified shape
array([[3., 7.],
       [3., 4.],
       [1., 4.],
       [2., 2.],
       [7., 2.],
       [4., 9.]])
a.T  # returns the array, transposed
array([[3., 1., 7.],
       [7., 4., 2.],
       [3., 2., 4.],
       [4., 2., 9.]])
a.T.shape
(4, 3)
a.shape
(3, 4)
```
This above three commands return the modified array but do not change the original array.  
- No matter how much dimensions does array have it is stored in memory as a 1D array so ravel is fast here as it go in column to column order
  like C-style.in Fortan programming (F-style) we go row to row order.

- The reshape function returns its argument with a modified shape, whereas the ndarray.resize method modifies the array itself:
 ```
  a
array([[3., 7., 3., 4.],
       [1., 4., 2., 2.],
       [7., 2., 4., 9.]])
a.resize((2, 6))
a
array([[3., 7., 3., 4., 1., 4.],
       [2., 2., 7., 2., 4., 9.]])
```
- we can also use -1 in reshape but only one -1 is allowed, for example (3,4,-1) or (3,-1). using -1 it calculates that remaining dimension
  using size. for ex., let's in case of (3,4,-1) you have array size of 24 and you reshaped array to (3,4,-1) so it auto calculates the value
  at -1 by 24 / (3 x 4) which is 2 their it returns the array of size (3,4,2).

Cases of copy and view while using .reshape() function :  
- If the elements of your array are stored in a contiguous (unbroken) block in memory that matches the requested order ('C' by default),
   .reshape() simply creates a new array header with updated shape and strides pointing to the exact same data buffer.
  *It means modifying the array will also modify the original array because of view*
- the elements are scattered in memory—usually because the array was created via transposing (.T) or non-contiguous slicing
  (like a[:, ::2])—NumPy cannot represent the new shape simply by adjusting strides. Instead, it silently allocates new memory and copies
  the data into a contiguous block.
  *It means modifying the array will not affect the original array because of copy*

Functions : 
1. `numpy.resize(arr,new_shape)` --> return a new array with the specified shape.
2. `ndarray.resize(new_shape)` --> Change shape and size of array in-place.
3. `np.reshape` and `ndarray.reshape` :  
| Feature | `np.reshape(a, newshape, ...)` | `a.reshape(*shape, ...)` |
| :--- | :--- | :--- |
| **Input type (`a`)** | Accepts any **array-like** object (Python `list`, `tuple`, or `ndarray`). | Requires an existing **`ndarray`**. |
| **How shape is passed** | Must pass shape as a **single tuple, list, or int** (e.g., `np.reshape(a, (2, 3))`). Passing `np.reshape(a, 2, 3)` raises a `TypeError`. | Accepts **separate integers** (`a.reshape(2, 3)`) **or** a tuple (`a.reshape((2, 3))`). |
| **Method chaining** | Cannot be chained directly onto an expression. | Ideal for chaining (e.g., `np.arange(6).reshape(2, 3)`). |
4. `numpy.ravel(arr,order='C')` --> return a contiguous flattened array  


**Stacking together different arrays :**  

		
