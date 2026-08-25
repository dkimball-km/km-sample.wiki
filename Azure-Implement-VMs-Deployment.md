# VM Deployment Options
Azure provides three ways of deploying VMs, once a [VM Image](Azure-Implement-VMs#deploying-vms) has been created:

## Single VM
A single VM, that runs until you manually shut it down.

This is the simplest VM deployment option, but simple means lower conceptual and administrative overhead, and often lower processing power constraints as well. And they still enjoy the [benefits of cloud hosting](CloudPhilosophy-Benefits); [security and governance](CloudPhilosophy-Benefits-SecurityAndGovernance) are often the most important for these. They have many use cases:

* Network appliances for Azure [virtual networks](Azure-Networking-VNets), used for [filtering network traffic](Azure-Networking-Filtering)
* Virtual desktops for developers and testers (remember, these should be [size family B](Azure-Implement-VMs#b----burstable), "Burstable")
* Internal tools, like Web dashboards and administrator utilities, implementing Azure's many [Management and Governance tools](Azure-MgmtGov-Tools)
* Build agents, automatically running compilers and deploying changes to your cloud estate
* Low-traffic websites
* Low-activity domain controllers
* Low-workload legacy applications
* Proof-of-concept deployments

All cloud estates will have at least a few single VMs, although modern ones will probably not have the other, more complex VM deployment modes.

## VM Scale Sets
A VM scale set automatically creates and deletes identical VMs, all derived from the same [VM Image](Azure-Implement-VMs#deploying-vms), in response to increasing and decreasing levels of activity. The VM scale set's internal dispatcher also makes sure that the VMs have roughly the same level of load.

Scale Sets are Azure's preferred way of implementing [horizontal scaling](Azure-Implement-Architectures-ParallelismConcurrency#horizontal-scaling) for VMs. They integrate with [Load Balancer](Azure-Networking-Performance-LoadBalancer) and [Azure Autoscale](Azure-MgmtGov-Tools-Monitor#Azure-Autoscale) (both of which are tools provided by Microsoft; you don't have to write them yourself) to scale up and down, and to dispatch tasks to their managed VMs. And they can be configured further; they can create VMs in response to custom levels of CPU or memory load, or other custom metrics you specify.

VM Scale Sets are valuable when the VM configuration has to change fairly often; they give you a centralized place to make configuration changes.

## VM Availability Sets
VM Availability Sets do not provide autoscaling like VM Scale Sets do. Instead, they offer ways of interacting with many permanent or semi-permanent VMs at once. They protect against "rack-level" failures (failures of a server or a server rack, within a data center), and provide uptime during planned maintenance; but, unlike [zonal VMs](Azure-Implement-VMs-Deployment#Zonal-VMs) and [scale sets with zonal distribution](Azure-Implement-VMs-Deployment#scale-sets-with-zonal-distribution), they don't offer protections against data center-level outages.

Availability Sets group their VMs by either Update Domain or Fault Domain.

### Update Domain
All VMs in an Update Domain can be rebooted together, during planned maintenance. You'll normally have multiple Update Domains, which between them cover all the VMs doing a given task; by putting identical VMs in different Update Domains, you keep them from all going down for maintenance at once.

### Fault Domains
These are VMs that share a potential point of failure: ones that have the same power source, or use the same networking resources. (In pre-cloud architectures, a VM Fault Domain was used for all VMs hosted on the same server rack.)

Where the point of an Update Domain Availability Set is to change all the VMs in the set at the same time, the point of a Fault Domain set is to keep the VMs from all doing the same thing -- namely, stopping responding -- at once.

## Alternatives to Availability Sets
Availability Sets are limited to a single [Azure Region](Azure-PhysicalImplementation). And if the Region implements multiple [Availability Zones](Azure-PhysicalImplementation), as most do, they're limited to a single zone.

There are alternative approaches that normally offer better resilience:

### Zonal VMs
All Virtual Machines exist within a specific [Availability Zone](Azure-PhysicalImplementation) within an Azure Region. If you have an Availability Set-like arrangement of mostly-permanent VMs, you can distribute them among multiple Availability Zones; this protects you against data center-level outages, in exchange for a slight loss of performance.

### Scale Sets with Zonal Distribution
A [VM Scale Set](Azure-Implement-VMs-Deployment#VM-Scale-Sets) can be configured to distribute its parallel VMs across the Availability Zones of a Region. Performance will be slightly lower, resilience much higher. This is called the Zone-Spanning model.

### Zone-Redundant Services
Azure's SQL Database, and some of its other [PaaS](CloudPhilosophy-TypesAndEstates#paas) offerings, are automatically zone-redundant within a region. They can be an alternative to zonal distribution of VMs.

### Cross-Region Redundancy
Mission-critical workloads -- whether VMs or not -- can be replicated across regions, as well as zones. This is the highest level of resilience Azure offers.