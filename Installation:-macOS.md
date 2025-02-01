# Install Guide for macOS

## Prerequisites

* Xcode (or C++ build tools)
* homebrew [https://brew.sh/](https://brew.sh/)
* CMake
* Visual Studio Code, with the C/C++ extension

## Install Dependencies

* Run: `brew install fmt`
* Run: `brew install lua`
* Run: `brew install glew`
* Run: `brew install sdl2`
* Run: `brew install assimp`
* Run: `brew install bullet3`
* Run: `brew install glm`
* Run: `brew install zlib`
* Run: `brew install cpr`
* Run: `brew install cgal`
* Run: `brew install boost`
* Run: `brew install nlohmann-json`
* Run: `brew install cxxopts`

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
5. Run: `./scripts/pkg-resources.zsh`

## Running

See [Running the Visualization](https://github.com/TAU-CGL/uav-fdml/wiki/Running-the-Visualization) wiki page.