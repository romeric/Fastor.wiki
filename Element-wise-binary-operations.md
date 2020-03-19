# Element wise binary operations
## Element wise binary arithmetic operations
The following element-wise binary arithmetic operators are available all as free functions

#### +(Fastor::Expression, Fastor::Expression)
#### -(Fastor::Expression, Fastor::Expression)
#### *(Fastor::Expression, Fastor::Expression)
#### /(Fastor::Expression, Fastor::Expression)

For example element-wise multiplication of two tensors can be achieved as 
~~~c++
Tensor<double,2,3> a,b,c;
c = a*b;
~~~ 

## Element wise binary comparison/boolean operations
The following element-wise binary boolean operators are available all as free functions

#### ==(Fastor::Expression, Fastor::Expression)
#### !=(Fastor::Expression, Fastor::Expression)
#### >(Fastor::Expression, Fastor::Expression)
#### <(Fastor::Expression, Fastor::Expression)
#### >=(Fastor::Expression, Fastor::Expression)
#### <=(Fastor::Expression, Fastor::Expression)
#### &&(Fastor::Expression, Fastor::Expression)
#### ||(Fastor::Expression, Fastor::Expression)

Note that a `Fastor::Expression` can also include numbers/scalars, for example

~~~c++
Tensor<int,2,2> a = {{1,2},{3,4}};
Tensor<bool,2,2> b = a > 2; // create a boolean array from the result
~~~
will give you
~~~
[0, 0]
[1, 1]
~~~

You can have complex expressions on both sides of the comparisons
~~~c++
Tensor<int,2,2> a = {{1,2},{3,4}};
Tensor<bool,2,2> b = a+1 > a-1; 
~~~
will give you
~~~
[1, 1]
[1, 1]
~~~

Note that, the result of the comparison is an expression and not another tensor so you will have to manually assign the result to a boolean tensor of the same dimensions.