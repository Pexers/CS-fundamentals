<h1 align='center'>Cloud Networking</h1>

Copyright &copy; 2025, [Pexers](https://github.com/Pexers)

Cloud networking covers how resources running in a public cloud are isolated from other tenants, connected to each other, and exposed to the internet or to on-premises networks. The building blocks are the same across providers (AWS, Azure, GCP), even if their names differ slightly.

## Virtual Private Cloud (VPC)

A **Virtual Private Cloud (VPC)**, called a _Virtual Network (VNet)_ in Azure, is a logically isolated private network inside a public cloud. It gives an organization control over its network, similar to an on-premises one, while keeping the scalability and flexibility of the public cloud.

Each VPC has a range of [private IP addresses](../../Networking/IP%20Addressing.md#public-vs-private-ip-addresses) written in **CIDR notation**, such as `10.0.0.0/16`: the `/16` means the first 16 bits identify the network, leaving the remaining 16 bits for 65,536 addresses. In AWS and Azure a VPC belongs to a single region, while in GCP a VPC is global.

### Key Features of a VPC

- **Isolation:** VPC resources are logically separated from other tenants in the public cloud.
- **Customizable Networking:** users define their own IP address ranges, subnets, route tables and gateways.
- **Security Controls:** security groups and network access control lists restrict inbound and outbound traffic (see [Traffic Filtering](#traffic-filtering)).
- **Hybrid Connectivity:** on-premises networks can connect securely to the VPC through a VPN or a dedicated connection (see [Connectivity](#connectivity)).

### How Is a VPC Isolated Within a Public Cloud?

All tenants share the provider's physical network, so VPCs are isolated through **network virtualization**: each VPC is an _overlay network_ built on top of the physical one. The provider tags or encapsulates every packet with the VPC it belongs to, for example using VXLAN. VXLAN carries Layer 2 frames inside UDP packets, extending the VLANs that segment networks at Layer 2 of the [OSI model](../../Networking/Network%20Models.md#osi-model) from about 4,000 to 16 million isolated networks. Traffic can't cross from one VPC to another unless they are explicitly connected, for example through [VPC Peering](#connectivity).

### Subnet Types

Subnets divide the VPC's IP address range into smaller ranges (e.g., `10.0.1.0/24`). In AWS, each subnet belongs to a single [Availability Zone](./Cloud%20Environments.md#regions--availability-zones), so highly available setups use at least one subnet per AZ. In Azure and GCP, subnets span all the zones of a region.

- **Public Subnet:** has a route to an Internet Gateway, so its resources with a public IP address can be reached from the internet, if the [traffic filtering](#traffic-filtering) rules allow it. Typically used for load balancers and web servers.
- **Private Subnet:** has no route to an Internet Gateway, so its resources can't be reached from the internet, only from within the VPC or from connected networks. Used for databases and internal services.

### Route Tables

Each subnet is associated with a **route table**: a list of rules that decide where outgoing traffic goes, based on its destination IP range. When several rules match, the most specific range wins. Every route table has a _local_ route, so all subnets in the VPC can reach each other. The route for all other destinations (`0.0.0.0/0`) is what makes a subnet public or private:

| Destination                   | Public subnet target | Private subnet target |
| ----------------------------- | -------------------- | --------------------- |
| `10.0.0.0/16` (the VPC)       | Local                | Local                 |
| `0.0.0.0/0` (everything else) | Internet Gateway     | NAT Gateway           |

### Gateways

- **Internet Gateway**: allows resources with a public IP address in public subnets to communicate with the internet, in both directions.
- **NAT Gateway**: allows resources in private subnets to initiate outbound connections to the internet (e.g., to download updates), while blocking any inbound connection initiated from the internet. It sits in a public subnet and replaces the private source addresses with its own public IP address. See [Public Vs Private IP Addresses](../../Networking/IP%20Addressing.md#public-vs-private-ip-addresses).

### Traffic Filtering

Using AWS terms (other providers differ slightly, e.g., Azure's Network Security Groups also support _deny_ rules):

| Security Groups                                        | Network ACLs (NACLs)                                      |
| ------------------------------------------------------ | --------------------------------------------------------- |
| Applied to individual resources (e.g., a VM).          | Applied to entire subnets.                                |
| **Stateful**: return traffic is allowed automatically. | **Stateless**: return traffic must be explicitly allowed. |
| Only support _allow_ rules.                            | Support both _allow_ and _deny_ rules.                    |
| All rules are evaluated before deciding.               | Rules are evaluated in order, and the first match wins.   |

## Connectivity

- **VPC Peering**: connects two VPCs privately, so their resources can communicate as if they were on the same network. Their IP address ranges must not overlap. Peering isn't transitive: if VPC A is peered with B, and B with C, A can't reach C through B.
- **Transit gateway** (e.g., AWS Transit Gateway, Azure Virtual WAN): a central hub that connects many VPCs and on-premises networks, instead of peering every pair of VPCs.
- **Private endpoints** (e.g., AWS PrivateLink, Azure Private Link, GCP Private Service Connect): give a managed service, such as object storage or a database, a private IP address inside the VPC, so traffic to it never crosses the public internet.
- **Site-to-site VPN**: an encrypted tunnel over the internet between the VPC and an on-premises network.
- **Dedicated connection** (e.g., AWS Direct Connect, Azure ExpressRoute, Google Cloud Interconnect): a private physical link between the on-premises network and the cloud provider, offering more bandwidth and more predictable latency than a VPN.

## Load Balancers

Load balancers distribute incoming traffic across multiple instances, usually spread across [Availability Zones](./Cloud%20Environments.md#regions--availability-zones), and stop sending traffic to instances that fail health checks. Cloud providers usually offer two types:
- **Layer 4** (transport): routes TCP/UDP connections based on IP addresses and ports. Very fast, but unaware of the content. E.g., AWS Network Load Balancer, Azure Load Balancer.
- **Layer 7** (application): routes HTTP(S) requests based on their content, such as the path or headers, and can terminate TLS. Works like a managed [reverse proxy](../../Networking/Proxy%20Servers.md). E.g., AWS Application Load Balancer, Azure Application Gateway.

## DNS & CDN

- **Managed DNS** (e.g., Amazon Route 53, Azure DNS, Google Cloud DNS): hosts public [DNS](../../Networking/Domain%20Name%20System.md) zones, and private zones that only resolve inside a VPC. Many can also route users based on latency, location or health checks.
- **Content Delivery Network (CDN)** (e.g., Amazon CloudFront, Azure Front Door, Google Cloud CDN): caches content at [edge locations](./Cloud%20Environments.md#regions--availability-zones) close to users, which reduces latency and the load on the origin servers.
