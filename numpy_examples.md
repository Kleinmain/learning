# NumPy Examples - explained for beginners

Each section has a short explanation, then a code cell you can run.
Run cells top to bottom (or click **Run All**) - later examples reuse
names like `a` and `m` from earlier cells.

**How to read the notes:**
- **What it does** explains the goal of the example in plain words.
- **Notes** point out details that usually confuse beginners.
- **Try it** suggests a small change so you can experiment.

## 0. Import

**What it does:** loads NumPy into the notebook so we can use it.

**Notes:**
- `import numpy as np` imports the library and gives it the short nickname `np` - that is why every command starts with `np.` instead of `numpy.`.
- The nickname is a convention, not a rule, but almost all Python code uses `np`, so stick with it.
- You only need to run this once per session; the notebook kernel remembers it.


```python
# 0. Import
import numpy as np
print('NumPy version:', np.__version__)
```

    NumPy version: 2.5.4
    

## 1. Creating arrays

**What it does:** shows the most common ways to build an array from scratch.

**Notes:**
- `np.array([...])` turns a normal Python list into an array.
- `np.zeros` / `np.ones` take a *shape* (here `(2, 3)` = 2 rows, 3 columns) and fill it.
- `np.arange(start, stop, step)` is like Python's `range` but returns an array - the stop value is excluded.
- `np.linspace(start, stop, n)` returns `n` evenly spaced values, and it *includes* the stop value.
- Notice `zeros` and `ones` print with dots (`0.`) - they default to floats, while `arange` gives integers.

**Try it:** change `np.linspace(0, 1, 5)` to `np.linspace(0, 1, 11)` and count the values.


```python
a = np.array([1, 2, 3, 4, 5])
print('From list      :', a)
print('Zeros          :', np.zeros((2, 3)))
print('Ones           :', np.ones(4))
print('Range          :', np.arange(0, 10, 2))
print('Evenly spaced  :', np.linspace(0, 1, 5))
```

    From list      : [1 2 3 4 5]
    Zeros          : [[0. 0. 0.]
     [0. 0. 0.]]
    Ones           : [1. 1. 1. 1.]
    Range          : [0 2 4 6 8]
    Evenly spaced  : [0.   0.25 0.5  0.75 1.  ]
    

## 2. Array attributes

**What it does:** inspects the "metadata" of an array - its shape, type and size.

**Notes:**
- `shape` is a tuple with one number per dimension: `(2, 3)` = 2 rows, 3 columns.
- `dtype` is the type of the *elements* (`int64`, `float64`, `bool`, ...).
- `ndim` = number of dimensions (1 = vector, 2 = matrix, ...), `size` = total number of elements.
- `shape` multiplied together always equals `size`.

**Try it:** print `m.shape[0]` and `m.shape[1]` - rows and columns separately.


```python
m = np.array([[1, 2, 3], [4, 5, 6]])
print('shape:', m.shape)
print('dtype:', m.dtype)
print('ndim :', m.ndim)
print('size :', m.size)
```

    shape: (2, 3)
    dtype: int64
    ndim : 2
    size : 6
    

## 3. Reshaping

**What it does:** changes the *shape* of an array without changing its data.

**Notes:**
- `np.arange(12)` makes 12 numbers; `.reshape(3, 4)` reinterprets them as 3 rows x 4 columns.
- Reshape requires the same number of elements: 3 x 4 = 12. `reshape(5, 3)` would fail.
- `ravel()` flattens back to 1-D.
- Reshape returns a *view* of the same data (no copy) when it can.

**Try it:** try `a.reshape(2, 6)` or `a.reshape(4, -1)` - `-1` means "figure this dimension out yourself".


```python
a = np.arange(12)
print('Original     :', a)
print('Reshaped 3x4 :')
print(a.reshape(3, 4))
print('Flattened    :', a.reshape(3, 4).ravel())
```

    Original     : [ 0  1  2  3  4  5  6  7  8  9 10 11]
    Reshaped 3x4 :
    [[ 0  1  2  3]
     [ 4  5  6  7]
     [ 8  9 10 11]]
    Flattened    : [ 0  1  2  3  4  5  6  7  8  9 10 11]
    

## 4. Element-wise arithmetic

**What it does:** applies math to arrays position by position ("element-wise").

