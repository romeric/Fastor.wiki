## Numeric functions

The following functions from STL numeric/algorithm are available. 

### Sum [sum]
Sum all elements of a tensor. Works for any order tensors 
~~~c++
Tensor<double,K,M,N> A;
double value = sum(A);
~~~

### Product [product]
Multiply all elements of a tensor. Works for any order tensors 
~~~c++
Tensor<double,K,M,N> A;
double value = product(A);
~~~

### Min [min]
Compute the minimum element of a tensor. Works for any order tensors 
~~~c++
Tensor<double,K,M,N> A;
double value = min(A);
~~~

### Max [max]
Compute the maximum element of a tensor. Works for any order tensors 
~~~c++
Tensor<double,K,M,N> A;
double value = max(A);
~~~