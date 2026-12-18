<h1 align='center'>Network Protocols</h1>

Copyright &copy; 2026, [Pexers](https://github.com/Pexers)

A network protocol is a set of rules that defines how data is formatted, transmitted and received between devices. Each protocol operates at a specific layer of the [network models](./Network%20Models.md), and relies on the protocols of the layers below it.

## Network Layer

### ICMP

The **Internet Control Message Protocol (ICMP)** is a network layer protocol that devices use to report errors and diagnostic information, such as _destination unreachable_ or _time exceeded_. Unlike TCP and UDP, it has no ports.
- `ping` sends ICMP _Echo Request_ messages and waits for _Echo Reply_ messages, to check if a host is reachable and measure the round-trip time.
- `traceroute` sends packets with an increasing Time To Live (TTL), the maximum number of routers a packet can cross. Each router that drops a packet because its TTL ran out replies with an ICMP _Time Exceeded_ message, revealing the path (see [Routing](./The%20Internet.md#routing)).

```sh
# Send 4 echo requests to a host (-n on Windows)
$ ping -c 4 example.com
```

## Transport Layer

### TCP Vs UDP

The two main transport layer protocols:

|             | TCP (Transmission Control Protocol)                      | UDP (User Datagram Protocol)                          |
| ----------- | -------------------------------------------------------- | ----------------------------------------------------- |
| Connection  | Connection-oriented, requires a handshake                | Connectionless, data is sent right away               |
| Reliability | Guarantees delivery, retransmitting lost packets         | No delivery guarantee                                 |
| Ordering    | Packets are delivered in order                           | Packets may arrive out of order                       |
| Overhead    | Higher (acknowledgements, flow and congestion control)   | Lower                                                 |
| Use cases   | Web (HTTP/1.1, HTTP/2), email, file transfers, SSH       | Video streaming, online gaming, VoIP, DNS, HTTP/3     |

#### TCP three-way handshake

Before exchanging data, TCP establishes a connection in three steps:
1. **SYN**: the client asks the server to open a connection.
2. **SYN-ACK**: the server acknowledges the request and asks to open a connection back.
3. **ACK**: the client acknowledges, and the connection is established.

## Application Layer

In the TCP/IP model, the application layer also covers the OSI presentation and session layers, which is where TLS sits (see [Network Models](./Network%20Models.md#tcpip-model)).

### HTTP

The **Hypertext Transfer Protocol (HTTP)** is the application layer protocol of the web. It follows a request-response model: a client (e.g., a browser) sends a request to a server, which returns a response. HTTP is **stateless**, meaning each request is independent, so state such as a login session is kept through cookies or tokens. **HTTPS** is HTTP encrypted with TLS (see [Web Security](../Security/Web%20Security.md#https)).

#### _Request methods_

| Method   | Purpose                                  | Idempotent |
| -------- | ---------------------------------------- | :--------: |
| `GET`    | Retrieve a resource                      |    Yes     |
| `POST`   | Create a resource or submit data         |     No     |
| `PUT`    | Replace a resource entirely              |    Yes     |
| `PATCH`  | Partially update a resource              |     No     |
| `DELETE` | Delete a resource                        |    Yes     |
| `HEAD`   | Same as `GET`, but without the body      |    Yes     |
| `OPTIONS`| Describe the communication options, used by CORS preflight requests | Yes |

An idempotent method produces the same result whether it's called once or multiple times, which makes it safe to retry.

#### _Status codes_

| Range | Category      | Common examples                                                         |
| ----- | ------------- | ----------------------------------------------------------------------- |
| `1xx` | Informational | `101 Switching Protocols`                                               |
| `2xx` | Success       | `200 OK`, `201 Created`, `204 No Content`                               |
| `3xx` | Redirection   | `301 Moved Permanently`, `302 Found`, `304 Not Modified`                |
| `4xx` | Client error  | `400 Bad Request`, `401 Unauthorized`, `403 Forbidden`, `404 Not Found`, `429 Too Many Requests` |
| `5xx` | Server error  | `500 Internal Server Error`, `502 Bad Gateway`, `503 Service Unavailable`, `504 Gateway Timeout` |

#### _HTTP versions_

- **HTTP/1.1**: text-based. Connections can be reused, but requests on the same connection are processed one at a time, so browsers open several connections in parallel.
- **HTTP/2**: binary protocol that _multiplexes_ many requests over a single TCP connection and compresses headers.
- **HTTP/3**: runs over **QUIC**, a protocol built on top of UDP, which avoids TCP's head-of-line blocking (one lost packet delaying all the others) and makes connections faster to establish.

### TLS

**Transport Layer Security (TLS)** encrypts and authenticates the data exchanged over a connection, such as a TCP connection. It's the "S" in HTTPS (see [Web Security](../Security/Web%20Security.md#https)). Only TLS 1.2 and 1.3 are considered secure: SSL and TLS 1.0 and 1.1 are deprecated.

#### _TLS handshake_

After the [TCP handshake](#tcp-three-way-handshake), a TLS 1.3 handshake takes a single round trip:
1. **ClientHello**: the client sends the TLS versions and cipher suites it supports, and its half of a key exchange.
2. **ServerHello**: the server picks the version and cipher suite and sends its half of the key exchange. Both sides can now derive the same session keys, without ever sending them. The server also sends its [certificate](../Security/Cryptography.md#certificates-and-pki) and a [signature](../Security/Cryptography.md#digital-signatures) that proves it owns the certificate's private key.
3. **Finished**: the client checks that a trusted CA issued the certificate for the requested domain, and both sides confirm that the handshake wasn't tampered with. From then on, all data is encrypted with the session keys ([symmetric encryption](../Security/Cryptography.md#symmetric-encryption)).

TLS 1.2 needs two round trips. QUIC (HTTP/3) merges the transport and TLS handshakes into one.

### WebSocket

**WebSocket** keeps a single connection open, so that the client and the server can both send messages at any time. This suits real-time applications, such as chats, live dashboards and multiplayer games, where the server must push data without waiting for a request. The connection starts as an HTTP request with an `Upgrade: websocket` header, and the server answers with `101 Switching Protocols`. WebSocket URLs use the `ws://` and `wss://` (encrypted) schemes.

### gRPC

**gRPC** is a Remote Procedure Call (RPC) framework: a client calls a method on a remote server as if it were a local method. Services and messages are defined in a schema and serialized with [Protocol Buffers](../Development/Data%20Serialization%20Languages.md), a compact binary format. It runs over HTTP/2 and supports streaming in both directions. It's popular for communication between microservices, while browser clients usually use REST APIs over HTTP instead.

## Common Ports

A **port** is a number from 0 to 65535 that TCP and UDP use to identify which application on a device should receive the data, so that one IP address can serve many applications. Ports 0 to 1023 are _well-known ports_, reserved for standard services.

| Port   | Protocol | Description                                   |
| :----: | -------- | --------------------------------------------- |
| 20, 21 | FTP      | File transfer (data and control)              |
| 22     | SSH      | Secure remote shell, also used by SFTP and SCP |
| 25     | SMTP     | Email transfer between mail servers           |
| 53     | DNS      | Domain name resolution (see [Domain Name System](./Domain%20Name%20System.md)) |
| 67, 68 | DHCP     | Automatic IP configuration (server and client, see [DHCP](./IP%20Addressing.md#dhcp)) |
| 80     | HTTP     | Web traffic                                   |
| 123    | NTP      | Clock synchronization                         |
| 443    | HTTPS    | Encrypted web traffic (over UDP for HTTP/3)   |
| 587    | SMTP     | Email submission from clients to mail servers |
| 3306   | MySQL    | MySQL database                                |
| 5432   | PostgreSQL | PostgreSQL database                         |
| 6379   | Redis    | Redis key-value store                         |
