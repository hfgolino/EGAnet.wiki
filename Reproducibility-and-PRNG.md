Random number generation is [important](https://quantumbase.com/sse/background/) and some methods are better than others. In {EGAnet}, there are two common cases where random number generation is used: bootstrap (e.g., `bootEGA`) and permutation (e.g., `invariance`). The most common approaches for R packages and R users alike is to use `sample` for permutation and bootstrap with replacement and `rnorm` for parametric (normal) bootstrap.

Under the hood, these functions use a random number generator to obtain their values. By default, R uses the Mersenne-Twister, a well-known and widely used pseudorandom number generator (PRNG). There are good reasons why R and other software programs use the Mersenne-Twister: it's fast, it has a long period (meaning it will be a long time before it repeats itself), and most other software use it. There are, however, many known [limitations](https://arxiv.org/pdf/1910.06437.pdf) of the Mersenne-Twister. A quick [search](https://www.google.com/search?q=limitations+of+mersenne+twister) or question to ChatGPT can provide some insight. R offers a few better alternatives (see `?RNGkind`) but these must be manually set (with the consequence of resetting the state!). 

Before getting into how {EGAnet} can make PRNG "reproducible", it's useful to know how {EGAnet} generates pseudorandom numbers (or not and skip ahead to the [Reproducibility](#reproducibility) section).

## PRNG in {EGAnet}

Using an alternative PRNG in {EGAnet} is based on three aims: (1) PRNG results in {EGAnet} should be reproducible without affecting R's PRNG, (2) statistical quality, and (3) speed. The algorithms used in {EGAnet} are open-source and available in C. Because seeds are set in C, they do not affect the PRNG in R. 

The bottom line: scripts with {EGAnet} PRNG functions do not change the PRNG in R, keeping your code reproducible regardless of whether {EGAnet} PRNG functions remain in your script.

### Permutation, Bootstrap, and Random Uniform

The xoshiro256++ ([Blackman & Vigna, 2021](https://doi.org/10.1145/3460772)) algorithm is _the_ PRNG in {EGAnet}. The algorithm is used wherever random numbers are generated: permutation, pre-generating seeds (see [Reproducibility](#reproducibility)), bootstrap with resampling, and generating uniform values between 0 and 1 that are used in random normal generation. The xoshiro256++ is a robust generator with its creators claiming (and [verifying](https://doi.org/10.1145/3460772), but see [repeat flaws](https://www.pcg-random.org/posts/xoshiro-repeat-flaws.html)<sup>[1](#footnote1), [2](#footnote2)</sup>) that it passes all known tests for PRNG (including tests where the Mersenne-Twister and other algorithms [fail](https://prng.di.unimi.it/#shootout)). Besides having robust statistical quality, xoshiro256++ is fast.

To show the speed, a benchmark comparison between `sample`, `sample.int` (a simpler, stricter version of `sample`), and an equivalent function using xoshiro256++ for PRNG was performed. The setup used `500` repetitions in `"block"` order meaning all iterations of one method are performed before another. These settings mirror the default usage in `bootEGA`. The number of values shuffled _without_ replacement (_N_) were manipulated in powers of 10. Here's the comparison:

_N_ = 10
```
Unit: microseconds
         expr min  lq   mean median  uq  max neval cld
 xoshiro256++ 1.9 2.0 2.2252    2.1 2.3 19.3   500 a  
       sample 4.2 4.5 4.8908    4.7 4.9 24.0   500  b 
   sample.int 4.0 4.3 4.5910    4.4 4.7 15.6   500   c
```

_N_ = 100
```
Unit: microseconds
         expr min  lq   mean median   uq  max neval cld
 xoshiro256++ 3.7 3.9 4.4188    4.0 4.20 21.7   500 a  
       sample 8.0 8.8 9.3612    9.1 9.40 27.5   500  b 
   sample.int 7.7 8.2 8.7588    8.4 8.75 30.4   500   c
```

_N_ = 1000
```
Unit: microseconds
         expr  min   lq    mean median   uq   max neval cld
 xoshiro256++ 21.3 22.0 25.2782   22.4 22.9  99.0   500 a  
       sample 48.7 50.2 54.1798   50.9 51.7 121.3   500  b 
   sample.int 45.5 47.0 50.4094   47.6 48.4 117.2   500   c
```

_N_ = 10000
```
Unit: microseconds
         expr   min     lq     mean median     uq    max neval cld
 xoshiro256++ 197.9 225.80 245.8802  229.8 237.25 5204.8   500 a  
       sample 470.9 502.90 531.4490  508.1 517.10 5106.3   500  b 
   sample.int 446.6 470.25 486.4594  473.7 480.40 5160.2   500   c
```

Focusing on the median values, the pattern becomes clear: xoshiro256++ is 2x faster than base R's `sample` and `sample.int`.

### Random Normal

The Ziggurat method ([Marsaglia & Tsang, 2000](https://doi.org/10.18637/jss.v005.i08)) is a fast and robust method for generating random normal data ([Thomas et al., 2007](https://doi.org/10.1145/1287620.1287622)). Dirk Eddelbuettel has a fantastic [write-up](https://cran.r-project.org/web/packages/RcppZiggurat/vignettes/RcppZiggurat.pdf) on the approach and his C++ implementation in {RcppZiggurat}, so details are not provided here. A major difference between the original and {RcppZiggurat}'s implementation and the implementation in {EGAnet} is that the xoshiro256++ is used to generate random uniform values. As Eddelbuettel compares in his write-up, a number of different generators can be used with the Ziggurat method (including the Mersenne-Twister; [Leong et al., 2005](https://doi.org/10.18637/jss.v012.i07)). By using xoshiro256++, the robust statistical quality of the random uniform values are built into the Ziggurat method. Its speed benefits also apply. 

The same conditions for the benchmark comparison with the `sample` functions was performed to generate random normal data with the Ziggurat method. A comparison was performed between {EGAnet}'s Ziggurat, {RcppZiggurat}'s `zrnorm`, and base R's `rnorm`. Here's the comparison:

_N_ = 10
```
Unit: nanoseconds
         expr  min   lq   mean median   uq   max neval cld
       EGAnet 1300 1400 1515.2   1400 1500 15500   500 a  
 RcppZiggurat  800  900 1169.4   1000 1100 26900   500  b 
        rnorm 1000 1100 1318.8   1200 1400  7400   500   c
```

_N_ = 100
```
Unit: microseconds
         expr min  lq   mean median  uq  max neval cld
       EGAnet 1.6 1.9 2.6648    2.0 2.2 32.4   500 a  
 RcppZiggurat 1.2 1.4 1.7258    1.5 1.7 17.6   500  b 
        rnorm 3.7 4.0 4.4048    4.1 4.4 70.6   500   c
```

_N_ = 1000
```
Unit: microseconds
         expr  min   lq    mean median   uq   max neval cld
       EGAnet  6.1  6.9  7.9282   7.25  7.7  49.9   500  a 
 RcppZiggurat  5.4  6.6  7.9688   7.00  7.3  82.3   500  a 
        rnorm 32.9 34.3 36.5986  34.60 35.1 102.2   500   b
```

_N_ = 10000
```
Unit: microseconds
         expr   min     lq     mean median    uq    max neval cld
       EGAnet  55.1  69.25  83.7548   71.4  73.7 6600.7   500  a 
 RcppZiggurat  45.3  63.60  77.4220   64.7  66.4 5810.9   500  a 
        rnorm 320.5 339.40 362.7910  344.6 353.0 7259.8   500   b
```

Focusing on the median values, {EGAnet}'s implementation starts out the slowest when generating only 10 values. As _N_ increases, {EGAnet}'s Ziggurat keeps pace with {RcppZiggurat}'s implementation, outpacing `rnorm` by about 2-5*x*. The gap between {RcppZiggurat} and {EGAnet} starts to widen as _N_ becomes greater than 1000000 (median = 5.44 and 6.38 milliseconds, respectively). In practice, the speed difference between them would hardly be noticeable.

## Reproducibility

Reproducibility is fundamental to the integrity of scientific research _yet_ reproducibility is the opposite of randomness. Nevertheless, reproducing results that require randomness (e.g., bootstrap, permutation) are necessary. {EGAnet} tackles this problem in two different ways: (1) pre-generating seeds using PRNG in C and (2) using internal functions to maintain R's PRNG state.

Pre-generating seeds in C (using xoshiro256++) avoids any potential for conflicts with R's PRNG. _N_ seeds are generated based on a single seed from a function (e.g., `seed = 1234`). Using the single `seed`, the resulting pre-generated seeds will always be the same. The seeds are also expected to be independent (due to the PRNG) and therefore they are ["thread safe"](https://en.wikipedia.org/wiki/Thread_safety) meaning there is a minimal chance of overlap when parallelizing (e.g., `ncores` > 1). By default, R is _not_ thread safe and requires some [consideration](https://www.rdocumentation.org/packages/parallel/versions/3.6.2/topics/RNGstreams) for parallelization.

The internal functions `store_state()` and `restore_state()` store the current state of R's PRNG at the very start of an {EGAnet} PRNG function and restore the state at the very end, respectively. This strategy alone is enough to ensure consistent results before and after PRNG in {EGAnet}.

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

For your scripts and {EGAnet} to be reproducible, there are two things we need to see: (1) the exact same values from running `runif(10)` twice where running `runif(10)` before a PRNG {EGAnet} function and then again after is the same as running it twice in a row without running {EGAnet} PRNG and (2) the exact same values from running a PRNG {EGAnet} function before and after running a PRNG R function like `runif(10)`. Here's the result:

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
Frequency:  0.024 0.642 0.302 0.032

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
Frequency:  0.024 0.642 0.302 0.032

Median dimensions: 2 [0.86, 3.14] 95% CI
```

The results of `runif` interspersed with `bootEGA` were fully reproduced. In this example, the Leading Eigenvector (`uni.method = "LE"`) was used because the Louvain algorithm uses PRNG that is not controlled by {EGAnet}. For more details on reproducibility with the Louvain algorithm, see [Louvain Reproducibility](#louvain-reproducibility).

## Random Results

Random results in PRNG functions in {EGAnet} are achieved by setting `seed = NULL`. A message will pop-up letting you know that the results will not be reproducible, so be sure to save your data before leaving R/RStudio. When setting `seed = NULL`, _n_ seeds will be pre-generated but rather than using a defined seed. The seeds will be set based on your computer's clock time in _nanoseconds_ from the date January $1^{\text{st}}$, 1970 [UT](https://en.wikipedia.org/wiki/Universal_Time). This means that unless you can pinpoint the exact _nanosecond_ (i.e., 0.000000001 second) when the computer grabbed your clock time, you're unlikely to get that exact seed (and results!) again. Although PRNG are never _truly_ random (but see [_true_ RNG](https://random.org)), the results you'll get will certainly be hard to reproduce.

## Louvain Reproducibility

The Louvain algorithm represents a special case in reproducibility in the {EGAnet} package. By default, the Louvain algorithm shuffles the order of the nodes when performed using some PRNG. The PRNG in {igraph} is not controlled by {EGAnet} and therefore results will usually be similar but not _exactly_ the same:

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
Frequency:  0.006 0.646 0.314 0.034

Median dimensions: 2 [0.9, 3.1] 95% CI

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
Frequency:  0.004 0.646 0.316 0.034

Median dimensions: 2 [0.9, 3.1] 95% CI
```

Notice that the results are very similar but they are not _exactly_ the same (frequencies for `1` and `3` are slightly different). The data that were generated in `bootEGA` _are_ exactly the same but the shuffles performed by the Louvain algorithm in {igraph} were not. The similarity in results may vary with how stable your data are (`itemStability` can help you gauge that). Implementing a reproducible Louvain is work-in-progress and a goal for future {EGAnet} versions. 

## References
Blackman, D., & Vigna, S. (2021). Scrambled linear pseudorandom number generators. _ACM Transactions on Mathematical Software (TOMS)_, _47_(4), 1-32. https://doi.org/10.1145/3460772

Leong, P. H., Zhang, G., Lee, D. U., Luk, W., & Villasenor, J. D. (2005). A Comment on the Implementation of the Ziggurat method. _Journal of Statistical Software_, _12_(7), 1-4. [https://doi.org/10.18637/jss.v012.i07](https://doi.org/10.18637/jss.v012.i07)

Marsaglia, G., & Tsang, W. W. (2000). The ziggurat method for generating random variables. _Journal of Statistical Software_, _5_, 1-7. https://doi.org/10.18637/jss.v005.i08

Thomas, D. B., Luk, W., Leong, P. H., & Villasenor, J. D. (2007). Gaussian random number generators. _ACM Computing Surveys_ (CSUR), _39_(4), 11-es. [https://doi.org/10.1145/1287620.1287622](https://doi.org/10.1145/1287620.1287622)

## Source Code

[xoshiro256++](https://prng.di.unimi.it/xoshiro256plusplus.c)

[Ziggurat](https://people.sc.fsu.edu/~jburkardt/c_src/ziggurat/ziggurat.html)

***

<a name="footnote1"><sup>1</sup></a> When running [this program](https://gist.github.com/imneme/b706137e8da12d71f4dc376611750849) over xoshiro256++, the issue of repeats is present; however, with the recommended Splitmix64 generator for seed setting, this issue to go away. {EGAnet} implements xoshiro256++ with the Splitmix64 generator. Splitmix64 may not fully resolve the issue but it makes much less likely.  

<a name="footnote2"><sup>2</sup></a> There is some contention in the contemporary PRNG space. The [PCG](https://www.pcg-random.org/index.html) and [xo(ro)shiro](https://prng.di.unimi.it/) families of PRNG are two recent developments that are considered high quality PRNGs. Despite the tension that exists, choosing one of these developments is a general improvement over most standard PRNGs. The choice to use xoshiro256++ came down to speed and ease of implementation and integration within {EGAnet} and the Ziggurat method.