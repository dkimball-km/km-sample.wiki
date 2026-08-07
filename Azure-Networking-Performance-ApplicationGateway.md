# Application Gateway
Azure Application Gateway is an Azure [PaaS](CloudPhilosophy-TypesAndEstates#paas) service which sorts incoming requests. It examines their URL, and uses this to send them to the right destination: "/api/\*" will go to one place, "/images/\*" to another, "/shopping-cart/\*" to a third. All this is highly configurable, and multiple URL elements might send traffic to the same destination. Application Gateway can even rewrite URLs, and headers as well, although you need to be careful there.

It often sends requests to [API Management](Azure-Networking-Performance-APIManagement) instead, for further verification and sanity checks before committing to processing them.

To facilitate [defense in depth](Azure-IAS-IntraNetworkSecurity-DefenseInDepth), it includes a Web Application Firewall (WAF), which is smaller and simpler than a dedicated [Azure firewall](Azure-Networking-Filtering#azure-firewall), but still offers further protection.

It can help to think of the Application Gateway as comparable to the CGI Gateways of yore. A CGI Gateway sent an incoming request to an individual script for processing; Application Gateway sends them to much bigger things. But the basic operation of "sort this based on the URL and send it to the appropriate location" is the same.

Application Gateway is barely mentioned in Microsoft's training materials for the AZ-900, but it's absolutely on the test.

## Per-Region Deployment?
Application Gateway is typically deployed in each [Region](Azure-PhysicalImplementation#Regions) of large cloud [estates](CloudPhilosophy-TypesAndEstates#Estates). But it's sometimes deployed at the [Estate](CloudPhilosophy-TypesAndEstates#Estates) level instead.

In a large cloud estate, an incoming request will be examined and processed by a number of services, and Application Gateway will be one of them. It will always come before [Load Balancer](Azure-Networking-Performance-LoadBalancer), and it will _probably_ come after the highest-level [traffic filtering](https://github.com/dkimball-km/km-sample/wiki/Azure-Networking-Filtering), but nothing else is guaranteed.

Will it come before [Traffic Manager](Azure-Networking-Performance-TrafficManager) or after it? Before or after [API Management](Azure-Networking-Performance-APIManagement)? Will there be [firewalls](Azure-Networking-Filtering#azure-firewall) or [other security measures](Azure-IAS-IntraNetworkSecurity-DefenseInDepth) in between?

The answers will vary from one estate to the next.

## Ways of Getting an Application Gateway
Add it to your [cloud estate](CloudPhilosophy-TypesAndEstates#cloud-estates) as a service.

## Networking Layer
[Layer 7](https://en.wikipedia.org/wiki/OSI_model#Layer_7:_Application_layer), Application.

Application Gateway doesn't work in terms of packets at all, but in terms of fully assembled incoming and outgoing requests.

## Alternatives
A small cloud estate doesn't need an Application Gateway, but there are no estate-scale turnkey alternatives to it within Azure.

## Other Core Performance Tools
[Load Balancer](Azure-Networking-Performance-LoadBalancer) distributes vetted traffic among [healthy](Azure-MgmtGov-Tools-ServiceHealth), parallelizable [compute resources](Azure-Implement-Compute).

[Front Door](Azure-Networking-Performance-FrontDoor) caches outgoing content in the [Region](Azure-PhysicalImplementation#Regions) nearest the user, to deliver it more quickly with less use of bandwidth.

[Traffic Manager](Azure-Networking-Performance-TrafficManager) sends incoming network traffic to the [Region](Azure-PhysicalImplementation#Regions) under the least load. Of the four core performance tools, it's the most similar to Load Balancer.

[API Gateway](Azure-Networking-Performance-APIManagement#api-gateway) inspects and directs [software activity](Azure-Networking-Performance-APIManagement#what-are-apis) in the same way that Application Gateway inspects and directs network traffic.

## Scale
[Region](Azure-PhysicalImplementation#Regions) or [Estate](CloudPhilosophy-TypesAndEstates#Estates).

As a [PaaS](CloudPhilosophy-TypesAndEstates#paas) service, Application Gateway can be deployed anywhere in your network topology, but it's typically deployed at these very high levels.