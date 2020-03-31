# Element-wise unary operations
## Element-wise unary math operations
The following element-wise unary operators are available all as free functions

#### +(Fastor::Expression)
#### -(Fastor::Expression)
#### abs(Fastor::Expression)
#### sqrt(Fastor::Expression)
#### log(Fastor::Expression)
#### exp(Fastor::Expression)
#### sin(Fastor::Expression)
#### cos(Fastor::Expression)
#### tan(Fastor::Expression)
#### asin(Fastor::Expression)
#### acos(Fastor::Expression)
#### atan(Fastor::Expression)
#### sinh(Fastor::Expression)
#### cosh(Fastor::Expression)
#### tanh(Fastor::Expression)

for instance to obtain element-wise square root of a tensor you do
~~~c++
Tensor<double,2,3,4> a; 
// fill a
a.random();
// get the square roots of every element
Tensor<double,2,3,4> b = sqrt(a); 
~~~

Note that this operators work on tensor expression and not only tensors in that you can do

~~~c++
sqrt(a+1);
sin(sqrt(a+1));
exp(sin(sqrt(a+1)));
exp(sin(sqrt(a+1))) + log(a*10);
// and so on

// or on TensorMap
TensorMap<double,2,3,4> b(a);
sqrt(b); // same as sqrt(a)
~~~