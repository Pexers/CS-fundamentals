<h1 align='center'>The Internet</h1>

Copyright &copy; 2025, [Pexers](https://github.com/Pexers)

The Internet is a global collection of networks that connect to each other. The name comes from this idea: _interconnected networks_. Because these networks are all connected, a computer can exchange data with another computer anywhere in the world.

An **Internet Service Provider (ISP)** is a company that provides access to the Internet. ISPs connect their networks to each other, and they all exchange data using the TCP/IP protocol suite (see [Network Models](./Network%20Models.md#tcpip-model)).

## Physical infrastructure

Many kinds of hardware make the Internet work. The most important are:

- **Routers**: forward packets between networks based on their destination [IP address](./IP%20Addressing.md) (see [Routing](#routing)).
- **Switches**: connect devices within the same network, forwarding data to the right device based on its [MAC address](./IP%20Addressing.md#mac-addresses-and-arp).
- **Firewalls**: allow or block traffic between networks based on rules, such as the source and destination IP addresses, ports and protocol. _Stateful_ firewalls track connections, so they automatically allow the replies to allowed traffic. Firewalls can be dedicated devices or software running on routers and servers (see also [cloud traffic filtering](../Infrastructure/Cloud%20Computing/Cloud%20Networking.md#traffic-filtering)).
- **Servers**: computers that store and serve content (web pages, images, videos) and run applications and databases. Other servers, such as [DNS](./Domain%20Name%20System.md) servers, keep the Internet running. Most servers live in large data centers around the world.

For example, to show you this document, a web server sent it over the Internet as thousands of data packets. They traveled over cables and radio waves, through routers and switches, to your device:
1. _DNS query_: your browser looked up the website's IP address (see [DNS Resolution Process](./Domain%20Name%20System.md#dns-resolution-process)).
2. _TCP handshake_: your browser opened a connection to that IP address (see [TCP three-way handshake](./Network%20Protocols.md#tcp-three-way-handshake)).
3. _TLS handshake_: your browser and the web server set up encryption, so that attackers can't read the packets sent between them (see [TLS](./Network%20Protocols.md#tls)).
4. _HTTP request_: your browser requested the content of the page (see [HTTP](./Network%20Protocols.md#http)).
5. _HTTP response_: the server sent the content as HTML, CSS and JavaScript, split into packets. Once your device received all of them, your browser used that code to render this document.

## Routing

**Routing** is choosing the path that a packet takes to reach its destination. Each router and device keeps a **routing table** that maps destination networks, written in [CIDR notation](./IP%20Addressing.md#subnets-and-cidr), to the next router (_next hop_) to send packets to. When several routes match, the most specific one (longest prefix) wins.

- **Default gateway**: the router that a device sends packets to when the destination is outside its own subnet. It's the route for `0.0.0.0/0`, which matches any address. At home, it's your home router.
- **Autonomous System (AS)**: a network run by a single organization, such as an ISP, a cloud provider or a large company, and identified by an AS number (ASN). The Internet is made of tens of thousands of ASes.
- **Border Gateway Protocol (BGP)**: the protocol that ASes use to tell each other which IP ranges they can reach. It ties the Internet together, so a wrong BGP announcement can make large services unreachable, as in Facebook's 2021 outage. Inside an AS, protocols such as OSPF choose the paths.

```sh
# Show the routing table, including the default gateway (Linux; route print on Windows)
$ ip route

# Show each router (hop) on the path to a host (tracert on Windows)
$ traceroute example.com
```

> [!TIP]
> For public and private IP addresses and NAT, see [IP Addressing](./IP%20Addressing.md#public-vs-private-ip-addresses).

## URI Vs URL Vs Domain

- **URI** (Uniform Resource Identifier): any string that identifies a resource, such as a web page, a book or a document.
- **URL** (Uniform Resource Locator): a type of URI that also says how to access the resource, through a scheme (protocol).
- **Domain**: the part of a web address that identifies the website. It's an easy-to-remember alias for an IP address (see [Domain Name System](./Domain%20Name%20System.md)).

### _Example_

```sh
# URI (a URN, which names a book by its ISBN, but doesn't say how to access it)
urn:isbn:0451450523

# URL
https://www.example.com.pt
sftp://username@hostname/path/to/file
file:///C:/Users/Username/Documents/file.txt # Local file address

# Domain
www.example.com.pt
```
```sh
# URL 
{scheme}://{sub-domain}.{second-level-domain}.{top-level-domain}:{port}/{path}?{query}#{fragment}
```

1. Scheme/Protocol: `https`, `sftp`, `mqtt`, etc.
2. [optional] Sub-domain: `www`
3. Second-level domain (SLD): `example`, `google`
4. Top-level domain (TLD): generic TLDs such as `.com` and `.dev`, or country code TLDs (ccTLDs) such as `.pt` and `.de`.
    - Some ccTLDs have second-level domains for different purposes, such as `.com.pt` (commercial), `.gov.pt` (government) or `.co.uk`. In `example.com.pt`, the TLD is `.pt`, and `example` is registered under `.com.pt`.
5. [optional] Port: defaults to `80` for HTTP and `443` for HTTPS.
6. Path: path to the resource.
7. [optional] Query: parameters sent to the server, such as `?page=2&sort=asc`.
8. [optional] Fragment: points to a section of the page, such as `#example`. The browser handles it and doesn't send it to the server.
