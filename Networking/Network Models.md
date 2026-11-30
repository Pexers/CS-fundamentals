<h1 align='center'>Network Models</h1>

Copyright &copy; 2025, [Pexers](https://github.com/Pexers)

> [!NOTE]
> Work in progress.

Network models describe how communication between systems is split into layers, each with its own responsibilities and protocols.

## OSI Model

The **Open Systems Interconnection (OSI) model** is a conceptual framework that describes how data travels across a network by splitting communication into seven abstraction layers. Each layer serves the layer above it and is served by the layer below it, which makes it easier to design, troubleshoot and reason about network protocols independently.

### The Seven Layers

| #   | Layer        | Responsibility                                                                 | Data unit (PDU) | Examples                     |
| :-: | ------------ | ------------------------------------------------------------------------------ | --------------- | ---------------------------- |
| 7   | Application  | Network services consumed directly by end-user applications.                   | Data            | HTTP, DNS, SMTP, SSH, FTP    |
| 6   | Presentation | Translation, encoding, compression and encryption of data.                     | Data            | TLS/SSL, JPEG, ASCII, UTF-8  |
| 5   | Session      | Opening, maintaining and closing sessions between applications.                | Data            | RPC, NetBIOS, SOCKS          |
| 4   | Transport    | End-to-end delivery, segmentation, flow control and error recovery.            | Segment/Datagram | TCP, UDP                     |
| 3   | Network      | Logical addressing and routing of packets between different networks.          | Packet          | IP, ICMP, routers            |
| 2   | Data Link    | Node-to-node delivery within the same network using physical (MAC) addresses.  | Frame           | Ethernet, Wi-Fi, ARP, switches, VLANs |
| 1   | Physical     | Transmission of raw bits over a physical medium.                               | Bit             | Cables, fiber, radio, hubs   |

## TCP/IP Model

The OSI model is mostly used as a reference. The protocols that power the Internet follow the simpler **TCP/IP model**, which groups the OSI layers into four:

| TCP/IP layer      | OSI layers                          |
| ----------------- | ----------------------------------- |
| Application       | Application, Presentation, Session  |
| Transport         | Transport                           |
| Internet          | Network                             |
| Network Access    | Data Link, Physical                 |

> [!TIP]
> For how the most common protocols of these layers work (TCP, UDP and HTTP), see [Network Protocols](./Network%20Protocols.md).
