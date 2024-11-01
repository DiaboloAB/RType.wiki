<div style="text-align:center">
  <img src="https://shmups.wiki/images/thumb/6/64/R-Type_Logo.png/500px-R-Type_Logo.png" width="400" alt="logo"/>
</div>

**In this section, you'll have every information about Network in the project.**

# Summary
  - [Network Specifications](#network-specifications)
     - [Network library choice](#network-library-choice)
     - [Network architecture](#network-architecture)
  - [Protocol](#protocol)
     - [Connection between Server and client](#connection-between-server-and-client)
     - [Inside the game](#inside-the-game)


# Network Specifications
## Network library choice

### Introduction

In our project, network communication between the server and client is a crucial aspect that must be optimized and robust. One of the primary constraints is the requirement to use UDP communication between the server and client. After researching potential network libraries for C++ that support UDP, we initially considered **RakNet**, a cross-platform C++ library that provides TCP-like reliability features. However, due to project requirements, and after discussions with the educational team, we have decided to use **Asio** for this project (see [Asio documentation](https://think-async.com/Asio/asio-1.30.2/doc/)).

### Why Use UDP?

UDP (User Datagram Protocol) is commonly used in game development for sending data to multiple clients more quickly than TCP. In certain cases, the potential for data loss is preferred over the delays caused by retransmission, which is crucial for maintaining real-time responsiveness. While UDP does not inherently guarantee reliable delivery, this protocol provides significant performance benefits that are highly desirable in the context of fast-paced, real-time gaming environments.

### Choice of Asio Library

**Asio** was selected for the following reasons:

1. **Project Requirements**: While the project requires the use of UDP, we are aware of scenarios where TCP might be practical, and Asio offers flexibility to implement both protocols. It’s important to note that implementing TCP may require thorough justification, so it will only be used if absolutely necessary.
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

## Network architecture

> **Note** : To see the global project architecture, click [here](https://drive.google.com/file/d/1Y_aq5phRnMzslVb5zKpemQD_VAKFRckF/view)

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
    D --> |Packet Transmition|E[ReceiveData]
    E --> |Deserialize & insert| G(ReceiveQueue)
    G --> |Get & pop| H[NetworkSystem]
    H --> PacketValidationHandler
    PacketValidationHandler --> |Erase validated packet|F
    H --> |Update game depending on packet|Handlers["CreateEntityHandler
        DestroyEntityHandler
        UpdateEntityHandler
        MoveEntityHandler
        PingHandler
        HiServerHandler
        HiClientHandler"]
    H --> |Server only|ClientEventHandler
    ClientEventHandler --> |Manage Client Event|NetworkEventHandler
    NetworkEventHandler --> Events["MoveUpEvent
                                    MoveDownEvent
                                    MoveRightEvent
                                    MoveLeftEvent
                                    StopMoveUpEvent
                                    ..."]
    C --> Packets["CreateEntityPacket
                   DestroyEntityPacker
                   MoveEntityPacket
                   ..."]
```
# Protocol

> **Note** : Our network protocol works via UDP with a Packet system. Its overall operation and all packets are described in [RFC-53952](https://github.com/DiaboloAB/RType/blob/main/docs/rfc-53952.txt).

## 

## Connection between Server and client

Here is an example connection sequence.<br>

![image](https://github.com/user-attachments/assets/9ad4050e-9b9c-4901-820b-86c826f4ce82)

As soon as the client knows the server's host and port, it sends a connection attempt packet (HiServer) to the server. Once the server receives this packet, it registers the client and sends a confirmation packet (HiClient) in return. If this packet is not received, the client retries the connection (a timeout feature will be added later in the project development).<br>
Since the protocol is UDP only, packet loss is possible, so the server must ensure that the client has received the connection packet. To do this, acknowledgment packets (PacketValidation) are implemented. The server only finalizes the connection once the HiClient packet acknowledgment is received.

## Inside the game

Here is an example communication sequence:
![Start Game - Client - Server - Room](https://github.com/user-attachments/assets/526d87d1-eea2-4e8a-993b-0e1545d10c26)

In this example, both client1 and client2 join the same room. When one of the clients initiates a request to start the game, it sends a ClientEvent to the server. In response, the server sends an UpdatePacket to each client in the room, redirecting their endpoints to the room's endpoint. This redirection enables direct communication between the room and its clients, which offloads the main server's queue, reduces potential bottlenecks, and improves the distribution and efficiency of communications across the system.

> **Note**: All in-game content on the client side is managed by events sent to the server, allowing for custom events to be added for additional content.

At the start of the game, the server sends packets to create various entities (players, monsters, bullets, etc.) to the clients (CreateEntity) so that each client can display the game content.

Once the game is set up for all clients, the server triggers the events it receives (e.g., player movement in this example) and performs the necessary actions (sending a MoveEntity packet to update the player's position on all clients).