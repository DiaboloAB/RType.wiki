<div style="text-align:center">
  <img src="https://shmups.wiki/images/thumb/6/64/R-Type_Logo.png/500px-R-Type_Logo.png" width="400" alt="logo"/>
</div>

# Specifications
# Summary
- [Introduction](#introduction)
- [Communication Protocol](#communication-protocol)
- [Network library](#network-library)
- [Architecture](#architecture)

# Introduction

The **Dimension** library is a UDP network library developed by [mlargeot](https://github.com/mlargeot) and [MaxenceLgt](https://github.com/MaxenceLgt). Initially designed for the RType project, this library is built to be generic and modular, allowing it to integrate network communication with a game engine as an external component.

Dimension operates using packet transfers, with packets that can be created and modified as needed. The library also provides a default list of packets to streamline development. Additionally, it supports Room management, enabling multiple game instances (multi-instance) within the same game environment. It provides essential features for server-client communication, including:

- Establishing and managing server-client connections
- Transferring data across the network.

# Communication Protocol

In multiplayer gaming and other real-time applications, network communication must be both fast and efficient to maintain a smooth and responsive user experience. Choosing UDP as the communication protocol offers clear advantages by minimizing latency and reducing overhead from built-in reliability management. Originally developed for a specific project, this network library was designed to be independent, making it suitable for integration into various real-time game engines.

### Why UDP is Ideal for Real-Time Network Communication

1. **Minimal Latency and Enhanced Responsiveness**: UDP enables data transmission without enforcing strict ordering or delivery verification, which avoids delays caused by retransmissions, common in TCP. This delay-free exchange is essential in real-time applications, where even slight lag can impact user experience and gameplay responsiveness.

2. **Simplicity and Flexibility**: By not handling guaranteed delivery or ordering as TCP does, UDP simplifies data flow management, enabling higher data throughput, which is especially valuable in data-heavy environments like gaming.

### Addressing UDP Limitations with Optional Acknowledgments

While UDP doesn’t provide built-in delivery guarantees, applications that require reliability for critical data can implement an optional acknowledgment system. This approach would add packet identifiers and confirmation responses to track essential data delivery without compromising overall performance. Adding this functionality can offer:

- **Selective Reliability**: By targeting only critical packets for acknowledgment, this mechanism would limit retransmissions to essential data, maintaining the continuity of important information while keeping communication lightweight.

- **Flexible Implementation**: This acknowledgment system can be enabled or adjusted based on the specific needs of the game engine or application, allowing adaptability according to tolerance for data loss.

### Conclusion

By using UDP as the core protocol, this network library maximizes the speed of data exchanges in real-time applications while offering the potential for targeted reliability mechanisms, such as acknowledgments, to offset UDP’s limitations. This combination makes the library ideal for scenarios where performance is paramount while providing the flexibility to meet the unique needs of real-time gaming and other applications.

# Network library

In our library, network communication between the server and client is a crucial aspect that must be both optimized and robust. One of the primary constraints is the requirement to use UDP communication between the server and client, as the library aims to integrate into the RType project. After researching potential C++ network libraries that support UDP, we initially considered **RakNet**, a cross-platform C++ library that provides TCP-like reliability features. However, due to project requirements and after discussions with the educational team, we decided to use **Asio** for this library (see [Asio documentation](https://think-async.com/Asio/asio-1.30.2/doc/)).

### Choice of Asio Library

**Asio** was selected for the following reasons:

1. **Project Requirements**: While the RType requires the use of UDP, we are aware of scenarios where TCP might be practical, and Asio offers flexibility to implement both protocols. It’s important to note that implementing TCP may require thorough justification, so it will only be used if absolutely necessary.
2. **Cross-Platform Compatibility**: Like RakNet, Asio is cross-platform, supporting Windows, macOS, and Linux, which aligns with our project's goal of being cross-platform.
3. **Lightweight and Efficient**: Compared to other libraries like Boost.Asio, Asio provides the same core functionality in a more lightweight form, without the additional dependencies that can sometimes lead to performance overhead. Asio can fulfill our network requirements with reduced bloat, making it ideal for performance-sensitive applications such as real-time games.

### Comparative Analysis: Asio vs. Boost.Asio

#### Similarities
- **Core Functionality**: Both libraries offer a robust foundation for asynchronous networking, with support for TCP and UDP protocols.
- **Scalability and Flexibility**: Both are designed with scalability in mind, making them suitable for applications that need to handle many concurrent connections, such as multiplayer games.

#### Differences
- **Dependencies**: Boost.Asio is a part of the larger Boost library, which requires incorporating a larger set of dependencies into the project. Asio, on the other hand, is available as a standalone library, making it a lighter option and better suited for projects where minimizing dependencies is a priority.
- **Overhead**: Boost.Asio can introduce additional overhead due to its integration with the broader Boost ecosystem. In contrast, Asio provides the core networking functionality we need with less overhead, which is ideal for real-time applications where performance is critical.

### Conclusion on Asio vs. Boost.Asio
While Boost.Asio is feature-rich, Asio provides the exact functionality needed for this project without the additional weight of the entire Boost library. Asio’s leaner structure allows us to focus on optimizing our network code for the specific needs of a multiplayer gaming environment, particularly when UDP is mandated.

### Conclusion
In summary, Asio was chosen for its lightweight design, support for both UDP and TCP, and ability to meet our project's cross-platform requirements. We will proceed with UDP as the primary protocol, carefully evaluating and justifying any potential inclusion of TCP based on specific project needs.

# Architecture

```mermaid
---
title: Network Management
---
flowchart TD
    A[Client / Server] -->|Create Packet| C[APacket]
    A --> |Get endpoint| B[Endpoint]
    B --> D[serialize & SendNewData]
    D --> |Insert if packet needs validation| F(Validation Queue)
    C --> D
    D --> |Packet Transmission| E[ReceiveData]
    E --> |Deserialize & insert| G(ReceiveQueue)
    G --> |Get & pop| H[NetworkSystem]
    H --> PacketValidationHandler
    PacketValidationHandler --> |Erase validated packet| F
    H --> |Update game depending on packet| Handlers["CreateEntityHandler\nDestroyEntityHandler\nUpdateEntityHandler\nMoveEntityHandler\nPingHandler\nHiServerHandler\nHiClientHandler"]
    H --> |Server only| ClientEventHandler
    ClientEventHandler --> |Manage Client Event| NetworkEventHandler
    NetworkEventHandler --> Events["MoveUpEvent\nMoveDownEvent\nMoveRightEvent\nMoveLeftEvent\nStopMoveUpEvent\n..."]
    C --> Packets["CreateEntityPacket\nDestroyEntityPacket\nMoveEntityPacket\n..."]
    
    %% Project Structure
    subgraph Project_Structure
        direction TB
        dimension["dimension"] 
        dimension --> cmake[CMakeLists.txt]
        dimension --> src[src]
        src --> dimension_src["dimension"]
        dimension_src --> IdFactory["IdFactory.cpp\nIdFactory.hpp"]
        dimension_src --> Logger["Logger.hpp"]
        dimension_src --> endpoint["endpoint"]
        endpoint --> AEndpoint["AEndpoint.cpp\nAEndpoint.hpp"]
        endpoint --> IEndpoint["IEndpoint.hpp"]
        endpoint --> ResendTimer["ResendTimer.hpp"]
        endpoint --> client["client"]
        client --> Client["Client.cpp\nClient.hpp"]
        endpoint --> room["room"]
        room --> Room["Room.cpp\nRoom.hpp"]
        endpoint --> server["server"]
        server --> AServer["AServer.cpp\nAServer.hpp"]
        dimension_src --> packet["packet"]
        packet --> APacket["APacket.cpp\nAPacket.hpp"]
        packet --> PacketFactory["PacketFactory.cpp\nPacketFactory.hpp"]
        packet --> PacketManager["PacketManager.cpp\nPacketManager.hpp"]
        packet --> basics["basics"]
        basics --> AdiosServer["AdiosServer.cpp\nAdiosServer.hpp"]
        basics --> ClientEvent["ClientEvent.cpp\nClientEvent.hpp"]
        basics --> ClientEventType["ClientEventType.hpp"]
        basics --> CreateEntity["CreateEntity.cpp\nCreateEntity.hpp"]
        basics --> DestroyEntity["DestroyEntity.cpp\nDestroyEntity.hpp"]
        basics --> HiClient["HiClient.cpp\nHiClient.hpp"]
        basics --> HiServer["HiServer.cpp\nHiServer.hpp"]
        basics --> MoveEntity["MoveEntity.cpp\nMoveEntity.hpp"]
        basics --> PacketValidation["PacketValidation.cpp\nPacketValidation.hpp"]
        basics --> Ping["Ping.cpp\nPing.hpp"]
        basics --> UpdateEntity["UpdateEntity.cpp\nUpdateEntity.hpp"]
```

---

Previous page: [Dimension Documentation](https://github.com/DiaboloAB/RType/wiki/%5BNetwork%5D-Dimension-Documentation)<br>
Next page: [Protocol](https://github.com/DiaboloAB/RType/wiki/%5BNetwork%5D-Protocol)