# What and Why are VMs?
Virtual machines, VMs, are most commonly discussed in the plural. A VM is a package of hardware assets that behaves as if it's a single computer. It's much faster than an emulator -- which reproduces the behavior of hardware in software -- because a VM is using real hardware, although it might be hardware from multiple computers, and/or from disk controllers and network appliances that aren't really general-purpose computers at all.

VMs came into being before the cloud; they were how you addressed hardware in a Beowulf cluster, or in grid computing. When the cloud was invented -- initially as a purely IaaS cloud -- VMs were the first form of compute made available for it.

Today, VMs are showing their age as a solution; cloud-native forms of compute are much more efficient for most tasks. But VMs still have quite a few niches that cloud-native compute isn't on track to challenge. Their role isn't what it used to be, but their place in the cloud ecology is secure.

## Hypervisors
[Hypervisors](https://en.wikipedia.org/wiki/Hypervisor) are the software that oversees a VM or a group of VMs. This odd term comes from the name "supervisor," an alternate name for an OS kernel; a hypervisor is a supervisor of supervisors.

Hypervisors were originally software that ran on a single server, which created multiple virtual machines. With the development of [cluster](CloudPhilosophy-Overview-History#early-1990s-virtualization-beowulf-cluster-computing) and [grid](CloudPhilosophy-Overview-History#late-1990s-grid-computing) computing, and then of [the cloud itself](CloudPhilosophy-Overview), it became routine to have a hypervisor running on a virtualized server composed of multiple physical servers.

VMs in the cloud might use physical hardware located in different servers, or even in different data centers, but each VM will always have a single hypervisor, which in turn has one or more VMs.

## Use Cases
### Lift-and-Shift and Legacy Applications
When you do a lift-and-shift of an existing VM-based solution into the cloud, the result is a VM-based IaaS cloud.

Some companies choose to stop there, because refactoring is slow, expensive, and risky. You might have no way of knowing what the full requirements for your system are, because key people have retired or certain requirements were never written down. The cost savings of reworking your system into a modern language and software architecture, and taking advantage of cheap, cloud-native general-purpose compute, might be outweighed by the expense and risk of refactoring. Refactoring might be entirely impossible, because it would take away personnel necessary to implement changing regulatory requirements. In this sort of situation, your cloud estate will continue to use VMs indefinitely, but this is an afterthought.

And even if a refactor is possible -- even if your system is well-documented and well-understood, and can be refactored with confidence -- you'll certainly be in VMs for a time. Areas of the system that haven't yet been refactored will remain in VMs; refactored ones might also remain in them, for reasons discussed below.

And whether in VMs or in some other compute architecture, your lifted-and-shifted software estate will enjoy the benefits of an IaaS cloud: resilience; turn-key solutions for load-balancing software and parts of network security; not having to maintain and secure your own physical infrastructure; and not having hard-to-value, depreciating servers on your books.

### Custom Drivers and OS Configurations
Azure cloud-native compute lives in what it thinks are Windows and Linux environments, but always ones with standard configurations and drivers. If you need custom OS configuration or custom drivers, your only way to get them -- at least as of this writing in 2026 -- is through VMs.

### Third-Party Legacy Software
If your software, even fully modernized, needs some piece of legacy software (including old versions of Oracle or SAP), you need a VM in which to run it. It may be that the VM has only a narrow task, and most of your work is done in cloud-native compute; but you still need a VM.

### Small, Slow, Steady Work
[Containers](Azure-Implement-Native-Containers) can get expensive, if there's a job you need to do that will be running for a while. As noted [in that article](Azure-Implement-Native-Containers#an-aci-isnt-a-vm), it's sometimes more cost-efficient to use a VM.

### Hybrid Clouds and Data Center Extension
If you have data centers and you're comfortable with keeping and maintaining them, you can set up a hybrid cloud, where you handle baseline load and send workloads out to Azure when demand is high. This is most often done with VMs, so that you can seamlessly use the same software in your own data centers and in the Azure cloud.

### Hybrid-Cloud Disaster Recovery
For hybrid-cloud customers, Azure offers a turn-key disaster recovery solution, ASR, Azure Site Recovery. This requires VMs.

### Software Development and Testing
Software development, and especially software testing, has a way of leaving a computer in a strange state. You're better off doing it on a VM, and throwing it away when the work is complete -- spinning it down and spinning up a new one. CI/CD teams are particularly likely to go through a lot of VMs. And this is as true in the Azure cloud as it is anywhere else.

Azure offers a VM size family, Burstable, which is particularly well suited for software development and testing work.

### Network Virtual Appliances
Network Virtual Appliances (NVAs) are the narrowest VM use case, but they're present in just about every cloud estate: if you need a dedicated network appliance for an Azure-internal network, you need a VM in which to run it. Because of this, even the newest greenfield cloud estate will always have a few VMs.

NVAs are discussed in more detail in [Filtering Network Traffic](Azure-Networking-Filtering#Network-Virtual-Appliances)

### Specialized Workloads
Certain tasks require specialized hardware, which you can't get in the form of cloud-native compute:

#### GPU Workloads
GPUs are used for six families of tasks:
* Graphics rendering
* Video encoding
* Physics simulations
* Other big-data analysis
* AI training
* Cryptocurrency mining

Cryptocurrency mining is forbidden in the Azure cloud, by its TOS; but the other four are all permitted. All of them require GPUs, and therefore all four require VMs.

SETI@Home is an example of an "other big-data analysis" task; Folding@Home is a case of physics simulations. Both are technically a form of [cluster computing](CloudPhilosophy-Overview-History#early-1990s-virtualization-beowulf-cluster-computing), and are worth remembering as a form of [parallelism](Azure-Implement-Architectures-ParallelismConcurrency). [Azure VM Scale Sets (VMSS)](Azure-Implement-VMs-Deployment#vm-scale-sets) perform dispatching in ways similar to these projects.

#### High-performance computing, HPC
High-performance computing (HPC) is the conceptual descendant of the Cray supercomputers that appeared in _Jurassic Park_, and it really is used in genetics research. It's also used in climate modeling, robotics development, and simulation of very complex physical subjects: wind tunnels, car crashes, and the like. It even has applications in pharmacology, where it simulates molecular interactions, allowing new drugs to be developed quickly.

HPC has many performance constraints not present even in ordinary GPU workloads; but Azure can deliver this service, and provides a specialized family of VMs for HPC tasks. These VMs will most often be deployed in [Scale Sets](Azure-Implement-VMs-Deployment#vm-scale-sets), since the work is highly parallelized.

#### Regulatory Compliance
Sometimes regulations will require data to never leave the borders of a particular country; or will require it to always be encrypted. Azure provides dedicated regulatory-compliance VMs, which, together with suitable choices for your [storage options](Azure-StorageTypes), can ensure that you'll meet these regulations.

Azure provides software-level awareness of many compliance regimes, together with a [compliance view](Azure-MgmtGov-Policy#compliance-view) in the [Azure Policy](Azure-MgmtGov-Policy) management package.

## When Not to Use VMs
If you're a young organization doing greenfield development, not facing regulatory requirements, without any particular quantity of legacy code, VMs are the wrong solution, except for specialized tasks that only they can do. You're better off with a PaaS solution, designing for microservices or a serverless architecture from day one.

Likewise, after a successful lift-and-shift into the cloud, most organizations are better off refactoring over time, moving parts of their solution out of VMs and into more Azure-friendly idioms.

But VMs aren't simply an obsolete solution, and [containers](Azure-Implement-Native-Containers) aren't simply a newer, better one. For a sense of how they fit together, see the discussion of [right-sizing compute](Azure-MgmtGov-CostManagement-BeforeDeployment#right-sizing-compute) in [Cost Management Before Deployment](Azure-MgmtGov-CostManagement-BeforeDeployment).

# Configuring VMs
## Size Families
As of this writing in July 2026, Azure provides seven "size families" of VM, which are about role and hardware characteristics more than size.
### B -- Burstable
Good for tasks where the usual processing power will be low, but there will be spikes of intense activity. (For example, software-development tasks with a human in the loop, like software development, QA/UAT testing, and looking for bugs on one particular configuration or hardware architecture.)

These are very billing-efficient VMs: they accumulate "CPU credits" while they're at low utilization, and then spend them during spikes.
### D -- General-Purpose.
Good for Web servers, microservices, and small-to-medium app servers.
### E -- Memory-Optimized.
High RAM-to-CPU ratio; good for VMs with large analytics workloads, in-memory databases, or large caches.
### F -- Compute-Optimized.
High CPU-to-RAM; good for CPU-intensive applications; used for [HPC](Azure-Implement-VMs#High-performance computing, HPC). Data compression and decompression, media encoding, game servers, scientific simulations, and financial modeling are use cases where Compute-Optimized makes sense.
### M -- Large Memory Footprint.
Good for hosting a large enterprise database. (M is for Massive Memory.)
### L -- Storage-Optimized.
Good for VMs which will be hosting a database and doing a lot of I/O in it. L-type VMs should be used to host Cassandra, ElasticSearch, and NoSQL databases. They should also be used to host MUMPS, which uses B-tree database that gives extremely high performance, and therefore encourages programs with many small reads and writes. (In the late 2000s, the fastest SQL system on the market was Intersystems Caché, used in a configuration where it implemented an SQL database in MUMPS.)
### N -- GPU-enabled.
Necessary for graphics rendering, video encoding, and other [GPU-enabled tasks](Azure-Implement-VMs#GPU Workloads).

Scientific computing normally needs either N or F, depending on the task at hand and the software you're using.

## Deploying VMs
This is a two-step process.

First, create a template, which Azure calls a VM Image. This contains an OS, Web hosting components, and other necessary software.

Then, deploy one or more VMs from that image, or set up a software rule for when they'll be deployed. "Flashing" is a hardware term, but deploying a VM from a template is the software version of flashing.

# Structuring teams for working with VMs
VM solutions normally need three teams:

* One to maintain the golden image (note how the VA also speaks of a gold copy of VistA)
* One to deploy VMs from it
* One (Ops/SRE) to monitor and scale VMs