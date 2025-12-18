***
# Linalg API
## Basic Matrix Operations
***
### `Linalg.add(A, B)`
**Description**  
Computes the elementwise sum of two matrices `A` and `B`.

**Parameters**
- `A` (`Array`)  
  First input matrix.
- `B` (`Array`)  
  Second input matrix. Must have the same shape as `A`.

**Returns**
- (`Array`)  
  Matrix containing the elementwise sum `A + B`.

**Raises**
- If `A` and `B` have different dimensions.

**Notes**
- Both inputs must be 2D arrays with identical shapes.
- This operation performs no broadcasting.

**Example**
```gdscript
var A = [[1, 2], [3, 4]]
var B = [[5, 6], [7, 8]]

var result = Linalg.add(A, B)
# result == [[6.0, 8.0], [10.0, 12.0]]
```
***
### `Linalg.mult(A, B)`

**Description**  
Performs matrix multiplication of `A` and `B`.

**Parameters**
- `A` (`Array`)  
  Left-hand matrix of shape `(m, n)`.
- `B` (`Array`)  
  Right-hand matrix of shape `(n, k)`.

**Returns**
- (`Array`)  
  Resulting matrix of shape `(m, k)`.

**Raises**
- If the number of columns in `A` does not match the number of rows in `B`.

**Notes**
- This is standard matrix multiplication, not elementwise multiplication.
- No broadcasting is performed.

**Example**
```gdscript
var A = [[1, 2], [3, 4]]
var B = [[5, 6], [7, 8]]

var result = Linalg.mult(A, B)
# result == [[19.0, 22.0], [43.0, 50.0]]
```
***
### `Linalg.scalar_mult(A, s)`

**Description**  
Multiplies every element of matrix `A` by a scalar value `s`.

**Parameters**
- `A` (`Array`)  
  Input matrix.
- `s` (`float`)  
  Scalar multiplier.

**Returns**
- (`Array`)  
  Matrix where each element of `A` has been multiplied by `s`.

**Raises**
- None.

**Notes**
- Equivalent to elementwise multiplication by a constant.
- The shape of `A` is preserved.

**Example**
```gdscript
var A = [[1, 2], [3, 4]]

var result = Linalg.scalar_mult(A, 2.0)
# result == [[2.0, 4.0], [6.0, 8.0]]
```
***
### `Linalg.elem_mult(A, B)`

**Description**  
Performs elementwise multiplication of two matrices `A` and `B`.

**Parameters**
- `A` (`Array`)  
  First input matrix.
- `B` (`Array`)  
  Second input matrix. Must have the same shape as `A`.

**Returns**
- (`Array`)  
  Matrix containing the elementwise product of `A` and `B`.

**Raises**
- If `A` and `B` have different dimensions.

**Notes**
- This operation multiplies corresponding elements independently.
- This is not matrix multiplication.

**Example**
```gdscript
var A = [[1, 2], [3, 4]]
var B = [[5, 6], [7, 8]]

var result = Linalg.elem_mult(A, B)
# result == [[5.0, 12.0], [21.0, 32.0]]
```
***
### `Linalg.transpose(A)`

**Description**  
Computes the transpose of matrix `A`.

**Parameters**
- `A` (`Array`)  
  Input matrix of shape `(rows, cols)`.

**Returns**
- (`Array`)  
  Transposed matrix of shape `(cols, rows)`.

**Raises**
- None.

**Notes**
- Rows become columns and columns become rows.
- The original matrix is not modified.

**Example**
```gdscript
var A = [[1, 2], [3, 4]]

var result = Linalg.transpose(A)
# result == [[1.0, 3.0], [2.0, 4.0]]
```
***
### `Linalg.inv(A)`

**Description**  
Computes the matrix inverse of `A`.

**Parameters**
- `A` (`Array`)  
  Square input matrix.

**Returns**
- (`Array`)  
  Inverse of matrix `A`.

