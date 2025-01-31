# Install Guide for Windows

## Prerequisites

* Visual Studio C++ 2022
    * Make sure to install "Desktop development with C++"
* vcpkg [https://vcpkg.io/en/](https://vcpkg.io/en/)
    * In command prompt, `cd` into a directory where you'd like to install vcpkg
    * Run: `git clone https://github.com/microsoft/vcpkg.git`
    * Run: `cd vcpkg` and then `.\bootstrap-vcpkg.bat`
    * Add the `vcpkg` directory to `PATH` and `VCPKG_ROOT` environment variables
* Visual Studio Code, with the C/C++ extension

## Install Dependencies

* Run: `vcpkg install fmt:x64-windows`
* Run: `vcpkg install lua:x64-windows`
* Run: `vcpkg install glew:x64-windows`
* Run: `vcpkg install sdl2:x64-windows`
* Run: `vcpkg install assimp:x64-windows`
* Run: `vcpkg install bullet3:x64-windows`
* Run: `vcpkg install glm:x64-windows`
* Run: `vcpkg install zlib:x64-windows`
* Run: `vcpkg install cpr:x64-windows`
* Run: `vcpkg install cgal:x64-windows`
* Run: `vcpkg install boost:x64-windows`
* Run: `vcpkg install nlohmann-json:x64-windows`
* Run: `vcpkg install cxxopts:x64-windows`

## Clone Repository

1. Run: `git clone https://github.com/TAU-CGL/uav-fdml.git` and then `cd uav-fdml`
2. Run: `git submodule init`
3. Run: `git submodule update --init --recursive --remote`

## Compile

We suggest using the VS Code C/C++ plugin since it is an easy(ish) workflow.

1. Open the repository in Visual Studio Code
2. Make sure to use `amd64` build tools (and not any variation of `x86`)
3. On the status bar: Change the build type to `Release`
4. On the status bar: Press the `build` button
5. TEMP HOTFIX: Copy all files from `third-party/LightEngine3/bin/Release` to `bin/Release`
6. Run: `.\bin\pkg-resources resources .\bin\Release`

## Running

See [Running the Visualization](https://github.com/TAU-CGL/uav-fdml/wiki/Running-the-Visualization) wiki page.