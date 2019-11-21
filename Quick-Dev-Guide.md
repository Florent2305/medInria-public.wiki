# Minimum supported OS
 * Ubuntu 16 / 18
 * Fedora (v?)
 * Mac (v?)
 * Windows 10

# Pre-requisites

## On Linux

CMake should be >= CMake 3.3. You can check with cmake --version.

### On Deb based distributions (Debian, Ubuntu, Mint...)

```bash
sudo apt install git g++ cmake cmake-curses-gui cmake qt5-default libboost-all-dev
sudo apt install qtcreator
```

### On RPM based distributions (Fedora, Red-Hat, OpenSUSE...)

/!\ To update

```bash
yum install gcc gcc-g++ gcc-c++ git subversion cmake qt-devel libXt-devel boost-devel qtwebkit-devel
```

## On Mac

/!\ To update

In a terminal: 
 * `xcode-select --install`
 * As on `https://brew.sh/`: `/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"`

Then:

``` bash
brew update
brew install cmake
brew install cartr/qt4/qt
brew install python
brew install boost --with-python
brew install swig
```

## On Windows

[See en_win_Development-environement-setup](https://github.com/Florent2305/medInria-public/wiki/en_win_Development-environement-setup)

# Compilation

## On Linux & Mac

``` bash
git clone https://github.com/medInria/medInria-public.git
cd medInria-public && mkdir build
cd build
ccmake .. 
#CMAKE_BUILD_TYPE_externals_pro = RelWithDebInfo
#CMAKE_BUILD_TYPE_medInria = RelWithDebInfo
#medInria_BUILD_TYPE = RelWithDebInfo
#If you want the external projects source and build in a directory in medInria-public, not at the root:
#EP_CHECKBOX_ON_TOP_LEVEL = Off 
make -j8 [package]
```

In QtCreator:
 * Open the CMakeLists, and choose the compilation directory
 * Projects -> medInria -> Exec environment -> add env variables found in `build/superbuild/medInria.sh`: MEDINRIA_PLUGINS_DIR and MEDINRIA_PLUGINS_DIR_LEGACY
 * Cmake and compilation

## On Windows

/!\ To update
```
cmake .. -G "Visual Studio 16 2019" -A Win32 #or "Visual Studio 14 2015", "Visual Studio 15 2017" without the "-A Win32" parameter
msbuild ALL_BUILD.vcxproj /nologo /verbosity:minimal /maxcpucount /p:Configuration=Release
```
Or graphically: use CMake software, choose your source and build paths, configure, choose your Visual Studio version, fill parameters if needed, generate. Then open ALL_BUILD.vcxproj through CMake or your file manager, choose ALL_BUILD, and generate.

# Run

## On Linux and Mac

``` bash
cd superbuild
./medInria.sh [--debug]
```
 * Or with QtCreator.
 * On Linux you can run the `medInria.sh` script in the package, in the `bin` directory. 
 * On Mac, you can install the DMG package and run the application. 

## On Windows

Through Visual Studio (v?), or installing the application.

# Add external projects

/!\ Add a way to add external plugins into medInria