To install the Matlab API from pre-compiled binaries, download from [releases](https://github.com/eti-p-doray/FeCl/releases), which include the library (in a folder named +fec) and examples. For Matlab to recognize the library, you should either move the +fec folder anywhere you want and add it to your Matlab path (see [Change Folders on the Search Path](http://www.mathworks.com/help/matlab/matlab_env/add-remove-or-reorder-folders-on-the-search-path.html)), or move it to one of your Matlab directories (usually home/Matlab). <br/>
The toolbox is built for the following architectures<br/>
* win64 
* maci64 
* glnxa64 

You can build the source files for C++ and Matlab with cmake.
For an out-of-place build, run the following from the project directory<br/>
`mkdir build; cd build` <br/>
`cmake ..` <br/>
`make install` <br/>