# Filtering Network Traffic
For filtering traffic between and among [subnets](Azure-Networking-Subnets), and between any [subnet](Azure-Networking-Subnets) and the wider Internet, Azure offers three types of tool: Network Security Groups, Network Virtual Appliances, and the Azure Firewall. You'll normally want all three.

## Network Security Groups
Network Security Groups (NSGs) are stateless packet filters.

They can be attached to specific resources in your network (meaning specific [NICs](Azure-Networking-VNets#nics)); or to [subnets](Azure-Networking-Subnets) of a [VNet](Azure-Networking-VNets). Remember that a [VNet](Azure-Networking-VNets) might only have one [subnet](Azure-Networking-Subnets), in which case the NSG is filtering all traffic entering and leaving that [VNet](Azure-Networking-VNets).

They're a coarse-grained sieve, a first pass when analyzing a packet. Given the properties of this packet, should it be allowed or dropped? They're given a list of rules, ordered by priority (100 to 4096, first one executed first); all of them must be true for a packet to be allowed to pass.

Azure provides a list of default rules, and you can add more or even remove the default ones; but whatever rules you adopt, they must be simple. Unlike NVAs and the Azure Firewall, NSGs are stateless.

You can use a Network Security Group to open or close a port (for this [subnet](Azure-Networking-Subnets) or [NIC](Azure-Networking-VNets#nics), not globally), allow or reject a protocol, and accept or reject traffic based on its source and destination IP addresses.

When an NSG rejects a packet, the packet is discarded, sparing work for whatever else would otherwise look at it. But when an NSG accepts a packet, the packet isn't yet in the clear; it will be inspected by further security.

## Network Virtual Appliances
Network Virtual Appliances (NVAs) are [virtual machines (VMs)](Azure-Implement-VMs#network-virtual-appliances) that do the work of a hardened network appliance, carrying out one or more specialized tasks. These can be virtualized versions of firewalls, routers, [load balancers](Azure-Networking-Performance-LoadBalancer), or a wide variety of other useful things.

An NVA is a full-fledged [VM](Azure-Implement-VMs), running dedicated software of its own; so it's stateful, like the Azure Firewall and unlike NSGs, and can carry out very complex analysis. It might inspect the packet for malware, unencrypted PHI, or anything else that shouldn't be there; log the packet's contents; apply application-level rules; check whether this packet might be part of an ongoing intrusion; filter it based on the URLs involved or its TLS (Transport Layer Security) status; or do any number of other things. 

Networks will normally use both NSGs and NVAs. If you know that a packet shouldn't be there at all, there's no point giving it the deep inspection an NVA can carry out.

NVAs are often the hub in hub-and-spoke [routing](Azure-Networking-Routing), which requires [user-defined routes](Azure-Networking-Routing#user-defined-routes).

## Azure Firewall
A purpose-built [firewall](https://en.wikipedia.org/wiki/Firewall_(computing)) maintained and expanded by Microsoft, tightly integrated with other Azure monitoring tools, capable of carrying out standard firewall tasks as well as some tasks unique to itself.

An NVA can also be set up as a firewall, but with that choice, you lose the integration with other [security features](Azure-IAS), especially [intra-network security](Azure-IAS-IntraNetworkSecurity), that the Azure Firewall provides.

Like NVAs, and unlike NSGs, the Azure Firewall is stateful. It can do a great deal more than providing a yes/no response for packets; it can even detect and shut down an intrusion attempt as it happens. The Azure Firewall is also kept informed by Microsoft Threat Intelligence feeds, allowing it to adapt when human eyes spot an intrusion, and shut down the intrusion mid-hack.

Also like NVAs, the Azure Firewall can act as a hub in hub-and-spoke [routing](Azure-Networking-Routing).