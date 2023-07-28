## Introduction

Random number generation is important and some methods are better than others. In {EGAnet}, there are two common cases where random number generation is used: bootstrap (e.g., `bootEGA`) and permutation (e.g., `invariance`). The most common approaches for R packages and R users alike is to use `sample` for permutation and bootstrap with replacement and `rnorm` for parametric bootstrap.

Under the hood, these functions use a random number generator to obtain their values. By default, R uses the Mersenne-Twister, a well-known and widely used pseudorandom number generator (PRNG). There are good reasons why R and other software programs use the Mersenne-Twister: it's fast, it has a long period (meaning it will be a long time before it repeats itself), and most other software use it. There are, however, many known limitations of the Mersenne-Twister. R does indeed offer better alternatives (see `?RNGkind`) but these must be manually set and few packages and users do. A quick [search](https://www.google.com/search?q=limitations+of+mersenne+twister) or question to ChatGPT can provide some insight.

Before getting into how {EGAnet} can make "PRNG" reproducible, it's useful to know how {EGAnet} generates (pseudo)random numbers (or not and skip ahead to the [Reproducibility](#reproducibility) section).

## PRNG in {EGAnet}

The move to alternative PRNG for {EGAnet} was based on three goals: (1) results (even PRNG) should be reproducible without affecting R's PRNG, (2) statistical quality, and (3) speed. The algorithms used in {EGAnet} are open-source and available in C. With the PRNG performed in C, all seeds set in C will not affect seeds set in R. This ability is valuable for scripting with {EGAnet}.

### xoshiro128++

