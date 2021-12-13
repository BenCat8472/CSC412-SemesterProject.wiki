# Dependencies
The project uses the [NTL library](https://libntl.org/) which itself uses the [GNU Multiple Precision Library](https://gmplib.org/) (gmp). 

The project has been built and tested using C++11 on Linux and C++14 on Windows.

# Compiling on Linux
First, check if gmp and NTL are installed. Many Linux distributions come with gmp, but you will likely need to install NTL. To install NTL, download an appropriate source package from [here](https://libntl.org/download.html) and follow the install instructions [here](https://libntl.org/doc/tour-unix.html).

The following should work:
```
> wget https://libntl.org/ntl-xxx.tar.gz
> gunzip ntl-xxx.tar.gz
> tar xf ntl-xxx.tar
> cd ntl-xxx/src
> ./configure 
> make
> sudo make install
```
where `xxx` is any valid version number (e.g., `11.5.1`, which is the version the project has been tested with).

To build the project on Linux, clone the repository, open a terminal in the main folder, and run `make main`.
The executable will be named `main` and can be run with no arguments, e.g.:
```
> git clone https://github.com/BenCat8472/CSC412-SemesterProject.git project
> cd project
> make main
...
> ./main
```
(See the [unittests workflow](/BenCat8472/CSC412-SemesterProject/tree/main/.github/workflows/unittests.yml) for an example installation on Ubuntu)

# Compiling on Windows
Note: Development was done in Linux; NTL is also optimized for Linux (which can significantly affect performace, specifically for RSA). Both the project and NTL are easier to install with `make`. If you have access to a Linux environment, building in Linux would be easier and produce a more efficient executable.

First, NTL needs to be installed. Follow the official instructions [here](https://libntl.org/doc/tour-win.html) for details. You will need to download the source code from [here](https://libntl.org/download.html) and build a static library appropriate for your build environment.

To build on Windows with Visual Studios 2019, clone the repository and, from the `File` dropdown menu, select `File -> New -> Project From Existing Code`.
Select the main repository directory (the one containing the Makefile) as the Project file location and name the project.\
Important: make sure to **add `inc` to the /I option** (include search paths).\
Remove the unittests.cpp file from the project (otherwise Visual Studios will be confused by multiple `main` definitions) and run the project.
