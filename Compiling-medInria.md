In order to ease medInria compilation, a super-build project based on CMake retrieves and compiles all the necessary dependencies as well as medInria.

To compile everything, you just need these steps:

* Install [Git](http://git-scm.com)
* Install [CMake](http://www.cmake.org)
* Install [Qt5](https://www.qt.io)
* run the following commands:

```
git clone https://github.com/medInria/medInria-public.git
mkdir build
cd build
ccmake ../medInria-public
```
Then in CMake you just configure (C) and generate (G), and finally:
```
make
```
and go for a coffee, it will compile for a while.