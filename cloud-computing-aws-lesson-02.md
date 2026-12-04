# Cloud Computing & AWS – The Production Engineer's Playbook

> **CHAPTER 01 · CLOUD COMPUTING FUNDAMENTALS**
>
> # Lesson 02: Virtualization – The Foundation of Cloud Computing

## 1. What is Virtualization?

Your understanding is correct. Let's refine it into a technical definition.

**Virtualization is a technology that allows us to create multiple virtual computing environments (Virtual Machines) on a single physical machine by sharing its underlying hardware resources.**

Instead of requiring separate physical computers for different operating systems or applications, virtualization allows multiple isolated virtual machines to run on the same physical hardware.

Each virtual machine can have its own:
- Operating system.
- CPU allocation.
- RAM allocation.
- Virtual hard disk.
- Network interface.
- Applications and dependencies.

### Simple example

Imagine you have one physical computer with:

- 16 CPU cores.
- 64 GB RAM.
- 1 TB SSD storage.

Using virtualization, you can create three virtual machines:

![Virtualization one physical server with three virtual machines and a hypervisor](images/virtualization-overview.png)

| Resource | VM 1 | VM 2 | VM 3 |
|---|---:|---:|---:|
| CPU allocation | 4 cores | 4 cores | 4 cores |
| RAM | 16 GB | 16 GB | 16 GB |
| Storage | 200 GB | 200 GB | 200 GB |
| Operating System | Ubuntu | Windows | CentOS |

All three virtual machines run on the same physical computer.

**Important:** These are illustrative allocations. CPU and memory allocation methods depend on the hypervisor. Allocated CPU cores may be virtual CPUs rather than dedicated physical cores.

## 2. Why Do We Need Virtualization?

Before virtualization became widely adopted, organizations often needed separate physical servers for different applications.

For example:

- Server 1: PHP application.
- Server 2: MySQL database.
- Server 3: Node.js application.
- Server 4: Testing environment.

This created several problems:

1. Hardware was expensive.
2. Physical resources were underutilized.
3. Scaling required purchasing more servers.
4. Hardware maintenance was complicated.
5. Different operating systems required separate machines.

Virtualization solves many of these problems by allowing multiple isolated environments to share the same physical hardware.

### Benefits of virtualization

| Benefit | Explanation |
|---|---|
| Resource utilization | Uses available CPU, RAM, and storage more efficiently |
| Isolation | Each VM operates independently |
| Cost reduction | Reduces the need for separate physical servers |
| Flexibility | Run different operating systems on one machine |
| Scalability | Create additional VMs when resources are available |
| Portability | VMs can often be moved between compatible hosts |
| Testing | Create isolated development and testing environments |

## 3. How Does Virtualization Work?

The key component responsible for virtualization is called a **Hypervisor**.

A hypervisor is software or firmware that creates and manages virtual machines and allocates physical hardware resources to them.

![Hypervisor virtualization architecture showing physical hardware, hypervisor, and guest virtual machines](images/hypervisor-architecture.png)

The architecture works like this:

1. A physical machine provides CPU, RAM, storage, and networking.
2. The hypervisor runs on or above the physical hardware.
3. The hypervisor creates virtual machines.
4. Each VM receives virtualized hardware resources.
5. Each VM runs its own guest operating system.
6. Applications run inside their respective operating systems.

**Example:**

You can run Ubuntu and Windows simultaneously on your Mac or Windows computer using virtualization software.

The two operating systems run independently, even though they share the same physical machine.

## 4. Hypervisor – The Core of Virtualization

A hypervisor is also called a Virtual Machine Monitor (VMM).

It manages the virtual machines and coordinates access to physical hardware resources.

There are two major types of hypervisors.

### 4.1 Type 1 Hypervisor – Bare-Metal Hypervisor

A Type 1 hypervisor runs directly on physical hardware without requiring a general-purpose host operating system underneath it.

![Type 1 bare-metal hypervisor architecture with hardware and multiple guest operating systems](images/type-1-hypervisor.png)

