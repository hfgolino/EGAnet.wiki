## Introduction

Random number generation is [important](https://quantumbase.com/sse/background/) and some methods are better than others. In {EGAnet}, there are two common cases where random number generation is used: bootstrap (e.g., `bootEGA`) and permutation (e.g., `invariance`). The most common approaches for R packages and R users alike is to use `sample` for permutation and bootstrap with replacement and `rnorm` for parametric (normal) bootstrap.

Under the hood, these functions use a random number generator to obtain their values. By default, R uses the Mersenne-Twister, a well-known and widely used pseudorandom number generator (PRNG). There are good reasons why R and other software programs use the Mersenne-Twister: it's fast, it has a long period (meaning it will be a long time before it repeats itself), and most other software use it. There are, however, many known limitations of the Mersenne-Twister. R offers better alternatives (see `?RNGkind`) but these must be manually set (and with the consequence of resetting the state!). A quick [search](https://www.google.com/search?q=limitations+of+mersenne+twister) or question to ChatGPT can provide some insight.

Before getting into how {EGAnet} can make PRNG "reproducible", it's useful to know how {EGAnet} generates pseudorandom numbers (or not and skip ahead to the [Reproducibility](#reproducibility) section).

## PRNG in {EGAnet}

The use of alternative PRNG for {EGAnet} was based on three goals: (1) PRNG results should be reproducible without affecting R's PRNG, (2) statistical quality, and (3) speed. The algorithms used in {EGAnet} are open-source and available in C. With the PRNG performed in C, all seeds set in C will not affect seeds set in R. This feature is valuable because it allows scripts with {EGAnet} functions that set seeds to not interrupt the seed you've already set.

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

Reproducibility is fundamental to scientific research _yet_ reproducibility is the opposite of randomness. The idea of generating random numbers that are reproducible is an oxymoron. Nevertheless, reproducing results that require randomness (e.g., bootstrap, permutation) are necessary. {EGAnet} tackles this problem in two different ways: (1) generating seeds using PRNG in C and (2) `store_state()` and `restore_state()`.

In the first way, generating integer seeds in C using xoshiro128++ does not rely on R's seed system (avoiding conflicts) and ensures quality seeds (based on quality (pseudo)random integer generation). By pre-computing _n_ seeds based on a single seed based from a function (e.g., `seed = 1234`) in {EGAnet}, the resulting seeds will always be the same. The seeds are also expected to be independent (due to the PRNG) and are therefore less likely to overlap (causing issues when using parallelization).

In the second way, the internal functions `store_state()` and `restore_state()` will obtain the current state of R's PRNG at the very start of a function where any PRNG will be used and restore at the very end, respectively. This strategy may be enough to avoid needing C for PRNG but see points [above](#prng-in-eganet) about using alternative PRNG algorithms in the first place.

To see this reproducibility in action, here's a minimal example in R:

```
# Set R's PRNG state
> set.seed(1)

# Perform `runif(10)` once
> runif(10)
[1] 0.26550866 0.37212390 0.57285336 0.90820779 0.20168193
[6] 0.89838968 0.94467527 0.66079779 0.62911404 0.06178627

# Perform `runif(10)` again
> runif(10)
[1] 0.2059746 0.1765568 0.6870228 0.3841037 0.7698414 
[6] 0.4976992 0.7176185 0.9919061 0.3800352 0.7774452
```

For {EGANet} to be reproducible and not effect the current stream of PRNG, we would want to see two things: (1) the exact same values from running `runif(10)` twice where running `runif(10)` before a PRNG {EGAnet} function and then again and (2) the exact same values from running a PRNG {EGAnet} function before and after setting a seed in the function. Here's the result:

```
# Load {EGAnet}
> library(EGAnet)

# Set R's PRNG state
> set.seed(1)

# Perform `runif(10)` once
> runif(10)
[1] 0.26550866 0.37212390 0.57285336 0.90820779 0.20168193
[6] 0.89838968 0.94467527 0.66079779 0.62911404 0.06178627

# Perform `bootEGA` and set seed to `1234`
> boot <- bootEGA(wmt2[,7:24], uni.method = "LE", seed = 1234)

# Print summary
> summary(boot)
Model: GLASSO (EBIC)
Correlations: auto
Algorithm:  Walktrap
Unidimensional Method:  Leading Eigenvector

----

EGA Type: EGA 
Bootstrap Samples: 500 (Parametric)
                                   
                1     2     3     4
Frequency:  0.014 0.626 0.324 0.036

Median dimensions: 2 [0.86, 3.14] 95% CI

# Perform `runif(10)` (again)
> runif(10)
[1] 0.2059746 0.1765568 0.6870228 0.3841037 0.7698414
[6] 0.4976992 0.7176185 0.9919061 0.3800352 0.7774452

# Perform `bootEGA` and set seed to `1234` (again)
> boot <- bootEGA(wmt2[,7:24], uni.method = "LE", seed = 1234)

# Print summary (again)
> summary(boot)
Model: GLASSO (EBIC)
Correlations: auto
Algorithm:  Walktrap
Unidimensional Method:  Leading Eigenvector

----

EGA Type: EGA 
Bootstrap Samples: 500 (Parametric)
                                   
                1     2     3     4
Frequency:  0.014 0.626 0.324 0.036

Median dimensions: 2 [0.86, 3.14] 95% CI
```

The results of `runif` interspersed with `bootEGA` were fully reproduced (and they should reproduce on your computer too). In this example, the Leading Eigenvector (`uni.method = "LE"`) was used because the Louvain algorithm uses PRNG that is not controlled by {EGAnet}. For more details on reproducibility with the Louvain algorithm, see [Louvain Reproducibility](#louvain-reproducibility).

## Random Results

Random results are achieved by setting `seed = NULL`. A message will pop-up letting you know that the results will not be reproducible, so be sure to save your data before leaving R/RStudio. When setting `seed = NULL` in {EGAnet} PRNG functions, _n_ seeds will still be pre-computed but rather than using a defined seed, the seed will be set based on your computer's clock time in _nanoseconds_ from the date January $1^{\text{st}}$, 1970 [UT](https://en.wikipedia.org/wiki/Universal_Time). Unless you can pinpoint the exact _nanosecond_ (i.e., 0.000000001 second) when the computer grabbed your clock time, you're unlikely to ever fetch that exact seed again. Although results from the PRNG are never _truly_ random, the results you'll get will certainly be hard to reproduce.

## Louvain Reproducibility

The Louvain algorithm represents a special case in reproducibility in the {EGAnet} package. As implemented in {igraph}, the Louvain algorithm shuffles the order of the nodes when performed. Because the nodes are shuffled, there is some inherent PRNG. The PRNG in {igraph} is not controlled by {EGAnet} and therefore results will usually be similar but not _exactly_ the same:

```
# Load {EGAnet}
> library(EGAnet)

# Set R's PRNG state
> set.seed(1)

# Perform `bootEGA` and set seed to `1234`
> boot <- bootEGA(wmt2[,7:24], seed = 1234)

# Print summary
> summary(boot)
Model: GLASSO (EBIC)
Correlations: auto
Algorithm:  Walktrap
Unidimensional Method:  Louvain

----

EGA Type: EGA 
Bootstrap Samples: 500 (Parametric)
                                   
                1     2     3     4
Frequency:  0.012 0.626 0.326 0.036

Median dimensions: 2 [0.87, 3.13] 95% CI

# Perform `bootEGA` and set seed to `1234` (again)
> boot <- bootEGA(wmt2[,7:24], seed = 1234)

# Print summary (again)
> summary(boot)
Model: GLASSO (EBIC)
Correlations: auto
Algorithm:  Walktrap
Unidimensional Method:  Louvain

----

EGA Type: EGA 
Bootstrap Samples: 500 (Parametric)
                                   
                1     2     3     4
Frequency:  0.012 0.628 0.324 0.036

Median dimensions: 2 [0.87, 3.13] 95% CI
```

Notice that the results are very similar but they are not _exactly_ the same. The data that were generated in `bootEGA` are _exactly_ the same but the shuffles performed by the Louvain algorithm were not. Your mileage may vary with how stable your data are (fortunately, `itemStability` is there to help you out with that).

## References
Blackman, D., & Vigna, S. (2021). Scrambled linear pseudorandom number generators. _ACM Transactions on Mathematical Software (TOMS)_, _47_(4), 1-32. https://doi.org/10.1145/3460772

Marsaglia, G., & Tsang, W. W. (2000). The ziggurat method for generating random variables. _Journal of Statistical Software_, _5_, 1-7. https://doi.org/10.18637/jss.v005.i08

## Source Code

[xoshiro128++](https://prng.di.unimi.it/xoshiro128plusplus.c)

[Ziggurat](https://people.sc.fsu.edu/~jburkardt/c_src/ziggurat/ziggurat.html)