**Raises**
- If `A` is not a square matrix.
- If `A` is singular or non-invertible.

**Notes**
- Uses Eigen’s dense matrix inversion.
- Numerical stability depends on the conditioning of `A`.
- For ill-conditioned matrices, consider using `pinv` instead.

**Example**
```gdscript
var A = [[4, 7], [2, 6]]

var result = Linalg.inv(A)
# result == [[0.6, -0.7], [-0.2, 0.4]]
```

## Reductions & Global Statistics
***

### `Linalg.sum(A)`

**Description**  
Computes the sum of all elements in matrix `A`.

**Parameters**
- `A` (`Array`)  
  Input matrix.

**Returns**
- (`float`)  
  Sum of all elements in `A`.

**Raises**
- None.

**Notes**
- This is a global reduction over all entries.
- Equivalent to summing every row and column.

**Example**
```gdscript
var A = [[1, 2], [3, 4]]

var result = Linalg.sum(A)
# result == 10.0
```
***

### `Linalg.mean(A)`

**Description**  
Computes the mean (average) of all elements in matrix `A`.

**Parameters**
- `A` (`Array`)  
  Input matrix.

**Returns**
- (`float`)  
  Mean value of all elements in `A`.

**Raises**
- None.

**Notes**
- This is a global reduction over all entries.
- The mean is computed as the sum of all elements divided by the total number of elements.

**Example**
```gdscript
var A = [[1, 2], [3, 4]]

var result = Linalg.mean(A)
# result == 2.5
```
***

### `Linalg.min(A)`

**Description**  
Returns the minimum value among all elements in matrix `A`.

**Parameters**
- `A` (`Array`)  
  Input matrix.

**Returns**
- (`float`)  
  Minimum element value in `A`.

**Raises**
- None.

**Notes**
- This is a global reduction over all entries.
- Returns the smallest scalar value contained in the matrix.

**Example**
```gdscript
var A = [[1, 2], [3, 4]]

var result = Linalg.min(A)
# result == 1.0
```
***
### `Linalg.max(A)`

**Description**  
Returns the maximum value among all elements in matrix `A`.

**Parameters**
- `A` (`Array`)  
  Input matrix.

**Returns**
- (`float`)  
  Maximum element value in `A`.

**Raises**
- None.

**Notes**
- This is a global reduction over all entries.
- Returns the largest scalar value contained in the matrix.

**Example**
```gdscript
var A = [[1, 2], [3, 4]]

var result = Linalg.max(A)
# result == 4.0
```
***
### `Linalg.trace(A)`

**Description**  
Computes the trace of matrix `A`, defined as the sum of its diagonal elements.

**Parameters**
- `A` (`Array`)  
  Square input matrix.

**Returns**
- (`float`)  
  Sum of the diagonal elements of `A`.

**Raises**
- If `A` is not a square matrix.

**Notes**
- The trace is only defined for square matrices.
- Computed as `A[0,0] + A[1,1] + ...`.

**Example**
```gdscript
var A = [[1, 2], [3, 4]]

var result = Linalg.trace(A)
# result == 5.0
```
***
### `Linalg.norm(A)`

**Description**  
Computes the Frobenius (L2) norm of matrix `A`.

**Parameters**
- `A` (`Array`)  
  Input matrix.

**Returns**
- (`float`)  
  Frobenius norm of `A`.

**Raises**
- None.

**Notes**
- The Frobenius norm is defined as the square root of the sum of the squares of all elements.
- Equivalent to treating the matrix as a vector and computing its L2 norm.

**Example**
```gdscript
var A = [[1, 2], [3, 4]]

var result = Linalg.norm(A)
# result == sqrt(30.0)
```

## Row-wise Operations
***
### `Linalg.row_sum(A)`

**Description**  
Computes the sum of each row in matrix `A`.

**Parameters**
- `A` (`Array`)  
  Input matrix.

