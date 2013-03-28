In order to ease medInria compilation, a super-build project based on CMake retrieves and compiles all the necessary dependencies as well as medInria.

To compile everything, you just need these steps:

* Install [Git](http://git-scm.com)
* Install [CMake](http://www.cmake.org)
* run the following commands:

```
git clone git@github.com:medInria/medinria-superproject.git
mkdir build
cd build
ccmake ../medinria-superproject/
```
Then in CMake you just configure (C) and generate (G), and finally:
```
make
```
and go for a coffee, it will compile for a while.