<div style="text-align:center">
  <img src="https://shmups.wiki/images/thumb/6/64/R-Type_Logo.png/500px-R-Type_Logo.png" width="400" alt="logo"/>
</div>

# Feature Implementation
# Summary
- [Introduction](#introduction)
- [Packet Creation](#packet-creation)

# Introduction

<div style="text-align:center">
  <img src="https://github.com/user-attachments/assets/6c8ee8eb-a57f-47ca-9ec9-9de66a9b8fc6" width="400" alt="logo"/>
</div>

Building on the packet choices discussed in the previous section, this page explains how to create new features like packets within the Dimension library. By defining custom packets for example, developers can introduce new game features and expand the library’s functionality to suit unique project requirements.

This guide covers the steps to implement and integrate features, maintaining compatibility with Dimension’s modular, game-agnostic structure.

# Packet Creation

> **Note:** All the steps explanations take place into RType directory. Feel free to move the Dimension library directory in your personal workspace.

### Create Packet File
In the directory `engine/libs/dimension/src/dimension/packet/basics`, you have to create your `.cpp`, `.hpp` packet file (Example: `HelloWorld.cpp` & `HelloWorld.hpp`)

### Packet file content

Each `.hpp` packet file contains at least this structure:

```cpp
#pragma once
#include "APacket.hpp"

namespace dimension
{
class HelloWorld : public dimension::APacket
{
   public:
    HelloWorld(uint8_t type);

    //Construct new object with serialized data by deserializing them.
    HelloWorld(std::vector<char> &buffer);
    ~HelloWorld();

   public:
    // Serialize class data to binary to make it sendable.
    std::vector<char> serializeData() const 
};
}  // namespace dimension
```

Each `.cpp` packet file contains at least this structure:

```cpp
#include "HelloWorld.hpp"

namespace dimension
{
HelloWorld::HellowWorld(uint8_t type) : APacket(type) { this->_packetDataSize = 0; }

HelloWorld::HelloWorld(std::vector<char> &buffer) : APacket(buffer) {}

HelloWorld::~HelloWorld(){};

std::vector<char> HelloWorld::serializeData() const
{
    std::vector<char> buffer;
    return buffer;
}
}  // namespace dimension
```

> **Note**: If you want to add custom data, take a look at more complex packets like **CreateEntity** to see how they're implemented.

### Register your packet

To complete the creation of your packet, you need to register it to the packet factory.<br>
To do it so, you have to include your packet into `engine/libs/dimension/src/dimension/packet/PacketFactory.hpp`:

```cpp
#pragma once

...
#include "HelloWorld.hpp"

namespace dimension
{
class PacketFactory
{
   ...
};
}  // namespace dimension
```

Then register your packet into `engine/libs/dimension/src/dimension/packet/PacketFactory.cpp`:
```cpp
#include "PacketFactory.hpp"

namespace dimension
{
PacketFactory::PacketFactory()
{
    ...
    this->_packetManager.registerPacket<HelloWorld>();
}

PacketFactory::~PacketFactory() {}
}  // namespace dimension
```

You can now use your packet into your project.

---

Previous page: [Specifications](https://github.com/DiaboloAB/RType/wiki/%5BNetwork%5D-Dimension-specifications)  
Next page: [[Engine] Holtzman Engine Documentation](https://github.com/DiaboloAB/RType/wiki/%5BHoltzman-Engine%5D-Holtzman-Engine-Documentation)