Windows

Mac (following this [source](https://techrah.github.io/posts/build-openmp-macos-catalina-complete#tcl-tk-and-texinfo))

With Macs, there are several steps needed to get R up and running. Most of the steps involve the terminal, so go ahead and open it up (search "terminal" to find it).

a. Install XCode

$ sudo xcode-select --install

You'll need administrator privileges so make sure you are an admin and you have your password handy.

b. Install Homebrew

$ /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

Homebrew is used to install and compile many software making it handy regardless of installing R. Once Homebrew is installed, make sure to add it to your PATH. There is usually some output that says how to do this step after your Homebrew has installed. It will look something like this:

$ echo 'eval "$/usr/local/bin/brew shellenv)"' >> /Users/admin/.profile

and

$ eval "$(/usr/local/bin/brew shellenv)"


c. Install tcl/tk and texinfo

Using Homebrew, you can now install tcl/tk and texinfo

$ brew install tcl-tk texinfo

This installation takes a while.

d. Install OpenMP

OpenMP is an optimization library for parallel processing. This library is used in all sorts of package in R and will help you run your code fast:

$ brew install llvm libomp

There are several dependencies to install so it will take some time.

e. Install gcc

gcc is used to run Fortran code which underlies a lot of modern code and software. Installing gcc also uses Homebrew:

$ brew install gcc


f. Set up your Makevars file

This last step is perhaps the trickiest but it's largely copy and paste. To start, open up R and type:

> file.edit("~/.R/Makevars")

This file doesn't exist but R knows to create a file for you. This file tells R how to compile packages from source files such C, C++, and Fortran. Here's what you need to put into the file:

# macOS Makevars configuration for LLVM/GCC
# for OpenMP support with R v4.0.x
#
# For installation details, see
# http://ryanhomer.github.io/posts/build-openmp-macos-catalina-complete
#
# Some sources used as reference:
# https://github.com/Rdatatable/data.table/wiki/Installation
# https://asieira.github.io/using-openmp-with-r-packages-in-os-x.html
# https://thecoatlessprofessor.com/programming/openmp-in-r-on-os-x/
# https://bit.ly/3d16TuW
# https://www.kthohr.com/r-mac-source.html

XCBASE:=$(shell xcrun --show-sdk-path)
GCCBASE:=$(shell brew --prefix gcc)
GETTEXT:=$(shell brew --prefix gettext)
GCCVERSION:=$(shell find "${GCCBASE}/bin" -type f -name "gcc-[0-9]*" | sed "s/[^-]*-//")

CC=$(GCCBASE)/bin/gcc-${GCCVERSION}
CXX=$(GCCBASE)/bin/g++-${GCCVERSION}
CXX11=$(GCCBASE)/bin/g++-${GCCVERSION}CXX14=$(GCCBASE)/bin/g++-${GCCVERSION}
CXX17=$(GCCBASE)/bin/g++-${GCCVERSION}
CXX1X=$(GCCBASE)/bin/g++-${GCCVERSION}

CPPFLAGS=-isystem "$(GCCBASE)/include" -isysroot "$(XCBASE)"
LDFLAGS=-L"$(GCCBASE)/lib" -L"$(GETTEXT)/lib" --sysroot="$(XCBASE)"

FC=$(GCCBASE)/bin/gfortran
F77=$(GCCBASE)/bin/gfortran
FLIBS=-L$(GCCBASE)/lib/gcc/${GCCVERSION}/ -lm -lgfortran

Save and close the file once you have this information copied in there.

g. Try installing {data.table} from source

Restart R and try installing {data.table} from source using the code:

> install.packages("data.table", type = "source")

The package should (hopefully) install without error. If so, then you're ready to run with R!

Ubuntu