**Returns**
- (`Array`)  
  1D array where each element is the sum of the corresponding row in `A`.

**Raises**
- None.

**Notes**
- The length of the returned array equals the number of rows in `A`.

**Example**
```gdscript
var A = [[1, 2], [3, 4]]

var result = Linalg.row_sum(A)
# result == [3.0, 7.0]
```
***
### `Linalg.row_mean(A)`

**Description**  
Computes the mean (average) of each row in matrix `A`.

**Parameters**
- `A` (`Array`)  
  Input matrix.

**Returns**
- (`Array`)  
  1D array where each element is the mean of the corresponding row in `A`.

**Raises**
- None.

**Notes**
- The length of the returned array equals the number of rows in `A`.
- Each row mean is computed independently.

**Example**
```gdscript
var A = [[1, 2], [3, 4]]

var result = Linalg.row_mean(A)
# result == [1.5, 3.5]
```
***
### `Linalg.row_norm(A)`

**Description**  
Computes the L2 (Euclidean) norm of each row in matrix `A`.

**Parameters**
- `A` (`Array`)  
  Input matrix.

**Returns**
- (`Array`)  
  1D array where each element is the L2 norm of the corresponding row in `A`.

**Raises**
- None.

**Notes**
- Each row is treated as an independent vector.
- The norm is computed as the square root of the sum of squared row elements.

**Example**
```gdscript
var A = [[3, 4], [5, 12]]

var result = Linalg.row_norm(A)
# result == [5.0, 13.0]
```
***
### `Linalg.get_row(A, i)`

**Description**  
Extracts the `i`-th row from matrix `A`.

**Parameters**
- `A` (`Array`)  
  Input matrix.
- `i` (`int`)  
  Row index to extract (0-based).

**Returns**
- (`Array`)  
  1D array containing the elements of row `i`.

**Raises**
- If `i` is out of bounds for the number of rows in `A`.

**Notes**
- Row indexing is zero-based.
- The returned array represents a copy of the selected row.

**Example**
```gdscript
var A = [[1, 2], [3, 4]]

var result = Linalg.get_row(A, 1)
# result == [3.0, 4.0]
```

## Column-wise Operations
***

### `Linalg.col_sum(A)`

**Description**  
Computes the sum of each column in matrix `A`.

**Parameters**
- `A` (`Array`)  
  Input matrix.

**Returns**
- (`Array`)  
  1D array where each element is the sum of the corresponding column in `A`.

**Raises**
- None.

**Notes**
- The length of the returned array equals the number of columns in `A`.

**Example**
```gdscript
var A = [[1, 2], [3, 4]]

var result = Linalg.col_sum(A)
# result == [4.0, 6.0]
```
***

### `Linalg.col_mean(A)`

**Description**  
Computes the mean (average) of each column in matrix `A`.

**Parameters**
- `A` (`Array`)  
  Input matrix.

**Returns**
- (`Array`)  
  1D array where each element is the mean of the corresponding column in `A`.

**Raises**
- None.

**Notes**
- The length of the returned array equals the number of columns in `A`.
- Each column mean is computed independently.

**Example**
```gdscript
var A = [[1, 2], [3, 4]]

var result = Linalg.col_mean(A)
# result == [2.0, 3.0]
```
***

### `Linalg.col_norm(A)`

**Description**  
Computes the L2 (Euclidean) norm of each column in matrix `A`.

**Parameters**
- `A` (`Array`)  
  Input matrix.

**Returns**
- (`Array`)  
  1D array where each element is the L2 norm of the corresponding column in `A`.

**Raises**
- None.

**Notes**
- Each column is treated as an independent vector.
- The norm is computed as the square root of the sum of squared column elements.

**Example**
```gdscript
var A = [[3, 5], [4, 12]]

var result = Linalg.col_norm(A)
# result == [5.0, 13.0]
```
***

