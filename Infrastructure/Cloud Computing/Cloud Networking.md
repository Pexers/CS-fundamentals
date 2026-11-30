<h1 align='center'>Cloud Networking</h1>

Copyright &copy; 2025, [Pexers](https://github.com/Pexers)

> [!NOTE]
> Work in progress.

Cloud networking covers how resources running in a public cloud are isolated from other tenants, connected to each other, and exposed to the internet or to on-premises networks. The building blocks are the same across providers (AWS, Azure, GCP), even if their names differ slightly.

## Virtual Private Cloud (VPC)

A **Virtual Private Cloud (VPC)** is a secure, isolated environment within a public cloud, allowing organizations to run code, store data, and host applications with the privacy and control of a private cloud, but with the scalability and flexibility of public cloud infrastructure. VPCs are widely used to balance security requirements with the benefits of cloud computing.

### Key Features of a VPC

- **Isolation:** VPC resources are logically separated from other tenants in the public cloud.
- **Customizable Networking:** Users can define their own IP address ranges, subnets, route tables, and network gateways.
- **Security Controls:** Integration with firewalls, security groups, and access control lists to restrict inbound and outbound traffic.
- **Hybrid Connectivity:** Ability to connect on-premises infrastructure securely to the VPC via VPN or dedicated connections.

### How Is a VPC Isolated Within a Public Cloud?

A VPC uses several networking technologies to ensure isolation and security:

- **Subnets:** Subnets divide the VPC’s IP address range into smaller segments. Private subnets are not accessible from the public internet, while public subnets can be reached externally.
- **VLAN (Virtual LAN):** VLANs segment the network at Layer 2 of the [OSI model](../../Networking/Network%20Models.md#osi-model), providing further isolation between resources.
- **VPN (Virtual Private Network):** VPNs encrypt traffic between the VPC and external networks, ensuring secure communication over public infrastructure.

A typical VPC setup includes dedicated subnets and VLANs accessible only by the VPC owner. The customer connects to their VPC via VPN, so data in transit remains private and protected from other public cloud users.

### Subnet Types

- **Public Subnet:** Accessible from the internet, typically used for web servers or resources that need external access.
- **Private Subnet:** Only accessible from within the VPC, used for databases or internal services.

## Gateways

- **Internet Gateway**: allows resources in public subnets to communicate with the internet, in both directions.
- **NAT Gateway**: allows resources in private subnets to initiate outbound connections to the internet (e.g., to download updates), while blocking any inbound connection initiated from the internet. See [Public Vs Private IP Addresses](../../Networking/The%20Internet.md#public-vs-private-ip-addresses).

## Traffic Filtering

| Security Groups                                      | Network ACLs (NACLs)                                     |
| ---------------------------------------------------- | -------------------------------------------------------- |
| Applied to individual resources (e.g., a VM).        | Applied to entire subnets.                               |
| **Stateful**: return traffic is allowed automatically. | **Stateless**: return traffic must be explicitly allowed. |
| Only support _allow_ rules.                          | Support both _allow_ and _deny_ rules.                   |

## Connectivity

- **VPC Peering**: connects two VPCs privately, so their resources can communicate as if they were on the same network. Their IP address ranges must not overlap.
- **Site-to-site VPN**: an encrypted tunnel over the internet between the VPC and an on-premises network.
- **Dedicated connection** (e.g., AWS Direct Connect, Azure ExpressRoute): a private physical link between the on-premises network and the cloud provider, offering more bandwidth and more predictable latency than a VPN.

## Load Balancers

Load balancers distribute incoming traffic across multiple instances, usually spread across [Availability Zones](./Cloud%20Environments.md#regions--availability-zones), and stop sending traffic to instances that fail health checks. Cloud providers usually offer two types:
- **Layer 4** (transport): routes TCP/UDP connections based on IP addresses and ports. Very fast, but unaware of the content.
- **Layer 7** (application): routes HTTP(S) requests based on their content, such as the path or headers, and can terminate TLS. Works like a managed [reverse proxy](../../Networking/Proxy%20Servers.md).
