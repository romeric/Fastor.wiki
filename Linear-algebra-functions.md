## Linear algebra module

Fastor has a built-in linear algebra module for vectors (1D tensors), matrices (2D) tensors and multi-dimensional tensors. You do not need to link to an additional library like BLAS or LAPACK to access these features

### Matrix-matrix multiplication
~~~c++
Tensor<double,M,K> A;
Tensor<double,K,N> B;
Tensor<double,M,N> C = matmul(A,B);
~~~

### Matrix-vector multiplication
~~~c++
Tensor<double,M,K> A;
Tensor<double,K> b;
Tensor<double,M> c = matmul(A,b);
~~~

### Vector-matrix multiplication
~~~c++
Tensor<double,K> a;
Tensor<double,K,N> B;
Tensor<double,N> c = matmul(a,B);
~~~

### Norm
Works for any order tensors 
~~~c++
Tensor<double,M,N> A;
double value = norm(A);
~~~

### Inner
The inner product of two same size tensors. Works for any order tensors 
~~~c++
Tensor<double,K,M,N> A,B;
double value = inner(A,B);
~~~

### Outer
The outer product of two tensors that results in an isomorphic product. Works for any order tensors 
~~~c++
Tensor<double,K,M> A;
Tensor<double,N,P> B;
Tensor<double,K,M,N,P> C = outer(A,B);
~~~

### Determinant
Works for any order tensors. 
~~~c++
Tensor<double,M,M> A;
double value = determinant(A);
~~~
For higher order tensors it will return the determinant of matrices of the last two dimensions for instance
~~~c++
Tensor<double,K,M,M> A;
Tensor<double,K> values = determinant(A);
~~~

### Transpose
Works for 1D and 2D tensors only
~~~c++
Tensor<double,M,N> A;
Tensor<double,N,M> B = transpose(A);
~~~

### Trace
Compute the trace of a 2D tensor
~~~c++
Tensor<double,M,M> A;
double value = trace(A);
~~~

### Solve
Solve a linear system of equations
~~~c++
Tensor<double,M,M> A;
Tensor<double,M> b;
Tensor<double,M> x = solve(A,b);
~~~

### Inverse
Compute the inverse of a 2D tensor
~~~c++
Tensor<double,M,M> A;
Tensor<double,M,M> B = inverse(A);
~~~