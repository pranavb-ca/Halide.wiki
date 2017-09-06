Halide in true sense is a code_generator + compiler. The programmer specifies the semantics of the program and halide spits out the desired code using the LLVM compiler backend. So, any if-else conditions placed inside the generator file would change the semantics of the program but will not insert if-else branch conditions in the generated code. For example:

	if (image_format = PLANAR) {
		// Some code
	} else if (image_format = INTERLEAVED) {
		// More code
	} else {
		// Even more code
	}

The halide generated code however will not contain these conditions instructions [the conditions decide the code executed to define the semantics of the program to be produced by halide.].In order to put conditional instructions within the halide generated code we have select operator [for halide-algorithm] and specialize directive [for halide-schedule]

Lets say we want to have a different flavor of the algorithm-schedule pair for each image format. To address this scenerio we Halide provides "select" and "specialize":

## Select:
Select is equivalent to if (condition) return true_expr else return false_expr. However there is one difference. Halide evaluates both expressions i.e. true_expr and false_expr and then returns the value according to the boolean condition. Evaluating makes sense on HVX to exploit data parallelism - evaluate both exprs in different vectors and use the vmux instruction to select the value at each point in the domain of the function being evaluated. Select should be used within the halide-algorithm to select expr based on condition [Note sometimes having multiple definitions (pure definition + update definition) of the function might be better than using select conditions].

The condition is evaluated at runtime. For example

	f(x, y) = select(x==0 || y==0, 2*input(x, y), 5*input(x, y));

This is equivalent to the following pseudocode [Except, 2*input(x, y) and 5*input will be evaluated at all points in the (x, y) domain.]:

	for y in range:
		for x in range:
			If (x == 0 || y == 0)
				f(x, y) = 2*input(x, y);
			Else
				f(x, y) = 5*input(x, y);

## Specialize:
Specialize directive is used if we want to have different schedules for a stage of the pipeline depending upon a boolean condition.

	output
		.vectorize(x);
	
	output
		.specialize(image_format == PLANAR)
		.unroll(y, 2);

Here y will be unrolled by 2 only if specialize condition evaluates to true.