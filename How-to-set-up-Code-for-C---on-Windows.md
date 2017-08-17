## How to Set Up Visual Studio Code for C++ (on windows)
1. Follow [the tutorial](https://code.visualstudio.com/docs/languages/cpp)
2. Download and install [CMake for Windows](https://cmake.org/download/)
3. Configure the tasks.json:
```json
{
    "version": "0.1.0",
    "command": "cmake .; make",
    "isShellCommand": true,
    "showOutput": "always"
}
```
Now you are set! You can use VSCode to compile things using CMake