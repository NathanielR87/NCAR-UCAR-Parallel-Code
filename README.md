# NCAR/UCAR Parallel Code

A short parallel program in C++ with OpenMP, written for question 2
of my application for Software Engineer II at NCAR/UCAR:

> Write a short parallel program, in your language choice, using either
> MPI, OpenMP, OpenACC, OpenMP offload, or CUDA. Then push your code into
> a public GitHub repository. Please provide a link to your repository
> and write an explanation of the code.

## What it does

[`parallel_sum.cpp`](parallel_sum.cpp) adds up a vector of 1,000,000
integers (all set to 1) using several CPU threads at once.

- `#pragma omp parallel for` splits the loop iterations across the
  available threads, so each thread sums its own slice of the array.
- `reduction(+:sum)` gives every thread a private copy of `sum`, then
  adds the copies together when the loop ends. This avoids a race
  condition where threads overwrite each other's updates to one
  shared variable.
- `sum` is a `long long` so larger arrays would not overflow.

Expected output:

```
Sum: 1000000
```

## Build and run

With GCC:

```bash
g++ -fopenmp parallel_sum.cpp -o parallel_sum
OMP_NUM_THREADS=4 ./parallel_sum
```

`OMP_NUM_THREADS` sets how many threads OpenMP uses; without it, OpenMP
uses one per available core.
