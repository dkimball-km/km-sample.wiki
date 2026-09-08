# Azure ExpressRoute
ExpressRoute is a connectivity solution for [hybrid cloud](CloudPhilosophy-TypesAndEstates#hybrid-cloud) and [multi-cloud](CloudPhilosophy-TypesAndEstates#multi-cloud) [estates](CloudPhilosophy-TypesAndEstates#cloud-estates). It includes a [peering location](Azure-Networking-Connectivity-ExpressRoute#Peering-Locations), a [connection type](Azure-Networking-Connectivity-ExpressRoute#Connection-Types), and a [level of service](Azure-Networking-Connectivity-ExpressRoute#Levels-of-Service). You also need an ExpressRoute Gateway within your [VNet](Azure-Networking-VNets).

ExpressRoute creates a dedicated connection between your network (whether a private cloud, another public cloud, or a traditional network) and Azure. This is both more private and higher-bandwidth than the traditional choice of a site-to-site [VPN](Azure-Networking-Connectivity-VPNs), but often carries capital costs for setup.

Microsoft connects an Azure Cloud datacenter to a [peering location](Azure-Networking-Connectivity-ExpressRoute#Peering-Locations), with a dedicated fiber connection. You do the same, connecting one of your data centers to the same place. Azure ExpressRoute runs there, and mediates the link between the two networks.

Each of your locations needs its own dedicated connection to the Azure cloud; ExpressRoute is conceptually "your Azure cloud plus the sites ExpressRouted into it." It's a little bit like [Azure Virtual Desktop](Azure-Implement-VirtualDesktop), but for data centers.

A small amount of metadata still travels over the public internet: [DNS queries](Azure-Networking-DNS), certificate verification, and [Azure CDN](Azure-Networking-Performance-FrontDoor) (Content Delivery Network) requests.

ExpressRoute is particularly good for situations with strict compliance or data-transfer requirements, a consistent need for high bandwidth and low latency, and a need for privacy, keeping traffic and data off the public Internet.

## Peering Locations
A peering location is a site where the Azure cloud network connects to your own network; it's neither Azure nor your data center.

Azure offers three types of peering location:

### Colocation Facilities
The most expensive choice, requiring the highest capital investment, but also the highest-bandwidth and most secure.

A colocation facility is one of three kinds of "peering location." ExpressRoute traffic always enters the Azure network at a peering location, but can go to any Azure [Region](Azure-PhysicalImplementation#Regions) from there.

### Carrier Hotels
Carrier hotels are colocation facilities where equipment, space, and bandwidth can be rented even on a small scale or a short term. The customer owns the equipment or leases it from a third party; the facility provides power and cooling.

### Telecom Networks
When telecom providers have dedicated networks, as most do, these can also be connected directly to the Azure cloud, creating ExpressRoute connections. Here your (encrypted) traffic does travel over the same network as the rest of the telecom provider's traffic, but not with traffic from outside.

## Connection Types
ExpressRoute connection types are:

### Any-to-Any, IP-VPN:
* Provided by cable companies that can do IP-VPN -- AT&T, Verizon, etc. again.
* Your WAN (Wide-Area-Network, corporate intranet) provider connects your corporate WAN to Azure; Azure becomes one more site on your VPN.
* This is the most common model.

### Point-to-Point Ethernet:
* A private fiber link.
* Dedicated layer-2 connection between your data center and Azure
* Physical or virtualized Ethernet circuit

### Cloud Exchange / Colocation Cross-Connect:
* You colocate some of your physical hardware with some of the Azure cloud's physical hardware, at a facility like Equinix
* You plug in the relevant cables between your machines and Microsoft's, and now you're connected

## Levels of Service
ExpressRoute includes three levels of service:

### Local
ExpressRoute-speed access only to the nearest [Region](Azure-PhysicalImplementation#Regions).

### Standard
ExpressRoute-speed access to every [Region](Azure-PhysicalImplementation#Regions) in your [Geopolitical Region](Azure-PhysicalImplementation#geopolitical-regions).

### Premium
ExpressRoute-speed access to every [Region](Azure-PhysicalImplementation#Regions) in the Azure cloud, along with higher [route limits](Azure-Networking-Connectivity-ExpressRoute#Route-Limits).

# Circuits
Circuits are the ExpressRoute connections between your data center and the Azure cloud.

They come in bandwidth tiers, which range (as of 2026) from 50 Mbps to 10 Gbps.

They're capped by your [route limits](Azure-Networking-Connectivity-ExpressRoute#Route-Limits).

The term "circuit" is within the scope of the AZ-900, but the details of circuits are not.

# ExpressRoute and Regions
An ExpressRoute connection is tied to a peering location in a [geopolitical region](Azure-PhysicalImplementation#Geopolitical-Regions) (US, EU, Asia-Pacific, etc.).

In all ExpressRoute [Levels of Service](Azure-Networking-Connectivity-ExpressRoute#Levels-of-Service), you can connect to all [Azure Regions](Azure-PhysicalImplementation#Regions) in that [geopolitical region](Azure-PhysicalImplementation#Geopolitical-Regions) at ExpressRoute speeds.

Your connections outside that [geopolitical region](Azure-PhysicalImplementation#Geopolitical-Regions) will be slower, but will still exist. All [Azure Regions](Azure-PhysicalImplementation#Regions) can communicate with all other [Azure Regions](Azure-PhysicalImplementation#Regions), although not as quickly when ExpressRoute isn't in use.

## Global Reach
ExpressRoute Global Reach lets you connect your own sites to each other over the ExpressRoute backbone, even across continents. It's optional, and not necessary for intra-Azure communications.

When set up, it keeps data off the public Internet, while providing very high speed and bandwidth.

# [Border Gateway Protocol (BGP)](Azure-Networking-Routing)
ExpressRoute provides dynamic routing that merges your network and your Azure cloud, using [BGP, Border Gateway Protocol](Azure-Networking-Routing).

It provides built-in redundancy in every peering location. This built-in redundancy is important to keep your ExpressRoute connection from breaking; it's a matter of physically redundant devices and connections. You can get yet more redundancy by setting up multiple Ethernet circuits, physical or virtual, that connect to the Azure cloud.

## Route Limits
This is outside the scope of the AZ-900:

BGP has "route limits," which restrict how many connections can exist between your network and the Azure cloud. The [Premium level of service](Azure-Networking-Connectivity-ExpressRoute#Premium) gives higher route limits.

# Direct Access
ExpressRoute allows direct access to Microsoft Office 365, Microsoft Dynamics 365, all Azure [compute](Azure-Implement-Compute) services, and "Azure Cloud Services" -- which, in ExpressRoute documentation, means the older PaaS model from Azure Service Manager, and is outside the scope of the AZ-900.

# [Failover](Azure-PhysicalImplementation#Region-Pairs)
ExpressRoute automatically supports failover based on existing [Region Pairs](Azure-PhysicalImplementation#Region-Pairs). It supports Active-Active and Active-Standby failover.