### `Linalg.get_col(A, j)`

**Description**  
Extracts the `j`-th column from matrix `A`.

**Parameters**
- `A` (`Array`)  
  Input matrix.
- `j` (`int`)  
  Column index to extract (0-based).

**Returns**
- (`Array`)  
  1D array containing the elements of column `j`.

**Raises**
- If `j` is out of bounds for the number of columns in `A`.

**Notes**
- Column indexing is zero-based.
- The returned array represents a copy of the selected column.

**Example**
```gdscript
var A = [[1, 2], [3, 4]]

var result = Linalg.get_col(A, 0)
# result == [1.0, 3.0]
```
## Matrix Structure & Indexing
***

### `Linalg.diag(A)`

**Description**  
Extracts the main diagonal elements of matrix `A`.

**Parameters**
- `A` (`Array`)  
  Input matrix.

**Returns**
- (`Array`)  
  1D array containing the diagonal elements of `A`.

**Raises**
- None.

**Notes**
- For non-square matrices, the diagonal is defined up to `min(rows, cols)`.
- The returned array has length equal to the number of diagonal elements.

**Example**
```gdscript
var A = [[1, 2], [3, 4]]

var result = Linalg.diag(A)
# result == [1.0, 4.0]
```
### `Linalg.block(A, r0, c0, r, c)`
***

**Description**  
Extracts a contiguous submatrix (block) from matrix `A`.

**Parameters**
- `A` (`Array`)  
  Input matrix.
- `r0` (`int`)  
  Starting row index (0-based).
- `c0` (`int`)  
  Starting column index (0-based).
- `r` (`int`)  
  Number of rows in the block.
- `c` (`int`)  
  Number of columns in the block.

**Returns**
- (`Array`)  
  Submatrix of shape `(r, c)` extracted from `A`.

**Raises**
- If block indices or dimensions are invalid.
- If the block exceeds the bounds of `A`.

**Notes**
- Indices are zero-based.
- The returned block is a copy of the corresponding region in `A`.

**Example**
```gdscript
var A = [
    [1,  2,  3],
    [4,  5,  6],
    [7,  8,  9]
]

var result = Linalg.block(A, 0, 1, 2, 2)
# result == [[2.0, 3.0], [5.0, 6.0]]
```
### `Linalg.reshape(A, rows, cols)`
***

**Description**  
Reshapes matrix `A` into a new matrix with the specified number of rows and columns.

**Parameters**
- `A` (`Array`)  
  Input matrix.
- `rows` (`int`)  
  Number of rows in the reshaped matrix.
- `cols` (`int`)  
  Number of columns in the reshaped matrix.

**Returns**
- (`Array`)  
  Reshaped matrix of shape `(rows, cols)`.

**Raises**
- If `rows * cols` does not equal the total number of elements in `A`.

**Notes**
- Elements are read in row-major order.
- The total number of elements must remain unchanged.

**Example**
```gdscript
var A = [[1, 2], [3, 4]]

var result = Linalg.reshape(A, 1, 4)
# result == [[1.0, 2.0, 3.0, 4.0]]
```

## Vector Operations
***

### `Linalg.dot(a, b)`

**Description**  
Computes the dot (inner) product of two vectors `a` and `b`.

**Parameters**
- `a` (`Array`)  
  First input vector.
- `b` (`Array`)  
  Second input vector. Must have the same length as `a`.

**Returns**
- (`float`)  
  Dot product of vectors `a` and `b`.

**Raises**
- If `a` and `b` have different lengths.

**Notes**
- Both inputs are treated as 1D vectors.
- The dot product is computed as the sum of elementwise products.

**Example**
```gdscript
var a = [1, 2, 3]
var b = [4, 5, 6]

var result = Linalg.dot(a, b)
# result == 32.0
```
***

### `Linalg.normalize(a)`

**Description**  
Normalizes vector `a` to unit length.

