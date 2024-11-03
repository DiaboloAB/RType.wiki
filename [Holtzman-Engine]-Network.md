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

## Solution

---

Previous page: [Graphic](https://github.com/DiaboloAB/RType/wiki/%5BHoltzman-Engine%5D-Graphic)<br>
Next page: [Accessibility](https://github.com/DiaboloAB/RType/wiki/%5BHoltzman-Engine%5D-Accessibility)