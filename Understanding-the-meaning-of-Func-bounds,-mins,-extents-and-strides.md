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

Like we said earlier in this article, each Func is "backed" by storage to hold the resulting values that are computed for the _Func_. Think of this to be a computed image. Halide stores information about this "image" in an object of type _halide_buffer_t_. This object holds information about the location of the storage allocated for the _Func_ and the size of its _dimensions_. Each dimension is described by 3 parameters - min, extent & stride.

_min_ -> this is the coordinate of the first element allocated in memory.
_extent_ -> The number of elements/pixels in this dimension
_stride_ -> The number of elements between two consecutive elements in this dimension.

Most of the time, for a two dimensional (grayscale) image we'll have the following values for the x and y dimensions
    
    min = 0; extent = width; stride = 1;  // x dimension
    min = 0; extent = height; stride = width; // y dimension

Sometimes, however, we need to make sure that we allocate memory such that every row starts at an aligned address. This means over allocating in the x dimensions such that each new row starts at an address that is a multiple of the vector size. This is especially true on HVX. We do that like so

    int y_stride = (width + vlen-1) & (-vlen); // Assume vlen is 128 (HVX 128 byte mode)
    min = 0; extent = width; stride = 1;  // x dimension
    min = 0; extent = height; stride = y_stride; // y dimension
     
Also, sometimes we may want to leave the boundary of the output untouched. This can be done by changing the bounds over which the _Func_ for the output is computed. So, for the _Func_ _f_ above, if we do the following, we'll ensure that the first and last elements in storage are never overwritten

    f.bound(x, 1, 8);
    f.dim(0).set_min(0); f.dim(0).set_stride(1); f.dim(0).set_extent(9); 

_f_ is computed only from _f(1)_ to _f(8)_ and the first element in the _halide_buffer_t buffer that backs _f_ corresponds to element 0, i.e. _f(0)_ which we do not compute.

The address in memory for _g(x, y)_ is computed as
     
    g + ((x - x.min)*x.stride + (y-y.min)*y.stride)*sizeof(element_type);

