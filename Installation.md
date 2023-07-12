Building packages with C/C++ and Fortran code often requires a bit more than your usual R/RStudio installation. Packages with these code require building from source to compile them. Below is a step-by-step guide to walk you through installing additional components needed to maximize your experience with {EGAnet}.

# Windows

### Install Rtools

R conveniently supplies toolchains called _Rtools_ to allow you to build from source. There are different versions of _Rtools_ that should correspond to your current version of R (type `R.version.string` into your console of R/RStudio to find out what version you have). Here are some quick links to jump you to your _Rtools_ version:

* [4.3.x](https://cran.r-project.org/bin/windows/Rtools/rtools43/rtools.html)
* [4.2.x](https://cran.r-project.org/bin/windows/Rtools/rtools42/rtools.html)
* [4.0.x](https://cran.r-project.org/bin/windows/Rtools/rtools40.html)
* [Earlier versions](https://cran.r-project.org/bin/windows/Rtools/history.html)

It's a good idea to install _Rtools_ **before** installing any packages in R because many packages have code that needs to be build from source. You can re-download packages from source if you need to though. To see if all went well, try installing {EGAnet} from source:

```
> install.packages("EGAnet", type = "source")
```

If the package successfully installs, then you know you've set _Rtools_ up properly!

# Mac

Macs are a bit more involved than Windows, requiring several more steps. Most of these steps involve the terminal so go ahead and open it up (search "terminal" to find it).

### Install XCode

More than likely, you already have Xcode installed. To check, use the following code in your terminal:

```
$ xcode-select --version
```

If you have Xcode, then you should see output that looks like this:

```
xcode-select version 2373
```

Your version might differ from the one above but if you can see a version number, then you have Xcode and can skip ahead to Homebrew.

If you don't have Xcode, then you'll need to install it. Installing XCode requires administrator privileges so make sure you are an admin and have your password handy. Type the following code into your terminal

```
$ sudo xcode-select --install
```

After the installation is complete, check your version with the code above. You should now see a version meaning you've successfully installed Xcode.

### Install Homebrew

Homebrew is another software that you likely already have. You can use similar code as we did with Xcode to check the installation by checking the version:

```
$ brew --version
```

If you have Homebrew installed, then you should see the version pop up:

```
Homebrew 4.0.28
```

Your version might differ from the one above but if you can see a version number, then you have Homebrew and can skip ahead to gcc.

If you don't see a version number, then you'll need to install Homebrew. Enter the following code in your terminal:

```
$ /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

Homebrew is used to install and compile many software making it handy regardless of installing R. Once Homebrew is installed, you can add it to your PATH. There is usually some output that says how to do this step after your Homebrew has installed. It will look something like this:

```
$ echo 'eval "$/usr/local/bin/brew shellenv)"' >> /Users/admin/.profile
```

and

```
$ eval "$(/usr/local/bin/brew shellenv)"
```

Run these lines of code in your terminal and you should be set. Check your version with the code above to ensure it's been installed.


```
$ export PATH=/usr/local/clang8/bin:$PATH
```


### Install gcc

gcc is the compiling engine that makes C/C++ and Fortran code go on your computer. As with Xcode and Homebrew, you can check if you already have gcc on your computer:

```
$ gcc --version
```

gcc is unlikely to be on your computer _unless_ you've already installed it before. To install gcc, you can use Homebrew:

```
$ brew install gcc
```

The installation might take a while. There are several dependencies that will install prior to the compilation of gcc, so hang tight. After the installation completes, you can check your version to ensure proper installation.

At this point, you've set up your Mac to compile packages with C/C++ and Fortran code and should be able to install {EGAnet}.

However, it's **strongly** recommended you also install LLVM and OpenMP.

### Install LLVM

To install LLVM (and clang), you can use Homebrew:

```
$ brew install llvm
```

This installation time is lengthy and will install many dependencies (including clang). You can use this time to read ahead as the next steps require some nuance and finesse.

It's a good idea to add LLVM to your PATH so that your Mac knows where to find these shiny new tools:

```
$ echo 'export PATH="/usr/local/opt/llvm/bin:$PATH"' >> ~/.bash_profile
```

You should also add flags for compilers to find LLVM:

```
$ export LDFLAGS="-L/usr/local/opt/llvm/lib"
$ export CPPFLAGS="-I/usr/local/opt/llvm/include"
```

### Install {EGAnet}

If you've made it this far, then you're ready to try to install {EGAnet} from source. Let's do it:

```
> install.packages("EGAnet", type = "source")
```

If {EGAnet} successfully installs, then everything worked correctly. If not, then here are some additional installation guides that made help pinpoint what's missing:

[cpp for Mac](https://thecoatlessprofessor.com/programming/cpp/r-compiler-tools-for-rcpp-on-macos/)

[{data.table} installation guide](https://github.com/Rdatatable/data.table/wiki/Installation)

[OpenMP on Mac](https://mac.r-project.org/openmp/)

[Tools for Mac](https://cran.r-project.org/bin/macosx/tools/)

# Ubuntu

Coming soon...