**Parameters**
- `a` (`Array`)  
  Input vector.

**Returns**
- (`Array`)  
  Normalized vector with L2 norm equal to 1.

**Raises**
- If `a` is the zero vector.

**Notes**
- The normalization is performed using the L2 (Euclidean) norm.
- The direction of the vector is preserved.

**Example**
```gdscript
var a = [3, 4]

var result = Linalg.normalize(a)
# result == [0.6, 0.8]
```
***

### `Linalg.cross(a, b)`

**Description**  
Computes the cross product of two 3D vectors `a` and `b`.

**Parameters**
- `a` (`Array`)  
  First input vector of length 3.
- `b` (`Array`)  
  Second input vector of length 3.

**Returns**
- (`Array`)  
  3D vector representing the cross product `a × b`.

**Raises**
- If `a` or `b` does not have length 3.

**Notes**
- The cross product is only defined for 3D vectors.
- The result is perpendicular to both input vectors.

**Example**
```gdscript
var a = [1, 0, 0]
var b = [0, 1, 0]

var result = Linalg.cross(a, b)
# result == [0.0, 0.0, 1.0]
```

## Linear System Solvers
### `Linalg.solve(A, b)`

**Description**  
Solves the linear system of equations `A x = b`.

**Parameters**
- `A` (`Array`)  
  Square coefficient matrix.
- `b` (`Array`)  
  Right-hand side vector or matrix.

**Returns**
- (`Array`)  
  Solution `x` to the system `A x = b`.

**Raises**
- If `A` is not a square matrix.
- If the number of rows in `A` does not match the number of rows in `b`.

**Notes**
- Uses LU decomposition with partial pivoting.
- For singular or ill-conditioned systems, results may be unstable.
- If `A` is not square, use `least_squares` instead.

**Example**
```gdscript
var A = [[3, 1], [1, 2]]
var b = [9, 8]

var result = Linalg.solve(A, b)
# result == [2.0, 3.0]
```
***

### `Linalg.least_squares(A, b)`

**Description**  
Computes the least-squares solution to the (possibly overdetermined) linear system `A x ≈ b`.

**Parameters**
- `A` (`Array`)  
  Coefficient matrix of shape `(m, n)`.
- `b` (`Array`)  
  Right-hand side vector or matrix of shape `(m)` or `(m, k)`.

**Returns**
- (`Array`)  
  Least-squares solution `x` that minimizes `||A x − b||₂`.

**Raises**
- If the number of rows in `A` does not match the number of rows in `b`.

**Notes**
- Uses QR decomposition internally.
- Suitable for overdetermined systems (`m > n`).
- For square, well-conditioned systems, `solve` may be preferred.

**Example**
```gdscript
var A = [[1, 1], [1, 2], [1, 3]]
var b = [1, 2, 2]

var result = Linalg.least_squares(A, b)
# result == [0.6666667, 0.5]
```
***

### `Linalg.pinv(A)`

**Description**  
Computes the Moore–Penrose pseudoinverse of matrix `A`.

**Parameters**
- `A` (`Array`)  
  Input matrix.

**Returns**
- (`Array`)  
  Pseudoinverse of matrix `A`.

**Raises**
- None.

**Notes**
- Uses singular value decomposition (SVD) internally.
- Singular values below a numerical tolerance are treated as zero.
- Useful for solving ill-conditioned or non-square systems.
- The pseudoinverse satisfies the Moore–Penrose conditions.

**Example**
```gdscript
var A = [[1, 2], [3, 4]]

var result = Linalg.pinv(A)
# result == [[-2.0, 1.0], [1.5, -0.5]]
```

## Matrix Decompositions
***

### `Linalg.qr(A)`

**Description**  
Computes the QR decomposition of matrix `A`.

**Parameters**
- `A` (`Array`)  
  Input matrix of shape `(m, n)`.

