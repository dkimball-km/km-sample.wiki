# Subnets
Beyond creating a [VNet](Azure-Networking-VNets), you may create subnets of that VNet, giving each its own private IP sub-range. You can choose, for each subnet, which other subnets within the VNet it can see.

Each [virtual NIC](Azure-Networking-VNets#nics), and its attached service, exists within one and only one subnet of a virtual network.

When you create a VNet, Azure creates a Default Subnet, which spans the whole VNet. You can create more subnets, or stick to this default.

[Subnets](Azure-Networking-Subnets) are a key part of how you implement [Isolation and Segmentation](Azure-Networking-IsolationAndSegmentation). But they're also important to many other aspects of Azure [networking](Azure-Networking) and [security](Azure-IAS), enough that they're discussed in [their own article](Azure-Networking-Subnets).

All of this requires [DNS resolution](Azure-Networking-DNS), discussed in its own article.

# Why Subnets?
## Security
Subnets allow better security, keeping services from being able to see others that they don't need to be able to see, so that [even if part of the VNet is compromised, other parts can remain secure](Azure-IAS-IntraNetworkSecurity-DefenseInDepth).

## [Networking Performance](Azure-Networking-Performance))
Sometimes, the best way to improve performance is to spread out your incoming messages, so that services never even see messages irrelevant to them. There are two important ways of doing that with subnets:

### [Load Balancing](Azure-Networking-Performance-LoadBalancer)
When traffic comes into a subnet, it can be spread out among identical members of a [VM Scale Set](Azure-Implement-VMs-Deployment#vm-scale-sets), a [Container App](Azure-Implement-Native-Containers#azure-container-apps-aca) or a [Kubernetes](Azure-Implement-Native-Containers#azure-kubernetes-services-aks) pod within that subnet. (It can also be distributed to [compute](Azure-Implement-Compute) resources outside the subnet, provided they have a [public](Azure-Networking-Endpoints#public-endpoint) or [restricted](Azure-Networking-Endpoints#restricted-endpoint) endpoint that the subnet can address.)

This is called [Load Balancing](Azure-Networking-Performance-LoadBalancer). One of a public cloud's advantages over a private cloud or an on-prem data center, is that you don't have to write or license your own load balancer; it's furnished by the cloud provider, as a [PaaS](CloudPhilosophy-TypesAndEstates#paas) product.

### [Traffic Routing](Azure-Networking-Performance-TrafficManager)
Where [Load Balancing](Azure-Networking-Performance-LoadBalancer) divvies up traffic among comparable recipients within a subnet, [traffic routing](Azure-Networking-Performance-TrafficManager) distributes traffic based on its kind: maybe to a load balancer, maybe to something else within the subnet, maybe to something outside the subnet entirely.

This way, your login logic never has to see what people do after they're logged in; your sales-message-request logic never sees the desktop client's requests for images for the storefront. This is good for performance. When a service receives a message, it has to examine it and figure out whether it wants to do anything with it or not; that can become a heavy price to pay when you're operating at sufficiently large scale.

# Details of Subnets
## Subnets and Regions
Like its parent [VNet](Azure-Networking-VNets), a Subnet can only exist within a single [Region](Azure-PhysicalImplementation#Regions).

## Subnets, Public Endpoints, and Restricted Endpoints
When you create a [public endpoints](Azure-Networking-Endpoints#public-endpoint) or a [restricted endpoints](Azure-Networking-Endpoints#restricted-endpoint) in any subnet, Azure treats it as belonging to the entire VNet, not the subnet.

As such, a public endpoint from any subnet is accessible to all subnets. So is a restricted endpoint, if its allowlist/whitelist includes the other subnet's IP range.

## Subnets and Network Security Groups
Azure's [Network Security Groups (NSGs)](Azure-Networking-Filtering#Network-Security-Groups) operate at the level of subnets.

## Subnets and Routing
As touched on above, [routing network traffic](Azure-Networking-Routing) is done at the Subnet level. Each subnet can be given a custom route table, directing traffic to specific [NICs](Azure-Networking-VNets#nics) within it, to outside destinations with [public](Azure-Networking-Endpoints#public-endpoint) or [restricted](Azure-Networking-Endpoints#restricted-endpoint) endpoints that it can address, to on-prem servers in a [hybrid cloud](CloudPhilosophy-TypesAndEstates#hybrid-cloud), or to other clouds in a [multi-cloud](CloudPhilosophy-TypesAndEstates#multi-cloud) estate.

## Subnets and [Name Resolution](Azure-Networking-DNS)
Subnets require DNS resolution -- translating names to IPs -- but the rest of Azure networking requires it too. This is discussed in [its own article](Azure-Networking-DNS).

## Subnets and Running Out of IP Addresses
When a subnet is created, its IP address range is fixed -- and when a [VM Scale Set](Azure-Implement-VMs-Deployment#vm-scale-sets), a [Container App](Azure-Implement-Native-Containers#azure-container-apps-aca) or a [Kubernetes pod](Azure-Implement-Native-Containers#azure-kubernetes-services-aks) adds another member, it claims another IP address. Therefore, your subnet can never host more of these scalable compute resources than it has IP addresses!

And subnets, once created, are closer to permanent than not. So size them carefully. Avoid putting multiple horizontally-scaling tasks in the same subnet; and try putting all the tasks that don't require horizontal scaling into a single subnet, with a narrow IP address range.