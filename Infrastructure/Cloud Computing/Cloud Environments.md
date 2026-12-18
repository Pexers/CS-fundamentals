<h1 align='center'>Cloud Environments</h1>

Copyright &copy; 2025, [Pexers](https://github.com/Pexers)

Cloud computing is the on-demand delivery of computing resources, such as servers, storage, databases and software, over the internet. Customers rent them from a provider (e.g., AWS, Microsoft Azure, Google Cloud), scale them up or down as needed, and pay only for what they use.

## IaaS Vs CaaS Vs PaaS Vs FaaS Vs SaaS

- **IaaS** (Infrastructure as a Service): delivers on-demand infrastructure resources, such as virtual machines, storage and networking. Customers don't have to run their own data centers, but are responsible for the operating system, middleware, runtime, applications and data.
    - Examples: Amazon EC2, Azure Virtual Machines, Google Compute Engine.
- **CaaS** (Containers as a Service): runs [containers](../../Computing%20Systems/Virtualization.md#virtual-machines-vs-containers) on a platform managed by the provider. Customers supply container images and configuration, and the provider runs and scales them, often through managed [Kubernetes](../Containerization/Container%20Orchestration.md).
    - Examples: Amazon EKS, Azure Kubernetes Service (AKS), Google Kubernetes Engine (GKE), AWS Fargate, Azure Container Apps, Google Cloud Run.
- **PaaS** (Platform as a Service): delivers a managed platform to build, run and manage applications. The provider maintains the infrastructure, operating system and runtime, while customers write the code and manage their applications and data.
    - Examples: Azure App Service, Red Hat OpenShift, Google App Engine, AWS Elastic Beanstalk.
- **FaaS** (Function as a Service): runs small pieces of code (functions) that each perform a specific task, in response to events such as HTTP requests or new files in storage. The provider runs and scales the functions automatically, and customers pay only while they execute. It's the main form of _serverless_ computing.
    - Examples: AWS Lambda, Azure Functions, Google Cloud Run functions (formerly Cloud Functions).
- **SaaS** (Software as a Service): delivers a complete application, fully managed by the provider, including updates, bug fixes and maintenance. Most SaaS applications are used through a web browser, so customers don't have to install anything.
    - Examples: Google Workspace (Gmail, Drive, etc.), Microsoft 365, Salesforce, Slack.

Providers also offer **managed services**, which apply the PaaS idea to a single component, such as a database (e.g., Amazon RDS), a message queue or object storage. The provider handles setup, patching, backups and scaling.

## Shared Responsibility Model

In the cloud, the provider and the customer share responsibility for security and maintenance. The provider is always responsible for the physical data centers, hardware and network, while the customer is always responsible for their data and who can access it. Everything in between shifts towards the provider as we move from on-premises to IaaS, PaaS and SaaS:
<p align="center">
  <img alt="On-premises vs IaaS vs PaaS vs SaaS responsibilities" src="https://github.com/Pexers/CS-fundamentals/assets/47757441/8e56eb85-cd50-4b60-80bb-972616b48869" width="500">
</p>

## Cloud deployment models

- **Public cloud**: delivered over the internet, on infrastructure shared by many organizations.
- **Private cloud**: dedicated to a single organization, either on-premises or hosted by a provider.
- **Hybrid cloud**: combines public and private clouds, connected to each other.
- **Multi-cloud**: uses services from more than one public cloud provider, to avoid depending on a single provider (_vendor lock-in_) or to use each provider's strengths.

## Pricing Models

- **On-demand** (pay-as-you-go): pay per second or hour of use, with no commitment. The most flexible and the most expensive option.
- **Reserved** (or committed use): commit to a certain usage for one or three years in exchange for a large discount (e.g., AWS Savings Plans, Azure Reservations, Google Cloud committed use discounts). Suits steady, predictable workloads.
- **Spot** (or preemptible): use the provider's spare capacity at a discount of up to about 90%, but the provider can reclaim it at short notice (e.g., two minutes on AWS). Suits interruptible work, such as batch jobs and CI builds.

Data transfer into the cloud is usually free, but data sent out to the internet or between regions (_egress_) is charged.

## Regions & Availability Zones

- **Region**: a geographic area (e.g., `eu-west-1` in Ireland) where a cloud provider operates data centers. Choosing a region close to the users reduces latency, and some regulations require data to stay within a certain region.
- **Availability Zone (AZ)**: one or more isolated data centers within a region, with independent power, cooling and networking. Deploying across multiple AZs protects an application from the failure of a single data center.
- **Edge locations**: smaller sites spread around the world that bring content closer to users, mostly used by Content Delivery Networks (CDNs) and DNS services (see [DNS & CDN](./Cloud%20Networking.md#dns--cdn)).

Spreading workloads across AZs and regions is how cloud applications achieve high availability (see [Consistency & Availability](../Distributed%20Systems/Consistency%20%26%20Availability.md)).

> [!TIP]
> For how resources are isolated and connected within the cloud, see [Cloud Networking](./Cloud%20Networking.md).
