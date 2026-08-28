# Drivers of Cost
How much does Azure cost? It depends on what you're doing with it, where, and how.

Azure charges as OPEX rather than CAPEX; you only pay for what you use. 

Azure provides [cost optimizations](Azure-MgmtGov-CostManagement-CostOptimizations) for the resources you use. [Azure Advisor](Azure-MgmtGov-Tools-Advisor) will provide cost-optimization advice automatically in the [Azure Portal](Azure-MgmtGov-Tools-Portal), and careful thought can sometimes open up optimizations that the Advisor wouldn't have thought to provide.

The drivers of cost are:

## Resource type
The types of resources you're using, and the settings you've chosen. When you provision a resource, Azure tracks how much of it you use, and charges you accordingly.

Compute, storage, networking, and licensing are charged separately. [Compute](Azure-Implement-Compute) is a major driver of cost in most estates, but is relatively easy to [optimize](Azure-MgmtGov-CostManagement-CostOptimizations). Media-heavy and data-heavy estates will see more expenses from [storage](Azure-StorageTypes), which is harder to optimize. Licensing can be a major cost driver as well, but it can be the hardest of all to reduce.

Storage accounts will charge you differently depending on the kind of data stored, the access speed you want, how many backups you pay for, and the [Region](Azure-PhysicalImplementation#Regions) you use.

A [VM-based](Azure-Implement-VMs) solution requires you to pay for OS licenses and other software licenses on the VM. Rates will differ based on number of VMs, hardware specifications for each (processor count, number of cores, RAM, etc.), the amount of attached storage, and the network interface. As with storage, your choice of [Region](Azure-PhysicalImplementation#Regions) will have an impact.

## Consumption
[Consumption-based pricing](CloudPhilosophy-ConsumptionBasedPricing) is the rule in clouds. If you use more compute or other resources this quarter, you pay more; if you use less, you pay less. But this creates uncertainty for the cloud provider, and they compensate for that uncertainty by charging high prices. Give them firmer guarantees, and you can get various [cost optimizations](Azure-MgmtGov-CostManagement-CostOptimizations).

## Geography
Azure infrastructure is globally distributed, but some [Regions](Azure-PhysicalImplementation) are cheaper and easier to operate in than others. Building a Region's 37th data center is a solved problem, barring lobbying against it. Building its first or second is more of an adventure.

The difference between where you are and where you're transmitting data to, can also have an impact on billing. A data center in Mumbai to serve customers in Peru isn't a great idea in bandwidth terms. This is covered in more detail just below, in Network Traffic.

## Network Traffic
Azure has billing zones, as distinct from [availability zones](Azure-PhysicalImplementation#Availability-Zones); these are a grouping of [Regions](Azure-PhysicalImplementation#Regions) used for data transfer pricing.

Transferring data into the Azure cloud is free, except in certain specialized scenarios that are outside the AZ-900's scope.

But moving data back out of the cloud, or transferring it from one [Region](Azure-PhysicalImplementation#Region) to another, carries a fee, which will be higher or lower depending on the bandwidth of the two Regions. Sending data between two North American or European Regions costs 2 cents per GB as of May 2026; sending it between two South American ones costs 16 cents/GB (making [Data Boxes](Azure-Storage-Migration#data-box) a promising alternative); everywhere else is in the middle.

Data transfer within a Region is normally free, although there are some load-balancer and NAT (Network Address Translation) gateway situations where fees can be charged.

Standard Internet I/O is free for the first 100 GB/month. Past that, it follows the same pattern, North America and Europe cheapest, South America most expensive. All of these rates will change over time.

## Subscription Type
Azure offers free trials: 1 year of free access to certain products, and various credits to be spent within 30 days of signup. Some Azure services are [always free](https://azure.microsoft.com/en-us/pricing/free-services/).

Outside of free trials and free services, there are various subscription types, some of which include usage allowances for certain services which are free with the price of the subscription.

Large organizations will most often use a Microsoft Customer Agreement (MCA). There's also a legacy subscription type, Enterprise Agreements (EA), which you'll encounter in many well-established organizations. Both types of agreement offer discounts, consolidated billing, and extra [cost management tools](Azure-MgmtGov-CostManagement).

## Azure Marketplace costs
In the Azure Marketplace, you can license various [SaaS](CloudPhilosophy-TypesAndEstates#saas) services, and [PaaS](CloudPhilosophy-TypesAndEstates#paas) components for your own estate. Specialized VMs (which arrive with software, data, and configuration ready to go), preconfigured Web servers, and backup software are common examples.

For a product to be listed in the Azure Marketplace, it has to pass Microsoft reviews and certifications. But the vendor can set whatever billing rate and structure they please. Proceed with caution!

Marketplace charges appear on your quarterly Azure bill, but they're pass-through charges. Microsoft collects the money, and transfers it to the vendor.