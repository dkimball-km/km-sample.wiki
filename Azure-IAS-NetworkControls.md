Network controls are who and what is allowed into and out of your system. Firewalls, VPNs, and DDOS protection are network controls. So are internal structuring and security systems, aspects of [Zero Trust](Azure-IAS-IntraNetworkSecurity-ZeroTrust) and [Defense in Depth](Azure-IAS-IntraNetworkSecurity-DefenseInDepth) -- systems like Network Security Groups (allowing internal firewalls within your network) and private endpoints (allowing parts of your network to be available only to certain other parts, not to all of it).

Routing and load-balancing rules are also network controls.

In IaaS, you configure all network controls. In PaaS, you configure firewalls but not much else. In SaaS, the provider handles all of it; you only configure access policies.