**Returns**
- (`Dictionary`)  
  Dictionary containing:
  - `Q` (`Array`) — orthogonal matrix of shape `(m, n)`
  - `R` (`Array`) — upper triangular matrix of shape `(n, n)`

**Raises**
- None.

**Notes**
- Uses Householder QR decomposition.
- Suitable for solving least-squares problems and numerical linear algebra tasks.
- The decomposition satisfies `A = Q * R`.

**Example**
```gdscript
var A = [[1, 2], [3, 4]]

var result = Linalg.qr(A)
var Q = result["Q"]
var R = result["R"]
```
***

### `Linalg.svd(A)`

**Description**  
Computes the singular value decomposition (SVD) of matrix `A`.

**Parameters**
- `A` (`Array`)  
  Input matrix of shape `(m, n)`.

**Returns**
- (`Dictionary`)  
  Dictionary containing:
  - `U` (`Array`) — left singular vectors of shape `(m, k)`
  - `S` (`Array`) — singular values as a 1D array of length `k`
  - `V` (`Array`) — right singular vectors of shape `(n, k)`

  where `k = min(m, n)`.

**Raises**
- If the SVD computation fails to converge.

**Notes**
- Uses a thin SVD (`U` and `V` have reduced dimensions).
- Singular values are sorted in descending order.
- Commonly used for dimensionality reduction, pseudoinverse computation, and low-rank approximation.

**Example**
```gdscript
var A = [[1, 2], [3, 4]]

var result = Linalg.svd(A)
var U = result["U"]
var S = result["S"]
var V = result["V"]
```
### `Linalg.eig(A)`

**Description**  
Computes the eigenvalues and eigenvectors of a square, symmetric matrix `A`.

**Parameters**
- `A` (`Array`)  
  Square input matrix.

**Returns**
- (`Dictionary`)  
  Dictionary containing:
  - `values` (`Array`) — eigenvalues of `A`
  - `vectors` (`Array`) — corresponding eigenvectors as columns

**Raises**
- If `A` is not a square matrix.
- If the eigenvalue decomposition fails.

**Notes**
- Uses a self-adjoint eigen solver.
- `A` must be symmetric (or Hermitian) for results to be valid.
- Eigenvalues are returned in ascending order.

**Example**
```gdscript
var A = [[2, 1], [1, 2]]

var result = Linalg.eig(A)
var values = result["values"]
var vectors = result["vectors"]
```
***

### `Linalg.lu(A)`

**Description**  
Computes the LU decomposition of matrix `A` with partial pivoting.

**Parameters**
- `A` (`Array`)  
  Input matrix of shape `(m, n)`.

**Returns**
- (`Dictionary`)  
  Dictionary containing:
  - `L` (`Array`) — unit lower triangular matrix
  - `U` (`Array`) — upper triangular matrix
  - `P` (`Array`) — permutation matrix representing row pivots

  such that `P * A = L * U`.

**Raises**
- None.

**Notes**
- Uses partial pivoting for numerical stability.
- The decomposition is valid for square and rectangular matrices.
- Commonly used for solving linear systems and determinant computation.

**Example**
```gdscript
var A = [[2, 3], [5, 4]]

var result = Linalg.lu(A)
var L = result["L"]
var U = result["U"]
var P = result["P"]
```

## Matrix Construction
***
### `Linalg.zeros(rows, cols)`

**Description**  
Creates a matrix of the specified shape filled with zeros.

**Parameters**
- `rows` (`int`)  
  Number of rows in the matrix.
- `cols` (`int`)  
  Number of columns in the matrix.

**Returns**
- (`Array`)  
  Matrix of shape `(rows, cols)` with all elements set to `0.0`.

**Raises**
- If `rows` or `cols` is not a positive integer.

**Notes**
- Useful for initializing matrices before assignment or accumulation.
- All values are stored as floating-point numbers.