**Architecture:**

```text
Physical Hardware
       |
       v
Type 1 Hypervisor
       |
       +---- VM 1 (Linux)
       |
       +---- VM 2 (Windows)
       |
       +---- VM 3 (Linux)
```

**Examples:**
- VMware ESXi.
- Microsoft Hyper-V (hypervisor architecture).
- Xen.

**Where is it used?**

- Enterprise data centers.
- Server virtualization.
- Cloud infrastructure.
- Production workloads.

### 4.2 Type 2 Hypervisor – Hosted Hypervisor

A Type 2 hypervisor runs as an application on top of an existing host operating system.

![Type 2 hosted hypervisor architecture with host operating system and guest virtual machines](images/type-2-hypervisor.png)

**Architecture:**

```text
Physical Hardware
       |
       v
Host Operating System
       |
       v
Type 2 Hypervisor
       |
       +---- VM 1 (Ubuntu)
       |
       +---- VM 2 (Windows)
```

**Examples:**
- Oracle VirtualBox.
- VMware Workstation.
- VMware Fusion.

**Where is it used?**

- Local development.
- Learning Linux.
- Testing applications.
- Running multiple operating systems on a laptop.

### 4.3 Type 1 vs Type 2 Hypervisor

| Factor | Type 1 | Type 2 |
|---|---|---|
| Runs on | Physical hardware | Host OS |
| Additional host OS | Not required | Required |
| Performance overhead | Generally lower | Generally higher |
| Usage | Enterprise and cloud | Desktop and development |
| Examples | ESXi, Xen | VirtualBox, VMware Workstation |

**Interview question:** Which hypervisor is generally preferred for enterprise production infrastructure?

**Answer:** Type 1, because it runs directly on hardware and is designed for server virtualization.

---

## 5. Virtual Machine (VM)

A Virtual Machine is a software-based representation of a physical computer.

It behaves like an independent computer with virtual CPU, memory, storage, network interfaces, and an operating system.

### Components of a VM

| Component | Purpose |
|---|---|
| vCPU | Virtual processing capacity |
| vRAM | Allocated virtual memory |
| Virtual Disk | Stores operating system and application data |
| Virtual NIC | Provides network connectivity |
| Guest OS | Operating system running inside VM |
| Hypervisor | Manages the virtual machine |

### Practical example: Running Ubuntu inside your Mac

Suppose your primary operating system is macOS, but your PHP application needs an Ubuntu environment.

You can:

1. Install VirtualBox or VMware Fusion.
2. Download an Ubuntu ISO image.
3. Create a virtual machine.
4. Allocate CPU and RAM.
5. Create a virtual disk.
6. Install Ubuntu.
7. Install PHP, Nginx, MySQL, and other dependencies.

Now you have an Ubuntu environment running inside your Mac without installing Ubuntu directly on your physical hardware.

## 6. Virtualization vs Containerization

This is a very important concept for backend developers.

You may already be familiar with Docker. Docker uses containerization, which is different from traditional hardware virtualization.

![Virtual machines versus Docker containers architecture comparing guest operating systems with shared host kernel](images/vm-vs-containers.png)

### 6.1 Virtualization

Each VM has its own guest operating system.

For example:

```text
Physical Hardware
       |
    Hypervisor
       |
  +----+----+
  |         |
 VM 1      VM 2
  |         |
Ubuntu    Windows
  |         |
PHP       Node.js
```

### 6.2 Containerization

Containers isolate applications and their dependencies while sharing the host operating system kernel.

For example:

```text
Physical Hardware
       |
    Host OS
       |
 Container Runtime
       |
  +----+----+
  |         |
Container  Container
  1          2
  |          |
 PHP       Node.js
```

### 6.3 VM vs Container

