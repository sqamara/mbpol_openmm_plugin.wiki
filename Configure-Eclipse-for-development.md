* First follow the instructions to build the plugin from the command line and make sure it works there
* Download the last version of `eclipse-cdt` (the C++ development environment) from the official eclipse website.
* Install OpenJDK 1.7 in `debian` if required by eclipse `openjdk-7-jre` and run `sudo update-alternatives --config java` to set the default version of the JVM
* If `eclipse` crashes, see http://stackoverflow.com/questions/24872995/why-does-my-eclipse-luna-4-4-crash-on-debian-wheezy-7-4-with-oracle-jdk8-64bit
* From the `build_mbpol` folder, run `cmake` to create the Eclipse project files `cmake -G"Eclipse CDT4 - Unix Makefiles" ../mbpol/`
* Import project files in Eclipse, with File->Import->General-> Existing Projects into Workspace, details: http://www.vtk.org/Wiki/Eclipse_CDT4_Generator
* In case you get import errors on standard C++ packages: Go to `Project > Properties > C/C++ General > Preprocessor Includes... > Providers`  and select "CDT GCC Built-in Compiler Settings". (http://stackoverflow.com/questions/10373788/c-unresolved-inclusion-iostream)

