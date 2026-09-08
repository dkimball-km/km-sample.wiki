# What is a VPN, and why does it work?
A VPN (Virtual Private Network) creates an "encrypted tunnel" on a network that isn't necessarily encrypted or secure. An encrypted tunnel means:
* The packets are encapsulated: the whole packet is sent as the encrypted payload of another "wrapper" packet
* The wrapper packet, as well, is encrypted
* The sender and recipient have a shared secret that lets them authenticate each other
* The sender and recipient treat the encapsulated packets as if they were sent on a private network

The word "tunnel" is used because, from the endpoints' perspective, traffic sent within the tunnel is invisible to the outside world. And it's routed as if it were sent on a private network.

The VPN endpoints only accept packets that are credible wrappers for intra-VPN packets: they must have the right encryption and the right peer. Once the packet is decrypted, it's treated with more trust, as if it came from a private network.

VPNs can be set up and used entirely within the Azure cloud, connecting two Azure [VNet](Azure-Networking-VNets) to each other; but they're more often used as a bridge between the Azure cloud and the wider world.

# Deploying Azure VPN Gateways
Azure VPN Gateways are deployed within a [VNet](Azure-Networking-VNets). A given VNet has only one VPN Gateway, but that Gateway can host any number of connections.

These connections can be of three kinds:
* Point-to-site, for [Azure Virtual Desktop](Azure-Implement-VirtualDesktop) and people logging in to the network
* Site-to-Site, connecting on-premises data centers, or an on-premises cloud, to this Azure VPN
* Network-to-network, connecting two virtual networks to each other

In all three cases, you can have any number of connections.

# Authentication
Azure VPNs can authenticate by four methods:
* Pre-shared keys (PSK), common for site-to-site connections
* Certificates, common for point-to-site
* [Azure AD authentication](Azure-IAS-IdentityTools-AD), again common for point-to-site
* RADIUS authentication, again a point-to-site method

# Policy-Based and Route-Based
When setting up a VPN, it must be either policy-based or route-based. This is how the VPN determines which traffic needs encryption:

## Policy-Based
Looks at the originator of a packet. All packets from a given list of IP addresses (including IP ranges as well as individual addresses) are encrypted and sent through a particular tunnel.

This is an aging model, limited to a single tunnel and a static network geometry.

It supports only IKEv1, and is not compatible with [ExpressRoute](Azure-Networking-Connectivity-ExpressRoute), [BGP](Azure-Networking-Routing#BGP), multi-site connectivity (equivalent to site-to-site, discussed above), or [VNet](Azure-Networking-VNets)-to-VNet connectivity. Remembering these specific features is outside the scope of the AZ-900; suffice it to say that Policy-Based is getting up there in years.

## Route-Based
Looks at the destination of a packet rather than its originator; if a packet is being sent to a particular IP, it's encrypted and sent through a particular tunnel.

This is the current model as of 2026, supporting multiple tunnels, IKEv2, [BGP](Azure-Networking-Routing#BGP), multi-site, VNet-to-VNet, and [ExpressRoute](Azure-Networking-Connectivity-ExpressRoute). Remembering these specific technologies is outside the AZ-900's scope.

## Choose Route-Based for New Estates
Policy-based was the original model, but route-based is generally preferred today. Route-based is particularly well suited for supporting users logging into a system. It also requires less reconfiguration when subnets are created, or when resources are added to or removed from a VPN.

Route-based is necessary if you need one or more of:
* Connections among multiple VPNs
* Point-to-site connections
* Multisite connections (a design philosophy that uses multiple site-to-site connections to knit several [VNets](Azure-Networking-VNets) together)
* An [Azure ExpressRoute](Azure-Networking-Connectivity-ExpressRoute) Gateway in the same [VNet](Azure-Networking-VNets)

# [High Availability](CloudPhilosophy-Benefits-HighAvailabilityAndScalability#high-availability) for Azure VPNs
## Active-Standby
The basic deployment model is Active-Standby, which is the default mode for VPNs created in Azure.

This is deployed as two VPN instances. When the active instance goes down, whether from planned maintenance or from an unplanned disruption, the standby instance automatically takes over its role.

Connections are lost during this failover, but they can be restored within a few seconds for planned maintenance, and within 90 seconds for unplanned disruption.

## Active-Active
Active-Active creates two instances within the VPN gateway, just like Active-Standby; but this time, both instances are active at the same time.

When an external resource connects to the gateway, it creates tunnels to both instances. If one tunnel stops responding, the resource tries the other one.

Active-Active requires the [BGP routing protocol](Azure-Networking-Routing#BGP), which allows automatic failover, dynamic route propagation, ECMP (Equal-Cost Multi-Path routing), and seamless switching between instances.

# VPNs and [ExpressRoute](Azure-Networking-Connectivity-ExpressRoute)
[ExpressRoute](Azure-Networking-Connectivity-ExpressRoute) connections have resiliency built in, with dual connections, but they can still have problems -- especially physical problems with their cables, or outages that affect an entire [ExpressRoute](Azure-Networking-Connectivity-ExpressRoute) location.

So a VPN can be set up as a failover option for [ExpressRoute](Azure-Networking-Connectivity-ExpressRoute).

In theory, [ExpressRoute](Azure-Networking-Connectivity-ExpressRoute) could be set up as a failover option for a VPN as well; but in practice, [ExpressRoute](Azure-Networking-Connectivity-ExpressRoute) offers higher performance, and you'll either use it with a VPN as backup, or not use it at all.

# Zone-redundant gateways
You can set up a VPN Gateway in multiple [Availability Zones](Azure-PhysicalImplementation#Availability-Zones) of a [Region](Azure-PhysicalImplementation#Region), and an on-premises VPN that connects to all three zones. Or you can set up [ExpressRoute](Azure-Networking-Connectivity-ExpressRoute) across multiple [Availability Zones](Azure-PhysicalImplementation#Availability-Zones), with a zone-redundant VPN as a failover option. Either option creates an extremely reliable connection.

This requires a specialized gateway SKU. Gateway SKUs aren't physical hardware, but are identifiers for VPN gateways; this is all you need to know about them for the AZ-900.

This approach also requires a Standard public IP. There are two kinds of public IPs in Azure: Basic, which can only indicate a single [Availability Zones](Azure-PhysicalImplementation#Availability-Zones); and Standard, which can indicate one or more of them.