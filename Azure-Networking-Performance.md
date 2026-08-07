# Network Performance Tools
To improve the performance of your [VNet](Azure-Networking-VNets) and its [subnet(s)](Azure-Networking-Subnets), Azure offers a wide variety of network performance tools.

Five of these tools have roles that are easily confused with each other. The distinctions among them _will_ be on the AZ-900. These are:
* [Load Balancer](Azure-Networking-Performance-LoadBalancer)
    * Distributes vetted incoming traffic to one of several identical [compute resources](Azure-Implement-Compute). Similar to [Traffic Manager](Azure-Networking-Performance-TrafficManager).
* [Application Gateway](Azure-Networking-Performance-ApplicationGateway)
    * Sorts incoming packets based on the URL they're directed to, sending them to the right part of your cloud estate. A little similar to [Front Door](Azure-Networking-Performance-FrontDoor) and very similar to [API Gateway](Azure-Networking-Performance-APIManagement#api-gateway).
* [Front Door](Azure-Networking-Performance-FrontDoor)
    * Caches outgoing content in the [Region](Azure-PhysicalImplementation#Regions) nearest the user, to deliver it more quickly with less use of bandwidth. A little similar to [Application Gateway](Azure-Networking-Performance-ApplicationGateway).
* [Traffic Manager](Azure-Networking-Performance-TrafficManager)
    * Sends incoming network traffic to the [Region](Azure-PhysicalImplementation#Regions) under the least load. Similar to [Load Balancer](Azure-Networking-Performance-LoadBalancer).
* [API Gateway](Azure-Networking-Performance-APIManagement#api-gateway)
    * Does for [API calls](Azure-Networking-Performance-APIManagement#what-are-apis), from one program to another, what [Application Gateway](Azure-Networking-Performance-ApplicationGateway) does for network traffic. Very similar to [Application Gateway](Azure-Networking-Performance-ApplicationGateway) and slightly similar to [Front Door](Azure-Networking-Performance-FrontDoor)
    * [API Gateway](Azure-Networking-Performance-APIManagement#api-gateway) is unusual for being part of [integration](Azure-Integration) and [IAS](Azure-IAS) as well as [networking](Azure-Networking).