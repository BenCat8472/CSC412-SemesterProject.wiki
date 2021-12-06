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
where `xxx` is any valid version number (e.g., `11.5.1`).

To build the project on Linux, clone the repository, open a terminal in the main folder, and run `make`.
The executable will be named `main` and can be run with no arguments, e.g.:
```
> git clone https://github.com/BenCat8472/CSC412-SemesterProject.git project
> cd project
> make
...
> ./main
```

# Compiling on Windows
First, NTL needs to be installed. Follows the official instructions [here](https://libntl.org/doc/tour-win.html) for details.

To build on Windows with Visual Studios 2019, clone the repository and, from the `File` dropdown menu, select `File -> New -> Project From Existing Code`.
Select the main repository directory (the one containing the Makefile) as the Project file location and name the project.\
Important: make sure to **add `inc` to the /I option** (include search paths).\
Remove the unittests.cpp file from the project (otherwise Visual Studios will be confused by multiple `main` definitions) and run the project.
