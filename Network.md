<div style="text-align:center">
  <img src="https://shmups.wiki/images/thumb/6/64/R-Type_Logo.png/500px-R-Type_Logo.png" width="400" alt="logo"/>
</div>

**In this section, you'll have every information about Network in the project.**

## Summary
  - [Network Specifications](#network-specifications)
     - [Network library choice](#network-library-choice)
     - [Communication between client & server](#communication-between-client--server)
  - [Client & server launching](#client--server-launching)
  - [Protocol](#protocol)

## Network Specifications
### Network library choice

#### Introduction

In our project, network communication between the server and client is a crucial aspect that must be optimized and robust. One of the primary constraints is the requirement to use UDP communication between the server and client. After researching potential network libraries for C++ that support UDP, we initially considered **RakNet**, a cross-platform C++ library that provides TCP-like reliability features. However, due to project requirements, and after discussions with the educational team, we have decided to use **Asio** for this project.

#### Why Use UDP?

UDP (User Datagram Protocol) is commonly used in game development for sending data to multiple clients more quickly than TCP. In certain cases, the potential for data loss is preferred over the delays caused by retransmission, which is crucial for maintaining real-time responsiveness. While UDP does not inherently guarantee reliable delivery, this protocol provides significant performance benefits that are highly desirable in the context of fast-paced, real-time gaming environments.

#### Choice of Asio Library

**Asio** was selected for the following reasons:

1. **Project Requirements**: While the project requires the use of UDP, we are aware of scenarios where TCP might be practical, and Asio offers flexibility to implement both protocols. It’s important to note that implementing TCP may require thorough justification, so it will only be used if absolutely necessary.
2. **Cross-Platform Compatibility**: Like RakNet, Asio is cross-platform, supporting Windows, macOS, and Linux, which aligns with our project's goal of being cross-platform.
3. **Lightweight and Efficient**: Compared to other libraries like Boost.Asio, Asio provides the same core functionality in a more lightweight form, without the additional dependencies that can sometimes lead to performance overhead. Asio can fulfill our network requirements with reduced bloat, making it ideal for performance-sensitive applications such as real-time games.

#### Comparative Analysis: Asio vs. Boost.Asio

##### Similarities
- **Core Functionality**: Both libraries offer a robust foundation for asynchronous networking, with support for TCP and UDP protocols.
- **Scalability and Flexibility**: Both are designed with scalability in mind, making them suitable for applications that need to handle many concurrent connections, such as multiplayer games.

##### Differences
- **Dependencies**: Boost.Asio is a part of the larger Boost library, which requires incorporating a larger set of dependencies into the project. Asio, on the other hand, is available as a standalone library, making it a lighter option and better suited for projects where minimizing dependencies is a priority.
- **Overhead**: Boost.Asio can introduce additional overhead due to its integration with the broader Boost ecosystem. In contrast, Asio provides the core networking functionality we need with less overhead, which is ideal for real-time applications where performance is critical.

#### Conclusion on Asio vs. Boost.Asio
While Boost.Asio is feature-rich, Asio provides the exact functionality needed for this project without the additional weight of the entire Boost library. Asio’s leaner structure allows us to focus on optimizing our network code for the specific needs of a multiplayer gaming environment, particularly when UDP is mandated.

### Considerations for TCP

Although our project mandates UDP, we recognize that there could be instances where TCP's reliable delivery could be advantageous, such as in cases of critical data transmission that must be guaranteed. While these cases are expected to be rare, we have chosen Asio for its support of both protocols, allowing for future adaptability should TCP use become justifiable.

In summary, Asio was chosen for its lightweight design, support for both UDP and TCP, and ability to meet our project's cross-platform requirements. We will proceed with UDP as the primary protocol, carefully evaluating and justifying any potential inclusion of TCP based on specific project needs.

### Communication between client & server
## Client & server launching
## Protocol