**Example**
```gdscript
var result = Linalg.zeros(2, 3)
# result == [[0.0, 0.0, 0.0], [0.0, 0.0, 0.0]]
```
***

### `Linalg.ones(rows, cols)`

**Description**  
Creates a matrix of the specified shape filled with ones.

**Parameters**
- `rows` (`int`)  
  Number of rows in the matrix.
- `cols` (`int`)  
  Number of columns in the matrix.

**Returns**
- (`Array`)  
  Matrix of shape `(rows, cols)` with all elements set to `1.0`.

**Raises**
- If `rows` or `cols` is not a positive integer.

**Notes**
- Useful for initializing matrices with a constant non-zero value.
- All values are stored as floating-point numbers.

**Example**
```gdscript
var result = Linalg.ones(2, 3)
# result == [[1.0, 1.0, 1.0], [1.0, 1.0, 1.0]]
```
***

### `Linalg.full(rows, cols, value)`

**Description**  
Creates a matrix of the specified shape filled with a constant value.

**Parameters**
- `rows` (`int`)  
  Number of rows in the matrix.
- `cols` (`int`)  
  Number of columns in the matrix.
- `value` (`float`)  
  Value to assign to every element of the matrix.

**Returns**
- (`Array`)  
  Matrix of shape `(rows, cols)` with all elements set to `value`.

**Raises**
- If `rows` or `cols` is not a positive integer.

**Notes**
- Useful for initializing matrices with a fixed constant.
- All values are stored as floating-point numbers.

**Example**
```gdscript
var result = Linalg.full(2, 3, 5.0)
# result == [[5.0, 5.0, 5.0], [5.0, 5.0, 5.0]]
```
***

### `Linalg.eye(n)`

**Description**  
Creates an identity matrix of size `n × n`.

**Parameters**
- `n` (`int`)  
  Size of the identity matrix.

**Returns**
- (`Array`)  
  Identity matrix with ones on the main diagonal and zeros elsewhere.

**Raises**
- If `n` is not a positive integer.

**Notes**
- The identity matrix acts as the multiplicative identity in matrix multiplication.
- Equivalent to `diag([1, 1, ..., 1])`.

**Example**
```gdscript
var result = Linalg.eye(3)
# result == [
#   [1.0, 0.0, 0.0],
#   [0.0, 1.0, 0.0],
#   [0.0, 0.0, 1.0]
# ]
```
***

### `Linalg.rand(rows, cols)`

**Description**  
Creates a matrix of the specified shape filled with random values drawn from a uniform distribution in the range `[0, 1]`.

**Parameters**
- `rows` (`int`)  
  Number of rows in the matrix.
- `cols` (`int`)  
  Number of columns in the matrix.

**Returns**
- (`Array`)  
  Matrix of shape `(rows, cols)` with random floating-point values in `[0, 1]`.

**Raises**
- If `rows` or `cols` is not a positive integer.

**Notes**
- Values are generated using a uniform distribution.
- Randomness is not seeded by this function.

**Example**
```gdscript
var result = Linalg.rand(2, 2)
# result == [[0.13, 0.87], [0.42, 0.09]]  # example output
```
***

### `Linalg.randn(rows, cols)`

**Description**  
Creates a matrix of the specified shape filled with random values drawn from a standard normal (Gaussian) distribution.

**Parameters**
- `rows` (`int`)  
  Number of rows in the matrix.
- `cols` (`int`)  
  Number of columns in the matrix.

**Returns**
- (`Array`)  
  Matrix of shape `(rows, cols)` with random values drawn from a normal distribution with mean 0 and standard deviation 1.

**Raises**
- If `rows` or `cols` is not a positive integer.

**Notes**
- Values are sampled independently from a standard normal distribution.
- Randomness is not seeded by this function.

**Example**
```gdscript
var result = Linalg.randn(2, 2)
# result == [[-0.31, 1.24], [0.57, -0.88]]  # example output
```
***
