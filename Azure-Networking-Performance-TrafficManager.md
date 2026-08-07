# Traffic Manager
Azure Traffic Manager is an Azure [PaaS](CloudPhilosophy-TypesAndEstates#paas) service which [routes incoming traffic](Azure-Networking-Routing) to your most performant [Region](Azure-PhysicalImplementation#Regions).

This assumes that your [Regions](Azure-PhysicalImplementation#Regions) are parallelizable and interchangeable; that the traffic in question can be done in any of them; that you can divide work among them like a [Scale Set](Azure-Implement-VMs-Deployment#vm-scale-sets) dividing work among [VMs](Azure-Implement-VMs).

But [Regions](Azure-PhysicalImplementation#Regions) in a [cloud estate](CloudPhilosophy-TypesAndEstates#cloud-estates) are not always interchangeable. Not all traffic will go through Traffic Manager; and the traffic that does go through it, won't always be routed to every Region in your estate. And there are many estates that use multiple Traffic Managers for different types of traffic. Sometimes [Region](Azure-PhysicalImplementation#Regions) capabilities don't overlap. Sometimes different kinds of traffic need to be routed in different ways.

The ways you can use Traffic Manager to route traffic, and the kinds of traffic that might need to be routed in different ways, are well outside the scope of the AZ-900. Configuring Traffic Manager profiles, which are used to define routing behavior, is also outside of scope.

But Traffic Manager itself is within scope. It's a small but relevant subject, more prominent in the AZ-900 than in Microsoft's training materials.

Cloud estates with Traffic Manager will normally also use [Load Balancer](Azure-Networking-Performance-LoadBalancer) and [Application Gateway](Azure-Networking-Performance-ApplicationGateway); they might need [Front Door](Azure-Networking-Performance-FrontDoor) as well.

Like [Load Balancer](Azure-Networking-Performance-LoadBalancer), Traffic Manager uses [health probes](Azure-MgmtGov-Tools-ServiceHealth#Health-Probes) to make sure that a routing destination is responsive and can accept more work. It doesn't send traffic to a [Region](Azure-PhysicalImplementation#Regions) that's currently unresponsive.

## Routing Destinations
Traffic Manager will very often route to an instance of [Application Gateway](Azure-Networking-Performance-ApplicationGateway); these two services are very synergistic. But it can also route to an instance of [Load Balancer](Azure-Networking-Performance-LoadBalancer); or directly to any [network endpoint](Azure-Networking-Endpoint); or even to another instance of Traffic Manager.

## Ways of Getting Traffic Manager
Add it to your [cloud estate](CloudPhilosophy-TypesAndEstates#cloud-estates) as a service.

## Networking Layer
Not applicable.

Traffic Manager does [DNS-based](Azure-Networking-DNS) [packet routing](Azure-Networking-Routing). This changes the ways in which packets move within the [OSI model](https://en.wikipedia.org/wiki/OSI_model), but it isn't part of that model itself.

## Alternatives
Traffic Manager is unnecessary for smaller estates, and there's a bit of overlap between its work and [Application Gateway](Azure-Networking-Performance-ApplicationGateway)'s.

There's no [PaaS](CloudPhilosophy-TypesAndEstates#paas) alternative to it provided by the Azure cloud, but a [multi-cloud](CloudPhilosophy-TypesAndEstates#multi-cloud) estate might use the other cloud provider's Traffic Manager counterpart.

## Other Core Performance Tools
[Load Balancer](Azure-Networking-Performance-LoadBalancer) distributes vetted traffic among [healthy](Azure-MgmtGov-Tools-ServiceHealth), parallelizable [compute resources](Azure-Implement-Compute).

[Application Gateway](Azure-Networking-Performance-ApplicationGateway) sorts incoming packets based on the URL they're directed to, sending them to the right part of your cloud estate.

[Front Door](Azure-Networking-Performance-FrontDoor) caches outgoing content in the [Region](Azure-PhysicalImplementation#Regions) nearest the user, to deliver it more quickly with less use of bandwidth.

[API Gateway](Azure-Networking-Performance-APIManagement#api-gateway) inspects and directs [software activity](Azure-Networking-Performance-APIManagement#what-are-apis) in the same way that [Application Gateway](Azure-Networking-Performance-ApplicationGateway) inspects and directs network traffic.

[API Gateway](Azure-Networking-Performance-APIManagement#api-gateway) inspects and directs [software activity](Azure-Networking-Performance-APIManagement#what-are-apis) in the same way that [Application Gateway](Azure-Networking-Performance-ApplicationGateway) inspects and directs network traffic.

## Scale
[Estate](CloudPhilosophy-TypesAndEstates#Estates).

The point of Traffic Manager is to send packets to one [Region](Azure-PhysicalImplementation#Regions) or another. If it was confined to one Region, there would be no point in using it.