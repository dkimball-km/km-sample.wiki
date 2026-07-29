# Networking
Networking is how components of your cloud estate -- whether Azure [PaaS](CloudPhilosophy-TypesAndEstates#paas) components or your own [microservices](Azure-Implement-Architectures-Microservices) -- communicate with each other. And how they communicate with the wider world.

## Azure's Network Backbone
Azure communicates with itself through a [network backbone](Azure-PhysicalImplementation#Network-Backbone), of optical fiber laid by Microsoft. This connects all Azure servers and datacenters to each other.

Azure connects to the public Internet at colocation and [Front Door](Azure-Networking-Performance-FrontDoor) facilities, but connections within your Azure cloud estate -- and connections between two Azure cloud estates -- never touch the public Internet at all.

## Connecting to Other Clouds
Connections between Azure and other clouds, like Amazon AWS and Google GCP, go over the public Internet by default; but you can set up dedicated connections with [Azure ExpressRoute](Azure-Networking-Connectivity#ExpressRoute), AWS DirectConnect, or GCP Interconnect, using a colocation facility to connect the two clouds, keeping everything more confidential.

## Security
[Security](Azure-IAS) is a closely related subject, so much so that Microsoft's training materials commingle networking and security concerns. This wiki discusses security separately from networking, but suffice it to say that everything discussed in Networking can be secured.

## [VNets (Virtual Networks)](Azure-Networking-VNets)
Networking is mainly a matter of creating [virtual networks, or VNets](Azure-Networking-VNets) within the Azure cloud's networking connections, much like how [virtual machines](Azure-Implement-VMs) and other [compute resources](Azure-Implement-Native) are created within its [compute](Azure-Implement-Compute) resources.

### Not Everything Needs a VNet
Some Azure components can communicate directly with each other, through [integration tools](Azure-Integration), without a virtual network. So not all Azure components -- and not all of your own microservices, most likely -- will need to be provisioned into a VNet at all.

And this is an advantage. If something doesn't have an [endpoint](Azure-Networking-Endpoints), it can't be hacked. At least not directly.

### [Endpoints](Azure-Networking-Endpoints)
Within a VNet, or when communicating with an outside cloud or with the wider world, an Azure service -- whether one you wrote, or a turnkey service from the Azure cloud -- communicates through endpoints. [Storage endpoints](Azure-Storage-Endpoints) are touched on above, but endpoints as a whole have [their own article](Azure-Networking-Endpoints).

An endpoint is set up as Public, Private, or Restricted. A Restricted endpoint has a public IP; but you provide a list of IP address ranges and/or VNet subnets that can access this endpoint, and Azure blocks all other traffic coming into it. This makes it less restrictive than Private, but, by default, not by much.

Azure services can be given Private Endpoints within your network (a good solution for high-security networks working with regulated data), or you can have your network communicate with the public Service Endpoint.

### Subnets
Vnets are divided into [subnets](Azure-Networking-IsolationAndSegmentation#Subnets).

This allows better security, keeping services from being able to see others that they don't need to be able to see, so that [even if part of the VNet is compromised, other parts can remain secure](Azure-IAS-IntraNetworkSecurity-DefenseInDepth).

Division into subnets also supports [load balancing](Azure-Networking-Performance-LoadBalancer) and [traffic routing](Azure-Networking-Performance-TrafficManager), important considerations for [networking performance](Azure-Networking-Performance)).