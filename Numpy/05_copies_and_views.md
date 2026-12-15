- Simple assignments make no copy of objects or their data.
  ```
  a = np.array([[ 0,  1,  2,  3],
              [ 4,  5,  6,  7],
              [ 8,  9, 10, 11]])
  b = a            # no new object is created
  b is a           # a and b are two names for the same ndarray object
  True
  ```
- When you pass a variable into a Python function, Python passes a reference to the exact same object in memory rather than making a duplicate
  copy.
- If a is mutable (like a list, dict, or np.ndarray), changing x in-place inside the function will also change a outside the function:
  ```
  def f(x):
    print(id(x))

  id(a)  # id is a unique identifier of an object 
  148293216  # may vary
  f(a)   
  148293216  # may vary
  ```
- During f(a): Python does not copy the data inside a. Instead, it creates a new local name x inside the function and points it directly to
  that same object at 148293216.


**View(Shallow Copy) :**  
- A NumPy view (c = a.view()) creates a separate array wrapper with its own shape and metadata, while pointing to the exact same
  underlying data buffer in memory as a.
  ```
  c = a.view()
  c is a                 # c is a brand new array object(different id)
  False
  c.base is a            # c is a view of the data owned by a
  True                   # c borrows its actual numbers from a
  c.flags.owndata        # c does not own its own memory; a owns it
  False
  
  c = c.reshape((2, 6))  # a's shape doesn't change, reassigned c is still a view of a
  a.shape                # Because c has its own metadata (shape, strides, dimensions), reshaping c into (2, 6) only changes how c reads the data.
  (3, 4)                 # a stays (3, 4), and c remains a live view of a's data.
  c[0, 4] = 1234         # a's data changes
  a                      # Changing a Value Modifies Both Arrays
  array([[   0,    1,    2,    3],
         [1234,    5,    6,    7],
         [   8,    9,   10,   11]])
  ```
- Slicing an array returns a view of it:
  ```
  s = a[:, 1:3]
  s[:] = 10  # s[:] is a view of s. Note the difference between s = 10 and s[:] = 10
  a
  array([[   0,   10,   10,    3],
         [1234,   10,   10,    7],
         [   8,   10,   10,   11]])
  ```


**Deep Copy :**  
- The copy method makes a complete copy of the array and its data.
  ```
  d = a.copy()  # a new array object with new data is created
  d is a
  False
  d.base is a  # d doesn't share anything with a
  False
  d[0, 0] = 9999
  a
  array([[   0,   10,   10,    3],
         [1234,   10,   10,    7],
         [   8,   10,   10,   11]])
  ```
- Sometimes copy should be called after slicing if the original array is not required anymore. For example, suppose a is a huge 
intermediate result and the final result b only contains a small fraction of a, a deep copy should be made when constructing b with
slicing:
```
a = np.arange(int(1e8))
b = a[:100].copy()
del a  # the memory of ``a`` can be released.
```

