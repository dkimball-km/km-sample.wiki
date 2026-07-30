# VNets (Virtual Networks)
Everything in the Azure cloud is physically connected to everything else, using a high-bandwidth [network backbone](Azure-PhysicalImplementation#Network-Backbone) only connected to the wider Internet at certain controlled points.

But not everything in the Azure cloud can talk to everything else in it! Instead, resources are added (the term of art is "provisioned") to Virtual Networks, or VNets, giving them virtual NICs (Network Interface Controllers) within the VNet. This parceling out of a subset of the cloud's network connections is similar to how the cloud parcels out its [compute](Azure-Implement-Compute), creating [virtual machines](Azure-Implement-VMs) and other [compute resources](Azure-Implement-Native).

Nor will everything in your cloud estate will go into a single VNet. Resources in one VNet can't see or address devices in any other VNet (unless they've been added to that VNet too), so you can use VNets to segment different parts of your business. This is a form of [Isolation and Segmentation](Azure-Networking-IsolationAndSegmentation), an important task in network design.

And a small, simple cloud estate might not need a VNet at all.

## Benefits and Dangers
VNets provide the benefits that a physical network would provide:
* Internet connectivity
* allowing Azure resources within this VNet to communicate -- with each other, with on-premises resources, and with other VNets
* The ability to route and filter network traffic
* The ability to deploy an internal firewall, covering the VNet

But they also create the risks that a physical network would create:
* The danger of being hacked
* The danger of an insider accessing or changing data inappropriately
* The danger of a software problem in one microservice creating garbage or causing harm elsewhere in the VNet

The risk of hacking is slight, once Azure's powerful [security policies](Azure-IAS) are taken into account; but if a cloud resource doesn't need to be in a particular VNet, it should be kept out. No user and no service should be given access to what they don't need; this is an aspect of [Zero Trust philosophy](Azure-IAS-IntraNetworkSecurity-ZeroTrust) that can be implemented without any particular software or any extra security protocols.

## Not Everything Needs a VNet
Some Azure components can communicate directly with each other, through [integration tools](Azure-Integration), without a virtual network. So not all Azure components -- and not all of your own microservices, most likely -- will need to be provisioned into a VNet at all.

And this is an advantage. If something doesn't have an [endpoint](Azure-Networking-Endpoints), it can't be hacked. At least not directly.

### Some Resources that Need a VNet
[VMs](Azure-Implement-VMs)
[VM Scale Sets](Azure-Implement-VMs-Deployment#vm-scale-sets)
[Kubernetes (AKS)](Azure-Implement-Native-Containers#azure-kubernetes-services-aks)

### Some Resources that Can Join a VNet
These resources can be added to a VNet but don't have to be; they can communicate with other resources without a VNet connection:

[App Services](Azure-Implement-Native#azure-web-apps-app-services)
[Functions](Azure-Implement-Native#functions)
[Azure Table Storage (ATS)](Azure-StorageTypes-Databases-ATS)
[Azure SQL](Azure-StorageTypes-Databases-SQL)
[CosmosDB](Azure-StorageTypes-Databases-CosmosDB)

## Scale and Duration
Some parts of your Azure cloud estate are small and fleeting; VNets are large, long-lived, and permanent, a key part of your estate architecture. They're [Region-scale](Azure-PhysicalImplementation#Regions), and will remain in place for years or decades. Only corporate acquisitions, spinoffs, and reorganizations are likely to require VNets being created or destroyed.

## Subnets
Vnets can be further divided into [subnets](Azure-Networking-IsolationAndSegmentation#Subnets), which are discussed in their own article.

Subnets allow better security, keeping services from being able to see others that they don't need to be able to see, so that [even if part of the VNet is compromised, other parts can remain secure](Azure-IAS-IntraNetworkSecurity-DefenseInDepth).

Division into subnets also supports [load balancing](Azure-Networking-Performance-LoadBalancer) and [traffic routing](Azure-Networking-Performance-TrafficManager), important considerations for [networking performance](Azure-Networking-Performance)).