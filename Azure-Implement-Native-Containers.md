# What Are Containers?
## Origins
Containers began as a way of solving a Unix-specific problem: operating systems that shared the same kernel, but had different non-kernel configurations. (For example, all variants of Linux share the GNU/Linux kernel, but make different choices beyond the kernel level.) This made programs for Unix-like systems infamous for being "a rat's nest of #ifdefs"; and it was why they were generally distributed as source code rather than binaries.

The solution to this problem, the way to allow distributing binaries on Unix-like systems, was to give a program compiled for one variant a "container" that looked like that variant, even as the computer in question was running a different variant. With containers, you could run a Ubuntu or Red Hat binary on Debian -- although you couldn't run a BSD or Windows program on Debian, not with a container alone.

Containers seemed to be a narrow solution to a narrow problem, fated to never leave the Unix world. (Windows faced the similar problem of "DLL Hell," but ultimately solved it by shipping large numbers of DLLs and de-emphasizing their use.)

But part of creating a container was giving the containerized program a slice of the host machine's compute. Why did that host machine have to be a particular server or desktop? Why couldn't it be a cloud?

Experiments with containers in the cloud revealed that they were a perfect fit. Cloud providers took their vast amount of compute and turned it into a back-end for container software, of which Docker and Kubernetes are the most famous types.

Containers are now the standard way of deploying compute in the cloud: lighter-weight than a VM, but similarly able to address a subset of the host machine's compute. And even before they were repurposed for cloud use, containerization software was already very mature.
## Architecture
A container architecture contains three parts: Container, Container Runtime, and Container Host.
### Container
A Container is a single program, plus its dependencies: its runtime, libraries, configuration, environment variables, and filesystem. The app must expect a runtime environment that's built on the same kernel as the Container Host's. (The Azure cloud, despite being made by Microsoft, presents a Linux kernel to its containerized software.)
### Container Runtime
A Container Runtime, like Docker or Kubernetes, abstracts away many differences between distribution and the next, provided they share a kernel. (It can abstract away filesystem and library differences, but not kernel, system call, or OS-family ones.)

It accommodates any number of Containers, which can run programs written for different OSes. A single Container Runtime can run Ubuntu and Debian apps, but not Windows or BSD.

A container runtime also has a control and administration front-end, like Docker CLI.
### Container Host
The Container Host is the host machine (or VM, or cloud) on which the Container Runtime is running. Its kernel determines which other OSes can be containerized on this machine.

In the Azure cloud, the Container Host is always the Azure cloud itself.

# Recommended Use Cases
When creating a substantial greenfield system, containers are the optimal choice. Create [microservices](Azure-Implement-Architectures-Microservices) -- each microservice having 4-10 full-time developers, plus supporting staff -- and run each microservice in its own container. Or rather, make each microservice its own template, and spin up more or fewer containers running that template, in response to load.
## Why Containers instead of VMs?
Containers have the following advantages over VMs:
* They're "lighter-weight." They use less compute on overhead, and so they can either do more of your business-specific work for the same amount of compute, or cost you less money for the same amount of work.
* Containers are perfectly suited to microservices, where VMs are a bit heavy-weight for them.
* Containers scale more quickly and conveniently than VMs. Instances in a [VM Scale Set](Azure-Implement-VMs-Deployment#vm-scale-sets) will always be slower to create, and less responsive, than instances in an equivalent "pod" of containers.
* Two containers with the same configuration will always be the same runtime environment, while VMs have a risk of becoming out-of-date or having an unusual configuration.
    * (If you have a legacy system, "out-of-date" and "unusual configuration" are the entire point! They're why you'll want VMs instead of containers. But if you don't need any particular configuration that Azure doesn't provide, the flexibility to run an arbitrary configuration is more likely to cause harm than good.)
# Azure's Container Solutions
Azure provides three forms of containerization:
## Azure Container Instances (ACI)
Azure Container Instances (ACI) are the smallest and simplest kind of containerized compute in Azure: a [PaaS](CloudPhilosophy-TypesAndEstates#paas) container for a single copy of a single program.

You provide the Container Instance and the containerized program; the Azure cloud acts as a simple Container Runtime, as well as Container Host.

This is best used for a small-scale, short-lived, or straightforward task: the sort of thing that would get a [single VM](Azure-Implement-VMs-Deployment#single-vm), instead of a [VM Scale Set](Azure-Implement-VMs-Deployment#vm-scale-sets), if you were using VMs.
### An ACI Isn't a VM
This said, a singular Container Instance isn't equivalent to a single VM. If you have a small burst of work to do -- a program to compile or a DevOps task to carry out -- you want a Container Instance; but if you have a small but steady task, that the estate will be plugging away at for a while, you want a singular [VM](Azure-Implement-VMs), with a [Reservation](Azure-MgmtGov-CostManagement-CostOptimizations#Reservations) or a [Savings Plan](Azure-MgmtGov-CostManagement-CostOptimizations#Savings-Plans) for cost efficiency. Container Instances can get expensive.

## Azure Container Apps (ACA)
Azure Container Apps are a more elaborate version of Azure Container Instances; think of it as the container version of a [VM Scale Set](Azure-Implement-VMs-Deployment#vm-scale-sets). An ACA deployment runs a copy of Kubernetes under the hood, as your Container Runtime, but you can't control or reconfigure the Kubernetes deployment.

You give ACA a template, and it runs as many containerized copies of that template as it needs to: a minimum of one, a maximum of "as many as your budget constraints allow it to spin up." ACA handles load balancing and scaling among them.

This means that ACA is a serverless container platform. You don't set up its infrastructure, and Azure automatically handles scaling in response to demand.
## Azure Kubernetes Services (AKS)
AKS gives you a [Kubernetes](https://kubernetes.io/) instance running in the cloud, as your Container Runtime, and gives you full control over it.

(Although it's a [PaaS](CloudPhilosophy-TypesAndEstates#paas) kind of "full control." Microsoft continues to manage the Kubernetes instance: applying patches and updates, and monitoring its cluster health, which is equivalent to [service health](https://github.com/dkimball-km/km-sample/wiki/Azure-MgmtGov-Tools-ServiceHealth).)

You choose which templates to create containers from, and set the limits for each of these template types. You have access to the full range of Kubernetes deployment options.

If you're deploying a complex fleet of containers -- several that want to run as a single instance apiece, along with one or more templates that you'll want to deploy parallel copies of in response to demand -- then you'll want the fine-grained control that AKS provides, and the complexity will be an acceptable tradeoff.
### Kubernetes Pods
Kubernetes Pods are a parallel set of containers which Kubernetes creates, destroys, and [balances work among](Azure-Networking-Performance-LoadBalancer), much like a [VM Scale Set](Azure-Implement-VMs-Deployment#vm-scale-sets).
# Standardization
Modern containers use an integrated standard called OCI, the Open Container Initiative. This allows Docker to run containerized-software templates originally created for Kubernetes, and vice-versa. The Azure cloud only uses Kubernetes for its containerization, but because of OCI, this doesn't create a risk of lock-in.