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

Latency within the game engine is handled in a unique way. To ensure consistency in received packets, all packets are accepted as long as the sender’s latency is below 600 milliseconds. Clients are aware of the average latency for packet transmission to the room and vice versa. To determine this average latency, a ping packet is sent with both a creation timestamp and a reception timestamp. When the packet is received, the server or client sets the reception timestamp to send it back if it is still set to 0, or calculates the endpoint latency using the following formula: current timestamp - creation timestamp. This method of latency calculation, known as bidirectional ping calculation, has the advantage of relying solely on the starting clock, as system clocks can vary between different machines.

An enhancement to this system could involve adopting advanced bidirectional time synchronization protocols, such as the Network Time Protocol (NTP) or Precision Time Protocol (PTP). These protocols could improve time alignment between the server and clients, making latency calculations even more accurate, especially in high-stress network environments. By minimizing time discrepancies across systems, these methods would ensure greater accuracy in latency measurements and enhance the overall consistency of gameplay.

---

Previous page: [Graphic](https://github.com/DiaboloAB/RType/wiki/%5BHoltzman-Engine%5D-Graphic)<br>
Next page: [Accessibility](https://github.com/DiaboloAB/RType/wiki/%5BHoltzman-Engine%5D-Accessibility)