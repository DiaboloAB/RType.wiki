<div style="text-align:center">
  <img src="https://shmups.wiki/images/thumb/6/64/R-Type_Logo.png/500px-R-Type_Logo.png" width="400" alt="logo"/>
</div>

# Protocol
## Summary
- [Introduction](#introduction)
- [Packet Choices](#packet-choices)
- [Security](#security)
- [Communication Examples](#communication-examples)

---

## Introduction

The Dimension library includes its own RFC protocol (based on UDP) for packet-based communication between server/rooms and clients. It serves as a flexible foundation while excluding all specific game-related features. For full details, see the [RFC documentation (rfc-53952.txt)](https://github.com/DiaboloAB/RType/blob/main/docs/rfc-53952.txt).

> **Note:** Each packet mentioned here is documented in detail in the RFC. Be sure to review it for further clarification.

## Packet Choices

To make the Dimension library as adaptable as possible, a set of default packets is provided to handle common cases found in various games. These packets are designed to cover essential events and actions, while still allowing developers to extend functionality as needed.

For example, the **ClientEvent** packet can be used for a wide range of user-triggered events, such as key presses or game start actions. It includes a description field that allows for custom event types, giving developers flexibility to define their own behaviors without needing to modify the core library.

Other general-purpose packets, such as **CreateEntity**, **MoveEntity**, and **DestroyEntity**, support fundamental game operations. However, developers are encouraged to create additional packet types tailored to their specific game mechanics if necessary. This flexibility enables the Dimension library to integrate smoothly with different engines while maintaining a robust base of default functionalities.

## Security

As described in the RFC documentation, UDP inherently lacks acknowledgment for received packets, meaning packets can be lost or incomplete. To address this, Dimension includes an optional acknowledgment system for packets that require reliability.

Except for certain packets like **Ping** and **HiServer**—which are intended for status checking and do not need acknowledgment—most packets can include a **PacketValidation** mechanism. This acknowledgment ensures that important packets are confirmed received, helping reduce data loss in critical communications.

> **Note:** Acknowledgment packets do not require further validation.

This validation process is integrated into the Dimension library, so developers do not need to implement their own validation checks at the application level. This built-in feature allows the library to maintain network robustness without requiring additional work from the user.

## Communication Examples

The communication structure follows the patterns defined in the RFC documentation.

> Sequence diagrams and examples to follow.

---

Previous page: [Specifications](https://github.com/DiaboloAB/RType/wiki/%5BNetwork%5D-Dimension-specifications)  
Next page: [Feature Implementation](https://github.com/DiaboloAB/RType/wiki/%5BNetwork%5D-Feature-Implementation)