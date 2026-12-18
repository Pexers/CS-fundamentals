<h1 align='center'>Virtualization</h1>

Copyright &copy; 2025, [Pexers](https://github.com/Pexers)

Virtualization is the creation of a virtual (rather than physical) version of a resource, such as a server, a desktop, a storage device, an operating system or a network.

There are many types of virtualization:
- Hardware Virtualization;
- Operating System (OS) Virtualization;
- Network Virtualization;
- Storage Virtualization;
- (...)

This document focuses on hardware and OS virtualization: virtual machines and containers.

## Virtual Machines Vs Containers

A **virtual machine** (VM) is a virtual computer that runs inside a physical host computer. Each VM has its own guest OS and kernel, and runs on virtual hardware (CPU cores, memory, disk, network) carved out of the host's physical resources. A VM's disk is stored on the host as one or more files, called images. Since it virtualizes hardware, it's considered **hardware-level** virtualization.

A **container** is a standard unit of software that packages code and all its dependencies, so that the application runs the same way in any environment. Unlike VMs, containers don't include a full OS. Instead, they share the **host's OS kernel** (usually Linux) and the kernel isolates each container's processes from the rest of the system. This is called _containerization_, a form of **OS-level** virtualization. Since containers don't boot their own OS, they start almost instantly.
<p align="center">
  <img alt="Virtual machines vs containers architecture" src="https://user-images.githubusercontent.com/47757441/213234299-3f515b43-eca0-4a40-8531-4ac9b27f3515.png" width="700">
</p>

- **Virtualization software**
  - _Hypervisor_: also known as a _virtual machine monitor_ (VMM), is software that creates and runs VMs and shares the host's resources (CPU, RAM, disk) between them. There are two types:
    - _Type 1_ (bare-metal): runs directly on the hardware, e.g., VMware ESXi, Microsoft Hyper-V, KVM and Xen. Used in data centers and the cloud.
    - _Type 2_ (hosted): runs as an application on top of a host OS, e.g., Oracle VirtualBox and VMware Workstation.
  - _Container engine_: software that accepts user commands, pulls images and runs containers. It relies on a _container runtime_, a lower-level component that works with the host's OS kernel to create and run the containers (e.g., containerd and runc). Popular container engines include Docker, Podman, and LXD (Canonical's manager for LXC system containers).

- **Storage space**
  - VMs virtualize an entire machine, including a full OS, so their images usually take several gigabytes. Many VMs can quickly fill up the host's disk.
  - Container images are much smaller, often just tens of megabytes. As a result, far more containers than VMs can run on the same hardware.

- **Portability**
  - VMs can be moved between physical hosts, e.g., to servers with spare capacity. However, moving a VM means copying a whole OS and its data, often several gigabytes, so it takes much longer than moving a container.
  - Containers are built once into an image (or several images, for apps made of multiple services) and run on any host with a container engine. However, a container needs a kernel of the same type: Linux containers need a Linux kernel, and Windows containers need a Windows kernel. Windows can run Linux containers through a lightweight Linux VM, such as the one used by **WSL** (Windows Subsystem for Linux), but Linux can't run Windows containers. On macOS, containers also run inside a Linux VM.
 
- **Scalability** 
  - VMs can be scaled by giving them more resources or by adding more VMs. Since each VM runs its own OS, each new instance uses much more memory and storage than a container.
  - Containers are lightweight and start in seconds or less, so they scale quickly. An orchestrator, such as Kubernetes, can automatically add or remove container instances based on load.

- **Performance**
  - VMs are needed when an application requires a full OS, or a different OS than the host. However, each guest OS adds memory and CPU overhead, and VMs take longer to boot, build and update.
  - Containers run as regular processes on the host kernel, so they have near-native performance, small memory footprints and fast startup. They also reduce hardware, licensing and server costs, since fewer VMs are needed.

- **Maintainability**
  - The OS of each VM must be patched and updated separately, which takes a lot of effort when there are many VMs.
  - Containers are usually rebuilt from an image definition (e.g., a Dockerfile) instead of being patched in place, which makes them easier to update and keep consistent.

- **Security**
  - Each VM has its own kernel, and the hypervisor strongly isolates VMs from each other and from the host. A compromised VM rarely affects other VMs. VM snapshots also let you roll back to a known clean state, e.g., after a malware infection.
  - All containers share the host's kernel. A kernel vulnerability or a misconfiguration (e.g., a privileged container) can let an attacker escape a container and take over the host and the other containers. Also, public images from container registries may contain vulnerabilities or malware, so use trusted images and scan them.
  
_In summary:_

|                         | Storage space | Portability | Scalability | Performance | Maintainability | Security |
| ----------------------- | :-----------: | :---------: | :---------: | :---------: | :-------------: | :------: |
| _Virtual&nbsp;machines_ |       ⭐       |     ⭐⭐      |      ⭐      |     ⭐⭐      |        ⭐        |   ⭐⭐⭐    |
| _Containers_            |      ⭐⭐⭐      |     ⭐⭐      |     ⭐⭐⭐     |     ⭐⭐⭐     |       ⭐⭐⭐       |    ⭐⭐    |

Containers are a great fit for short-lived tasks and microservices. VMs are better for long-running workloads that need a full OS, a different kernel, or stronger isolation. The two are often combined: in the cloud, containers usually run inside VMs.

## Related Topics

For hands-on usage of container engines and orchestrators, see [Container Engines](../Infrastructure/Containerization/Container%20Engines.md) (Docker) and [Container Orchestration](../Infrastructure/Containerization/Container%20Orchestration.md) (Kubernetes).