**Notes:**
- `a + b` adds the *first* element of `a` to the first of `b`, the second to the second, and so on - it does NOT do a dot product.
- Both arrays must have the same shape (or be broadcastable, see example 13).
- `/` always returns floats, even when the division is exact.
- `**` is power: `a ** 2` squares each element.

**Try it:** try `a % b` (remainder) and `np.sqrt(a)`.


```python
a = np.array([10, 20, 30])
b = np.array([1, 2, 3])
print('a + b :', a + b)
print('a - b :', a - b)
print('a * b :', a * b)
print('a / b :', a / b)
print('a ** 2:', a ** 2)
```

    a + b : [11 22 33]
    a - b : [ 9 18 27]
    a * b : [10 40 90]
    a / b : [10. 10. 10.]
    a ** 2: [100 400 900]
    

## 5. Indexing and slicing

**What it does:** pulls out single elements, rows, columns or sub-blocks.

**Notes:**
- Indexing starts at 0, and 2-D arrays use `m[row, column]`.
- A bare number `m[0]` selects a whole row; `m[:, 1]` means "all rows, column 1" (`:` = everything in that dimension).
- Slices use `start:stop` and the stop index is *excluded*: `m[:2, :2]` keeps rows 0-1 and columns 0-1.
- Negative indices count from the end: `m[-1]` is the last row.

**Try it:** print `m[1:, 1:]` and `m[-1, -1]`.


```python
m = np.array([[1, 2, 3], [4, 5, 6], [7, 8, 9]])
print('Element [1, 2]  :', m[1, 2])
print('Row 0           :', m[0])
print('Column 1        :', m[:, 1])
print('Sub-matrix      :')
print(m[:2, :2])
```

    Element [1, 2]  : 6
    Row 0           : [1 2 3]
    Column 1        : [2 5 8]
    Sub-matrix      :
    [[1 2]
     [4 5]]
    

## 6. Boolean masking

**What it does:** filters values using True/False conditions instead of positions.

**Notes:**
- `a > 0` produces an array of `True`/`False` - one per element.
- Putting that mask inside brackets (`a[a > 0]`) keeps only the elements where it is `True`.
- `a[a < 0] = 0` assigns only into the masked positions - a common way to clip bad values.
- The mask must have the same shape as the array.

**Try it:** try `a[a > 5]` or combine conditions with `&` (and) / `|` (or) - remember the parentheses: `a[(a > 0) & (a < 8)]`.


```python
a = np.array([3, -1, 7, -5, 9, 0])
print('Positive values:', a[a > 0])
print('Mask itself    :', a > 0)
a[a < 0] = 0
print('After clipping negatives:', a)
```

    Positive values: [3 7 9]
    Mask itself    : [ True False  True False  True False]
    After clipping negatives: [3 0 7 0 9 0]
    

## 7. Aggregations

**What it does:** reduces an array (or one dimension of it) to summary statistics.

**Notes:**
- Without `axis`, the method reduces *everything* to one number.
- `axis=0` collapses the rows (you get one value per *column*); `axis=1` collapses the columns (one value per *row*).
- Rule of thumb: `axis=0` goes "down", `axis=1` goes "across".
- Same family: `product`, `median`, `argmin`, `argmax`, `std`, `var`.

**Try it:** compute `a.mean(axis=0)` and compare with `a.sum(axis=0) / 2` (2 = number of rows).


```python
a = np.array([[1, 2, 3], [4, 5, 6]])
print('sum       :', a.sum())
print('column sum:', a.sum(axis=0))
print('row sum   :', a.sum(axis=1))
print('mean      :', a.mean())
print('min / max :', a.min(), a.max())
print('std       :', a.std())
```

    sum       : 21
    column sum: [5 7 9]
    row sum   : [ 6 15]
    mean      : 3.5
    min / max : 1 6
    std       : 1.707825127659933
    

## 8. Matrix multiplication

**What it does:** does real linear-algebra multiplication of two matrices.

**Notes:**
- `A @ B` is matrix multiplication (rows of `A` times columns of `B`) - completely different from `A * B`, which multiplies element-wise.
- The inner dimensions must match: (2x2) @ (2x2) works; (2x3) @ (2x2) does not.
- `np.dot(A, B)` is the older function form of the same operation.
- Remember: `A @ B` is usually *not* equal to `B @ A`.