| Factor | Virtual Machine | Container |
|---|---|---|
| Virtualization level | Hardware | OS-level |
| Operating system | Separate guest OS per VM | Shares host kernel |
| Size | Generally larger | Generally smaller |
| Startup | Usually slower | Usually faster |
| Isolation | Separate guest OS boundary | Process/container isolation |
| Resource usage | Generally higher | Generally lower |
| Examples | VMware, VirtualBox | Docker, containerd |

**Important:** Containers are not simply lightweight VMs. They use operating-system-level isolation mechanisms and share the host kernel.

For example, Docker containers on Linux share the Linux kernel. Docker Desktop on macOS runs Linux containers inside a Linux VM because macOS does not provide a Linux kernel.

---

## 7. How Does Virtualization Relate to AWS?

Now let's connect virtualization with cloud computing.

Remember from Lesson 01:

AWS provides EC2 instances, which are virtual servers that you can launch on demand.

But how can AWS provide thousands of virtual servers to thousands of customers without requiring a separate physical server for every customer?

**Virtualization is one of the fundamental technologies that makes this possible.**

![AWS EC2 virtualization showing physical server, hypervisor, and isolated customer instances](images/aws-ec2-virtualization.png)

### Example: AWS EC2

Suppose three different companies use AWS:

- Company A launches an EC2 instance running Ubuntu.
- Company B launches an EC2 instance running Amazon Linux.
- Company C launches an EC2 instance running Windows Server.

These instances can run on shared underlying physical infrastructure while remaining isolated from each other.

Each customer sees their own virtual server and manages its own operating system and applications.

AWS manages the underlying infrastructure.

### What is AWS Nitro System?

AWS uses the **Nitro System** as the underlying platform for modern EC2 instances.

It combines dedicated hardware, software, and the Nitro Hypervisor to provide virtualization, isolation, networking, and storage capabilities.

The Nitro System offloads many infrastructure functions to dedicated hardware, helping improve performance and security isolation.

**Important distinction:**

- Virtualization is the underlying technology.
- Hypervisor manages virtual machines.
- EC2 is the AWS service that provides virtual compute instances.
- Nitro is AWS's infrastructure platform for modern EC2 instances.

Not every EC2 instance is necessarily a conventional VM: AWS also offers bare metal instance types that provide direct access to physical server hardware.

## 8. Production Scenario – Multiple Applications on One Physical Server

Imagine your company has one physical server with:

- 32 CPU cores.
- 128 GB RAM.
- 2 TB SSD.

You need to host three different environments:

1. Production application.
2. Development application.
3. Testing application.

Without virtualization, you might need separate physical machines.

With virtualization, you can create multiple isolated VMs.

![Enterprise server virtualization with separate production, development, and testing virtual machines](images/production-dev-test-vms.png)

| VM | Purpose | OS | RAM |
|---|---|---|---:|
| VM 1 | Production | Ubuntu | 48 GB |
| VM 2 | Development | Ubuntu | 32 GB |
| VM 3 | Testing | Ubuntu | 24 GB |

Remaining resources can be reserved for the host and infrastructure overhead.

### What happens if VM 1 crashes?

The other VMs can continue operating because they are isolated environments.

However, if the physical host itself fails, all VMs running on that host may become unavailable.

This is why production environments also require:

- High availability.
- Backup strategies.
- Disaster recovery.
- VM migration or failover capabilities.
- Monitoring and resource management.

**Key learning:** Virtualization provides isolation, but it does not automatically provide high availability.

## 9. Practical Tools for Virtualization

Here are some commonly used technologies.

| Technology | Purpose |
|---|---|
| VMware ESXi | Enterprise Type 1 hypervisor |
| VirtualBox | Desktop virtualization |
| VMware Fusion | Virtualization on Mac |
| KVM | Linux kernel-based virtualization |
| Xen | Hypervisor |
| Hyper-V | Microsoft virtualization technology |
| QEMU | Machine emulation and virtualization |
| Docker | Containerization, not a traditional VM hypervisor |

### Useful commands

If you are experimenting with local VMs using VirtualBox, these commands are useful.

