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

One of the important challenge when it comes to develop network inside the ECS with Dimension library was: "Which packet to send & when".
<br>For example, with a player movement the most common way to send with an UDP protocol is to send a packet each cycle like this.


![image](https://github.com/user-attachments/assets/de6f4b23-57f6-4708-8508-820dcb2bb071)


In this example, we send a lot of packets so even if we lost one packet of movement 



---

Previous page: [Graphic](https://github.com/DiaboloAB/RType/wiki/%5BHoltzman-Engine%5D-Graphic)<br>
Next page: [Accessibility](https://github.com/DiaboloAB/RType/wiki/%5BHoltzman-Engine%5D-Accessibility)