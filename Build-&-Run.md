<div style="text-align:center">
  <img src="https://shmups.wiki/images/thumb/6/64/R-Type_Logo.png/500px-R-Type_Logo.png" width="400" alt="logo"/>
</div>

**In this section, you’ll find all the information needed to install and launch the project.**

# Summary
  - [Installation](#installation)
     - [From source](#from-source)
     - [Using the installer](#using-the-installer)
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

> **Note** : If you encounter any issue, see [Conan installation](https://docs.conan.io/2/installation.html)

#### Windows
#### Linux
### Install CMake
#### Windows
#### Linux
### Install GCC or Clang
#### Windows
#### Linux

## Build From source

### Using the provided tools

```bash
git clone git@github.com:DiaboloAB/RType.git
cd RType
./tools.sh build  # or windows_build if you are on Windows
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


# Client & server launching

First, see: [Build the project](https://github.com/DiaboloAB/RType/wiki/Building-the-project)<br>
To play a client need to connect to a server.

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

The server can be launched without specifying any arguments when run as the client. <br>
> **Warning**: By default, the server will use 127.0.0.1 as the host and 8581 as the port, making it accessible only on a local machine.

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