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
1. `numpy.column_stack(tup)` --> Stack 1-D arrays as columns into a 2-D array.  
   ```numpy
   import numpy as np
	a = np.array((1,2,3))
	b = np.array((4,5,6))
	np.column_stack((a,b))
	array([[1, 4],
       [2, 5],
       [3, 6]])
	```
   - steps:
     	- if their is an 1D array make it a 2D array for ex., [1,2,3] --> [[1],[2],[3]] and if the array is 2D keep it as it is.
     	- once we got both 2D, stick them horizontally. which is np.concat(arrays,axis=1) 

2. `numpy.stack(arrays,axis=0)` --> Join a sequence of arrays along a new axis
   - If you stack N arrays that each have shape (X, Y):
		• axis=0 gives shape (N, X, Y)
		• axis=1 gives shape (X, N, Y)
		• axis=2 (or -1) gives shape (X, Y, N)

3. `numpy.hstack(tup)` --> Stack arrays in sequence horizontally (column wise).
4. `numpy.vstack(tup)` --> Stack arrays in sequence vertically (row wise).
5. `numpy.concat(arrays)` --> Join a sequence of arrays along an existing axis.
   - if you have to concat the two arrays of size (2,4) and (1,4) by axis = 0 then resultant shape will be (3,4).  
   - if you have to concat the two arrays of size (2,1) and (2,4) by axis = 1 then resultant shape will be (2,5).
   - if you have to concat the two arrays of size (2,3) and (3,2), it is not possible without reshaping because none of the one dimension is
     equal.  

- In general, for arrays with more than two dimensions, hstack stacks along their second axes, vstack stacks along their first axes, and concatenate allows for an optional arguments giving the number of the axis along which the concatenation should happen.

| Feature | `np.c_[A, B]` | `np.column_stack((A, B))` |
| :--- | :--- | :--- |
| **Syntax** | Indexing brackets `[]` | Function call `()` |
| **1D & 2D behavior** | Stands 1D arrays as columns, joins on `axis=1` | Identical |
| **3D+ behavior** | Concatenates along `axis=-1` (last axis) | Concatenates along `axis=1` (second axis) |
| **Inline slices** | Supported (e.g., `np.c_[1:4, 4:7]` → `[[1, 4], [2, 5], [3, 6]]`) | Not supported |
      
np.r_ and np.c_ :  
  
| Feature | `np.r_[A, B]` | `np.c_[A, B]` |
| :--- | :--- | :--- |
| **Default Axis** | First axis (`axis=0`) | Last axis (`axis=-1` / `axis=1` in 2D) |
| **Two 1D inputs `(3,)`** | Single 1D array `(6,)` | 2D array with 2 columns `(3, 2)` |
| **Two 2D inputs `(2, 2)`** | Stacked vertically as rows `(4, 2)` | Joined horizontally as columns `(2, 4)` |
| **Inline slices (`1:4`)** | Supported (e.g., `np.r_[1:4, 4:7]` → `[1, 2, 3, 4, 5, 6]`) | Supported (e.g., `np.c_[1:4, 4:7]` → `[[1, 4], [2, 5], [3, 6]]`) |
| **String directives** | Supported as first item to control output shape (`'1'` joins on `axis=1`; `'c'` makes a 2D column `(N, 1)`; `'r'` makes a 2D row `(1, N)`) | Not supported |
| **Closest function** | `np.concatenate((A, B), axis=0)` (both join arrays end-to-end along `axis=0` without adding new dimensions) | `np.column_stack((A, B))` (both turn 1D inputs into standing columns and join on `axis=1`) |
  
np.hsplit() and np.vsplit() :  


| Feature | `np.hsplit(arr, indices_or_sections)` | `np.vsplit(arr, indices_or_sections)` |
| :--- | :--- | :--- |
| **Full Name** | Horizontal Split | Vertical Split |
| **Target Axis** | `axis=1` (splits along `axis=0` if 1D) | `axis=0` |
| **Visual Action** | Vertical cuts (separates **columns**) | Horizontal cuts (separates **rows**) |
| **Equivalent Call** | `np.split(arr, ..., axis=1)` *(for 2D+)* | `np.split(arr, ..., axis=0)` |
| **Min Dimensions** | 1D | 2D (raises `ValueError` on 1D arrays) |
| **Example (`(2, 4)` array)** | `np.hsplit(arr, 2)` → two `(2, 2)` arrays | `np.vsplit(arr, 2)` → two `(1, 4)` arrays |
| **Return Type** | Python `list` of array **views** | Python `list` of array **views** |

- `numpy.split(arr,indices_or_sections,axis=0)` --> Split array into multiple sub-arrays of equal size.
  - if indices_or_sections is an integer the array will be divided into N equal arrays along axis. If such a split is not possible, an error is raised.
  - If indices_or_sections is a 1-D array of sorted integers, the entries indicate where along axis the array is split. For example, [2, 3] would, for axis=0, result in
	ary[:2]
	ary[2:3]
	ary[3:]
  - If an index exceeds the dimension of the array along axis, an empty sub-array is returned correspondingly.

- `numpy.array_split()` --> Split an array into multiple sub-arrays.
  - The only difference between these functions is that array_split allows indices_or_sections to be an integer that does not equally divide the axis. For an array of length l that should be split into n sections, it returns l % n sub-arrays of size l//n + 1 and the rest of size l//n.
