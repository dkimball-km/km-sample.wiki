# Load Balancer
Azure Load Balancer is an Azure [network appliance (NVA)](Azure-Networking-Filtering#network-virtual-appliances) which improves the performance of identical sets of [compute resources](Azure-Implement-Compute). It's mentioned in passing throughout the AZ-900 training materials.

## Distributing Work
Load Balancer has a simple but vital task: sitting in front of a group of identical, parallelizable [virtual machines](Azure-Implement-VMs), or a [VM scale set](Azure-Implement-VMs-Deployment#vm-scale-sets), or other identical [compute resources](Azure-Implement-Compute), it sorts incoming packets, and balances the load for the [compute](Azure-Implement-Compute) it manages. When incoming packets that represent a new request arrive, Load Balancer distributes them evenly among [healthy](Azure-MgmtGov-Tools-ServiceHealth) [compute resource](Azure-Implement-Compute).

It keeps an eye on [service health](Azure-MgmtGov-Tools-ServiceHealth), using [health probes](Azure-MgmtGov-Tools-ServiceHealth#Health-Probes) and only sends new material to healthy, responsive [compute resources](Azure-Implement-Compute). But it doesn't automatically remove unhealthy compute; it assumes that if a resource is unhealthy, that's because it has all the work it can handle, and once it finishes some of its work, it'll become healthy again.

## Conferring Privacy
A secondary benefit of Load Balancer: the [compute resources](Azure-Implement-Compute) it distributes work among, don't have to be part of your [VNet](Azure-Networking-VNets). The Load Balancer instance knows where to find them, and that's enough. In technical terms, this means that it provides outbound connectivity (SNAT) for these [compute resources](Azure-Implement-Compute).

This is a good thing, following the philosophies of [defense in depth](Azure-IAS-IntraNetworkSecurity-DefenseInDepth) and [zero trust](Azure-IAS-IntraNetworkSecurity-ZeroTrust). If the managed [compute](Azure-Implement-Compute) isn't in the [VNet](Azure-Networking-VNets) at all, it can't be tampered with.

## Ways of Getting a Load Balancer
When you're working with [virtual machines](Azure-Implement-VMs), you have to create an instance of Load Balancer as a [network appliance](Azure-Networking-Filtering#network-virtual-appliances), and provision the [VMs](Azure-Implement-VMs) or [VM scale set](Azure-Implement-VMs-Deployment#vm-scale-sets) to it.

[Azure Container Apps](Azure-Implement-Native-Containers#azure-container-apps-aca) contain an instance of Load Balancer under the hood, which you can't see or directly manage.

When you're using a [Kubernetes pod](Azure-Implement-Native-Containers#kubernetes-pods), you can and should create an instance of Load Balancer from a dropdown. [Kubernetes](Azure-Implement-Native-Containers#azure-kubernetes-services-aks) manages it once it's set up.

## Networking Layer
[Layer 4](https://en.wikipedia.org/wiki/OSI_model#Layer_4:_Transport_layer), Transport.

This is [TCP](https://en.wikipedia.org/wiki/Transmission_Control_Protocol)/[UDP](https://en.wikipedia.org/wiki/User_Datagram_Protocol) traffic: semantically meaningful and already screened for threats.

Load Balancer has no role in [network routing](Azure-Networking-Routing) or [packet filtering](Azure-Networking-Filtering). It exclusively works with packets which the network already trusts.

## Alternatives
If you don't use Azure Load Balancer, you'll need to use a load balancer by F5, NGINX, HAProxy, or some other organization. These can be set up as [network appliances](Azure-Networking-Filtering#network-virtual-appliances), and provisioned with Azure resources.

But operating at scale without a load balancer is more or less impossible.

## Other Core Performance Tools
[Application Gateway](Azure-Networking-Performance-ApplicationGateway) sorts incoming packets based on the URL they're directed to, sending them to the right part of your cloud estate.

[Front Door](Azure-Networking-Performance-FrontDoor) caches outgoing content in the [Region](Azure-PhysicalImplementation#Regions) nearest the user, to deliver it more quickly with less use of bandwidth.

[Traffic Manager](Azure-Networking-Performance-TrafficManager) sends incoming network traffic to the [Region](Azure-PhysicalImplementation#Regions) under the least load. Of the four core performance tools, it's the most similar to Load Balancer.

[API Gateway](Azure-Networking-Performance-APIManagement#api-gateway) inspects and directs [software activity](Azure-Networking-Performance-APIManagement#what-are-apis) in the same way that [Application Gateway](Azure-Networking-Performance-ApplicationGateway) inspects and directs network traffic.

## Scale
[Regional](Azure-PhysicalImplementation#Regions). It can allocate resources across [VMs](Azure-Implement-VMs) in multiple [Availability Zones](Azure-PhysicalImplementation#AvailabilityZones).