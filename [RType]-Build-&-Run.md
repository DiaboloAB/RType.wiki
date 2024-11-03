<div style="text-align:center">
  <img src="https://shmups.wiki/images/thumb/6/64/R-Type_Logo.png/500px-R-Type_Logo.png" width="400" alt="logo"/>
</div>

**In this section, you’ll find all the information needed to install and launch the project.**

# Summary
  - [Installation](#installation)
     - [Prerequisite](#prerequisite)
         - [Install Conan](#install-conan)
         - [Install CMake](#install-cmake)
         - [Install GCC or Clang](#install-gcc-or-clang)
     - [Build From source](#build-from-source)
         - [Using the provided tools](#using-the-provided-tools)
         - [Manual dependency installation](#manual-dependency-installation)
     - [Using the installer](#build-using-the-installer)
  - [Client & server launching](#client--server-launching)
     - [Client launching](#client-launching)
     - [Server launching](#server-launching)

# Installation

## Prerequisite

To compile this project, you’ll need the following dependencies:
- **Conan** for third-party dependencies.
- **CMake** to build the project.
- **GCC** or **Clang** to compile the project.

### Install Conan

> **Note**: If you encounter any issue, see the official [Conan installation guide](https://docs.conan.io/2/installation.html).

#### Windows
To install Conan on Windows, follow these steps:
1. Download the Conan installer from [Conan's official website](https://docs.conan.io/2/installation.html#install-with-the-installer).
2. Follow the installer instructions to complete the installation.

#### Linux
To install Conan on Linux, you can use pip:
```bash
pip install conan
```

### Install CMake

#### Windows
1. Download the CMake installer from [CMake’s official website](https://cmake.org/download/).
2. Run the installer and follow the instructions.

#### Linux
Install CMake via your package manager:
```bash
sudo apt update
sudo apt install cmake
```

### Install GCC or Clang

#### Windows
For Windows, you can install GCC via **MinGW** or install Clang directly:
1. Download MinGW from [MinGW’s official website](http://www.mingw.org/).
2. Follow the installation instructions, and ensure you add MinGW to your PATH.

#### Linux
On most Linux distributions, you can install GCC or Clang using the package manager:
```bash
# For GCC
sudo apt install gcc

# For Clang
sudo apt install clang
```
# Building the Project

## Prerequisites

- **CMake** (3.10+)
- **Conan** (1.36+)

## Building on Linux

1. Open a terminal and navigate to your project directory.
```bash
cd path\to\your\project
```
2. Create a build directory:
```bash
mkdir build && cd build
```
3. Install dependencies:
```bash
conan install .. --output-folder=build/conan --build=missing
```
4. Configure with CMake:
```bash
cmake .. -DCMAKE_TOOLCHAIN_FILE=conan/conan_toolchain.cmake -DCMAKE_BUILD_TYPE=Release
```
5. Build the project:
```bash
cmake --build .
```


## Building on Windows

1. Open a terminal and navigate to your project directory.
```cmd
cd path\to\your\project
```
2. Create a build directory:
```cmd
mkdir build && cd build
```
3. Install dependencies:
```cmd
conan install .. --output-folder=build\conan --build=missing
```
4. Configure with CMake:
```cmd
cmake .. -DCMAKE_TOOLCHAIN_FILE=conan\conan_toolchain.cmake -DCMAKE_BUILD_TYPE=Release
```
5. Build the project
```cmd
cmake --build . --config Release
```

## Customization

To build with SDL, use:
```bash
conan install .. -o graphics=SDL --output-folder=build/conan --build=missing
```

### Manual dependency installation

If you prefer not to use Conan, make sure you have the following dependency versions:
- **glm** > cci.20230113
- **asio** > 1.30
- **sfml** > 2.6
- **lua** > 5.4
- **nlohmann_json** > 3.11

## Build using the installer

> **Note**: Download the installer from [this link](https://github.com/DiaboloAB/RType/releases) and follow the instructions for a quick installation.

***

# Client & server launching

First, see: [Build the project](https://github.com/DiaboloAB/RType/wiki/Building-the-project).  
To play, a client needs to connect to a server.

## Client Launching

For the game launch of a client, our approach is based on a classic game startup process. Similar to **VALORANT**, **Overwatch**, and **Minecraft**, no parameters are required—just an executable to run. The program will automatically retrieve the player’s IP and use the first available port on their machine. The only connection needed occurs in the menu, where the server’s host and port are requested for the player to connect.

### Linux

```bash
./r-type_client
```

### Windows

```powershell
.\r-type_client.exe
```

### Optional: Specifying Host and Port

If you would like to specify the necessary fields for launching your game on the client side, a debug mode is available that allows you to choose your host and port.

**Linux**

```bash
./r-type_client --debug [HOST] [PORT]

# Example
./r-type_client --debug 127.0.0.1 4242
```

**Windows**

```powershell
.\r-type_client.exe --debug [HOST] [PORT]

# Example
.\r-type_client.exe --debug 127.0.0.1 4242
```

## Server Launching

The server can be launched without specifying any arguments, similar to the client.  
> **Warning**: By default, the server will use `127.0.0.1` as the host and `8581` as the port, making it accessible only on a local machine.

### Linux

```bash
./r-type_server
```

### Windows

```powershell
.\r-type_server.exe
```

### Optional: Specifying Host and Port

If you want to run your server with a specific host and port, use the following command:

**Linux**

```bash
./r-type_server -p [PORT] -H [HOST]

# Example
./r-type_server -p 4242 -H 127.0.0.2
```

**Windows**

```powershell
.\r-type_server -p [PORT] -H [HOST]

# Example
.\r-type_server -p 4242 -H 127.0.0.2
```


## If you want to build on windows

you may need to change the executions policy of scripts on your machine.  
To do that you need to launch a powershell as an administrator and run this command:  
```bash
Set-ExecutionPolicy -ExecutionPolicy bypass
```

another important prerequiste is having visual studio 2022 installed with the cpp package:  
[visual studio dl link](https://visualstudio.microsoft.com/fr/)

then run these commands:  
```
    conan profile detect --force
    conan install . --output-folder=build/conan --build=missing -c "tools.system.package_manager:mode=install" -c "tools.system.package_manager:sudo=true"
    cd build
    cmake .. -G "Visual Studio 17 2022" -DCMAKE_TOOLCHAIN_FILE="conan/conan_toolchain.cmake"
    cmake --build . --config Release
```
after that move the binary from /Release to the root of the project and have fun!

---

Previous page: [RType Documentation](https://github.com/DiaboloAB/RType/wiki/%5BRType%5D-RType-Documentation)<br>
Next page: [How to play](https://github.com/DiaboloAB/RType/wiki/%5BRType%5D-How-to-play) 