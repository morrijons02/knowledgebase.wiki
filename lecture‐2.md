# Virtualization

## Lecture Topics Covered

- Visualization / Virtualization
  - Virtualization concept and analogy
  - Isolation and sandboxing
  - Multi-tenancy
  - Resource utilization, cost savings, flexibility and agility
- Host Machine / OS
- Guest Machine / OS (Virtual Machine)
- Hypervisor (Virtual Machine Monitor / VMM)
- Orchestration
- Types of Hypervisors
  - Type 1 (Bare-Metal)
  - Type 2 (Hosted)
- Virtualization Methods
  - Full Virtualization
  - Hardware-Assisted Virtualization
  - Paravirtualization
  - OS-Level Virtualization (Containerization)
  - Emulation
- Full Virtualization
  - How it works
  - Hardware assistance (Intel VT-x, AMD-V)
  - Cons
- Paravirtualization / Hybrid Virtualization
  - How it works
  - Hypercalls
  - Key idea
  - Cons
- Emulation
  - How it works
  - Key idea
  - Cons

---

## Virtualization

Virtualization is a series of technologies that allows dividing physical computing resources into a series of virtual machines, operating systems, processes or containers.

- **Key Idea:** Abstracting physical resources, allowing them to be shared or replicated in software.
- **Analogy:** A large apartment building (physical server) with many individual apartments (virtual machines), each with its own utilities and inhabitants, but sharing the same underlying structure.

### Benefits and Uses

- **Isolation:** Keeps threats and crashes contained.
- **Sandboxing:** Safely tests unknown code or files.
- **Multi-tenancy:** Separates strangers on shared hardware.
- **Resource Utilization:** Improves use of available computing resources.
- **Cost Savings:** Reduces the need for physical hardware.
- **Flexibility and Agility:** Makes it easier to deploy and manage computing environments.

## Host Machine / OS

- The physical machine the hypervisor runs on.
- Any operating system installed directly on it.

## Guest Machine / OS (Virtual Machine, VM)

- An isolated computer system running on the host.
- Has its own virtual CPU, RAM, disk, network and OS.

## Hypervisor (Virtual Machine Monitor, VMM)

- The software layer that creates, runs and manages virtual machines.
- Acts as a mediator between the virtual machines and the physical hardware.

## Orchestration (Orchestrator)

- Automates deploying, scaling and networking containers.
- Operates across many hosts, for example Kubernetes.

## Types of Hypervisors

### Type 1 Hypervisor (Bare-Metal Hypervisor)

- Runs directly on the host hardware, without an underlying operating system.
- Examples:
  - VMware ESXi
  - Microsoft Hyper-V
  - Citrix XenServer
  - KVM
- Primarily used to run and manage virtual machines.
- Generally considered more secure due to a smaller underlying software layer.

### Type 2 Hypervisor (Hosted Hypervisor)

- Runs as an application on top of a conventional host operating system.
- Examples:
  - Oracle VirtualBox
  - VMware Workstation
  - KVM

- More flexible because it operates within an existing operating system.

## Virtualization Methods

### Full Virtualization

- Hypervisor fully simulates hardware.
- Guest OS runs unmodified.

### Hardware-Assisted Virtualization

- Leverages special CPU instructions, such as Intel VT-x and AMD-V, to accelerate virtualization.

### Paravirtualization

- Guest OS is modified or aware that it is virtualized.
- Communicates directly with the hypervisor.

### OS-Level Virtualization (Containerization)

- Shares the host OS kernel.
- Isolates applications within containers.

### Emulation

- Simulates an entire hardware platform.
- Often used for different CPU architectures.

## Full Virtualization

### How It Works

- Hypervisor simulates all hardware components for the guest OS.
- The guest OS runs unmodified, believing it has direct access to physical hardware.

### Hardware-Assisted Virtualization (Intel VT-x, AMD-V)

- Modern CPUs include features that offload much of the virtualization burden from the hypervisor.
- Significantly improves performance.

### Cons

- Higher overhead without hardware assistance.
- Resource-intensive in terms of CPU and RAM compared to lighter methods.

## Paravirtualization / Hybrid Virtualization

### How It Works

- The guest operating system is modified or uses special drivers to be aware that it is running in a virtualized environment.
- Makes special hypercalls to the hypervisor instead of directly issuing hardware instructions.

### Key Idea

- Guest OS and hypervisor cooperate to achieve better performance.

### Cons

- Requires modification or special drivers for the guest OS kernel, reducing compatibility.
- Has largely been superseded by hardware-assisted full virtualization.

## Emulation

### How it works
- Completely simulates the hardware and instruction set of a different system. The guest code is translated on the fly to run on the host’s native architecture.

### Key Idea
- Allows software designed for one type of hardware to run on entirely different hardware.

### Cons
- Very high performance overhead due to constant instruction translation.


## Layer of Risk tied to Virtualization

* Virtualization abstracts physical hardware, but introduces new attack vectors.
* Multiple workloads (VMs/Containers) share a single physical host.
* A Security breach can have a wider impact than on isolated physical machines.
* Understanding these risks is crucial for secure infrastructure.


## Security Challenges While *Inside* a guest

### VM/Container Escape

Out of guest and on to the host, see [CVE-2024-21626](https://www.cve.org/CVERecord?id=CVE-2024-21626)

### Hypervisor Vulnerabilities

One flaw in the shared layer affects every guest, see [XSA-523](https://xenbits.xen.org/xsa/advisory-523.html)

### Resource Exhaustion

One guest consuming all the resources that should be shared, see [XSA-509](https://xenbits.xen.org/xsa/advisory-509.html)

## Security Challenges While *Outside* a guest

### Management Plane

The console already is the host, see following:

* [CVE-2023-34048](https://www.cve.org/CVERecord?id=CVE-2023-34048): vCenter out-of-bounds write network-reachable, CISA-listed.
* [CVE-2024-37085](https://www.cve.org/CVERecord?id=CVE-2024-37085): ESXi trusted an AD group, so AD access became host access.

### Insecure Images and Templates

Compromised on deployment, by what the base carried, see following:

* [CVE-2024-3094](https://www.cve.org/CVERecord?id=CVE-2024-3094): the xz backdoor rode in on the upstream tarball; nothing to scan for.
