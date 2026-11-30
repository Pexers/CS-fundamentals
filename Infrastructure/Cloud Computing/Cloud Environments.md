<h1 align='center'>Cloud Environments</h1>

Copyright &copy; 2025, [Pexers](https://github.com/Pexers)

> [!NOTE]
> Work in progress.

## IaaS Vs PaaS Vs FaaS Vs SaaS

- **IaaS**: Infrastructure as a service, or IaaS, delivers on-demand infrastructure resources to organizations via the cloud, such as compute, storage, networking, and virtualization. Customers don’t have to manage, maintain, or update their own data center infrastructure, but are responsible for the operating system, middleware, virtual machines, and any apps or data.
    - Some examples of IaaS are: AWS, Microsoft Azure, GCE (Google Compute Engine).
- **PaaS**: Platform as a service, or PaaS, delivers and manages all the hardware and software resources to develop applications through the cloud. Developers and IT operations teams can use PaaS to develop, run, and manage applications without having to build and maintain the infrastructure or platform on their own. Customers still have to write the code and manage their data and applications, but the environment to build and deploy apps is managed and maintained by the cloud service provider.
    - Some examples of PaaS are: Heroku, Red Hat OpenShift, Google App Engine.
- **FaaS**: Function as a Service, or FaaS, allows you to build and deploy a small piece of code, or a function, that performs a specific task. The cloud provider adds scale if needed when a function executes.
    - Some examples of FaaS are: Cloud Functions, AWS Lambda, Azure Functions.
- **SaaS**: Software as a Service, or SaaS, provides the entire application stack, delivering an entire cloud-based application that customers can access and use. SaaS products are completely managed by the service provider and come ready to use, including all updates, bug fixes, and overall maintenance. Most SaaS applications are accessed directly through a web browser, which means customers don’t have to download or install anything on their devices. 
    - Some examples of SaaS are: Google Workspace apps (Gmail, GDrive, etc.), Netflix, Slack, and many others.

## Shared Responsibility Model

In the cloud, security and maintenance are a shared responsibility between the provider and the customer. The provider is always responsible for the physical data centers, hardware and network, while the customer is always responsible for their data and who can access it. Everything in between shifts towards the provider as we move from on-premises to IaaS, PaaS and SaaS:
<p align="center">
  <img alt="On-premises vs IaaS vs PaaS vs SaaS responsibilities" src="https://github.com/Pexers/CS-fundamentals/assets/47757441/8e56eb85-cd50-4b60-80bb-972616b48869" width="500">
</p>

## Cloud deployment models

- Public cloud: delivered via the internet and shared across organizations.
- Private cloud: dedicated solely to your organization.
- Hybrid cloud: any environment that uses both public and private clouds.

## Regions & Availability Zones

- **Region**: a geographic area (e.g., `eu-west-1` in Ireland) where a cloud provider operates data centers. Choosing a region close to the users reduces latency, and some regulations require data to stay within a certain region.
- **Availability Zone (AZ)**: one or more isolated data centers within a region, with independent power, cooling and networking. Deploying across multiple AZs protects an application from the failure of a single data center.
- **Edge locations**: smaller sites spread around the world that bring content closer to users, mostly used by Content Delivery Networks (CDNs) and DNS services.

Spreading workloads across AZs and regions is how cloud applications achieve high availability (see [Consistency & Availability](../Distributed%20Systems/Consistency%20%26%20Availability.md)).

> [!TIP]
> For how resources are isolated and connected within the cloud, see [Cloud Networking](./Cloud%20Networking.md).
