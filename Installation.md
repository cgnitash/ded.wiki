### Requirements
* make
* a C++ compiler (anything newer than GCC-7.3, or Clang-5.0)
* [range-v3](https://github.com/ericniebler/range-v3) library. Use the master branch. 
* R (version 3.5 or higher), and Rscript

### Installation
1. clone this repo. 
2. run `make`. This will create the builder program that will handle building ded with different options, different components, etc. This only needs to be done once. Note: you can specify the c++17 compiler to be used with `make CXX=...`
3. edit **components.cfg** to select which components you want to be built.
4. run `./builder` to generate the makefile. A string argument can be passed to this program specifying which compiler, flags, optimiser-levels, etc are to be used. By default the options are `g++ -Wall -Wextra -O3`.
5. run `make ded`
6. Voila! ded is ready to use. Run with `-h` to see options. If you want to add/remove components go back to step 3. 
 




