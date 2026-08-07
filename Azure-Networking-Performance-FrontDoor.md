# Front Door
Azure Front Door is an Azure [PaaS](CloudPhilosophy-TypesAndEstates#paas) service which lets you deliver data to your customers more efficiently.

Its basic operation is to cache data right at the user's front door, at the nearest Azure data center to them; but it also streamlines delivery of dynamic content. Even if the data has to be generated and sent to the user on the fly, it can at least be generated at the nearest data center, and Front Door sees to it that this happens.

Front Door is a part of the Azure CDN, its content-delivery network. Apart from Front Door, the Azure CDN is outside the scope of the AZ-900; but if you've seen "CDN" in various URLs and status messages in Web traffic, that's the sort of thing that Front Door is. CDNs are responsible for delivering large amounts of data quickly and performantly -- especially data that the user will see, but won't interact with and send back to the estate. Think of images and music, not prompts for user input.

Front Door does some routing and load balancing internally, and includes a Web Application Firewall like [Application Gateway](Azure-Networking-Performance-ApplicationGateway)'s, but these aren't things that you'll have access to or be able to configure. Front Door is very strongly [PaaS](CloudPhilosophy-TypesAndEstates#paas), and is meant to be a turnkey solution for medium-sized [cloud estates](CloudPhilosophy-TypesAndEstates#cloud-estates).

Because it specializes in sending data out from your estate, it doesn't have much conceptual overlap with [Load Balancer](Azure-Networking-Performance-LoadBalancer), [Application Gateway](Azure-Networking-Performance-ApplicationGateway), and 
[Traffic Manager](Azure-Networking-Performance-TrafficManager).

But it's a network-performance tool in the same way that they are, and comes up in a lot of the same discussions. It uses a lot of the same ideas, and even the same code, under the hood. And, also like them, it's a lot more prominent in the AZ-900 than it is in Microsoft's training materials.

## Ways of Getting Front Door
Add it to your [cloud estate](CloudPhilosophy-TypesAndEstates#cloud-estates) as a service.

## Networking Layer
[Layer 7](https://en.wikipedia.org/wiki/OSI_model#Layer_7:_Application_layer), Application. Sort of.

Front Door caches data to be sent out from your estate to your customers; thinking of it in terms of OSI layers is a bit misleading.

## Alternatives
Front Door isn't necessary if you're not sending out large amounts of data.

It also isn't necessary if you're using [CosmosDB](Azure-StorageTypes-Databases-CosmosDB). CosmosDB carries out Front Door-like behaviors itself, and gives you many more configuration options than Front Door itself does.

## Other Core Performance Tools
[Load Balancer](Azure-Networking-Performance-LoadBalancer) distributes vetted traffic among [healthy](Azure-MgmtGov-Tools-ServiceHealth), parallelizable [compute resources](Azure-Implement-Compute).

[Application Gateway](Azure-Networking-Performance-ApplicationGateway) sorts incoming packets based on the URL they're directed to, sending them to the right part of your cloud estate.

[Traffic Manager](Azure-Networking-Performance-TrafficManager) sends incoming network traffic to the [Region](Azure-PhysicalImplementation#Regions) under the least load. Of the four core performance tools, it's the most similar to Load Balancer.

[API Gateway](Azure-Networking-Performance-APIManagement#api-gateway) inspects and directs [software activity](Azure-Networking-Performance-APIManagement#what-are-apis) in the same way that [Application Gateway](Azure-Networking-Performance-ApplicationGateway) inspects and directs network traffic.

## Scale
[Estate](CloudPhilosophy-TypesAndEstates#Estates).

Your decision on Front Door is basically whether you want to use it or not. Azure does the rest.