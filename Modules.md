# Used Python modules

* [NumPy](https://docs.scipy.org/doc/numpy/reference/index.html) ([Website](http://www.numpy.org/)) is the fundamental package for scientific computing with Python.
    * numpy.**array** ([ref](https://docs.scipy.org/doc/numpy/reference/generated/numpy.array.html)) Create an array.
    * numpy.**dot** ([ref](https://docs.scipy.org/doc/numpy/reference/generated/numpy.dot.html)) [Dot product](https://en.wikipedia.org/wiki/Dot_product) of two arrays. Specifically,
    * numpy.**eye** ([ref](https://docs.scipy.org/doc/numpy/reference/generated/numpy.eye.html)) Return a 2-D array with ones on the diagonal and zeros elsewhere.
    * numpy.**kron** ([ref](https://docs.scipy.org/doc/numpy/reference/generated/numpy.kron.html)) [Kronecker product](https://en.wikipedia.org/wiki/Kronecker_product) of two arrays.
    * numpy.**prod** ([ref](https://docs.scipy.org/doc/numpy/reference/generated/numpy.prod.html)) Return the product of array elements over a given axis.
    * numpy.**zeros** ([ref](https://docs.scipy.org/doc/numpy/reference/generated/numpy.zeros.html)) Return a new array of given shape and type, filled with zeros.
  * numpy.linalg.**inv** ([ref](https://docs.scipy.org/doc/numpy/reference/generated/numpy.linalg.inv.html)) Compute the [(multiplicative) inverse](https://en.wikipedia.org/wiki/Multiplicative_inverse) of a matrix.
  * numpy.linalg.**norm** ([ref](https://docs.scipy.org/doc/numpy/reference/generated/numpy.linalg.norm.html)) Matrix or vector norm.
  * numpy.linalg.**solve** ([ref](https://docs.scipy.org/doc/numpy/reference/generated/numpy.linalg.solve.html)) [Solve](https://en.wikipedia.org/wiki/System_of_linear_equations#Solution_set) a linear matrix equation, or system of linear scalar equations.
  * numpy.linalg.**svd** ([ref](https://docs.scipy.org/doc/numpy/reference/generated/numpy.linalg.svd.html)) [Singular Value Decomposition](https://en.wikipedia.org/wiki/Singular-value_decomposition).
  * numpy.random.**rand** ([ref](https://docs.scipy.org/doc/numpy/reference/generated/numpy.random.rand.html)) Random values in a given shape.
* [SciPy](https://docs.scipy.org/doc/scipy/reference/) is open-source software for mathematics, science, and engineering.
  * scipy.sparse.**csr_matrix** ([ref](https://docs.scipy.org/doc/scipy/reference/generated/scipy.sparse.csr_matrix.html)) Compressed [Sparse Row matrix](https://en.wikipedia.org/wiki/Sparse_matrix)
  * scipy.sparse.csr_matrix.**shape** ([ref](https://docs.scipy.org/doc/scipy/reference/generated/scipy.sparse.csr_matrix.shape.html)) Get shape of a matrix.
  * scipy.sparse.**issparse** ([ref](https://docs.scipy.org/doc/scipy/reference/generated/scipy.sparse.issparse.html)) Is x of a sparse matrix type?
  * scipy.sparse.linalg.**eigsh** ([ref](https://docs.scipy.org/doc/scipy/reference/generated/generated/scipy.sparse.linalg.eigsh.html)) Find k eigenvalues and eigenvectors of the real symmetric square matrix or complex hermitian matrix A.
* [Python functions](https://docs.python.org/2/library/functions.html)
  * **len** ([ref](https://docs.python.org/2/library/functions.html#len)) Return the length (the number of items) of an object.
* [Python](https://docs.python.org/2/)
  * **kwargs** ([faq](https://docs.python.org/2/faq/programming.html#how-can-i-pass-optional-or-keyword-parameters-from-one-function-to-another)) How can I pass optional or keyword parameters from one function to another?



### Example: numpy.linalg.svd

```
    A = np.array([[2.0,-2,1],[5,1,4]])
    U, S, Vt = svd(A, full_matrices=False)
    print('type(A): ', type(A))
    print('A.shape: ', A.shape)
    print('A.dtype: ', A.dtype)
    print('A: ', A)
    print('U: ', U)
    print('S: ', S)
    print('Vt: ', Vt)

type(A):  <class 'numpy.ndarray'>
A.shape:  (2, 3)
A.dtype:  float64
A:  [[ 2. -2.  1.]
 [ 5.  1.  4.]]
U:  [[-0.30924417 -0.95098267]
 [-0.95098267  0.30924417]]
S:  [ 6.77511666  2.25782954]
Vt:  [[-0.79310837 -0.04907581 -0.60710023]
 [-0.15756038  0.97935184  0.12666767]]
```
[math source](http://people.revoledu.com/kardi/tutorial/LinearAlgebra/SVD.html)



### Example: numpy.kron

```
    S = np.array([3.0,5,7])
    print('type(S): ', type(S))
    print('S.shape: ', S.shape)
    print('S.dtype: ', S.dtype)
    print('S: ', S)
    Shat = kron(S, S)
    print('Shat: ', Shat)
    quit()

type(S):  <class 'numpy.ndarray'>
S.shape:  (3,)
S.dtype:  float64
S:  [ 3.  5.  7.]
Shat:  [  9.  15.  21.  15.  25.  35.  21.  35.  49.]
```


### Example: numpy.ndarray.reshape

```
    tmpA = (Shat / (Shat ** 2 + lmbdaR))
    print('type(tmpA): ', type(tmpA))
    print('tmpA.shape: ', tmpA.shape)
    print('tmpA.dtype: ', tmpA.dtype)
    print('tmpA: ', tmpA)
    print('rank: ', rank)
    tmpB = tmpA.reshape(rank, rank)
    print('type(tmpB): ', type(tmpB))
    print('tmpB.shape: ', tmpB.shape)
    print('tmpB.dtype: ', tmpB.dtype)
    print('tmpB: ', tmpB)
    quit()

type(tmpA):  <class 'numpy.ndarray'>
tmpA.shape:  (10000,)
tmpA.dtype:  float64
tmpA:  [ 0.09090909  0.09090909  0.09090909 ...,  0.09090909  0.09090909
  0.09090909]
rank:  100
type(tmpB):  <class 'numpy.ndarray'>
tmpB.shape:  (100, 100)
tmpB.dtype:  float64
tmpB:  [[ 0.09090909  0.09090909  0.09090909 ...,  0.09090909  0.09090909
   0.09090909]
 [ 0.09090909  0.09090909  0.09090909 ...,  0.09090909  0.09090909
   0.09090909]
 [ 0.09090909  0.09090909  0.09090909 ...,  0.09090909  0.09090909
   0.09090909]
 ..., 
 [ 0.09090909  0.09090909  0.09090909 ...,  0.09090909  0.09090909
   0.09090909]
 [ 0.09090909  0.09090909  0.09090909 ...,  0.09090909  0.09090909
   0.09090909]
 [ 0.09090909  0.09090909  0.09090909 ...,  0.09090909  0.09090909
   0.09090909]]
```
