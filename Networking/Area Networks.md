<h1 align='center'>Area Networks</h1>

Copyright &copy; 2025, [Pexers](https://github.com/Pexers)

A network is a group of connected computers that can send data to each other. Networks are usually classified by the area they cover and by their purpose:

1. **Personal Area Network (PAN)**: the smallest type of network. It connects the devices around one person, such as a phone, laptop, smartwatch and headphones, within a few meters. It typically uses Bluetooth or USB.
2. **Local Area Network (LAN)**: connects computers and devices within a small area, such as a home, an office or a single building, usually over Ethernet. LANs connect to wide area networks (WANs) through routers.
3. **Wireless Local Area Network (WLAN)**: a LAN that uses wireless technology, such as Wi-Fi, instead of cables.
4. **Virtual Local Area Network (VLAN)**: splits one physical LAN into several isolated logical networks, by tagging each Ethernet frame with a VLAN ID (IEEE 802.1Q). Devices in different VLANs can only talk through a router, even if they share the same switch.
5. **Campus Area Network (CAN)**: connects several LANs across nearby buildings, such as a university or a company campus. It's larger than a LAN, but smaller than a MAN.
6. **Metropolitan Area Network (MAN)**: covers a town or a city. It's larger than a CAN, but smaller than a WAN, and is usually owned by a city council, a utility company or an ISP.
7. **Wide Area Network (WAN)**: connects networks across large distances, such as cities, countries or continents. Companies build WANs with leased lines, MPLS or SD-WAN to connect their offices. The Internet is the largest WAN, and no single organization owns it.
8. **Storage Area Network (SAN)**: a dedicated high-speed network that connects servers to shared storage devices, separate from the LAN. Servers access SAN storage as if it were a locally attached drive. It typically uses Fibre Channel or iSCSI.
9. **System Area Network (also known as SAN)**: a local, high-speed and low-latency network that connects the nodes of a cluster (e.g., with InfiniBand), so that they operate as a single system.
10. **Passive Optical LAN (POLAN)**: an alternative to switch-based copper Ethernet LANs that uses [PON](#pon-network-structure) technology inside a building. A single-mode optical fiber is split by passive optical splitters to serve many users and devices (point-to-multipoint).
11. **Enterprise Private Network (EPN)**: a private network that a company builds to securely connect its offices and share resources.
12. **Virtual Private Network (VPN)**: extends a private network across the Internet through an encrypted tunnel. Users can access the private network remotely, as if their devices were directly connected to it.

## PON Network Structure

A **Passive Optical Network (PON)** is a point-to-multipoint fiber network that ISPs use to deliver fiber to the home (FTTH). It's called _passive_ because the equipment between the ISP and its customers, the optical splitters, needs no power. A single fiber from the ISP is split to serve up to 32, 64 or 128 customers, who share its bandwidth. Common standards are **GPON** (2.5 Gbps download, 1.25 Gbps upload) and **XGS-PON** (10 Gbps both ways).

```text
ISP network ── OLT ── fiber ── Splitter ─┬─ ONT (customer 1)
                                         ├─ ONT (customer 2)
                                         └─ ...
```

### OLT Vs ONT/ONU Vs ONR

- **Optical Line Terminal (OLT)**: the ISP's equipment, where the fiber starts. It connects the PON to the ISP's network and manages the ONTs.
- **Optical Network Terminal (ONT)** or **Optical Network Unit (ONU)**: the device at the customer's premises that receives the fiber and converts the optical signal to Ethernet. The two terms are often used interchangeably.
- **Optical Network Router (ONR)**: an ONT with a built-in router, so a single device both terminates the fiber and provides the home network (e.g., Wi-Fi). Many ISPs supply this type of device.

> [!TIP]
> For forward and reverse proxies, see [Proxy Servers](./Proxy%20Servers.md).
