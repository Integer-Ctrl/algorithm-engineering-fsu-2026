# Exam Assignment 16.12.2026

## Task 1
> How do bandwidth-bound computations differ from compute-bound computations?

Bandwidth-bound computations are limited by the speed at which data can be transferred between memory and the processor. That means the CPU can perform more computations than data can be fetched from memory, leading to underutilization of the CPU. In contrast, compute-bound computations are limited by the computational throughput of the CPU, meaning that the CPU can't perform the required computations faster. Bandwidth-bound computations can be improved by optimizing memory access to data, i.e. data locality (temporal & spatial locality), so that the CPU can fetch and (re-)use data more efficiently. However, compute-bound computations require either a faster CPU or, what makes more sense in most scenarios, optimizations of the underlying algorithms such as vectorization to solve the same problem with fewer computations.

## Task 2
> Explain why temporal locality and spatial locality can improve program performance.

Data locality aims to close the processor-memory gap by reducing the number of accesses to the memory. Temporal locality means that a memory location that is referenced once is likely to be referenced again in the near future. Transferring data from memory to the CPU cache is expensive, so once a datum is loaded into the cache, it is best to perform as many operations on it as possible before it is removed from the cache. If not, it is likely that the same data will be loaded into the cache several times, which is costly. Spatial locality, on the other hand, means that if a memory location is referenced, then it is likely that nearby memory locations (neighboring addresses) will be referenced in the near future. When a datum is loaded into the cache, not only the datum itself is loaded, but an entire cache line. Therefore, neighboring data is already in the cache and can be used without an additional fetch from memory. By using a data layout that can be accessed with unit stride, the number of cache misses, and therefore number of transfers from memory to the CPU cache, can be reduced, which improves program performance.

```
int sum = 0;
for (int i = 0; i < len; i++) {
    sum += arr[i];
}
```

The above pseudocode computes the sum of all elements in an array. Temporal locality is exploited on the variable `sum`, which is updated in every loop iteration. Due to its usage frequency, `sum` can be kept in the cache (or even CPU register) and be reused in every iteration. Spatial locality is exploited on the array `arr`. The elements of the array are accessed one after another, i.e., with unit stride. Loading one element into the cache also loads the neighboring elements, which can be used in following iterations without additional memory accesses.

## Task 3
> Select one slide from the lecture, research more about the topic, and report on it.

I selected slide 13 *"Streaming Stores (Non-Temporal Stores)"* and as source I used the article [Non-temporal Data](https://www.nic.uoregon.edu/~khuck/ts/acumem-report/manual_html/ch05s03.html) from the University of Oregon.

Data is said to be non-temporal if it is known not to be reused in the near future or needs to be evicted from the cache before it is reused. Non-temporal stores are CPU write operations that can bypass the cache hierarchy and write data directly to memory (RAM). This is useful when writing large amounts of data where we know that the data will not be reused soon, for example when writing a large array to memory.

The goal of non-temporal stores is to avoid polluting the cache with data that will not be reused, which would otherwise evict potentially useful data from the cache that could be reused in the near future. Hence, non-temporal stores can optimize bandwidth-bound computations, where the CPU is waiting for data to be available from memory by not filling the cache with non-temporal data. Another advantage of not evicting useful data from the cache is that it can reduce the number of cache misses, which are expensive in terms of memory access and transfer time.

A common example where non-temporal stores are used is copying large arrays, i.e. memory regions that are larger than the cache. With regular stores, the destination cache line may first be loaded into the cache before being overwritten and written back to memory. Since the previous data is overwritten anyway, fetching it wastes memory bandwidth. Non-temporal stores can avoid this additional memory transfer. A fairly trivial example is initializing a large array with zeros, assuming that the array will not be reused shortly afterwards.

The downside of non-temporal stores is that they are fairly complex and if used incorrectly, they can lead to performance degradation. Therefore the article recommends to keep the following points in mind when using non-temporal stores:
* Write full cache lines
* Avoid mixing regular and non-temporal stores on the same cache line
* Avoid reading a cache line while non-temporal stores are writing to it
* Write each part of a cache line only once
* Use memory fences as required to order non-temporal stores across threads

## Task 4
> Read the paper [An Overview of Cache Optimization Techniques and Cache-Aware Numerical Algorithms](https://link.springer.com/content/pdf/10.1007/3-540-36574-5_10.pdf). Discuss two things you find particularly interesting.

**Data Access Optimizations - Loop Blocking**

The first thing I found interesting is loop blocking. Data access optimizations in general are transformations that aim to improve data locality by restructuring the order of memory accesses, i.e. in which order iterations in a nested loop are executed. Loop blocking is a specific data access optimization technique that partitions the iteration space of a nested loop into smaller blocks, so that the data accessed within each block fits into the cache. These blocks can be loaded into the cache and improve temporal locality by allowing the reuse of data in the cache especially for large multi-dimensional arrays. This makes loop blocking particularly useful for matrix multiplications where the data locality can be poor on large matrices. Lastly, let's have a look at the example from the paper (Algorithm 10.3.3 Loop blocking for matrix transposition) to get more familiar with the practice of loop blocking:

```
1: // Original code:
2: for i =1 to n do
3:   for j =1 to n do
4:     a[i, j]= b[j, i];
5:   end for
6: end for

1: // Loop blocked code:
2: for ii =1 to n by B do
3:   for jj =1 to n by B do
4:     for i = ii to min(ii + B − 1,n) do
5:       for j = jj to min(jj + B − 1,n) do
6:         a[i, j]= b[j, i];
7:       end for
8:     end for
9:   end for
10: end for
```

In this example, for each dimension of the original loop, an outer loop is added that iterates over blocks of size B. The outermost loops are therefore the block loops, while the inner loops are traversing the elements of each block exploiting data locality. However, in practice not all dimensions of a nested loop need to be blocked. A n-nested loop can result in a depth between $n+1$ and $2n$ depending on how many dimensions are blocked.

**Data Layout Optimizations - Array Merging**

The second thing I found interesting is array merging, which is a data layout optimization technique that modifies how data structures are arranged in memory. Array merging aims to improve spatial locality by merging multiple arrays into one. This is particularly useful when corresponding elements of different arrays are located far apart in memory but are frequently accessed together. Furthermore, alternating accesses to different arrays can cause cache conflicts if their elements map to the same cache sets. By storing corresponding elements next to each other in memory, spatial locality can be improved and the number of conflict misses can be reduced. An example from the paper (Algorithm 10.3.5 Array merging) illustrates how array merging can be applied using two different approaches:

```
1: // Original data structure:
2: double a[1024];
3: double b[1024];

1: // array merging using multidimensional arrays:
2: double ab[1024][2];

1: // array merging using structures:
2: struct{
3: double a;
4: double b;
5: } ab[1024];
```

The original data structures are two separate arrays $a$ and $b$ whose elements are supposed to be accessed together. The first approach uses a multidimensional array with two columns to store the values of $a$ and $b$ next to each other in memory. The second approach achieves the same by using an array of structures. In both cases, accessing an element of $a$ will typically also load the corresponding element of $b$ into the same cache line. However, if only the elements of $a$ were frequently accessed, the original layout might actually be more efficient, since loading the elements of $b$ would unnecessarily block cache space and memory bandwidth.