**Try it:** compare `A @ B` with `A * B` and see how different they are.


```python
A = np.array([[1, 2], [3, 4]])
B = np.array([[5, 6], [7, 8]])
print('A @ B :')
print(A @ B)
print('np.dot :')
print(np.dot(A, B))
```

    A @ B :
    [[19 22]
     [43 50]]
    np.dot :
    [[19 22]
     [43 50]]
    

## 9. Random numbers

**What it does:** generates random data for experiments and simulations.

**Notes:**
- `np.random.default_rng(seed=42)` creates a random generator; the *seed* makes the results reproducible - the same seed always gives the same numbers.
- `rng.random(5)` gives 5 floats between 0 and 1.
- `rng.normal(mean, std, size)` draws from a bell curve; `rng.integers(low, high, size)` gives whole numbers (high is excluded).
- Using one generator object (`rng`) is the modern, recommended style.

**Try it:** change the seed to 7 and rerun - the numbers change, but they will be the same every time you use 7.


```python
rng = np.random.default_rng(seed=42)
print('Uniform 5 :', rng.random(5))
print('Normal 5  :', rng.normal(loc=0, scale=1, size=5))
print('Integers  :', rng.integers(0, 100, size=5))
```

    Uniform 5 : [0.77395605 0.43887844 0.85859792 0.69736803 0.09417735]
    Normal 5  : [-1.30217951  0.1278404  -0.31624259 -0.01680116 -0.85304393]
    Integers  : [50 37 18 92 78]
    

## 10. Conditional selection with np.where

**What it does:** picks values based on a condition - like an if/else for every element.

**Notes:**
- `np.where(condition, x, y)`: where the condition is True take `x`, elsewhere take `y`.
- With only one argument, `np.where(condition)` returns the *indices* where it is True - handy for locating values.
- It is much faster than a Python loop with if/else.

**Try it:** try `np.where(a > 0, 'pos', 'neg')` to label each element.


```python
a = np.array([1, -2, 3, -4, 5])
print('Where positive, else 0:', np.where(a > 0, a, 0))
print('Indices of negatives  :', np.where(a < 0))
```

    Where positive, else 0: [1 0 3 0 5]
    Indices of negatives  : (array([1, 3]),)
    

## 11. Stacking and splitting

**What it does:** glues arrays together or cuts them apart.

**Notes:**
- `np.concatenate([a, b])` joins along an existing axis (1-D arrays become one long array).
- `np.vstack` stacks rows on top of each other ("vertical"); `np.hstack` puts them side by side ("horizontal").
- `np.split(arr, 3)` cuts into 3 equal pieces - the length must divide evenly.

**Try it:** try `np.vstack([a, b, a])` and `np.concatenate([a, b], axis=0)` - same result for 1-D.


```python
a = np.array([1, 2, 3])
b = np.array([4, 5, 6])
print('Concatenate:', np.concatenate([a, b]))
print('Vertical   :')
print(np.vstack([a, b]))
print('Horizontal :')
print(np.hstack([a, b]))
print('Split      :', np.split(np.arange(6), 3))
```

    Concatenate: [1 2 3 4 5 6]
    Vertical   :
    [[1 2 3]
     [4 5 6]]
    Horizontal :
    [1 2 3 4 5 6]
    Split      : [array([0, 1]), array([2, 3]), array([4, 5])]
    

## 12. Sorting and unique values

**What it does:** orders values and removes duplicates.

**Notes:**
- `np.sort(a)` returns a sorted *copy* (the original is untouched).
- `np.argsort(a)` returns the *indices* that would sort it - useful to reorder other arrays the same way.
- `np.unique(a)` returns sorted distinct values - often used to count categories.

**Try it:** use the argsort result to sort a second array: `b[np.argsort(a)]`.


```python
a = np.array([3, 1, 2, 3, 1, 5])
print('Sorted     :', np.sort(a))
print('Sort index :', np.argsort(a))
print('Unique     :', np.unique(a))
```

    Sorted     : [1 1 2 3 3 5]
    Sort index : [1 4 2 0 3 5]
    Unique     : [1 2 3 5]
    

## 13. Broadcasting

**What it does:** lets NumPy combine arrays of *different* shapes when they are compatible.

