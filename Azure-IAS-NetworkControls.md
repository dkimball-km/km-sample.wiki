Network controls are the first, most basic part of security for your [VNet](Azure-Networking-VNets): what resources are allowed to talk to each other at all? What external resources are allowed to talk with your cloud estate; and within the estate, what resources may talk to each other, and which ones may not?

(Refer to the concepts of [Zero Trust](Azure-IAS-IntraNetworkSecurity-ZeroTrust) and [Defense in Depth](Azure-IAS-IntraNetworkSecurity-DefenseInDepth).)

The terminology here is a little confusing. Microsoft Learn and the AZ-900 use "Network Controls"; other terms that you'll see in the wild are "Network Access Controls" and "Access Controls." Avoid quotation marks when looking these up.

# Network Controls and Cloud Service Models
In [IaaS](CloudPhilosophy-TypesAndEstates#iaas), you configure all network controls.

In [PaaS](CloudPhilosophy-TypesAndEstates#paas), you configure firewalls, and set up access policies on a per-endpoint basis.

In [SaaS](CloudPhilosophy-TypesAndEstates#saas), the provider handles all network controls except for access policies.

# What are Azure's Network Controls?
There's no Azure package called "Network Controls," although the task is an important one. At least [Azure Advisor](Azure-MgmtGov-Tools-Advisor) provides a centralized page of security recommendations, which will generally include issues with your network controls.

Network controls, or network access controls, in Azure include:
* [Firewalls](Azure-Networking-Filtering#azure-firewall)
    * Firewalls filter traffic at your network perimeter -- accepting or rejecting communications from outside your cloud estate. Contrast with NSGs.
* [VPNs](Azure-Networking-Connectivity-VPNs)
* [Network Security Groups (NSGs)](Azure-Networking-Filtering#network-security-groups)
    * NSGs filter traffic inside your network, at the level of [subnets](Azure-Networking-Subnets#subnets) and individual [NICs](Azure-Networking-VNets#nics). Contrast with firewalls.
* [Private](Azure-Networking-Endpoints#private-endpoint), [restricted](Azure-Networking-Endpoints#restricted-endpoint), and [service](Azure-Networking-Endpoints#service-endpoint) [endpoints](Azure-Networking-Endpoints)
    * Private endpoints are a particularly valuable network control, by removing large amounts of traffic between your VNet and the wider world.
* [Routing](Azure-Networking-Routing)

[API Management](Azure-Networking-Performance-APIManagement) is not a network access control, but it's part of a closely-related category called perimeter controls. In 2025 and 2026, Microsoft began to group network controls and perimeter controls together as Network Security Perimeters (NSPs); NSPs might or might not be on the AZ-900, but it's worth knowing that they're out there in real life.

Many network controls are [network virtual appliances](Azure-Networking-Filtering#network-virtual-appliances), and vice versa, but they're not identical. [Load balancers](Azure-Networking-Performance-LoadBalancer), in particular, are virtual appliances but not network controls.

# Default Allow and Default Deny
There are two approaches for your network controls: default-allow, where everything gets in except known bad sources; and default-deny, where nothing gets in except known good sources.

Default-deny is the better choice when you can get away with using it. If only one IP address on the planet can talk to you, then a hacker can have the perfect payload to aim at your system and accomplish nothing, because he doesn't have that IP address. The technical term for this is "minimizing the attack surface."

But the point of the Internet is being able to communicate, rather than being able to deny communication; and so your estate will normally need default-allow for some of its endpoints and APIs.

If an endpoint or API needs to receive communications from a wide range of sources -- like a Web storefront or a webpage host, or an [Azure Virtual Desktop](Azure-Implement-VirtualDesktop) endpoint -- it should be default-allow.

But if it's doing a specialized task where it needs to talk with certain known servers and data sources, it should be default-deny, because only its known counterparties have a plausible case for accessing it; everything else either doesn't want to communicate with it (and so loses nothing by being shut out), or else is a bad actor (and shutting it out is actively desirable). [Event Hub](Azure-Integration-EventHub), for example, is almost always default-deny.