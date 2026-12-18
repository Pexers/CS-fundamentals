<h1 align='center'>Network Models</h1>

Copyright &copy; 2025, [Pexers](https://github.com/Pexers)

Network models describe how communication between systems is split into layers, each with its own responsibilities and protocols.

## OSI Model

The **Open Systems Interconnection (OSI) model** is a conceptual framework that splits network communication into seven layers. Each layer serves the layer above it and is served by the layer below it. This makes it easier to design, troubleshoot and reason about each protocol on its own.

### The Seven Layers

| #   | Layer        | Responsibility                                                                 | Data unit (PDU)  | Examples                              |
| :-: | ------------ | ------------------------------------------------------------------------------ | ---------------- | ------------------------------------- |
| 7   | Application  | Network services used directly by end-user applications.                       | Data             | HTTP, DNS, SMTP, SSH, FTP             |
| 6   | Presentation | Translation, encoding, compression and encryption of data.                     | Data             | TLS/SSL, JPEG, ASCII, UTF-8           |
| 5   | Session      | Opening, maintaining and closing sessions between applications.                | Data             | RPC, NetBIOS, SOCKS                   |
| 4   | Transport    | End-to-end delivery, segmentation, flow control and error recovery.            | Segment/Datagram | TCP, UDP                              |
| 3   | Network      | Logical (IP) addressing and routing of packets between networks.               | Packet           | IP, ICMP, routers                     |
| 2   | Data Link    | Node-to-node delivery within the same network using physical (MAC) addresses.  | Frame            | Ethernet, Wi-Fi, ARP, switches, VLANs |
| 1   | Physical     | Transmission of raw bits over a physical medium.                               | Bit              | Cables, fiber, radio, hubs            |

## TCP/IP Model

The OSI model is mostly used as a reference. The Internet's protocols follow the simpler **TCP/IP model**, which groups the OSI layers into four:

| TCP/IP layer      | OSI layers                          |
| ----------------- | ----------------------------------- |
| Application       | Application, Presentation, Session  |
| Transport         | Transport                           |
| Internet          | Network                             |
| Network Access    | Data Link, Physical                 |

## Encapsulation

When a device sends data, each layer wraps the data from the layer above with its own header, which holds the information that layer needs. The receiver removes the headers in reverse order, from the bottom layer up. For example, an HTTP request is sent as:

```text
Ethernet frame: [ MAC addresses | IP packet: [ IP addresses | TCP segment: [ ports | HTTP request ] ] ]
```

> [!TIP]
> For how the most common protocols of these layers work, see [Network Protocols](./Network%20Protocols.md) and [IP Addressing](./IP%20Addressing.md).