**Notes:**
- Rule: compare shapes from the right. Dimensions are compatible when they are equal or one of them is 1.
- `m + row` adds `row` to *every row* of `m` - the row is "broadcast" across the matrix.
- A scalar (`m * 2`) is broadcast to every element.
- Broadcasting avoids writing loops, but it can silently do the wrong thing when shapes align by accident - check shapes when a result looks surprising.

**Try it:** try `m + np.array([10, 20])` - why does it fail? (Hint: shapes (2,3) and (2,) don't line up from the right.)


```python
m = np.array([[1, 2, 3], [4, 5, 6]])
row = np.array([10, 20, 30])
print('Matrix + row (broadcast):')
print(m + row)
print('Matrix * 2:')
print(m * 2)
```

    Matrix + row (broadcast):
    [[11 22 33]
     [14 25 36]]
    Matrix * 2:
    [[ 2  4  6]
     [ 8 10 12]]
    

## 14. Universal functions (ufuncs)

**What it does:** applies a math function to every element, fast.

**Notes:**
- `np.sqrt`, `np.exp`, `np.log`, `np.abs` are "ufuncs": they work element-wise on whole arrays and stay fast (implemented in C).
- They are much faster than `[math.sqrt(x) for x in a]`.
- `np.round(a, 1)` rounds to 1 decimal place.

**Try it:** try `np.log10(a)` and `np.sin(np.linspace(0, np.pi, 5))`.


```python
a = np.array([1, 4, 9, 16])
print('sqrt :', np.sqrt(a))
print('exp  :', np.exp(np.array([0, 1, 2])))
print('log  :', np.log(a))
print('abs  :', np.abs(np.array([-3, 4, -5])))
print('round:', np.round(np.array([1.234, 5.678]), 1))
```

    sqrt : [1. 2. 3. 4.]
    exp  : [1.         2.71828183 7.3890561 ]
    log  : [0.         1.38629436 2.19722458 2.77258872]
    abs  : [3 4 5]
    round: [1.2 5.7]
    

## 15. Linear algebra

**What it does:** solves a system of linear equations and other classic matrix problems.

**Notes:**
- We solve `A @ x = b`: `np.linalg.solve(A, b)` finds `x`. We then verify `A @ x` equals `b`.
- Never compute `inv(A) @ b` to solve a system - `solve` is more accurate and faster.
- `np.linalg.inv(A)` returns the inverse; `np.linalg.eigvals(A)` returns the eigenvalues (may be complex, note the `+0.j`).
- `A` must be square and invertible (its determinant must not be 0).

**Try it:** change `b` to `[1, 1]` and see how the solution changes.


```python
A = np.array([[3, 1], [1, 2]])
b = np.array([9, 8])
x = np.linalg.solve(A, b)
print('Solution x       :', x)
print('Check A @ x == b :', A @ x)
print('Inverse          :')
print(np.linalg.inv(A))
print('Eigenvalues      :', np.linalg.eigvals(A))
```

    Solution x       : [2. 3.]
    Check A @ x == b : [9. 8.]
    Inverse          :
    [[ 0.4 -0.2]
     [-0.2  0.6]]
    Eigenvalues      : [3.61803399+0.j 1.38196601+0.j]
    

## 16. Fancy indexing

**What it does:** selects elements using a *list* of indices instead of slices.

**Notes:**
- `a[[0, 2, 4]]` returns elements at positions 0, 2 and 4 - repeat or reorder indices as you like.
- On a 2-D array, `m[[0, 2]]` selects whole rows 0 and 2.
- `a[::-1]` reverses an array (a step of -1 walks backwards).
- Unlike slicing, fancy indexing always returns a *copy*.

**Try it:** try `a[[4, 4, 0]]` - the same element can appear several times.


```python
a = np.array([10, 20, 30, 40, 50])
print('Pick indices [0, 2, 4]:', a[[0, 2, 4]])
m = np.arange(12).reshape(3, 4)
print('Rows 0 and 2:')
print(m[[0, 2]])
print('Reverse:', a[::-1])
```

    Pick indices [0, 2, 4]: [10 30 50]
    Rows 0 and 2:
    [[ 0  1  2  3]
     [ 8  9 10 11]]
    Reverse: [50 40 30 20 10]
    

## 17. Views vs copies

**What it does:** shows a classic NumPy gotcha - slices share memory with the original.

**Notes:**
- Basic slicing (`a[1:3]`) returns a **view**: changing it changes the original!
- `.copy()` makes an independent **copy**: changing it leaves the original alone.
- Fancy indexing (example 16) also returns a copy, unlike slicing. That inconsistency surprises everyone once.
- If you want to keep a slice safe, call `.copy()` on it.

**Try it:** remove the `.copy()` and rerun - watch the original array change.


```python
a = np.array([1, 2, 3, 4])
view = a[1:3]          # slice -> view
view[0] = 99
print('After editing the slice, original a:', a)
copy = a[1:3].copy()   # explicit copy
copy[0] = -1
print('After editing the copy,   original a:', a)
```

    After editing the slice, original a: [ 1 99  3  4]
    After editing the copy,   original a: [ 1 99  3  4]
    

## 18. Data types and casting

**What it does:** inspects and converts the element type of arrays.

**Notes:**
- An array has a single `dtype` for all elements - unlike Python lists.
- `.astype(float)` converts (makes a new array); comparing with `>` produces a `bool` array.
- Mixing types promotes to the "wider" one: int + float -> float.
- Choosing the right dtype saves memory: `int32` uses half the memory of `int64`.

**Try changing:** `a.astype(str)` to see strings.


```python
a = np.array([1, 2, 3])
print('int64  :', a.dtype)
print('float  :', a.astype(float).dtype, a.astype(float))
print('bool   :', (a > 1).dtype, a > 1)
print('Type promotion:', (a + 0.5).dtype)
```

    int64  : int64
    float  : float64 [1. 2. 3.]
    bool   : bool [False  True  True]
    Type promotion: float64
    

## 19. Handling NaN values

**What it does:** deals with missing values - `NaN` ("Not a Number").

**Notes:**
- `NaN` poisons statistics: `mean` of an array containing NaN is NaN.
- `np.isnan(a)` detects them; `np.nanmean` (and `nansum`, `nanmax`, ...) ignore them.
- `np.nan_to_num(a, nan=0.0)` replaces them with a value.
- NaN never equals anything, not even itself: `np.nan == np.nan` is False. Use `np.isnan` instead.

**Try it:** check `np.nan == np.nan` yourself.


```python
a = np.array([1.0, np.nan, 3.0, np.nan, 5.0])
print('Array   :', a)
print('isnan   :', np.isnan(a))
print('mean (broken by NaN) :', a.mean())
print('nanmean (ignores NaN):', np.nanmean(a))
print('Filled  :', np.nan_to_num(a, nan=0.0))
```

    Array   : [ 1. nan  3. nan  5.]
    isnan   : [False  True False  True False]
    mean (broken by NaN) : nan
    nanmean (ignores NaN): 3.0
    Filled  : [1. 0. 3. 0. 5.]
    

## 20. Meshgrid

**What it does:** builds coordinate grids out of two 1-D arrays.

**Notes:**
- `np.meshgrid(x, y)` returns two 2-D arrays: `X` repeats the x-values along rows, `Y` repeats the y-values along columns.
- Every pair `(X[i, j], Y[i, j])` is one point of the grid.
- Typical use: evaluating a function of two variables over a grid, or plotting surfaces.


```python
x = np.array([0, 1, 2])
y = np.array([10, 20])
X, Y = np.meshgrid(x, y)
print('X:')
print(X)
print('Y:')
print(Y)
```

    X:
    [[0 1 2]
     [0 1 2]]
    Y:
    [[10 10 10]
     [20 20 20]]
    

## 21. Clipping and conditional selection

**What it does:** limits values to a range, and labels values by conditions.

**Notes:**
- `np.clip(a, min, max)` forces every element into the `[min, max]` interval.
- `np.select(conditions, choices, default)` checks conditions in order - the *first* True one wins.
- These replace many if/else chains and run much faster.

**Try it:** add a third condition, e.g. `a > 10` mapped to `'huge'`.


```python
a = np.array([-5, -1, 0, 2, 8, 15])
print('clip to [0, 10]:', np.clip(a, 0, 10))
print('select       :', np.select([a < 0, a < 10], ['negative', 'small'], default='big'))
```

    clip to [0, 10]: [ 0  0  0  2  8 10]
    select       : ['negative' 'negative' 'small' 'small' 'small' 'big']
    

## 22. Tiling and repeating

**What it does:** duplicates elements in different patterns.

**Notes:**
- `np.tile(a, 2)` repeats the *whole array* twice: `[1 2 3 1 2 3]`.
- `np.repeat(a, 2)` repeats *each element* twice: `[1 1 2 2 3 3]`.
- `np.pad(a, 2, ...)` adds 2 values on each side - very common before image/convolutions work.

**Try it:** compare `np.tile(a, 3)` with `np.repeat(a, 3)`.


```python
a = np.array([1, 2, 3])
print('tile  :', np.tile(a, 2))
print('repeat:', np.repeat(a, 2))
print('pad   :', np.pad(a, 2, mode='constant', constant_values=0))
```

    tile  : [1 2 3 1 2 3]
    repeat: [1 1 2 2 3 3]
    pad   : [0 0 1 2 3 0 0]
    

## 23. Saving and loading arrays

**What it does:** stores arrays on disk and reads them back.

**Notes:**
- `.npy` (`np.save` / `np.load`) is NumPy's binary format: fast and exact, but not human-readable.
- `.csv` (`np.savetxt` / `np.loadtxt`) is plain text: slower and loses exact float precision, but you can open it anywhere.
- The files are created next to the notebook and cleaned up at the end of the cell.

**Try it:** open `arr.csv` in an editor *before* the cleanup line runs - you'll see it is just comma-separated numbers.


```python
import os
a = np.arange(6).reshape(2, 3)
np.save('arr.npy', a)                    # binary format
np.savetxt('arr.csv', a, delimiter=',')  # text format
print('Loaded .npy:')
print(np.load('arr.npy'))
print('Loaded .csv:')
print(np.loadtxt('arr.csv', delimiter=','))
os.remove('arr.npy')
os.remove('arr.csv')
```

    Loaded .npy:

    
    [[0 1 2]
     [3 4 5]]
    Loaded .csv:
    [[0. 1. 2.]
     [3. 4. 5.]]
    

## 24. Vectorization vs Python loops (speed)

**What it does:** measures how much faster NumPy is compared to a plain Python loop.

**Notes:**
- Both do exactly the same work (`x * 2 + 1`) for 1 million numbers.
- The loop runs in slow interpreted Python; the NumPy version runs one compiled C loop over the whole array.
- Expect NumPy to be tens of times faster - this is the main reason NumPy exists.
- `time.perf_counter()` measures elapsed time in seconds.

**Try it:** increase `n` to 10 million and watch the gap grow.


```python
import time
n = 1_000_000

t0 = time.perf_counter()
loop_result = [x * 2 + 1 for x in range(n)]
t1 = time.perf_counter()

arr = np.arange(n)
t2 = time.perf_counter()
vec_result = arr * 2 + 1
t3 = time.perf_counter()

print(f'Python loop : {t1 - t0:.4f} s')
print(f'NumPy vector: {t3 - t2:.4f} s')
print(f'Speedup     : {(t1 - t0) / (t3 - t2):.1f}x faster')
```

    Python loop : 0.2251 s
    NumPy vector: 0.0080 s
    Speedup     : 28.2x faster
    

## 25. einsum - one notation for many operations (advanced)

**What it does:** expresses dot products, transposes, sums and diagonals with a single notation.

**Notes:**
- Read `'ik,kj->ij'` as: take `A` indexed by `(i, k)`, `B` by `(k, j)`, and produce result `(i, j)` - the repeated index `k` is summed over. That is exactly matrix multiplication.
- `'ij->ji'` is a transpose, `'ij->i'` sums each row, `'ii->i'` extracts the diagonal, `'ij,ij->'` is the full element-wise dot product.
- It looks cryptic at first, but it replaces lots of special cases with one consistent rule.


```python
A = np.array([[1, 2], [3, 4]])
B = np.array([[5, 6], [7, 8]])
print('Matrix multiply   :', np.einsum('ik,kj->ij', A, B))
print('Transpose         :', np.einsum('ij->ji', A))
print('Row sums          :', np.einsum('ij->i', A))
print('Diagonal          :', np.einsum('ii->i', A))
print('Element-wise sum  :', np.einsum('ij,ij->', A, B))
```

    Matrix multiply   : [[19 22]
     [43 50]]
    Transpose         : [[1 3]
     [2 4]]
    Row sums          : [3 7]
    Diagonal          : [1 4]
    Element-wise sum  : 70
    

## 26. Memory layout and strides (advanced)

**What it does:** peeks at how arrays are stored in memory - the reason some operations are faster than others.

**Notes:**
- An array is one flat block of memory; `strides` tells how many *bytes* to jump to move one step along each dimension. Here a step along a row is 8 bytes (one int64), along a column 32 bytes (a whole row of 4).
- `a[:, 0]` is a view whose stride is 32 - its values are spread out in memory, not contiguous.
- Summing along the *contiguous* axis is much faster because the CPU reads memory sequentially (cache-friendly). Compare the two timings on a big matrix.
- This is why "vectorized" code can still be slow if the access pattern is bad.


```python
import time
a = np.arange(12).reshape(3, 4)
print('strides (bytes per step):', a.strides)
col = a[:, 0]
print('column view strides    :', col.strides)
print('column is contiguous   :', col.flags['C_CONTIGUOUS'])

big = np.random.default_rng(0).random((2000, 2000))
t0 = time.perf_counter(); big.sum(axis=0); t1 = time.perf_counter()
t2 = time.perf_counter(); big.sum(axis=1); t3 = time.perf_counter()
print(f'sum axis=0 (across rows)  : {t1 - t0:.4f} s')
print(f'sum axis=1 (within rows)  : {t3 - t2:.4f} s  <- faster, contiguous')
```

    strides (bytes per step): (32, 8)
    column view strides    : (32,)
    column is contiguous   : False
    sum axis=0 (across rows)  : 0.0029 s
    sum axis=1 (within rows)  : 0.0063 s  <- faster, contiguous
    

## 27. Broadcasting pitfalls and keepdims (advanced)

**What it does:** demonstrates the most common broadcasting bug and how `keepdims` fixes it.

**Notes:**
- `a.mean(axis=1)` gives shape `(2,)` - one mean per row, but with the dimension *removed*.
- Subtracting that from `a` fails (or silently misbehaves for square arrays!) because `(2,)` is matched against the *columns* (3), not the rows.
- `keepdims=True` keeps the reduced axis as size 1: shape `(2, 1)`, which broadcasts correctly against `(2, 3)`.
- Always `keepdims=True` when the result will be combined back with the original array.


```python
a = np.arange(6).reshape(2, 3).astype(float)
row_mean = a.mean(axis=1)
print('row_mean shape        :', row_mean.shape)
try:
    print(a - row_mean)
except ValueError as e:
    print('Error:', e)
row_mean_keep = a.mean(axis=1, keepdims=True)
print('with keepdims, shape  :', row_mean_keep.shape)
print('centered rows         :')
print(a - row_mean_keep)
```

    row_mean shape        : (2,)
    Error: operands could not be broadcast together with shapes (2,3) (2,) 
    with keepdims, shape  : (2, 1)
    centered rows         :
    [[-1.  0.  1.]
     [-1.  0.  1.]]
    

## 28. sliding_window_view - rolling statistics (advanced)

**What it does:** creates overlapping windows over an array without copying data - the basis for rolling averages, moving medians, etc.

**Notes:**
- `sliding_window_view(x, 3)` gives every consecutive block of 3: `[1,2,3]`, `[2,3,4]`, ...
- The result is a *view* - no data is duplicated in memory, even though it looks like much more.
- Aggregating over the window axis (`axis=1`) computes rolling statistics in one vectorized line.
- A pandas-style rolling mean, done with pure NumPy.


```python
from numpy.lib.stride_tricks import sliding_window_view
x = np.array([1, 2, 3, 4, 5, 6])
windows = sliding_window_view(x, 3)
print('Windows of 3:')
print(windows)
print('Rolling mean:', windows.mean(axis=1))
```

    Windows of 3:
    [[1 2 3]
     [2 3 4]
     [3 4 5]
     [4 5 6]]
    Rolling mean: [2. 3. 4. 5.]
    

## 29. Structured arrays - table-like data (advanced)

**What it does:** stores mixed-type rows (like a tiny table) in one array.

**Notes:**
- The `dtype` is a list of `(name, type)` fields - think of them as columns: `id` (int), `name` (text), `score` (float).
- Access a "column" with `people['name']`, and filter rows with `people[people['score'] > 30]`.
- For heavy table work use pandas; structured arrays are handy for compact binary storage.
- `'U10'` means unicode text up to 10 characters; `'i4'` is 4-byte int, `'f4'` is 4-byte float.


```python
people = np.array([(1, 'Alice', 31.5), (2, 'Bob', 25.0)],
                  dtype=[('id', 'i4'), ('name', 'U10'), ('score', 'f4')])
print(people)
print('Names:', people['name'])
print('Scores > 30:', people[people['score'] > 30])
```

    [(1, 'Alice', 31.5) (2, 'Bob', 25. )]
    Names: ['Alice' 'Bob']
    Scores > 30: [(1, 'Alice', 31.5)]
    

## 30. Masked arrays - NaN alternatives (advanced)

**What it does:** marks values as "invalid" while keeping the array's original shape.

**Notes:**
- `np.ma.masked_where(condition, a)` hides elements but keeps them in place - unlike filtering, which removes them.
- Aggregations (`mean`, `sum`, ...) automatically ignore masked values.
- `masked.filled(0)` gives a normal array with the masked spots replaced.
- Often nicer than NaN when working with integer data (NaN only exists for floats).


```python
a = np.array([1.0, -999.0, 3.0, -999.0, 5.0])
masked = np.ma.masked_where(a == -999.0, a)
print('Masked array :', masked)
print('Mean of valid:', masked.mean())
print('Filled       :', masked.filled(0))
```

    Masked array : [1.0 -- 3.0 -- 5.0]
    Mean of valid: 3.0
    Filled       : [1. 0. 3. 0. 5.]
    

## 31. np.vectorize vs true ufuncs (advanced)

**What it does:** proves a common myth - `np.vectorize` does NOT make your code faster.

**Notes:**
- `np.vectorize` is a convenience wrapper that still calls your Python function for every element - it is a loop in disguise.
- The plain list comprehension is about as fast (sometimes faster).
- Real speedups come from rewriting the logic with array operations, or from true ufuncs written in C.
- Rule: use `np.vectorize` for readability, never for performance.


```python
import time
def is_prime(n):
    if n < 2:
        return False
    return all(n % d for d in range(2, int(n ** 0.5) + 1))

nums = np.arange(50_000)

t0 = time.perf_counter()
vec = np.vectorize(is_prime)(nums)
t1 = time.perf_counter()

t2 = time.perf_counter()
loop = [is_prime(n) for n in nums]
t3 = time.perf_counter()

print(f'np.vectorize : {t1 - t0:.3f} s')
print(f'plain loop   : {t3 - t2:.3f} s')
print('Same results :', np.array_equal(vec, loop))
print('=> np.vectorize is a loop underneath: no speedup!')
```

    np.vectorize : 0.237 s
    plain loop   : 0.437 s
    Same results : True
    => np.vectorize is a loop underneath: no speedup!
    

## 32. argmax + take_along_axis - per-row selections (advanced)

**What it does:** finds the best element per row and picks values along an axis using index arrays.

**Notes:**
- `scores.argmax(axis=1)` returns the *position* of the maximum in each row.
- `scores[np.arange(2), best]` pairs row numbers with positions - classic "advanced indexing" trick.
- `np.take_along_axis(scores, idx, axis=1)` is the general version for any number of dimensions: idx must have the same shape as the input except along `axis`.
- `argsort(axis=1)[:, -2:]` gets the top-2 positions per row.

**Try it:** change `-2:` to `-1:` to get only the best value.


```python
scores = np.array([[70, 90, 80],
                   [95, 60, 88]])
best = scores.argmax(axis=1)
print('Best index per row :', best)
print('Best score per row :', scores[np.arange(2), best])
print('Via take_along_axis:', np.take_along_axis(scores, best[:, None], axis=1).ravel())
order = scores.argsort(axis=1)[:, -2:]
print('Top-2 per row:')
print(np.take_along_axis(scores, order, axis=1))
```

    Best index per row : [1 0]
    Best score per row : [90 95]
    Via take_along_axis: [90 95]
    Top-2 per row:
    [[80 90]
     [88 95]]
    
