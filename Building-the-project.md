<div style="text-align:center">
  <img src="https://shmups.wiki/images/thumb/6/64/R-Type_Logo.png/500px-R-Type_Logo.png" width="400" alt="logo"/>
</div>

To install the project you have two options :

- clone the repository and build it from source
- download the installer

***

  - [Client & server launching](#client--server-launching)
     - [Client launching](#client-launching)
     - [Server launching](#server-launching)

## From source

For this project, you will need the following dependencies:

* conan to get 3rd party depencies
* cmake to build the project.
* gcc or clang to compile the project.

**Using the tools at your disposal**

```
git clone git@github.com:DiaboloAB/RType.git
cd RType
./tools.sh build ( or windows_build if on windows )
```

You can now access the client and server binaries in the /bin folder :

```
./bin/Rtype-server -p <port>
./bin/Rtype-client -p <port> -i <ip adress>
```

**If you want to do everything manually**

here's the list of dependencies you need to have if don't want to install conan :

* glm > cci.20230113
* asio > 1.30
* sfml > 2.6
* lua > 5.4
* nlohmann_json > 3.11

***

## The installer




# Client & server launching

First, see: [Build the project](https://github.com/DiaboloAB/RType/wiki/Building-the-project)<br>
To play a client need to connect to a server.

## Client Launching

For the game launch of a client, our approach is based on a classic game startup process. Similar to VALORANT, Overwatch, and Minecraft, no parameters are required—just an executable to run. The program will automatically retrieve the player’s IP and use the first available port on their machine. The only connection needed occurs in the menu, where the server’s host and port are requested for the player to connect.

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