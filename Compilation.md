# Compiling on Linux
To build on Linux, clone the repository, open a terminal in the main folder, and run `make`.
The executable will be named `main` and can be run with no arguments, e.g.:
```
> git clone https://github.com/BenCat8472/CSC412-SemesterProject.git project
> cd project
> make
...
> ./main
```

# Compiling on Windows
To build on Windows with Visual Studios 2019, clone the repository and goto File -> New -> Project From Existing Code. Select the main repository directory (the one containing the Makefile) as the Project file location and name the project. Important: make sure to add "inc" to the /I option (include search paths). Remove the unittests.cpp file from the project to avoid `main` redefinition errors and run the project.
