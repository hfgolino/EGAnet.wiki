Everyone likes a beautiful plot but waiting to see the results can be a pain. Networks tend to take some time because every node is a point and every edge is a line.

The base graphics backend for RStudio is pretty slow. Fortunately, there is a better, faster way and its platform-independent.

The {ragg} package offers fast, clean, and beautiful plots. Since {ragg} is available on CRAN, you can install it using the conventional method:

```
> install.packages("ragg")
```

If {ragg} doesn't install successfully, then you might need to set up R with some toolchains (see [Toolchain Installation](https://github.com/hfgolino/EGAnet/wiki/Toolchain-Installation)).

Once {ragg} is installed, there's a bit more to do. You'll need to switch RStudio's graphics backend to {ragg}.

Here's step-by-step text instructions:

```
1. Open RStudio and click on the 'Tools' tab at the top
2. From the dropdown menu, select 'Global Options...'
3. Under "General", click on the "Graphics" tab
4. For the "Backend" option, select "AGG" from the dropdown menu
5. Click "Apply" in the lower right corner and then "OK"
6. Restart RStudio
```

Here's the same instructions in images:

<p align="center">
<img width="800px" height="600px" src="https://github.com/hfgolino/EGAnet/assets/32655669/499e7fad-4de8-49c2-8882-28197d0cf128">
</p>

<p align="center">
<img width="800px" height="700px" src="https://github.com/hfgolino/EGAnet/assets/32655669/a58932a9-2c1c-4758-b0d6-36515f22c3c7">
</p>

Restart RStudio and you're good to go!