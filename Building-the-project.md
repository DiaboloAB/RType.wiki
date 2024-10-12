<div style="text-align:center">
  <img src="https://shmups.wiki/images/thumb/6/64/R-Type_Logo.png/500px-R-Type_Logo.png" width="400" alt="logo"/>
</div>

To install the project you have two options :

- clone the repository and build it from source
- download the installer

***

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