```bash
# List available virtual machines
VBoxManage list vms

# Show running virtual machines
VBoxManage list runningvms

# Show host system information
VBoxManage list hostinfo

# Show details of a VM
VBoxManage showvminfo "Ubuntu-Server"

# Start a VM in headless mode
VBoxManage startvm "Ubuntu-Server" --type headless

# Gracefully shut down a VM
VBoxManage controlvm "Ubuntu-Server" acpipowerbutton
```

These commands require VirtualBox and its `VBoxManage` CLI to be installed.

For Linux systems using KVM, you may encounter:

```bash
# Check CPU virtualization support
lscpu | grep Virtualization

# List virtual machines
virsh list --all

# Show virtualization information
virt-host-validate
```

These are useful when working with Linux-based virtualization environments.

---

## 10. Important Terminology – Quick Revision

| Term | Meaning |
|---|---|
| Virtualization | Creating virtual computing environments using physical hardware |
| Physical Machine | Actual computer/server hardware |
| Virtual Machine | Software-based computer |
| Hypervisor | Software/firmware that manages VMs |
| Type 1 Hypervisor | Runs directly on physical hardware |
| Type 2 Hypervisor | Runs on top of a host OS |
| Host OS | Operating system of the physical host |
| Guest OS | Operating system inside a VM |
| vCPU | Virtual CPU assigned to a VM |
| vRAM | Virtual memory assigned to a VM |
| Virtual Disk | Software-based storage for a VM |
| Containerization | OS-level application isolation |
| Nitro System | AWS platform for EC2 infrastructure |

## 11. Common Interview Questions

**Q1. What is virtualization?**

Virtualization is a technology that allows multiple isolated virtual machines to run on a single physical machine by sharing its hardware resources.

**Q2. What is a hypervisor?**

A hypervisor is software or firmware that creates, manages, and allocates hardware resources to virtual machines.

**Q3. What is the difference between Type 1 and Type 2 hypervisors?**

Type 1 runs directly on physical hardware, whereas Type 2 runs on top of an existing host operating system.

**Q4. Can multiple operating systems run on one physical machine?**

Yes. Virtualization allows different operating systems to run simultaneously inside separate virtual machines, subject to hardware and hypervisor compatibility.

**Q5. What is the difference between virtualization and containerization?**

Virtualization creates separate virtual machines with guest operating systems, while containerization isolates applications and shares the host operating system kernel.

**Q6. How does AWS use virtualization?**

AWS uses virtualization technologies and the Nitro System to provide isolated compute environments through services such as EC2.

**Q7. Does virtualization provide high availability?**

No. Virtualization provides resource abstraction and isolation. High availability requires additional infrastructure, redundancy, and failover mechanisms.

---

## 12. Practical Exercises

Before moving forward, try these:

1. Explain virtualization using a real-world physical server example.
2. Explain how three VMs can run different operating systems on one physical machine.
3. Draw the architecture of Type 1 and Type 2 hypervisors.
4. Explain the difference between VMs and Docker containers.
5. Explain how virtualization makes AWS EC2 possible.
6. What happens if the physical host running multiple VMs fails?

---

## Lesson 02 – Completion Summary

**Lesson content prepared**

You have covered:

- Virtualization fundamentals.
- Why virtualization is required.
- Hypervisor architecture.
- Type 1 vs Type 2 hypervisors.
- Virtual machines and their components.
- Virtualization vs containerization.
- AWS EC2 virtualization.
- AWS Nitro System.
- Production virtualization scenarios.
- Virtualization tools and commands.

**Next lesson: Lesson 03 – Virtual Machines, Containers & Docker Fundamentals**

We will explore how virtual machines are provisioned, how operating systems interact with hardware, container architecture, Docker Engine, images, containers, and how these technologies fit into AWS.

---

## Lesson 02 – Completion Summary and Progress

| Lesson | Topic | Status |
|---|---|---|
| 01 | Introduction to Cloud Computing | Completed |
| 02 | Virtualization | Completed |
| 03 | Virtual Machines & Containers | Upcoming |
