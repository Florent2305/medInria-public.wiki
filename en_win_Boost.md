# Boost

## Description
Boost is collection of software libraies and headers for C++.
 
## Usage
Dans le cadre de medInria **`Boost`** apporte le support des _polynômes de Legendre_ pour les _harmonique sphérique_.<br/>
Sa mise en oeuvre est présente dans le plugin **`itkDataSHImage`**.

## Related pages
 * [Download](https://boostorg.jfrog.io/ui/native/main/release/1.76.0/source/boost_1_76_0.7z)
 * [Official website](https://www.boost.org/)

## Installation
### Process
Into a file explorer, right click on the boost archive. <br/>
_By example boost_1_70_0.7z_ <br/>

Click `Extract files ...`. <br/> <br/>
[[/img/devenv/windows/boost/Boost_1.PNG|alt="Extract Files, Context Menu "]] <br/> <br/> <br/> <br/> <br/>
Do the extraction preference in `C: \`. <br/> <br/>
[[/img/devenv/windows/boost/Boost_2.PNG|alt="Choose Location "]] <br/> <br/> <br/> <br/>
If possible, rename the extraction directory to `C: \ boost`. <br/> <br/>
[[/img/devenv/windows/boost/Boost_3.PNG|alt="Old name "]]
[[/img/devenv/windows/boost/Boost_4.PNG|alt="New name "]] <br/> <br/>

### Warning <br/>
If the final directory is not `C: \ boost \` CMake could not find the `boost` location by itself. <br/>
You will have to enter the CMake `Boost_INCLUDE_DIR` variable manually and you can ignore the `Boost_DIR` variable. <br/>

## Next installation
Next installation is Qt5.<br/>
**[Qt](en_win_Qt)**
 
