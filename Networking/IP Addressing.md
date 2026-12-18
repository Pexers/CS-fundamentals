<h1 align='center'>IP Addressing</h1>

Copyright &copy; 2026, [Pexers](https://github.com/Pexers)

An **IP address** is a number that identifies a device's network interface on an IP network, so that packets can be routed to it. The Internet Protocol (IP) works at the network layer of the [OSI model](./Network%20Models.md#osi-model).

## IPv4 Vs IPv6

|                    | IPv4                                                        | IPv6                                                                                                  |
| ------------------ | ----------------------------------------------------------- | ----------------------------------------------------------------------------------------------------- |
| Size               | 32 bits, about 4.3 billion addresses                        | 128 bits, about 3.4 × 10³⁸ addresses                                                                  |
| Notation           | Four decimal numbers (0–255) separated by dots: `192.0.2.1` | Eight groups of four hex digits separated by colons. Leading zeros and one run of zero groups can be omitted: `2001:db8::1` |
| Configuration      | Manual or [DHCP](#dhcp)                                     | Manual, DHCPv6 or SLAAC (the device builds its own address from the network prefix)                   |
| [NAT](#nat)        | Widely used, since there aren't enough addresses            | Not needed, since every device can get a public address                                               |
| Address resolution | [ARP](#mac-addresses-and-arp)                               | NDP (Neighbor Discovery Protocol), over ICMPv6                                                        |

The free pool of IPv4 addresses ran out in 2011. IPv6 was designed to replace IPv4, but the two aren't compatible, so most networks and devices run both (_dual stack_).

## Subnets And CIDR

An IP address has two parts: a **network prefix**, shared by all the devices in the same network (_subnet_), and a **host part**, unique to each device. **Classless Inter-Domain Routing (CIDR)** notation writes the address followed by `/` and the number of prefix bits. A **subnet mask** expresses the same prefix as an address whose prefix bits are all set to `1`.

| CIDR  | Subnet mask       | Addresses  | Usable hosts |
| ----- | ----------------- | ---------: | -----------: |
| `/8`  | `255.0.0.0`       | 16,777,216 | 16,777,214   |
| `/16` | `255.255.0.0`     | 65,536     | 65,534       |
| `/24` | `255.255.255.0`   | 256        | 254          |
| `/28` | `255.255.255.240` | 16         | 14           |
| `/32` | `255.255.255.255` | 1          | 1            |

- A `/N` IPv4 subnet has 2<sup>32−N</sup> addresses. The longer the prefix, the smaller the subnet.
- The first address of a subnet identifies the network, and the last one is the **broadcast address**, which reaches every device in the subnet. Neither can be assigned to a device. For example, `192.168.1.0/24` covers `192.168.1.0` to `192.168.1.255`, and devices use `192.168.1.1` to `192.168.1.254`.
- A large range can be split into smaller subnets. For example, `10.0.0.0/16` holds 256 `/24` subnets: `10.0.0.0/24`, `10.0.1.0/24`, etc. Cloud providers use this to split a VPC into [subnets](../Infrastructure/Cloud%20Computing/Cloud%20Networking.md#subnet-types), and reserve a few extra addresses in each one.
- IPv6 subnets are usually `/64`.

Devices in the same subnet reach each other directly. To reach any other network, they send packets to their [default gateway](./The%20Internet.md#routing).

## Public Vs Private IP Addresses

A public IP address identifies a device on the Internet. A private IP address identifies a device within a private network, such as a home or office network, and can't be reached directly from the Internet. Devices with private IP addresses access the Internet through [NAT](#nat).
<p align="center">
  <img alt="Public vs private IP addresses" src="https://user-images.githubusercontent.com/47757441/222959414-c82ad031-6768-4665-aa87-17617ea7f84f.png" width="400">
</p>

| Public IP address                                                                     | Private IP address                                                                                                                        |
| ------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------- |
| External (global) reach.                                                              | Internal (local) reach.                                                                                                                   |
| Used to communicate over the Internet, outside your private network.                  | Used to communicate with other devices in your private network.                                                                           |
| Unique across the whole Internet.                                                     | Only unique within its private network. The same address can be reused in other private networks.                                         |
| Found by searching "What is my IP address?".                                          | Found in your device's network settings.                                                                                                  |
| Assigned by your ISP or cloud provider.                                               | Assigned by your router (usually via [DHCP](#dhcp)) or set manually.                                                                      |
| Limited (IPv4), so static or extra addresses usually cost money.                     | Free to use.                                                                                                                              |
| Any address outside the reserved ranges.<br>Example: `8.8.8.8`                        | Reserved ranges (RFC 1918):<br>`10.0.0.0/8` (10.0.0.0 – 10.255.255.255)<br>`172.16.0.0/12` (172.16.0.0 – 172.31.255.255)<br>`192.168.0.0/16` (192.168.0.0 – 192.168.255.255)<br>Example: `10.11.12.13` |

### Special addresses

| Purpose      | IPv4                          | IPv6       | Description                                                                         |
| ------------ | ----------------------------- | ---------- | ----------------------------------------------------------------------------------- |
| Loopback     | `127.0.0.0/8` (`127.0.0.1`)   | `::1`      | The device itself, also known as `localhost`. Traffic never leaves the device.      |
| Unspecified  | `0.0.0.0`                     | `::`       | No specific address. A server that listens on it accepts connections on all of its interfaces. |
| Link-local   | `169.254.0.0/16`              | `fe80::/10` | Only valid within the local network. IPv4 devices pick one when DHCP fails, while IPv6 interfaces always have one. |
| Private      | RFC 1918 ranges (see above)   | `fc00::/7` | Unique Local Addresses (ULA) are the IPv6 equivalent of private addresses.          |

## NAT

**Network Address Translation (NAT)** lets many devices with private addresses share a single public address. The router replaces the private source IP address and port of each outgoing packet with its own public IP address and a free port. It records each mapping in a translation table, so it knows which device to send each reply to.

- Devices behind NAT can start connections to the Internet, but the Internet can't start connections to them, unless the router forwards a port to a specific device (**port forwarding**).
- **Carrier-grade NAT (CGNAT)**: ISPs that lack IPv4 addresses put many customers behind the same public address. The ISP's network uses the `100.64.0.0/10` range between the customers' routers and its NAT.
- In the cloud, a [NAT Gateway](../Infrastructure/Cloud%20Computing/Cloud%20Networking.md#gateways) gives private subnets outbound Internet access.

## DHCP

The **Dynamic Host Configuration Protocol (DHCP)** automatically gives a device an IP address, subnet mask, default gateway and DNS servers when it joins a network. The address is _leased_ for a limited time, and the device must renew the lease to keep it. DHCP runs over UDP, on port 67 (server) and 68 (client), in four steps (DORA):

1. **Discover**: the new device broadcasts a message looking for DHCP servers.
2. **Offer**: a DHCP server offers an available IP address.
3. **Request**: the device asks for the offered address.
4. **Acknowledge**: the server confirms the lease.

## MAC Addresses And ARP

A **Media Access Control (MAC) address** is a 48-bit hardware address that identifies a network interface, written as six pairs of hex digits (e.g., `00:1a:2b:3c:4d:5e`). The first half identifies the manufacturer. Switches use MAC addresses to deliver frames within a local network ([Data Link layer](./Network%20Models.md#the-seven-layers)), while routers use IP addresses to forward packets between networks. Phones and laptops now often use a random MAC address for each Wi-Fi network, so that they can't be tracked.

To send a packet to an IPv4 address on the same network, a device must first learn its MAC address. The **Address Resolution Protocol (ARP)** broadcasts a question such as _"Who has `192.168.1.1`?"_, and the device that owns that address replies with its MAC address. The answer is cached in the ARP table. IPv6 uses NDP instead.

```sh
# Show the IP and MAC addresses of each network interface (Linux; ipconfig /all on Windows)
$ ip address

# Show the ARP table (Linux; arp -a on Windows)
$ ip neighbor
```
