# Pre-requisites

## On Linux

CMake should be >= CMake 3.3. You can check with cmake --version.

### On Deb based distributions (Debian, Ubuntu, Mint...)

```bash
sudo apt install git g++ cmake cmake-curses-gui cmake qt5-default libboost-all-dev 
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

# Run