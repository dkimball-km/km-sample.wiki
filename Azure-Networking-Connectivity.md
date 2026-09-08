# Connectivity
[VNets](Azure-Networking-VNets) allow parts of your cloud estate to communicate with each other, and with the wider world. There are a variety of ways to do this:

# Internet Communications
Assign a public IP address to an Azure resource, and it can now send information out to the Internet at large. It can also potentially receive incoming Internet communications. But only if the incoming connection has the right credentials; and if the firewall allows it. Azure [public](Azure-Networking-Endpoints#public-endpoint) [endpoints](Azure-Networking-Endpoints) default to allowing outbound traffic but denying inbound.

Give a non-Azure [load balancer](Azure-Networking-Performance-LoadBalancer) awareness of an Azure resource (adding the Azure resource to the load balancer's backend pool), and the load balancer will assign the Azure resource some of its incoming traffic.

# Intra-Azure Communications
[VNets](Azure-Networking-VNets) allow Azure resources within the VNet to talk to each other. But they're not necessary for every Azure resource.

[VMs](Azure-Implement-VMs), [Azure VM scale sets](Azure-Implement-VMs-Deployment#vm-scale-sets), and [Azure Kubernetes Services](Azure-Implement-Native-Containers#azure-kubernetes-services-aks) require VNets.

Many Azure PaaS services (including [Blob Storage](Azure-StorageTypes-Blobs), [SQL databases](Azure-StorageTypes-Databases-SQL), [Cosmos DB](Azure-StorageTypes-Databases-CosmosDB), [Functions](Azure-Implement-Native-Functions), and [Key Vault](Azure-IAS-Encrypt-KeyManagement#KeyVault)) do not require a [VNets](Azure-Networking-VNets), and communicate over Azure's backbone by default. But to talk with things that can only communicate by [VNets](Azure-Networking-VNets), they need a [Private](Azure-Networking-Endpoints#private-endpoint) or [Service](Azure-Networking-Endpoints#service-endpoint) [Endpoint](Azure-Networking-Endpoints), which the [VNet](Azure-Networking-VNets) can communicate with.

An individual [App Services](Azure-Implement-Native#azure-web-apps-app-services) product doesn't require a [VNet](Azure-Networking-VNets), but the App Service Environment, used to host multiple App Services, does require one.

# VNet Peering
[VNets](Azure-Networking-VNets) can be connected by "Virtual Network Peering," which allows two to connect directly to each other, so that resources in one VNet can access those in another (including NICs for non-VM resources). This allows the two VNets to communicate as if they were a single network, while administrators can change one and leave the other untouched.

Address spaces between the two connected VNets must not overlap. Their subnets remain distinct.

Network traffic among peered Azure VNets travels purely on the Azure [network backbone](Azure-PhysicalImplementation#Network-Backbone), never entering the public Internet.

VNets in different [Subscription](Azure-LogicalOrganization#Subscriptions) can be peered, if they share an [ActiveDirectory](Azure-IAS-IdentityTools-AD) tenant. (A "tenant" is roughly an account; it contains an organization's users, groups, roles, subscriptions, policies, and the rest.)

## VPN-to-VPN and [Routing](Azure-Networking-Routing)
Peered VNets handle [routing](Azure-Networking-Routing) under the hood. The calculations still have to be done, but Azure's software handles the task without further intervention on your part. This contrasts with [hybrid connectivity](Azure-Networking-Connectivity#Hybrid-Connectivity), which requires you to configure [routing](Azure-Networking-Routing).

## Global VNet Peering
[VNets](Azure-Networking-VNets) in different [Regions](Azure-PhysicalImplementation#Regions) can be peered, allowing a globally interconnected network entirely within Azure. This is called Global VNet Peering.

Latency may be higher or lower depending on geography; and Global VNet Peering is not intrinsically transitive. If a network in US-South Central is peered with one in Europe-West, and the one in Europe-West is peered with Europe-East, the US-South Central VNet is not peered with the Europe-East one.

## [VNet](Azure-Networking-VNets)-to-VNet [VPNs](Azure-Networking-Connectivity-VPNs)
Azure also supports allowing a VNet to connect to another by [VPN](Azure-Networking-Connectivity-VPNs). This has been depreciated in favor of VNet peering, but is still supported, and is used in older cloud estates.

# Hybrid Connectivity
In a [hybrid cloud](CloudPhilosophy-TypesAndEstates#hybrid-cloud) estate, hybrid connectivity can connect this on-premises network with one or more Azure VNets. This creates a single network that contains both virtual within-Azure elements, and extra-Azure ones.

Hybrid connectivity requires you to configure [routing](Azure-Networking-Routing), a subject discussed on [its own page](Azure-Networking-Routing).

## Hybrid Connectivity and [Subscription](Azure-LogicalOrganization#Subscriptions)
Each Azure VNet belongs to one and only one [Subscription](Azure-LogicalOrganization#Subscriptions).

It's common to configure hybrid connectivity purely within Azure, so that the [VNets](Azure-Networking-VNets) of different [Subscriptions](Azure-LogicalOrganization#Subscriptions) can talk to each other. If suitable [routing](Azure-Networking-Routing) is configured, the connection is transparent; it's as if all of the VNets are integrated into a single network.

This said, if two VNets in different [Subscriptions](Azure-LogicalOrganization#Subscriptions) share an [ActiveDirectory](Azure-IAS-IdentityTools-AD) tenant, they can use [VNet Peering](Azure-Networking-Connectivity#VNet-Peering) instead. (A "tenant" is roughly an account; it contains an organization's users, groups, roles, subscriptions, policies, and the rest.)

# Ways of Connecting
There are three ways of connecting VNets to the wider world:

## Point-to-Site [VPNs](Azure-Networking-Connectivity-VPNs)
Point-to-site [VPNs](Azure-Networking-Connectivity-VPNs), from a computer outside the Azure environment into the Azure private network. The individual client computer initiates an encrypted VPN connection.

This approach is excellent for remote workers, test environments, and other small-scale connections, but not for connecting two networks to each other.

## Site-to-Site [VPNs](Azure-Networking-Connectivity-VPNs)
Site-to-site [VPNs](Azure-Networking-Connectivity-VPNs) connect your on-premises VPN device or gateway to your Azure service's [VPN gateway](Azure-Networking-Connectivity-VPNs#deploying-azure-vpn-gateways), in a [virtual network](Azure-Networking-VNets). This allows your local network to reach and address Azure devices, and vice-versa. The connection is over the public Internet, but, like all Azure connections, is encrypted.

[Azure VPNs](Azure-Networking-Connectivity-VPNs) are discussed at more length in [their own article](Azure-Networking-Connectivity-VPNs).

## [Azure ExpressRoute](Azure-Networking-Connectivity-ExpressRoute)
ExpressRoute is discussed in [its own article](Azure-Networking-Connectivity-ExpressRoute).