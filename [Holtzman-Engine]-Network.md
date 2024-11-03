<div style="text-align:center">
  <img src="https://shmups.wiki/images/thumb/6/64/R-Type_Logo.png/500px-R-Type_Logo.png" width="400" alt="logo"/>
</div>

# Network into Holtzman Engine
# Summary
- [Introduction](#introduction)
- [ECS Integration](#ecs-integration)
- [Packet Frequency](#packet-frequency)
- [Latency Management](#latency-management)
- [Features Implementation](#features-implementation)


# Introduction

This section details the role of the network within the engine, covering its integration with the ECS (Entity-Component-System) as well as the choices made to manage communication and data processing. It also explains how network features are integrated into the engine through scripts, systems, and components.

# ECS Integration
```c++
struct NetworkRoom
{
    std::shared_ptr<dimension::Room> room = nullptr;
    dimension::PacketFactory factory;
    dimension::IdFactory idFactory;

    NetworkRoom() {}
    static constexpr const char* name = "NetworkRoom";
};
```

```c++
class ComServer : public RType::ICppScript
{
   public:
    void update(mobs::Registry &registry, GameContext &gameContext) override
    {
        ...
    }
    static constexpr const char *name = "ComServer";

   private:
};
```
```c++
class RoomSystem : public ISystem
{
   public:
    RoomSystem() {}
    ~RoomSystem() {}

    void load(mobs::Registry &registry, GameContext &gameContext) override
    {
        if (_loadedOnce)
            return;
        try
        {
            std::map<std::string, std::string> args = gameContext._args;
            if (args.find("host") != args.end() && args.find("port") != args.end() &&
                args.find("code") != args.end())
            {
                mobs::Entity entity = gameContext._sceneManager.instantiate("room", gameContext);
                auto &room = registry.get<NetworkRoom>(entity);
                room.room = std::make_shared<dimension::Room>(
                    std::make_shared<dimension::PacketFactory>(), args.at("host"),
                    static_cast<unsigned int>(std::stoul(args.at("port"))), args.at("code"));
            }
            _loadedOnce = true;
        }
        catch (std::exception &e)
        {
            ERR_LOG("RoomSystem", std::string("Something went wrong roomSystem {") + e.what() + "}");
        }
    }

   private:
    bool _loadedOnce = false;
};
```

# Packet Frequency
## Challenge

One of the main challenges in developing the ECS network with the Dimension library was determining **which packets to send and when**.<br>
For example, in a basic UDP protocol, player movement might be handled by sending a packet every cycle, as shown below:

![Movement Packets](https://github.com/user-attachments/assets/de6f4b23-57f6-4708-8508-820dcb2bb071)

In this example, many packets are sent to ensure that if one is lost, the next packet will correct the movement issue.<br>
However, in our development process, we aimed to **minimize the number of packets sent** to better handle a larger number of clients efficiently. 

## Strategies

During development, we implemented two main strategies to minimize packet transmissions:

1. **Sending a single packet per action**

For example, in player movement, the client first sends an event packet to the server to request starting the movement. The client only begins displaying the movement on its side once it receives an acknowledgment (ACK) with an Update packet from the server, confirming that the action is also being performed on the server. When the player stops moving, the client sends another event packet to stop the movement on the server’s side. The server then processes the stop event and calculates any necessary corrections to "rollback" the client’s position if needed. This approach emphasizes the importance of ACKs for all packets except for pings, ensuring synchronized actions between client and server.

Here is an illustration based on movement example:
![image](https://github.com/user-attachments/assets/a1d218da-0342-4850-9994-bb32239c127f)


2. **Establishing a minimum delay between pings**  

To avoid unnecessary network traffic, we set a delay of 50ms between each ping call, ensuring a balance between connection stability checks and network efficiency. 

Together, these optimizations help ensure reliable gameplay with minimal packet usage, supporting efficient scaling for multiple clients.

# Latency management
Latency within the game engine is managed carefully to maintain consistency in packet transmission and reception. All packets are accepted as long as the sender's latency is under 600 milliseconds. Clients are regularly updated on the average latency for packet transmission to and from the room.

To determine this average latency, the system uses a **bidirectional ping calculation**:

1. A ping packet is sent with both a creation timestamp and a reception timestamp.
2. When the server or client receives this packet, it checks if the reception timestamp is set to `0`. If it is, the receiving endpoint updates the timestamp and returns the packet to the sender.
3. When the packet is received back, the latency is calculated using the formula:  
   **Latency = Current Timestamp - Creation Timestamp**  

This approach has the advantage of relying solely on the originating clock, as system clocks can vary between different machines, providing a reliable measure of round-trip latency.

### Potential Improvements

An enhancement to this system could involve incorporating advanced time synchronization protocols, such as **Network Time Protocol (NTP)** or **Precision Time Protocol (PTP)**. These protocols could help align the server and client clocks more precisely, especially useful in high-stress network environments where accurate timing is essential. By reducing time discrepancies across systems, this approach would further improve the accuracy of latency measurements, leading to a more consistent and smooth gameplay experience.

### Sources to explore

- [How to deal with network Latency (by Unity)](https://unity.com/how-to/manage-network-latency)
- [Latency Management inside online games](https://www.youtube.com/live/aYX5TXMArTs?si=HwSVLIrmHCXZuJgz)

And more...

---

Previous page: [Graphic](https://github.com/DiaboloAB/RType/wiki/%5BHoltzman-Engine%5D-Graphic)<br>
Next page: [Accessibility](https://github.com/DiaboloAB/RType/wiki/%5BHoltzman-Engine%5D-Accessibility)