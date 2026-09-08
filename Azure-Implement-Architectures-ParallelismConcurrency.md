# Parallelism and Concurrency
Parallelism is the ability to run multiple tasks at once, on a given piece or collection of computer hardware. Concurrency is the ability to start several tasks at once, without waiting for others to finish.

Cloud architectures use these abilities extensively. They're only fully possible when the tasks are ones that aren't dependent on each other; and when your cloud estate has been designed with concurrency in mind. They're easiest to get when your architecture is [stateless](Azure-Implement-Architectures-Stateless). For how statelessness enables parallelism and concurrency, see that article.

## Statelessness Enables Parallelism
[A stateless architecture](Azure-Implement-Architectures-Stateless) is one in which all software state is passed in an object alongside the requested change to be made, or is reconstructed on the fly, rather than any part of it living in the system itself. In such an architecture, any number of requests can be processed simultaneously -- with parallelism and concurrency -- without having to be processed in any particular order. This is a key part of successful scaling in the Azure cloud.

## Examples
[GPU](Azure-Implement-VMs#gpu-workloads) and [HPC](Azure-Implement-VMs#high-performance-computing-hpc) workloads, used with [virtual machines](Azure-Implement-VMs#what-and-why-are-vms), are good examples of parallelism-friendly tasks.

E-commerce is another good example of a parallelism-friendly task. Hundreds or thousands or (if all goes well for your company) millions of users will be logged onto your e-commerce site at once. Each of them will be viewing pages, clicking on links, adding items to their cart, making purchases; but none of their behaviors will depend on any other user's behavior. A single server or VM would struggle to keep up; but a large number of compute resources, deployed in parallel, can support their operations.

## Data and Task Parallelism
Task parallelism involves many simultaneous small tasks; e-commerce, API calls, and calls passed among [microservices](Azure-Implement-Architectures-Microservices) are textbook examples. 

Data parallelism is a single task, the analysis of a single large quantity of data, which can be split into large numbers of parallel pieces. Graphics rendering, protein folding, and other [GPU](Azure-Implement-VMs#gpu-workloads) and [HPC](Azure-Implement-VMs#high-performance-computing-hpc) workloads are cases of data parallelism.

## Implementation in Azure
Parallelism, operations on the Internet, and the cloud are highly synergistic, so Azure offers a very wide range of parallelism options:

[Azure VM Scale Sets](Azure-Implement-VMs-Deployment#vm-scale-sets), [Azure VMWare Solutions](Azure-Implement-AVS), [Azure Container Apps](Azure-Implement-Native-Containers#azure-container-apps-aca), [Azure Kubernetes Services](Azure-Implement-Native-Containers#azure-kubernetes-services-aks), [Functions](Azure-Implement-Native-Functions), and [Azure App Services](Azure-Implement-Native#azure-web-apps-app-services) all offer solutions for parallelism.

For a simple e-commerce site, developed as a greenfield application (meaning one with no existing software base to incorporate or modernize), expecting only modest traffic, [Azure App Services](Azure-Implement-Native#azure-web-apps-app-services) is probably the best choice. If the site flourishes, it will probably become necessary to rework it in terms of [Functions](Azure-Implement-Native-Functions) or [Kubernetes](Azure-Implement-Native-Containers#azure-kubernetes-services-aks).

For an application doing scientific computing, or other GPU-heavy or HPC-native tasks, [virtual machines](Azure-Implement-VMs) are the only possible choice; [VM Scale Sets](Azure-Implement-VMs-Deployment#vm-scale-sets) are suitable for straightforward tasks, but the more complex and robust [Azure VMWare Solutions](Azure-Implement-AVS) might be necessary.

### Horizontal Scaling
As a rule, Azure implements parallelism not by vertical scaling (which scales up one [compute resource](Azure-Implement-Compute)), but by horizontal scaling, which creates as many parallel compute resources as are needed. Azure's various dispatchers -- load balancers, queues, schedulers -- distribute work across these parallel resources.

## Limitations
Parallelism has its limitations. When tasks share state, or must be run sequentially; or when they depend on a shared resource (a database, in particular) with limited throughput, parallelism becomes sharply constrained or impossible. But when parallelism can be designed for, it should be; especially in greenfield development, an organization should keep an eye out for any tasks that can be parallelized.