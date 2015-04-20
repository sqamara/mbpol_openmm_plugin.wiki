* First follow the instructions to build the plugin from the command line and make sure it works there
* Download Eclipse Luna with CDT from the Eclipse website
* If `eclipse` crashes, see http://stackoverflow.com/questions/24872995/why-does-my-eclipse-luna-4-4-crash-on-debian-wheezy-7-4-with-oracle-jdk8-64bit
* From the `build_mbpol` folder, run `cmake` to create the Eclipse project files `cmake -G"Eclipse CDT4 - Unix Makefiles" ../mbpol/`
* Import project files in Eclipse, with New->Import Existing project, details: http://www.vtk.org/Wiki/Eclipse_CDT4_Generator
* Go to `Project > Properties > C/C++ General > Preprocessor Includes... > Providers`  and select "CDT GCC Built-in Compiler Settings". (http://stackoverflow.com/questions/10373788/c-unresolved-inclusion-iostream)

