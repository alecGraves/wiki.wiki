1. Install [mingw-w64](https://sourceforge.net/projects/mingw-w64/)
    1. Add mingw ```bin``` folder to PATH environment variable 
2. Install [cmake](https://cmake.org/)
    1. Add cmake ```bin``` folder to PATH environment variable (option during install)
3. Download a cmake project and run:
```bash
mkdir build
cd build
cmake .. -G "MinGW Makefiles"
mingw32-make
```