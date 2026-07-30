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

For more details, see the [VNet article](Azure-Networking-VNets).