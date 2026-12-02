# Exam Assignment 02.12.2026

- Last lecture: auto vectorization (compiler options)
- This lecture: guided vectorization (`#pragma omp simd`) & low-level vectorization (vector intrinsics)

## Task 1
> Explain three vectorization clauses of your choice that can be used with `#pragma omp simd`.

- `#pragma omp simd aligned(list[:alignment])`
  - This clause tells the compiler that the specified objects in the list are are aligned to a byte boundary spcified by the alignment value. The compiler may use this information to generate more efficient code for vectorization.
  - Example: `#pragma omp simd aligned(a, b: 32)` - a and b are 32-byte aligned
- `#pragma omp simd collapse(n)`
  - This clause tells the compiler to flatten $n$ nested loops into one larger loop. On the single loop, the compiler may apply vectorization to improve performance.
  - Example: `#pragma omp simd collapse(2)` - collapse the next two nested loops into one larger loop
- `#pragma omp simd reduction(operator:list)`
  - This clause asks the compiler to perform a reduction operation (`+`, `-`, `*`, `&`, `|`, `^`, `&&` and`||`) on each variable in list. To safely perform this, the compiler assigns a private copy of the variable to each thread and combines the results at the end to the final result.
  - OpenMP has no `min` or `max` reduction operators
  - Example: `#pragma omp simd reduction(+:sum)` - perform a reduction operation
- Other clauses:
  - data sharing attributes: `(first-,last-)private`, `linear`
  - vector length preference / restriction: `simdlen`, `safelen`

## Task 2
> On slide 17 is a graphic for SSE data types and how these data types occupy the XMM vector registers, create a similar graphic for AVX512 data types (__m512, __m512d, _m512i), how they occupy ZMM vector registers.

![AVX512 Data Types](../../assets/images/assignment07_avx512-data-types.png)

## Task 3
> Read the article Intel MMX for Multimedia PCs. https://dl.acm.org/doi/pdf/10.1145/242857.242865 Discuss two things you find particularly interesting.

The first thing I found interesting is that the MMX technology was designed to improve the performance of multimedia and communication applications. This gave a feeling of how copute intensive everyday applications have become and how important it is to optimize them. However, fortunately many operations are quite repetitive. An example is the processing of viedo conferencing compression schemes. Instead of encoding each frame in a video sequence independently, the differences between the current frame and a previous frame can be computed and encoded more efficiently. Therefore, all pixel-to-pixel differences need to be computed. Doing this sequentially is very time consuming, but the MMX technology allows to compute multiple pixel-to-pixel differences in parallel using SIMD instructions resulting in a significant performance improvement.

The second interesting topic to me are the saturation arithmetic operations. The article intoduces this by explaining a common problem in computer arithmetic: when adding two unsigned 16-bit integer values like $F000h$ + $3000h$, the result is $12000h$, which is a 17-bit value and cannot be represented in a 16-bit data type. Therefore, the result is truncated to $2000h$, which is not the mathematically correct result. The user might not notice this and the program may continue with the incorrect result. MMX instructions overcome this problem by utilizing saturation arithmetic. Instead of truncating the result, saturating arithmetic clamps the result to the maximum or minimum representable value of the corresponding data type whenever its range is exceeded. For the above example, the result would be $FFFFh$, which is the maximum value of an unsigned 16-bit integer.

Let' go back to the frame difference example. Computing the (absotlut) difference of a pixel requires a subtraction. Depending on the order of the two pixel values $A$ and $B$, one of the operations (e.g. $A - B$)may result in a negative value. Before saturation arithmetic, this could lead to an incorrect result, but with saturation arithmetic, the result is set to 0, which is the minimum value of an unsigned 16-bit integer. The other substraction operation (e.g. $B - A$) may result in a positive value, which is the correct result. Since one does not know always which substraction operands order is correct, computing the OR of both will give the correct result. Thanks to MMX and saturation arithmetic, this can be done in parallel for multiple pixel-to-pixel differences and furthermore, without branching, which is an expensive operation in terms of performance.

One last thing I cannot leave out is that MMX was designed to be backward compatible with existing software, including operating systems and applications. Applications could detect whether MMX was supported by the processor and select either an optimized MMX implementation or a conventional implementation.
