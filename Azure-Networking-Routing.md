# Routing Network Traffic
To operate a [VNet](Azure-Networking-VNets), your software needs to know where to deliver incoming [packets](https://en.wikipedia.org/wiki/Network_packet) to, and where to send outgoing packets in turn. This is called routing.

# Three Kinds of Traffic
Azure divides routeable communications (traffic) into three classes, based on its origins:
* From an Azure [virtual network (VNet)](Azure-Networking-VNets)
* From an on-premises network
* From the public Internet

# Routing Options
Azure provides the following approaches for routing:

## System Routes
These are the default routing approach, which you get if you don't choose one of the override options.

This approach uses Azure's default [route tables](Azure-Networking-Routing#Route-Tables), meaning:
* Traffic to the Internet goes out to the Internet
* Traffic to another [VNet](Azure-Networking-VNets) goes through [VNet peering](Azure-Networking-Connectivity#vnet-peering)
* Traffic to on-prem goes through [VPN](Azure-Networking-Connectivity-VPNs) or [ExpressRoute](Azure-Networking-Connectivity-ExpressRoute)
* Traffic from and to resources in this [VNet](Azure-Networking-VNets), stays within this [VNet](Azure-Networking-VNets)

### When Not to Use
If you need to do one or more of the following, you must override default routing:
* Send traffic through a particular firewall, other than the ones Azure provides by default
* Send traffic through a virtual appliance
* Override Azure's default Internet routing
* Integrate with an existing enterprise routing domain
* Control traffic flow among [VNets](Azure-Networking-VNets) and [subnets](Azure-Networking-Subnets)
* Route traffic asymmetrically
* Establish hub-and-spoke models of routing, useful for heightened security

## Route Tables
Route tables determine how traffic of various kinds should be directed: how packets should be routed among [subnets](Azure-Networking-Subnets) within Azure, and how they should be routed among these three types of communication-generators (public, Azure-internal, and on-premises).

With this approach, you're specifying new routing rules, but leaving Azure's defaults intact in most cases. (With the [System Routes](Azure-Networking-Routing#System-Routes) approach, you're accepting Azure's default route tables in all cases.)

## User-Defined Routes
User-Defined Routes, or UDRs, let you fully control the routing tables among [subnets](Azure-Networking-Subnets) in a [virtual network](Azure-Networking-VNets), and between [virtual networks](Azure-Networking-VNets).

Use with caution! Most cloud estates don't need this level of control over network flow.

This approach overrides Azure's [System Routes](Azure-Networking-Routing#System-Routes) entirely. You can apply a route table for each [subnet](Azure-Networking-Subnets), and can isolate [subnets](Azure-Networking-Subnets) from each other very effectively.

Poorly configured UDRs can easily black-hole traffic, or create security issues.

With UDR, you can:
* Force-tunnel, sending all outbound Internet traffic through a firewall or a proxy on-premises
* Route through a Network Virtual Appliance (NVA)
* Use a hub-and-spokes architecture, so that a hub inspects all traffic on the network
* Set up custom routing between [VNets](Azure-Networking-VNets), when [VNet peering](Azure-Networking-Connectivity#vnet-peering) isn't enough, or when you need asymmetric routing
* Override Azure's default Internet routing, for compliance or security reasons

## BGP
Border Gateway Protocol, or BGP, is [a well-established peer-to-peer networking protocol](https://en.wikipedia.org/wiki/Border_Gateway_Protocol), rolled out in 1994, and a common, solid choice for on-premises networks.

BGP is a must for [hybrid cloud](CloudPhilosophy-TypesAndEstates#hybrid-cloud) estates; refer back to the discussion of [hybrid connectivity](Azure-Networking-Connectivity#hybrid-connectivity). If you're already using BGP in an on-premises network (and you normally will be!), you can connect your existing network to an Azure [VPN gateway](Azure-Networking-Connectivity-VPNs#deploying-azure-vpn-gateways), Azure Route Server (outside the scope of the AZ-900), or [Azure ExpressRoute](Azure-Networking-Connectivity-ExpressRoute), making your Azure resources part of your existing BGP network.

BGP allows servers to exchange routing information and create -- and edit, on the fly -- routing paths. Azure uses it for [ExpressRoute](Azure-Networking-Connectivity-ExpressRoute), [VPN Gateway](Azure-Networking-Connectivity-VPNs#deploying-azure-vpn-gateways), Azure Route Server, and dynamic routing, between on-prem and Azure resources (whether [VNet](Azure-Networking-VNets) or otherwise). It's a necessity for sufficiently large networks.

### BGP and UUCP
As a sidenote (not on the AZ-900), BGP is a lot like [UUCP](https://en.wikipedia.org/wiki/UUCP#Mail_routing) and its [bang-paths](https://en.wikipedia.org/wiki/UUCP#Bang_path), used in early Usenet and elsewhere in early networking. It has three primary differences:
* BGP is within one network or [VNet](Azure-Networking-VNets) only.
* BGP splits its bang-path-equivalent into two parts, a destination plus a path; and when it has a message to send, it sends it in terms of the destination, using whatever path happens to currently be associated with that destination.
* Each server generates and updates its own routing paths, instead of leaving that work to the user. Bang-paths had to be updated manually; BGP does the same work algorithmically. But the basic idea is the same.