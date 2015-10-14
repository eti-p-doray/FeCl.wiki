To install the Matlab API from pre-compiled binaries, download from [releases](https://github.com/eti-p-doray/FeCl/releases) and add the project to your Matlab path or move the project in your Matlab directory. <br/>
Currently, the toolbox is built for the following architectures<br/>
* win64 
* maci64 
* glnxa64 

You can build the source files as a library with cmake.
For an out-of-place build, run the following from the project directory<br/>
`mkdir build; cd build` <br/>
`cmake ..` <br/>
`make install` <br/>