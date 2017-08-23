The concept of _Func_ bounds and how they differ from min, extent and stride can be very confusing. This article is an attempt at clearing some of this confusion.

The most important distinction is that bounds are associated with a _Func_ and min, extent and stride are associated with a Halide buffer (specifically the _halide_buffer_t_ class).

A _Func_ in Halide, is a pure function, that defines what is computed at a pixel. Note that it doesn't say __each__ pixel, but __a__ pixel. In the following example _f_ is a _Func_ that scales every pixel of the input by a factor of 2.

    f(x) = i(x) * 2;

A _Func_ is a stage in a pipeline. Bounds of a _Func_ is the range of values of _x_ over which Halide will compute the _Func_. In this case, we have said nothing about the bounds of _f_. This means that _f_ is computed from -infinity to +infinity

    f(-infinity) = i(-infinity) * 2;
    f(infinity) = i(infinity) * 2;

Note that this in turn implies that _i_ is defined at infinity as well.

Now, each Func is backed by memory and since in the real world, memory is finite, there is a need to __bound__ the range of values of _x_ over which _f_ is defined. This is the real meaning of the _bound_ method of the _Func_ class in Halide.
The following code bounds the range of values that _f_ is computed over to the interval (1, 8).

    f.bound(x, 1, 8);

Note that in mathematics, this is equivalent to saying that the _domain_ of the function is the interval (1, 8).

 associated with it, which is described by the _halide_buffer_t class. We live in the real world where memory is finite. So we need to bound
