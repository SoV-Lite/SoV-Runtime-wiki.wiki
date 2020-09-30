# Development

## Requirements
* [CMake](https://cmake.org/) latest version
* Latest graphics drivers
  - If you have hybrid graphics card installed please be sure that the core runs on the dedicated graphics card.
* [Visual Studio 2019 Community Eddition](https://visualstudio.microsoft.com/downloads/)

## Steps - CMake without library downloading
1. Open CMake
2. Configure source and destination folders
3. Select `Visual Studio` build tools
4. Press **Configure**
5. Set the variable `LIBS_DIR` to a folder containing the dependencies downloaded with the script
6. Press **Configure**
7. Enable all desired application modules
7. Press **Generate**
8. Open the Project

 * **WARNING! CMake ```build folder``` and ```LIBS_DIR``` should not contain spaces**

## Tested platforms:
  - Windows 10