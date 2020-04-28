Fastor implements most of the tensor algebra algorithm using the Einstein index notation. The indices of tensor contraction/permutation should be compile time constants as Fastor performs compile time operation minimisation to re-structure the tensor network expression and come up with the best by-pair product. Here are a few examples of tensor contraction, permutation and summing over multiple (more than two) indices.

~~~c++

    enum {I,J,K,L,M,N};

    // An example of Einstein summation
    Tensor<double,2,3,5> A; Tensor<double,3,5,2,4> B;
    // fill A and B
    A.random(); B.random();
    auto C = einsum<Index<I,J,K>,Index<J,L,M,N>>(A,B);

    // An example of summing over three indices
    Tensor<double,5,5,5> D; D.random();
    auto E = inner(D);

    // An example of tensor permutation
    Tensor<float,3,4,5,2> F; F.random();
    auto G = permutation<Index<J,K,I,L>>(F);
~~~