The [xoshiro128++](https://prng.di.unimi.it/) (Blackman & Vigna, 2021) algorithm is the workhorse of random number generation in {EGAnet}. The algorithm is used to generate random integers for seed setting and permutation as well as values between 0 and 1 from a uniform distribution. The xoshiro128++ is a 32-bit generator. 32-bit generators are smaller and more compact than 64-bit generators but also will work on older, less sophisticated systems. The decision to use the 32-bit generator, rather than 64-bit, was to ensure that no user would be left behind. Despite being a smaller generator, the xoshiro128++ claims to pass all known tests for PRNG (including tests where the Mersenne-Twister and other algorithms [fail](https://prng.di.unimi.it/#shootout)). Besides having higher statistical quality, the xoshiro128++ is fast.

To show the speed, {microbenchmark} was used with `500` iterations in `"block"` order meaning all iterations of one method are performed before the other. xoshiro128++ was compared against `sample.int` (a faster version of `sample`). xoshiro128++ went first (given a "cold" start). These settings are intended to represent the default usage in `bootEGA` (defaults to 500 iterations). Here's the comparison:

_N_ = 10
```
Unit: microseconds
         expr min  lq   mean median  uq  max neval cld
 xoshiro128++ 1.3 1.4 1.6852    1.5 1.6 16.1   500  a 
   sample.int 2.8 3.1 3.5050    3.3 3.5 23.5   500   b
```

_N_ = 100
```
Unit: microseconds
         expr min  lq   mean median  uq  max neval cld
 xoshiro128++ 2.9 3.0 3.2410    3.1 3.2 18.3   500  a 
   sample.int 6.7 7.3 7.8774    7.5 7.8 25.4   500   b
```

_N_ = 1000
```
Unit: microseconds
         expr  min   lq    mean median   uq   max neval cld
 xoshiro128++ 16.5 16.9 17.7804   17.0 17.4  36.2   500  a 
   sample.int 44.8 46.2 48.2780   46.9 48.0 108.0   500   b
```

_N_ = 10000
```
Unit: microseconds
         expr   min     lq     mean median    uq    max neval cld
 xoshiro128++ 155.7 160.25 163.8432  162.7 165.7  190.7   500  a 
   sample.int 448.1 462.40 481.4804  468.0 473.6 6041.5   500   b
```

Focusing on the median values, the pattern becomes clear: xoshiro128++ is about 2-3x faster than base R's `sample.int`. The gap between the two appears to widen as _N_ becomes larger.

xoshiro128++ is used to permutate with and without replacement, mirroring the function of `sample`. It is also used to generate random seeds, which will be covered in the [Reproduciblity](#reproducibility) section as well as random values from a uniform distribution bound between 0 and 1. This latter faculty is used as the basis to generate random normal values.

### Ziggurat

The Ziggurat method (Marsaglia & Tsang, 2000) is a fast and robust method for generating random normal data. Dirk Eddelbuettel has a fantastic write-up on the approach and his C++ implementation [here](https://cran.r-project.org/web/packages/RcppZiggurat/vignettes/RcppZiggurat.pdf), so details are not provided here. As a brief summary of the algorithm, the method uses rectangles and trapezoids under a standard normal distribution to generate normal values from uniform values. A major difference between the original implementation (both by the original authors, Marsaglia & Tsang, and Eddelbuettel) and the implementation in {EGAnet} is that the xoshiro128++ is used to generate uniform values rather than the KISS generator. As Eddelbuettel writes, a number of different generators have been used with the Ziggurat method (including the Mersenne-Twister). By using xoshiro128++, {EGAnet} ensures the statistical quality of the random uniform values are built into the Ziggurat method. The benefits also extend to its speed. 

The same benchmark comparison for the xoshiro128++ was performed for generating random normal data with the Ziggurat method. A comparison was performed between {EGAnet}'s Ziggurat, {RcppZiggurat}, and `rnorm`. Here's the comparison:

_N_ = 10
```
Unit: nanoseconds
         expr   min    lq    mean median    uq   max neval cld
       EGAnet 13500 13800 14339.6  13900 14100 31300   500  a 
 RcppZiggurat   800   900  1092.0   1000  1100 16400   500   b
        rnorm   900  1100  1225.2   1100  1200  7100   500   b
```

_N_ = 100
```
Unit: microseconds
         expr  min   lq    mean median   uq  max neval cld
       EGAnet 13.6 13.9 14.2456   14.1 14.2 43.5   500 a  
 RcppZiggurat  1.2  1.4  1.6434    1.5  1.6 15.7   500  b 
        rnorm  3.6  3.9  4.5046    4.1  4.4 71.2   500   c
```

_N_ = 1000
```
Unit: microseconds
         expr  min   lq    mean median   uq  max neval cld
       EGAnet 18.2 18.9 19.2566  19.10 19.4 35.2   500 a  
 RcppZiggurat  4.9  5.5  5.9126   5.75  6.0 34.2   500  b 
        rnorm 32.7 33.9 34.9506  34.40 34.9 72.8   500   c
```

_N_ = 10000
```
Unit: microseconds
         expr   min    lq     mean median    uq    max neval cld
       EGAnet  69.2  83.1  87.8464  84.30  86.7  153.6   500  a 
 RcppZiggurat  47.0  65.4  83.1800  66.60  69.8 6809.2   500  a 
        rnorm 345.3 353.2 376.5020 356.05 367.1 6786.4   500   b
```

Again, focusing on the median values, {EGAnet}'s implementation starts out the slowest when generating only 10 and 100 values. But flips to be faster than `rnorm` at about 1000 values. The switch in speed occurs around 500 values (or, in an applied sense, 50 cases and 10 variables). {RcppZiggurat}'s implementation is fastest through the tests (and maintains superiority into _N_ > 1000000).

Using {RcppZiggurat} in {EGAnet} comes with a caveat: C++ and Macs don't mix well. The build tools required and set up of those tools can be challenging and time-consuming. With {EGAnet}'s Ziggurat based in C and using xoshiro128++, there is a trade-off of some speed for ease of installation and statistical quality.

## Reproducibility

Coming soon...

## References
Blackman, D., & Vigna, S. (2021). Scrambled linear pseudorandom number generators. _ACM Transactions on Mathematical Software (TOMS)_, _47_(4), 1-32. https://doi.org/10.1145/3460772

Marsaglia, G., & Tsang, W. W. (2000). The ziggurat method for generating random variables. _Journal of Statistical Software_, _5_, 1-7. https://doi.org/10.18637/jss.v005.i08

## Source Code

[xoshiro128++](https://prng.di.unimi.it/xoshiro128plusplus.c)

[Ziggurat](https://people.sc.fsu.edu/~jburkardt/c_src/ziggurat/ziggurat.html)