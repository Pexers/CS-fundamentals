<h1 align='center'>Network Protocols</h1>

Copyright &copy; 2026, [Pexers](https://github.com/Pexers)

A network protocol is a set of rules that defines how data is formatted, transmitted and received between devices. Each protocol operates at a specific layer of the [network models](./Network%20Models.md), and relies on the protocols of the layers below it.

## TCP Vs UDP

The two main transport layer protocols:

|             | TCP (Transmission Control Protocol)                      | UDP (User Datagram Protocol)                          |
| ----------- | -------------------------------------------------------- | ----------------------------------------------------- |
| Connection  | Connection-oriented, requires a handshake                | Connectionless, data is sent right away               |
| Reliability | Guarantees delivery, retransmitting lost packets         | No delivery guarantee                                 |
| Ordering    | Packets are delivered in order                           | Packets may arrive out of order                       |
| Overhead    | Higher (acknowledgements, flow and congestion control)   | Lower                                                 |
| Use cases   | Web (HTTP/1.1, HTTP/2), email, file transfers, SSH       | Video streaming, online gaming, VoIP, DNS, HTTP/3     |

### TCP three-way handshake

Before exchanging data, TCP establishes a connection in three steps:
1. **SYN**: the client asks the server to open a connection.
2. **SYN-ACK**: the server acknowledges the request and asks to open a connection back.
3. **ACK**: the client acknowledges, and the connection is established.

## HTTP

The **Hypertext Transfer Protocol (HTTP)** is the application layer protocol of the web. It follows a request-response model: a client (e.g., a browser) sends a request to a server, which returns a response. HTTP is **stateless**, meaning each request is independent, so state such as a login session is kept through cookies or tokens. **HTTPS** is HTTP encrypted with TLS (see [Web Security](../Security/Web%20Security.md#https)).

### _Request methods_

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

### _Status codes_

| Range | Category      | Common examples                                                         |
| ----- | ------------- | ----------------------------------------------------------------------- |
| `1xx` | Informational | `101 Switching Protocols`                                               |
| `2xx` | Success       | `200 OK`, `201 Created`, `204 No Content`                               |
| `3xx` | Redirection   | `301 Moved Permanently`, `302 Found`, `304 Not Modified`                |
| `4xx` | Client error  | `400 Bad Request`, `401 Unauthorized`, `403 Forbidden`, `404 Not Found`, `429 Too Many Requests` |
| `5xx` | Server error  | `500 Internal Server Error`, `502 Bad Gateway`, `503 Service Unavailable`, `504 Gateway Timeout` |

### _HTTP versions_

- **HTTP/1.1**: text-based. Connections can be reused, but requests on the same connection are processed one at a time, so browsers open several connections in parallel.
- **HTTP/2**: binary protocol that _multiplexes_ many requests over a single TCP connection and compresses headers.
- **HTTP/3**: runs over **QUIC**, a protocol built on top of UDP, which avoids TCP's head-of-line blocking (one lost packet delaying all the others) and makes connections faster to establish.

## Common Ports

| Port   | Protocol | Description                                   |
| :----: | -------- | --------------------------------------------- |
| 20, 21 | FTP      | File transfer (data and control)              |
| 22     | SSH      | Secure remote shell, also used by SFTP and SCP |
| 25     | SMTP     | Sending email                                 |
| 53     | DNS      | Domain name resolution (see [Domain Name System](./Domain%20Name%20System.md)) |
| 80     | HTTP     | Web traffic                                   |
| 123    | NTP      | Clock synchronization                         |
| 443    | HTTPS    | Encrypted web traffic                         |
| 3306   | MySQL    | MySQL database                                |
| 5432   | PostgreSQL | PostgreSQL database                         |
| 6379   | Redis    | Redis key-value store                         |
