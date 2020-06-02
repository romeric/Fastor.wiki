### Performance tips

Here are a few tips to keep in mind while writing code that uses Fastor

#### Use NDEBUG to compile your code
Fastor uses a lot sanity checks under the hood to verify the validity and consistency of expressions when they are being assigned from one to other, specifically under debug mode. The use of the compiler flag `-DNDEBUG` or `/D:NDEBUG` is highly recommended if you want fast code. This flag is activated by default under release mode by most compilers

#### Control compiler's inlining heuristics
If your code features complex Fastor expressions it is beneficial to force the compiler to aggressively inline your functions by using the following compilers flag 

GCC
~~~shell
-finline-limit=<a high value>
~~~

Clang
~~~shell
-llvm -inline-threshold=<a high value>
~~~

Intel
~~~shell
-inline-forceinline 
~~~

#### Avoid assigning tensors of different order
This is not a major performance bottleneck but rather a *gotcha*. While working with views, you should try to avoid assigning tensors of different order as much as possible, for instance
~~~c++
Tensor<double,3,4,5> a; 
Tensor<double,3,2> b;

// Assigning part of a third order tensor to a second order tensor
b(all,2) = a(all,1,0);
~~~ 

While understandably this syntax is quite convenient (and you should use it) keep in mind that in such cases Fastor has to create two set of offsets for the two tensors in order extract the part from one tensor and assign it to a tensor of different order. This does not impact the performance much and in most cases you should not expect a degraded performance. However, in certain cases the compiler will simply give up doing too much work. A rather verbose workflow for this is to use the `TensorMap` feature to map your tensors to the same order first before assigning them for instance, in the above example you can do

~~~c++
Tensor<double,3,4,5> a; 
Tensor<double,3,2> b;
// map/pomote b to a third order tensor first - this does not copy b
TensorMap<double,3,2,1> bmap(b); 

// Now, assign part of a third order tensor to a third order tensor
bmap(all,2,0) = a(all,1,0);
~~~ 

In this case Fastor knows that both the left and the right hand sides are the same order and skips unnecessary offset computations 